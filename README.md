# buf-rules

buf's lint and breaking rules as an ordinary pb ruleset: every rule
in CEL under environment 1, tagged with buf's categories, with two of
buf's rules absent — `PROTOVALIDATE`, which judges constraint
expressions in another language, and
`FILE_SAME_PHP_GENERIC_SERVICES`, whose option protobuf removed from
`descriptor.proto`.

Import it from a lint file at a release, under an alias, and select
by name (`<alias>:<id>`), qualified tag or bare id:

```yaml
rulesets:
  - path: github.com/greatliontech/buf-rules
    version: v0.1.0
    alias: buf
enable: [buf:STANDARD]
```

buf's rule-shaping options are distinct rules here, not parameters:
`RPC_REQUEST_STANDARD_NAME_ALLOW_EMPTY` and
`RPC_RESPONSE_STANDARD_NAME_ALLOW_EMPTY` read the empty-request and
empty-response options, the `RPC_REQUEST_RESPONSE_UNIQUE_ALLOW_*`
variants each combination of the three rpc options, and every
breaking rule has a `_STABLE` variant (tagged `FILE_STABLE`,
`PACKAGE_STABLE`, `WIRE_JSON_STABLE`, `WIRE_STABLE`) that skips a
finding whose file, on either side of the pair, lies in a package
with an unstable version suffix, as `ignore_unstable_packages` does.
Every rule's predicate is a function of the ruleset, one namespace
across its files: a rule file importing this ruleset calls them as
`buf.serviceSuffix(service, 'Svc')`,
`buf.enumZeroValueSuffix(enumValue, '_NONE')` or
`buf.unstablePackage(file.package)`, which is how the value-bearing
options become a rule of your own.

The rule files under `lint/` and `breaking/` are the corpus pb's
engine is tested against, copied from pb at commit 6939ac6a6baade55fe8e73b64a4bda9556920e0c
(`internal/check/catalog/testdata/buf`); a change lands there first,
with the fixtures and goldens that prove every rule fires, and is
copied here at a tagged release.
