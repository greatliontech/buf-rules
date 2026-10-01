# The `_STABLE` twins, derived

Every breaking rule carries a `<ID>_STABLE` twin: the rule's call
guarded by `unstablePackage(...)` over either side's file, tagged
`<TAG>_STABLE` per tag of the rule, as the README states. The twins
are hand-written beside their base rules in `breaking/*.rules.yaml`,
sixty-eight pairs kept in step by hand. The twins stay (a selection
names rules and tags, every shaping lives in a rule body); the
duplication goes.

- [ ] 1. A generator deriving each twin from its base rule — the id,
      the tags, the message and the guarded expression — writing the
      rule files as they are laid out today, run by the task runner;
      a test holding every file to the derivation, so a base rule
      edited without its twin fails; the README naming the derivation
      as the one rule of the convention
