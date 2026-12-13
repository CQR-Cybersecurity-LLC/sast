# Changelog

All notable changes to the Insomnia SAST Claude Code plugin.

The plugin is the Claude Code front-end; the **engine binary it drives is released
separately and continuously** (see "Engine releases" below) — a quiet plugin version
does not mean a quiet engine.

## [1.8.6] — 2026-12-13

### Added — fallback ruleset: 12 → 18 vulnerability classes

The bundled zero-setup ruleset (used when the full `sast` engine is not installed)
gained six classes, so an out-of-the-box scan covers the common web top-10 shapes:

| Class | Severity | CWE |
|---|---|---|
| Server-Side Request Forgery (SSRF) | HIGH | CWE-918 |
| Path Traversal / Arbitrary File Access | HIGH | CWE-22 |
| Server-Side Template Injection (SSTI) | CRITICAL | CWE-1336 |
| XML External Entity (XXE) Injection | HIGH | CWE-611 |
| Prototype Pollution | MEDIUM | CWE-1321 |
| Insecure Cryptographic PRNG | LOW | CWE-338 |

### Added — more secret types in the edit-time tripwire

`scripts/post_edit_check.py` now also catches GitLab PATs (`glpat-`), SendGrid keys
(`SG.…`), HuggingFace tokens (`hf_`) and Slack webhook URLs.

### Changed — widened existing detectors

- **Deserialization (CWE-502):** added Java `ObjectInputStream` / `.readObject(`,
  Node `node-serialize`, and XStream `fromXML(`.
- **XSS (CWE-79):** added Vue `v-html` and Angular `ng-bind-html` sinks.
- **Secrets:** broadened the inline high-signal pattern (Anthropic `sk-ant-`,
  `github_pat_`, Google `AIza`, Slack `xox[baprs]`, Stripe `sk_live_`, PEM private keys).

### Fixed

- **Insecure PRNG rule never matched `Math.random()` or `random.random()`.** The
  pattern ended in a word boundary after `)`, which can never match a following
  `;` or newline — the two most common cases were silently missed. Verified fixed
  against JS/Python/PHP/C call shapes with no false positives on `crypto.randomBytes`,
  `secrets.token_hex`, `os.urandom`, `SystemRandom().random()`, `brand()` or `myrand()`.
- Engine resolution now also probes the Windows `%LOCALAPPDATA%\sast\bin` install
  location and candidate repo roots, so the real engine is found more often instead
  of silently dropping to the fallback.

### Docs

- Install instructions now point at this repository
  (`claude plugin marketplace add CQR-Cybersecurity-LLC/sast`).

---

## Engine releases

The scanning engine is versioned and shipped independently of this plugin, as
`YYYY.MM.DD-<commit>` builds published to the insom.ai manifest. The launcher
(`pip install sast`) checks for a newer engine and self-updates.

Recent engine work (visible via `cat ~/.cache/sast/bin/.version`):

- **2026-12-12** — Dart rule pack expanded 5 → 16 rules (sqflite raw-SQL
  interpolation, `Process` argument interpolation, `badCertificateCallback`
  always-true, `dart:mirrors` invoke, `innerHtml`/shelf XSS, weak hashes, ECB,
  insecure `Random()`), plus a gap-language benchmark corpus; **fixed a
  file-walker bug where extensionless secret files** (`credentials`, `id_rsa`,
  `.npmrc`, `.pgpass`, `.netrc`, `.htpasswd`, …) **were never scanned at all**.
- **2026-12-12** — language-gap rule pack for Swift / Kotlin / Scala / Elixir /
  Dart / Lua / Perl, with a keep-gate so downstream filters stop discarding its
  findings.
- **2026-12-12** — `--ignore STRING` / `--ignore-file FILE` (+ `.sastignore-strings`)
  to suppress known false positives.
- **2026-12-11** — Scan Git corpus false-positive guard (header-only PEM blocks,
  placeholder/descriptive "secrets", C bounded-copy idioms).

> Note on version numbers: `sast --version` reports the **launcher** version.
> The engine build is recorded in `~/.cache/sast/bin/.version`.

## [1.7.3] — 2026-11-22

Initial public release: 6 skills (`scan`, `diff`, `secrets`, `sca`, `triage`, `fix`),
2 agents (`security-auditor`, `remediation-engineer`), a PostToolUse secret tripwire
hook, and `scripts/sast_runner.py`.
