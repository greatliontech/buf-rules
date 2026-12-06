# `buf-rules`

**Buf-migration compatibility ruleset** for [`pb`](https://github.com/greatliontech/pb) — a thin `celEnv: 1` adapter built on top of [`github.com/greatliontech/pb-rules`](https://github.com/greatliontech/pb-rules) (`v0.1.1`) that preserves Buf's exact **113 rule IDs** (**45 `lint`** + **68 `breaking`**), category tags, typed `params`, and **87 exported `buf.*` helpers** across `proto2`, `proto3`, and Protobuf Editions (`2023`..`2026`).

> [!TIP]
> **Starting a new Protobuf repository?** Use [`github.com/greatliontech/pb-rules`](https://github.com/greatliontech/pb-rules) directly instead. It provides minimal, Editions-first categories (`STYLE`, `STRUCTURE`, `DOCS`, `EDITIONS`; `WIRE`, `WIRE_JSON`, `SOURCE`) with deterministic `pb lint --fix` quick-fixes and zero legacy codegen option rules. Keep `buf-rules` when migrating existing `buf.yaml` repositories via `pb migrate` or while transitioning incrementally — see [Graduating from `buf-rules` to `pb-rules`](#graduating-from-buf-rules-to-pb-rules).

Two Buf rules are intentionally absent:
- `PROTOVALIDATE` — evaluates `buf.validate` CEL constraint expressions embedded in field options rather than Protobuf schema structure.
- `FILE_SAME_PHP_GENERIC_SERVICES` — governed a `FileOptions` field (`php_generic_services`) removed from upstream `google/protobuf/descriptor.proto`.

Behavioral notes (`v0.3.0+`, inherited from [`pb-rules@v0.1.1`](https://github.com/greatliontech/pb-rules)):
- **`IMPORT_USED`** follows only direct `import` and up to **8 transitive `import public` hops** (ignoring private transitive imports). Unused imports that merely share a private import with the caller are now caught; `import public` chains deeper than 8 hops are outside the non-recursive `celEnv: 1` traversal bound.
- **Child-deletion rules** (`RPC_NO_DELETE`, `ONEOF_NO_DELETE`, `FIELD_NO_DELETE*`, `ENUM_VALUE_NO_DELETE*`) guard against parent FQN kind swaps (e.g., replacing an `enum` with a `service` or `message`) instead of throwing `ErrEval` or emitting spurious child findings.
- **Reserved & extension ranges** (`RESERVED_MESSAGE_NO_DELETE`, `RESERVED_ENUM_NO_DELETE`, `EXTENSION_MESSAGE_NO_DELETE`) allow lossless contiguous range splits (e.g., `1 to 5` → `1 to 2, 3 to 5`).
- **Explicit proto2 defaults** (`option message_set_wire_format = false;` and `option idempotency_level = IDEMPOTENCY_UNKNOWN;`) are coalesced with unset options so adding/removing redundant defaults does not trigger false positives.
- **Editions/C++ helpers:** `fieldEffectiveCardinality` treats singular extensions as `'explicit'`, and `FIELD_SAME_CPP_STRING_TYPE` accounts for explicit `ctype = STRING` and `ctype = STRING_PIECE` (mapped to `VIEW`) alongside `CORD`.

---

## Contents

- [Quickstart (`pb.yaml`)](#quickstart-pbyaml)
- [Graduating from `buf-rules` to `pb-rules`](#graduating-from-buf-rules-to-pb-rules)
- [Categories & Rule Parameters](#categories--rule-parameters)
- [Lint Rule Catalog (45 Rules)](#lint-rule-catalog-45-rules)
- [Breaking Rule Catalog (68 Rules)](#breaking-rule-catalog-68-rules)
- [Composing Custom Rules with Exported `buf.*` Functions](#composing-custom-rules-with-exported-buf-functions)
- [Development & Verification](#development--verification)
- [License](#license)

---

## Quickstart (`pb.yaml`)

`pb migrate` configures `github.com/greatliontech/buf-rules` automatically from your existing `buf.yaml`. To wire it manually, import it under an alias (conventionally `buf`) in `pb.yaml` and select category tags or individual rules:

```yaml title="pb.yaml"
# yaml-language-server: $schema=https://greatliontech.github.io/pb/schemas/pb.schema.json
module: github.com/acme/orders
root: proto
lint:
  rulesets:
    - path: github.com/greatliontech/buf-rules
      version: v0.3.0
      alias: buf
  enable:
    - buf:COMMENT_SERVICE
    - buf:STANDARD
  exclude:
    - buf:PACKAGE_DIRECTORY_MATCH
  severity:
    buf:COMMENT_SERVICE: warning
  params:
    buf:ENUM_ZERO_VALUE_SUFFIX:
      suffix: _UNSPECIFIED
    buf:SERVICE_SUFFIX:
      suffix: Service
breaking:
  against: main
  rulesets:
    - path: github.com/greatliontech/buf-rules
      version: v0.3.0
      alias: buf
  enable:
    - buf:FILE
  params:
    buf:FILE:
      ignore_unstable_packages: true
```

Pin in `pb.lock` and run checks:

```sh
pb dep tidy
pb check --against main
```

Release tags starting at `v0.3.0` are signed keyless with Sigstore `gitsign` in offline Rekor mode (embedding the `TransparencyLogEntry` unsigned CMS attribute, OID `1.3.6.1.4.1.57264.3.1`), and `buf-rules` pins and verifies its own `pb-rules@v0.1.1` dependency under `trust.posture: require-provenance`. Downstream `pb dep tidy` records both `buf-rules@v0.3.0` and transitive `pb-rules@v0.1.1` under `rulesets:` in the consumer's `pb.lock`, evaluating both against the consumer's own `pb.yaml` `trust:` policy (since external `trust:` blocks are authoring-only; scoped private-repo tokens must grant read access to both repos while private).

---

## Graduating from `buf-rules` to `pb-rules`

Once your repository has migrated off Buf and you want deterministic `pb lint --fix` quick-fixes, explicit Editions feature checks, and a smaller rule surface:

1. **Move per-file language options** (`go_package`, `java_package`, `csharp_namespace`, etc.) into `pb.yaml` `generate.overrides` so `.proto` files remain language-agnostic (eliminating the need for `PACKAGE_SAME_*` and `FILE_SAME_*` boilerplate; if you must pin a specific file option, import `github.com/greatliontech/pb-rules` — for example with `alias: core` — and call `core.fileSameOption(old, new, '<opt>')` in a local `*.rules.yaml`).
2. **Swap `rulesets` from `buf-rules` to `pb-rules`** using this category mapping:

| `buf-rules` (`buf:*`) | `pb-rules` (`pb:*`) | Notes |
| :--- | :--- | :--- |
| `buf:MINIMAL`, `buf:BASIC`, `buf:STANDARD` | `pb:STYLE`, `pb:STRUCTURE`, `pb:EDITIONS` | Adds 12 deterministic `--fix` quick-fixes and `EXTENSION_LOWER_SNAKE_CASE` in `pb:STYLE`; promotes `IMPORT_NO_WEAK` and `STABLE_PACKAGE_NO_IMPORT_UNSTABLE` from opt-in into `pb:STRUCTURE`. On `proto3`, add `pb:EDITION_REQUIRED` to `lint.exclude`; while still on `proto2`, defer `pb:EDITIONS` (or also exclude `ENUM_OPEN`, `STRING_UTF8_VERIFY`, `MESSAGE_JSON_FORMAT_ALLOW`, `ENUM_JSON_FORMAT_ALLOW`, and `FIELD_NO_DELIMITED_ENCODING`). |
| `buf:COMMENTS` | `pb:DOCS` | Also checks `extension` leading comments (`COMMENT_EXTENSION`) |
| `buf:UNARY_RPC` | *(local rule if needed)* | `!method.client_streaming` / `!method.server_streaming` |
| `buf:PACKAGE` (or `buf:FILE`) | `pb:SOURCE` | Package-scoped source compatibility (31 rules; allows moving declarations between files within one package and promotes `MESSAGE_SAME_MESSAGE_SET_WIRE_FORMAT` from opt-in) |
| `buf:WIRE_JSON` | `pb:WIRE_JSON` | Binary wire + ProtoJSON compatibility (23 rules; promotes `MESSAGE_SAME_MESSAGE_SET_WIRE_FORMAT` from opt-in) |
| `buf:WIRE` | `pb:WIRE` | Binary wire-only compatibility (16 rules; promotes `MESSAGE_SAME_MESSAGE_SET_WIRE_FORMAT` from opt-in) |

3. **Update `pb.yaml` selectors and inline `// pb:ignore` comments _before_ running `--fix`:**
   - Remove dropped `PACKAGE_SAME_*` / `FILE_SAME_*` selectors from `exclude`, `severity`, `params`, and `ignore`, and switch remaining prefixes from `buf:` to `pb:`.
   - Rewrite inline `// pb:ignore buf:<RULE>` directives to `// pb:ignore pb:<RULE>` first so waived identifiers are not rewritten by `--fix`.
   - Update renamed rule IDs in both `pb.yaml` and inline comments:
     - `buf:FIELD_NOT_REQUIRED` → `pb:FIELD_NO_LEGACY_REQUIRED`
     - `buf:PACKAGE_{MESSAGE,ENUM,SERVICE,EXTENSION}_NO_DELETE` → `pb:{MESSAGE,ENUM,SERVICE,EXTENSION}_NO_DELETE`
4. **Run `pb dep tidy && pb lint --fix && pb check`** (identifier quick-fixes update declaration sites only; review the diff if any referenced type is renamed).

---

## Categories & Rule Parameters

### Lint Categories

| Tag | Rules | Summary |
| :--- | :---: | :--- |
| **`MINIMAL`** | 5 | Package declaration (`PACKAGE_DEFINED`), directory/package layout (`DIRECTORY_SAME_PACKAGE`, `PACKAGE_SAME_DIRECTORY`, `PACKAGE_DIRECTORY_MATCH`), and acyclic package imports (`PACKAGE_NO_IMPORT_CYCLE`). |
| **`BASIC`** | 26 | Everything in `MINIMAL` plus PascalCase / `lower_snake_case` / `UPPER_SNAKE_CASE` naming, first enum value `0`, no `allow_alias`, no `required` fields, explicit `syntax`/`edition`, used non-`public` imports, and per-package language option consistency (`PACKAGE_SAME_*`). |
| **`STANDARD`** | 34 | Everything in `BASIC` plus `lower_snake_case.proto` filenames, enum value prefix & zero-value suffix, package version suffix (`v1`, `v1beta1`, etc.), `Service` suffix, unique `Request`/`Response` types, and standard RPC request/response naming. |
| **`COMMENTS`** | 7 | Non-empty leading doc comments on `enum`, `enum-value`, `field`, `message`, `oneof`, `method`, and `service` declarations. |
| **`UNARY_RPC`** | 2 | Disallows client-streaming (`RPC_NO_CLIENT_STREAMING`) and server-streaming (`RPC_NO_SERVER_STREAMING`) RPCs. |
| *(opt-in)* | 2 | `IMPORT_NO_WEAK` and `STABLE_PACKAGE_NO_IMPORT_UNSTABLE` (enable explicitly by ID). |

### Breaking Categories

| Tag | Rules | Summary |
| :--- | :---: | :--- |
| **`FILE`** | 51 | Strictest per-file source, generated-stub, ProtoJSON, and binary wire compatibility (flags moving declarations between `.proto` files). |
| **`PACKAGE`** | 51 | Per-package source, generated-stub, ProtoJSON, and binary wire compatibility (permits moving messages, enums, services, and extensions across files within the same Protobuf package). |
| **`WIRE_JSON`** | 22 | Binary wire + ProtoJSON compatibility (enforces field/enum names, JSON formats, and name/number reservation on deletion). |
| **`WIRE`** | 15 | Binary wire-only compatibility (permits wire-compatible type/cardinality evolutions and field renames while requiring number reservation on deletion). |
| *(opt-in)* | 4 | `FIELD_SAME_CTYPE`, `FIELD_SAME_LABEL`, `FILE_SAME_JAVA_STRING_CHECK_UTF8`, and `MESSAGE_SAME_MESSAGE_SET_WIRE_FORMAT` (enable explicitly by ID). |

### Typed Rule Parameters (`params`)

| Rule / Category Tag | Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `buf:ENUM_ZERO_VALUE_SUFFIX` | `suffix` | `string` | `"_UNSPECIFIED"` | Required suffix on enum values with number `0`. |
| `buf:SERVICE_SUFFIX` | `suffix` | `string` | `"Service"` | Required suffix on `service` names. |
| `buf:RPC_REQUEST_STANDARD_NAME` | `allow_empty` | `bool` | `false` | Allow `google.protobuf.Empty` as an RPC request message. |
| `buf:RPC_RESPONSE_STANDARD_NAME` | `allow_empty` | `bool` | `false` | Allow `google.protobuf.Empty` as an RPC response message. |
| `buf:RPC_REQUEST_RESPONSE_UNIQUE` | `allow_same` | `bool` | `false` | Allow a single RPC to share the same request and response message. |
| `buf:RPC_REQUEST_RESPONSE_UNIQUE` | `allow_empty_requests` | `bool` | `false` | Exempt `google.protobuf.Empty` requests from uniqueness checks. |
| `buf:RPC_REQUEST_RESPONSE_UNIQUE` | `allow_empty_responses` | `bool` | `false` | Exempt `google.protobuf.Empty` responses from uniqueness checks. |
| Every `breaking` rule *(or `buf:FILE`, `buf:PACKAGE`, `buf:WIRE_JSON`, `buf:WIRE`)* | `ignore_unstable_packages` | `bool` | `false` | Skip breaking checks on unstable package versions (`v1alpha1`, `v1beta1`, `v1test`, `v1p1beta1`, etc.); per-rule `params` override category-tag `params`. |

---

## Lint Rule Catalog (45 Rules)

| Rule ID | Target | Categories | Parameters | Source |
| :--- | :--- | :--- | :--- | :--- |
| `COMMENT_ENUM` | `enum` | `COMMENTS` | — | [`lint/comments.rules.yaml`](lint/comments.rules.yaml) |
| `COMMENT_ENUM_VALUE` | `enum-value` | `COMMENTS` | — | [`lint/comments.rules.yaml`](lint/comments.rules.yaml) |
| `COMMENT_FIELD` | `field` | `COMMENTS` | — | [`lint/comments.rules.yaml`](lint/comments.rules.yaml) |
| `COMMENT_MESSAGE` | `message` | `COMMENTS` | — | [`lint/comments.rules.yaml`](lint/comments.rules.yaml) |
| `COMMENT_ONEOF` | `oneof` | `COMMENTS` | — | [`lint/comments.rules.yaml`](lint/comments.rules.yaml) |
| `COMMENT_RPC` | `method` | `COMMENTS` | — | [`lint/comments.rules.yaml`](lint/comments.rules.yaml) |
| `COMMENT_SERVICE` | `service` | `COMMENTS` | — | [`lint/comments.rules.yaml`](lint/comments.rules.yaml) |
| `DIRECTORY_SAME_PACKAGE` | `set` | `MINIMAL`, `BASIC`, `STANDARD` | — | [`lint/package.rules.yaml`](lint/package.rules.yaml) |
| `ENUM_FIRST_VALUE_ZERO` | `enum` | `BASIC`, `STANDARD` | — | [`lint/structure.rules.yaml`](lint/structure.rules.yaml) |
| `ENUM_NO_ALLOW_ALIAS` | `enum` | `BASIC`, `STANDARD` | — | [`lint/structure.rules.yaml`](lint/structure.rules.yaml) |
| `ENUM_PASCAL_CASE` | `enum` | `BASIC`, `STANDARD` | — | [`lint/naming.rules.yaml`](lint/naming.rules.yaml) |
| `ENUM_VALUE_PREFIX` | `enum-value` | `STANDARD` | — | [`lint/naming.rules.yaml`](lint/naming.rules.yaml) |
| `ENUM_VALUE_UPPER_SNAKE_CASE` | `enum-value` | `BASIC`, `STANDARD` | — | [`lint/naming.rules.yaml`](lint/naming.rules.yaml) |
| `ENUM_ZERO_VALUE_SUFFIX` | `enum-value` | `STANDARD` | `suffix` (`string`, default `_UNSPECIFIED`) | [`lint/naming.rules.yaml`](lint/naming.rules.yaml) |
| `FIELD_LOWER_SNAKE_CASE` | `field` | `BASIC`, `STANDARD` | — | [`lint/naming.rules.yaml`](lint/naming.rules.yaml) |
| `FIELD_NOT_REQUIRED` | `field` | `BASIC`, `STANDARD` | — | [`lint/structure.rules.yaml`](lint/structure.rules.yaml) |
| `FILE_LOWER_SNAKE_CASE` | `file` | `STANDARD` | — | [`lint/naming.rules.yaml`](lint/naming.rules.yaml) |
| `IMPORT_NO_PUBLIC` | `file` | `BASIC`, `STANDARD` | — | [`lint/structure.rules.yaml`](lint/structure.rules.yaml) |
| `IMPORT_NO_WEAK` | `file` | *(opt-in)* | — | [`lint/structure.rules.yaml`](lint/structure.rules.yaml) |
| `IMPORT_USED` | `file` | `BASIC`, `STANDARD` | — | [`lint/structure.rules.yaml`](lint/structure.rules.yaml) |
| `MESSAGE_PASCAL_CASE` | `message` | `BASIC`, `STANDARD` | — | [`lint/naming.rules.yaml`](lint/naming.rules.yaml) |
| `ONEOF_LOWER_SNAKE_CASE` | `oneof` | `BASIC`, `STANDARD` | — | [`lint/naming.rules.yaml`](lint/naming.rules.yaml) |
| `PACKAGE_DEFINED` | `file` | `MINIMAL`, `BASIC`, `STANDARD` | — | [`lint/package.rules.yaml`](lint/package.rules.yaml) |
| `PACKAGE_DIRECTORY_MATCH` | `file` | `MINIMAL`, `BASIC`, `STANDARD` | — | [`lint/package.rules.yaml`](lint/package.rules.yaml) |
| `PACKAGE_LOWER_SNAKE_CASE` | `file` | `BASIC`, `STANDARD` | — | [`lint/naming.rules.yaml`](lint/naming.rules.yaml) |
| `PACKAGE_NO_IMPORT_CYCLE` | `set` | `MINIMAL`, `BASIC`, `STANDARD` | — | [`lint/package.rules.yaml`](lint/package.rules.yaml) |
| `PACKAGE_SAME_CSHARP_NAMESPACE` | `package` | `BASIC`, `STANDARD` | — | [`lint/package.rules.yaml`](lint/package.rules.yaml) |
| `PACKAGE_SAME_DIRECTORY` | `package` | `MINIMAL`, `BASIC`, `STANDARD` | — | [`lint/package.rules.yaml`](lint/package.rules.yaml) |
| `PACKAGE_SAME_GO_PACKAGE` | `package` | `BASIC`, `STANDARD` | — | [`lint/package.rules.yaml`](lint/package.rules.yaml) |
| `PACKAGE_SAME_JAVA_MULTIPLE_FILES` | `package` | `BASIC`, `STANDARD` | — | [`lint/package.rules.yaml`](lint/package.rules.yaml) |
| `PACKAGE_SAME_JAVA_PACKAGE` | `package` | `BASIC`, `STANDARD` | — | [`lint/package.rules.yaml`](lint/package.rules.yaml) |
| `PACKAGE_SAME_PHP_NAMESPACE` | `package` | `BASIC`, `STANDARD` | — | [`lint/package.rules.yaml`](lint/package.rules.yaml) |
| `PACKAGE_SAME_RUBY_PACKAGE` | `package` | `BASIC`, `STANDARD` | — | [`lint/package.rules.yaml`](lint/package.rules.yaml) |
| `PACKAGE_SAME_SWIFT_PREFIX` | `package` | `BASIC`, `STANDARD` | — | [`lint/package.rules.yaml`](lint/package.rules.yaml) |
| `PACKAGE_VERSION_SUFFIX` | `file` | `STANDARD` | — | [`lint/package.rules.yaml`](lint/package.rules.yaml) |
| `RPC_NO_CLIENT_STREAMING` | `method` | `UNARY_RPC` | — | [`lint/structure.rules.yaml`](lint/structure.rules.yaml) |
| `RPC_NO_SERVER_STREAMING` | `method` | `UNARY_RPC` | — | [`lint/structure.rules.yaml`](lint/structure.rules.yaml) |
| `RPC_PASCAL_CASE` | `method` | `BASIC`, `STANDARD` | — | [`lint/naming.rules.yaml`](lint/naming.rules.yaml) |
| `RPC_REQUEST_RESPONSE_UNIQUE` | `set` | `STANDARD` | `allow_same` (`bool`, default `false`), `allow_empty_requests` (`bool`, default `false`), `allow_empty_responses` (`bool`, default `false`) | [`lint/structure.rules.yaml`](lint/structure.rules.yaml) |
| `RPC_REQUEST_STANDARD_NAME` | `method` | `STANDARD` | `allow_empty` (`bool`, default `false`) | [`lint/structure.rules.yaml`](lint/structure.rules.yaml) |
| `RPC_RESPONSE_STANDARD_NAME` | `method` | `STANDARD` | `allow_empty` (`bool`, default `false`) | [`lint/structure.rules.yaml`](lint/structure.rules.yaml) |
| `SERVICE_PASCAL_CASE` | `service` | `BASIC`, `STANDARD` | — | [`lint/naming.rules.yaml`](lint/naming.rules.yaml) |
| `SERVICE_SUFFIX` | `service` | `STANDARD` | `suffix` (`string`, default `Service`) | [`lint/naming.rules.yaml`](lint/naming.rules.yaml) |
| `STABLE_PACKAGE_NO_IMPORT_UNSTABLE` | `file` | *(opt-in)* | — | [`lint/package.rules.yaml`](lint/package.rules.yaml) |
| `SYNTAX_SPECIFIED` | `file` | `BASIC`, `STANDARD` | — | [`lint/package.rules.yaml`](lint/package.rules.yaml) |

---

## Breaking Rule Catalog (68 Rules)

Every breaking rule below accepts `ignore_unstable_packages` (`bool`, default `false`).

| Rule ID | Target | Categories | Source |
| :--- | :--- | :--- | :--- |
| `ENUM_NO_DELETE` | `enum` | `FILE` | [`breaking/deletion.rules.yaml`](breaking/deletion.rules.yaml) |
| `ENUM_SAME_JSON_FORMAT` | `enum` | `FILE`, `PACKAGE`, `WIRE_JSON` | [`breaking/entity.rules.yaml`](breaking/entity.rules.yaml) |
| `ENUM_SAME_TYPE` | `enum` | `FILE`, `PACKAGE` | [`breaking/entity.rules.yaml`](breaking/entity.rules.yaml) |
| `ENUM_VALUE_NO_DELETE` | `enum-value` | `FILE`, `PACKAGE` | [`breaking/deletion.rules.yaml`](breaking/deletion.rules.yaml) |
| `ENUM_VALUE_NO_DELETE_UNLESS_NAME_RESERVED` | `enum-value` | `WIRE_JSON` | [`breaking/deletion.rules.yaml`](breaking/deletion.rules.yaml) |
| `ENUM_VALUE_NO_DELETE_UNLESS_NUMBER_RESERVED` | `enum-value` | `WIRE`, `WIRE_JSON` | [`breaking/deletion.rules.yaml`](breaking/deletion.rules.yaml) |
| `ENUM_VALUE_SAME_NAME` | `enum-value` | `FILE`, `PACKAGE`, `WIRE_JSON` | [`breaking/entity.rules.yaml`](breaking/entity.rules.yaml) |
| `EXTENSION_MESSAGE_NO_DELETE` | `message` | `FILE`, `PACKAGE` | [`breaking/deletion.rules.yaml`](breaking/deletion.rules.yaml) |
| `EXTENSION_NO_DELETE` | `extension` | `FILE` | [`breaking/deletion.rules.yaml`](breaking/deletion.rules.yaml) |
| `FIELD_NO_DELETE` | `field` | `FILE`, `PACKAGE` | [`breaking/deletion.rules.yaml`](breaking/deletion.rules.yaml) |
| `FIELD_NO_DELETE_UNLESS_NAME_RESERVED` | `field` | `WIRE_JSON` | [`breaking/deletion.rules.yaml`](breaking/deletion.rules.yaml) |
| `FIELD_NO_DELETE_UNLESS_NUMBER_RESERVED` | `field` | `WIRE`, `WIRE_JSON` | [`breaking/deletion.rules.yaml`](breaking/deletion.rules.yaml) |
| `FIELD_SAME_CARDINALITY` | `field` | `FILE`, `PACKAGE` | [`breaking/field.rules.yaml`](breaking/field.rules.yaml) |
| `FIELD_SAME_CPP_STRING_TYPE` | `field` | `FILE`, `PACKAGE` | [`breaking/field.rules.yaml`](breaking/field.rules.yaml) |
| `FIELD_SAME_CTYPE` | `field` | *(opt-in)* | [`breaking/field.rules.yaml`](breaking/field.rules.yaml) |
| `FIELD_SAME_DEFAULT` | `field` | `FILE`, `PACKAGE`, `WIRE_JSON`, `WIRE` | [`breaking/field.rules.yaml`](breaking/field.rules.yaml) |
| `FIELD_SAME_JAVA_UTF8_VALIDATION` | `field` | `FILE`, `PACKAGE` | [`breaking/field.rules.yaml`](breaking/field.rules.yaml) |
| `FIELD_SAME_JSON_NAME` | `field` | `FILE`, `PACKAGE`, `WIRE_JSON` | [`breaking/field.rules.yaml`](breaking/field.rules.yaml) |
| `FIELD_SAME_JSTYPE` | `field` | `FILE`, `PACKAGE` | [`breaking/field.rules.yaml`](breaking/field.rules.yaml) |
| `FIELD_SAME_LABEL` | `field` | *(opt-in)* | [`breaking/field.rules.yaml`](breaking/field.rules.yaml) |
| `FIELD_SAME_NAME` | `field` | `FILE`, `PACKAGE`, `WIRE_JSON` | [`breaking/field.rules.yaml`](breaking/field.rules.yaml) |
| `FIELD_SAME_ONEOF` | `field` | `FILE`, `PACKAGE`, `WIRE_JSON`, `WIRE` | [`breaking/field.rules.yaml`](breaking/field.rules.yaml) |
| `FIELD_SAME_TYPE` | `field` | `FILE`, `PACKAGE` | [`breaking/field.rules.yaml`](breaking/field.rules.yaml) |
| `FIELD_SAME_UTF8_VALIDATION` | `field` | `FILE`, `PACKAGE` | [`breaking/field.rules.yaml`](breaking/field.rules.yaml) |
| `FIELD_WIRE_COMPATIBLE_CARDINALITY` | `field` | `WIRE` | [`breaking/field.rules.yaml`](breaking/field.rules.yaml) |
| `FIELD_WIRE_COMPATIBLE_TYPE` | `field` | `WIRE` | [`breaking/field.rules.yaml`](breaking/field.rules.yaml) |
| `FIELD_WIRE_JSON_COMPATIBLE_CARDINALITY` | `field` | `WIRE_JSON` | [`breaking/field.rules.yaml`](breaking/field.rules.yaml) |
| `FIELD_WIRE_JSON_COMPATIBLE_TYPE` | `field` | `WIRE_JSON` | [`breaking/field.rules.yaml`](breaking/field.rules.yaml) |
| `FILE_NO_DELETE` | `file` | `FILE` | [`breaking/deletion.rules.yaml`](breaking/deletion.rules.yaml) |
| `FILE_SAME_CC_ENABLE_ARENAS` | `file` | `FILE`, `PACKAGE` | [`breaking/file.rules.yaml`](breaking/file.rules.yaml) |
| `FILE_SAME_CC_GENERIC_SERVICES` | `file` | `FILE`, `PACKAGE` | [`breaking/file.rules.yaml`](breaking/file.rules.yaml) |
| `FILE_SAME_CSHARP_NAMESPACE` | `file` | `FILE`, `PACKAGE` | [`breaking/file.rules.yaml`](breaking/file.rules.yaml) |
| `FILE_SAME_GO_PACKAGE` | `file` | `FILE`, `PACKAGE` | [`breaking/file.rules.yaml`](breaking/file.rules.yaml) |
| `FILE_SAME_JAVA_GENERIC_SERVICES` | `file` | `FILE`, `PACKAGE` | [`breaking/file.rules.yaml`](breaking/file.rules.yaml) |
| `FILE_SAME_JAVA_MULTIPLE_FILES` | `file` | `FILE`, `PACKAGE` | [`breaking/file.rules.yaml`](breaking/file.rules.yaml) |
| `FILE_SAME_JAVA_OUTER_CLASSNAME` | `file` | `FILE`, `PACKAGE` | [`breaking/file.rules.yaml`](breaking/file.rules.yaml) |
| `FILE_SAME_JAVA_PACKAGE` | `file` | `FILE`, `PACKAGE` | [`breaking/file.rules.yaml`](breaking/file.rules.yaml) |
| `FILE_SAME_JAVA_STRING_CHECK_UTF8` | `file` | *(opt-in)* | [`breaking/field.rules.yaml`](breaking/field.rules.yaml) |
| `FILE_SAME_OBJC_CLASS_PREFIX` | `file` | `FILE`, `PACKAGE` | [`breaking/file.rules.yaml`](breaking/file.rules.yaml) |
| `FILE_SAME_OPTIMIZE_FOR` | `file` | `FILE`, `PACKAGE` | [`breaking/file.rules.yaml`](breaking/file.rules.yaml) |
| `FILE_SAME_PACKAGE` | `file` | `FILE`, `PACKAGE`, `WIRE_JSON`, `WIRE` | [`breaking/file.rules.yaml`](breaking/file.rules.yaml) |
| `FILE_SAME_PHP_CLASS_PREFIX` | `file` | `FILE`, `PACKAGE` | [`breaking/file.rules.yaml`](breaking/file.rules.yaml) |
| `FILE_SAME_PHP_METADATA_NAMESPACE` | `file` | `FILE`, `PACKAGE` | [`breaking/file.rules.yaml`](breaking/file.rules.yaml) |
| `FILE_SAME_PHP_NAMESPACE` | `file` | `FILE`, `PACKAGE` | [`breaking/file.rules.yaml`](breaking/file.rules.yaml) |
| `FILE_SAME_PY_GENERIC_SERVICES` | `file` | `FILE`, `PACKAGE` | [`breaking/file.rules.yaml`](breaking/file.rules.yaml) |
| `FILE_SAME_RUBY_PACKAGE` | `file` | `FILE`, `PACKAGE` | [`breaking/file.rules.yaml`](breaking/file.rules.yaml) |
| `FILE_SAME_SWIFT_PREFIX` | `file` | `FILE`, `PACKAGE` | [`breaking/file.rules.yaml`](breaking/file.rules.yaml) |
| `FILE_SAME_SYNTAX` | `file` | `FILE`, `PACKAGE` | [`breaking/file.rules.yaml`](breaking/file.rules.yaml) |
| `MESSAGE_NO_DELETE` | `message` | `FILE` | [`breaking/deletion.rules.yaml`](breaking/deletion.rules.yaml) |
| `MESSAGE_NO_REMOVE_STANDARD_DESCRIPTOR_ACCESSOR` | `message` | `FILE`, `PACKAGE` | [`breaking/entity.rules.yaml`](breaking/entity.rules.yaml) |
| `MESSAGE_SAME_JSON_FORMAT` | `message` | `FILE`, `PACKAGE`, `WIRE_JSON` | [`breaking/entity.rules.yaml`](breaking/entity.rules.yaml) |
| `MESSAGE_SAME_MESSAGE_SET_WIRE_FORMAT` | `message` | *(opt-in)* | [`breaking/entity.rules.yaml`](breaking/entity.rules.yaml) |
| `MESSAGE_SAME_REQUIRED_FIELDS` | `message` | `FILE`, `PACKAGE`, `WIRE_JSON`, `WIRE` | [`breaking/entity.rules.yaml`](breaking/entity.rules.yaml) |
| `ONEOF_NO_DELETE` | `oneof` | `FILE`, `PACKAGE` | [`breaking/deletion.rules.yaml`](breaking/deletion.rules.yaml) |
| `PACKAGE_ENUM_NO_DELETE` | `enum` | `PACKAGE` | [`breaking/deletion.rules.yaml`](breaking/deletion.rules.yaml) |
| `PACKAGE_EXTENSION_NO_DELETE` | `extension` | `PACKAGE` | [`breaking/deletion.rules.yaml`](breaking/deletion.rules.yaml) |
| `PACKAGE_MESSAGE_NO_DELETE` | `message` | `PACKAGE` | [`breaking/deletion.rules.yaml`](breaking/deletion.rules.yaml) |
| `PACKAGE_NO_DELETE` | `package` | `PACKAGE` | [`breaking/deletion.rules.yaml`](breaking/deletion.rules.yaml) |
| `PACKAGE_SERVICE_NO_DELETE` | `service` | `PACKAGE` | [`breaking/deletion.rules.yaml`](breaking/deletion.rules.yaml) |
| `RESERVED_ENUM_NO_DELETE` | `enum` | `FILE`, `PACKAGE`, `WIRE_JSON`, `WIRE` | [`breaking/deletion.rules.yaml`](breaking/deletion.rules.yaml) |
| `RESERVED_MESSAGE_NO_DELETE` | `message` | `FILE`, `PACKAGE`, `WIRE_JSON`, `WIRE` | [`breaking/deletion.rules.yaml`](breaking/deletion.rules.yaml) |
| `RPC_NO_DELETE` | `method` | `FILE`, `PACKAGE` | [`breaking/deletion.rules.yaml`](breaking/deletion.rules.yaml) |
| `RPC_SAME_CLIENT_STREAMING` | `method` | `FILE`, `PACKAGE`, `WIRE_JSON`, `WIRE` | [`breaking/entity.rules.yaml`](breaking/entity.rules.yaml) |
| `RPC_SAME_IDEMPOTENCY_LEVEL` | `method` | `FILE`, `PACKAGE`, `WIRE_JSON`, `WIRE` | [`breaking/entity.rules.yaml`](breaking/entity.rules.yaml) |
| `RPC_SAME_REQUEST_TYPE` | `method` | `FILE`, `PACKAGE`, `WIRE_JSON`, `WIRE` | [`breaking/entity.rules.yaml`](breaking/entity.rules.yaml) |
| `RPC_SAME_RESPONSE_TYPE` | `method` | `FILE`, `PACKAGE`, `WIRE_JSON`, `WIRE` | [`breaking/entity.rules.yaml`](breaking/entity.rules.yaml) |
| `RPC_SAME_SERVER_STREAMING` | `method` | `FILE`, `PACKAGE`, `WIRE_JSON`, `WIRE` | [`breaking/entity.rules.yaml`](breaking/entity.rules.yaml) |
| `SERVICE_NO_DELETE` | `service` | `FILE` | [`breaking/deletion.rules.yaml`](breaking/deletion.rules.yaml) |

---

## Composing Custom Rules with Exported `buf.*` Functions

`buf-rules` preserves all **87 typed, non-recursive `celEnv: 1` helper functions** across `lint/*.rules.yaml` and `breaking/*.rules.yaml` as thin 1-line delegations to [`github.com/greatliontech/pb-rules`](https://github.com/greatliontech/pb-rules) (`core.*`), so existing custom rulesets continue to work with zero duplicated CEL math (new custom rulesets should import `pb-rules` directly):

- **Unstable package helpers** ([`breaking/file.rules.yaml`](breaking/file.rules.yaml)):
  - `buf.unstablePackage(pkg: string) -> bool`
  - `buf.skipUnstableFile(ignore: bool, old: FileDescriptorProto, new: FileDescriptorProto) -> bool`
  - `buf.skipUnstablePackage(ignore: bool, oldPackage: dyn, newPackage: dyn) -> bool`
- **Map & Editions normalization helpers** ([`breaking/field.rules.yaml`](breaking/field.rules.yaml)):
  - `buf.fieldIsMap(f: FieldDescriptorProto) -> bool`
  - `buf.fieldMapEntryField(f: FieldDescriptorProto, num: int) -> FieldDescriptorProto`
  - `buf.fieldEffectiveCardinality(f: FieldDescriptorProto) -> string` (`"map"`, `"repeated"`, `"legacy_required"`, `"explicit"`, or `"implicit"`)
  - `buf.fieldEffectiveMessageEncoding(f: FieldDescriptorProto) -> int`
- **Parameterized lint predicates** ([`lint/naming.rules.yaml`](lint/naming.rules.yaml), [`lint/structure.rules.yaml`](lint/structure.rules.yaml)):
  - `buf.serviceSuffix(service, suffix)`, `buf.enumZeroValueSuffix(enumValue, suffix)`, `buf.rpcRequestStandardName(method, allowEmpty)`, `buf.rpcResponseStandardName(method, allowEmpty)`, `buf.rpcRequestResponseUnique(files, allowSame, allowEmptyRequests, allowEmptyResponses)`
- **Every breaking rule predicate** (`buf.fileNoDelete`, `buf.fieldSameType`, `buf.fieldWireCompatibleType`, `buf.enumSameJsonFormat`, etc.)

Example custom `*.rules.yaml` importing `buf-rules`:

```yaml title="acme.rules.yaml"
# yaml-language-server: $schema=https://greatliontech.github.io/pb/schemas/pb.rules.schema.json
celEnv: 1
imports:
  - path: github.com/greatliontech/buf-rules
    version: v0.3.0
    alias: buf
rules:
  - id: STABLE_SERVICE_COMMENT_REQUIRED
    kind: lint
    target: service
    severity: error
    cel: buf.unstablePackage(file.package) || comments(service).leading.trim() != ""
    message: services in stable packages must have a leading doc comment
```

---

## Development & Verification

Every rule in `lint/*.rules.yaml` and `breaking/*.rules.yaml` is paired with declarative `*.test.yaml` fixture suites covering `proto2`, `proto3`, and Protobuf Editions:

```sh
task check          # pb fmt --check, pb dep tidy --locked, pb dep verify, pb test --locked
```

---

## License

Licensed under the **Apache License 2.0** — see [LICENSE](LICENSE).
