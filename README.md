# buf-rules

buf's lint and breaking rules as an ordinary pb ruleset: every rule
in CEL under environment 1, tagged with buf's categories, with two of
buf's rules absent — `PROTOVALIDATE`, which judges constraint
expressions in another language, and
`FILE_SAME_PHP_GENERIC_SERVICES`, whose option protobuf removed from
`descriptor.proto`.

Import it from a lint file and select by name, id or tag:

```yaml
rulesets:
  - github.com/greatliontech/buf-rules
enable: [STANDARD]
```

The rule files under `lint/` and `breaking/` are the corpus pb's
engine is tested against, copied from pb at commit e4b05803abeb4a64ea4cc9fcbcbad4255a8c3520
(`internal/check/catalog/testdata/buf`); a change lands there first,
with the fixtures and goldens that prove every rule fires, and is
copied here at a tagged release.
