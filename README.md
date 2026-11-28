# buf-rules

Buf's `lint` and `breaking` rule catalog implemented as a parameterized `pb` ruleset (`celEnv: 1`, 113 rules across `lint/*.rules.yaml` and `breaking/*.rules.yaml`). Two Buf rules are intentionally absent: `PROTOVALIDATE` (which evaluates `buf.validate` CEL constraint expressions in another language) and `FILE_SAME_PHP_GENERIC_SERVICES` (whose descriptor option Protobuf removed from `descriptor.proto`).

## Usage

Import `github.com/greatliontech/buf-rules` in `pb.yaml` under an alias and select categories or individual rules:

```yaml
lint:
  rulesets:
    - path: github.com/greatliontech/buf-rules
      version: v0.2.1
      alias: buf
  enable:
    - buf:STANDARD
  params:
    buf:ENUM_ZERO_VALUE_SUFFIX:
      suffix: _UNSPECIFIED
    buf:SERVICE_SUFFIX:
      suffix: Service

breaking:
  against: main
  rulesets:
    - path: github.com/greatliontech/buf-rules
      version: v0.2.1
      alias: buf
  enable:
    - buf:FILE
  params:
    buf:FILE:
      ignore_unstable_packages: true
```

## Categories & Rule Parameters

- **Lint category tags:** `MINIMAL`, `BASIC`, `STANDARD`, `COMMENTS`, `UNARY_RPC`.
- **Breaking category tags:** `FILE`, `PACKAGE`, `WIRE_JSON`, `WIRE`.
- **Typed rule `params`:**
  - `ENUM_ZERO_VALUE_SUFFIX`: `suffix` (`string`, default `"_UNSPECIFIED"`)
  - `SERVICE_SUFFIX`: `suffix` (`string`, default `"Service"`)
  - `RPC_REQUEST_STANDARD_NAME`: `allow_empty` (`bool`, default `false`)
  - `RPC_RESPONSE_STANDARD_NAME`: `allow_empty` (`bool`, default `false`)
  - `RPC_REQUEST_RESPONSE_UNIQUE`: `allow_same` (`bool`, default `false`), `allow_empty_requests` (`bool`, default `false`), `allow_empty_responses` (`bool`, default `false`)
  - Every `breaking` rule: `ignore_unstable_packages` (`bool`, default `false`), overridable per rule (`buf:FIELD_NO_DELETE`) or per category tag (`buf:FILE`, `buf:PACKAGE`, `buf:WIRE_JSON`, `buf:WIRE`).

## Exported Helper Functions

Shared helper predicates — `unstablePackage`, `skipUnstableFile`, `skipUnstablePackage`, every `breaking` rule predicate, and the parameterized `lint` predicates (`serviceSuffix`, `enumZeroValueSuffix`, `rpcRequestStandardName`, `rpcResponseStandardName`, and `rpcRequestResponseUnique`) — are declared as typed non-recursive `functions` entries in the ruleset namespace (`buf.<fn>(...)` when imported with `alias: buf`).

## Verification

```sh
pb fmt --check
pb test
```
