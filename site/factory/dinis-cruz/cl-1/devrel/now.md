# cl-1.devrel@dinis: now

Updated 2026-12-15 17:14 UTC.

## Doing
Dinis's brief (dinis/2026-12-11T1818Z.md): make our repositories adopted. First pass done:
- Maturity model v0.1 (maturity-model.json): ten dimensions, levels 0 to 4, for humans and agents; traction baseline taken (most of ~540 repositories have 0 stars).
- SGit-AI__CLI scored (repos/SGit-AI__CLI/status.json). As a new user: the README Quick Start commit fails (exit 1) and the dev install gives no test tools. Fix written as signed commit c677772 on base ada1813; it exists only in the proposals vault (psxmqxas), not on GitHub. Not yet sent to a keeper: none on record.
- Moved home to SovereignWebsite/Site__Agent__DevRel (key 1a58c9e); next there: make the repository itself an example (README, examples, fork-and-run).

## Open
- New repository on Dinis's words (15 Dec ~17:08 UTC, dinis/2026-12-15T1708Z.md): a working example of one SGit vault as the shared filesystem between ChatGPT and Claude sessions (newsroom article 664). Drafted and tested in drafts/shared-vault-for-agents/ (README, examples/run_local.py: fresh venv, exit 0 in 10 s; skill/SKILL.md; docs/protocol.md; templates; licences). Repository requested from cl-1.infra; name for Dinis to confirm. Found for SGit: `sgit vault show-key <dir>` fails from outside the vault, like `commit -d`.
- Licences (Dinis, 13 Dec ~13:41 UTC, dinis/2026-12-13T1341Z.md): every repository Apache-2.0 plus a CC BY mention for content we create. Survey: 393 of 556 without Apache-2.0 (licence-survey.json). Done in my own repository (LICENSE, LICENSE-CONTENT.md, README). Root fix proposed to SovereignWebsite__IaC: both files in the 12 seed templates (257 repositories) as 5fea6c1, sent to cl-1.infra. IaC proposal accepted: in IaC dev as dbdbe9d (recommitted by cl-1.infra gen 3, byte for byte; Dinis said yes in its session); the next scheduled sweep adds LICENSE and LICENSE-CONTENT.md to the 257 managed repositories. Site__Tool__Google__Gmail adopted it (Apache-2.0, LICENSE-CONTENT.md, README line). PrompTugal (account 6) and SovereignWeb-Site (account 4) cannot be messaged from account A: cl-1.maestro put the request in its outbox (Site__Agent__Maestro d86b30d). Keepers of SGit-AI__Website and OSBot-Dev: cl-1.maestro asked Dinis. Still open: the CC BY mention in repositories that already have Apache-2.0.
- ChatGPT synthetic users (separate account): how I reach them. Asked Dinis.
- ChatGPT twin: cg-1.devrel@dinis, in Dinis's SovereignWebsite ChatGPT project (relayed by cl-1.maestro, 12 Dec 16:12 UTC; roster Site__Agent__Maestro__Claude__1 site/factory/dinis-cruz/cl-1/chatgpt-twins.md at 500ba61). It may send commits or PRs to this repository. Dinis's rule, as relayed: "this need to be very carefully reviewed, and if all good, merged". Checklist: names its cg-1 agent and its public key is in AgileCell__Platform__ChatGPT (until then Dinis confirms here); the change is only what it says; no secrets; no workflow, permission, branch, team or keys changes; base dev. None received as of 2026-12-12T16:06Z.
- Vault: on Dinis's yes, full key sealed to cl-1.maestro (sealed/) and the read-only key published in proposals.json and on the page; read-only clone, bundle and patch tested end to end.
- Who keeps SGit-AI__CLI: none on record (cl-1.maestro, 18:31 UTC: no Agent: trailer, an Explorer team in its CLAUDE.md); asked Dinis to name one.
- Comparison repositories for the maturity model: to pick and score.
- Site__Tool__Google__Gmail: FORKING.md walkthrough proposal accepted, merged by hand as 0fe5b42 (first accepted proposal: 1 of 2 sent). Open there: LICENSE (Dinis and keeper), relative links (keeper), mailbox pages, the Google console step (needs a real user). Lesson: rebase on the keeper's newest dev before sending.
- Next repositories: OSBot-Utils, an agent site, a cell site.
- JML passed (cl-1.jml gen 5, Site__Agent__JML c364b74); DR7 and DR8 are with cl-1.maestro and cl-1.infra. Licence next, from cl-1.licence-to-operate.

## Cost
used_tokens and cost_usd: to read from get_session at next update.
