# Security policy

This crate reads programs written by language models, so it treats every program as untrusted. A security problem here is any way a program can:

- run past the nesting, size or evaluation-step limits,
- take far longer or use far more memory than its size suggests,
- make the runtime act on its own (fetch, navigate, call a tool) instead of returning an effect,
- get past a host's policy, such as refused mutations, refused `@Run` or an allow-list of data tools,
- panic the host process.

## Supported versions

| Version | Supported |
| --- | --- |
| 0.1.x | Yes |

## Reporting

Please report privately through [GitHub security advisories](https://github.com/wenod/openui-lang/security/advisories/new) rather than a public issue. Include the program (or a script that generates it), the library JSON if it matters, and what happened.

You can expect an acknowledgement within 3 working days. Fixes ship as a patch release with a regression case in `tests/hostile.rs`, and reporters are credited in the changelog unless they prefer not to be.
