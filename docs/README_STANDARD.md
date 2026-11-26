# README Authoring Standard

A repository's `README.md` should be the shortest reliable entry point for its primary audience—not a development diary or a duplicate of detailed technical specifications.

## 1. Establish Facts Before Writing

- Inspect actual repository files, release artifacts, build entry points, dependency manifests, and test evidence.
- Identify whether the repository is a template, research repo, test patch, or supported release, and put the primary audience first (players first for a released patch; developers first for a tool or template).
- Clearly separate verified facts, untested behavior, and planned work; never infer completion from directory names, string counts, or unit-test counts alone.
- Match the repository's chosen language while keeping generic engineering architecture locale-neutral.

## 2. Recommended Section Order

1. **Identity and status**: target game/platform/locale, current release state, and key limitations.
2. **Player quick start**: supported inputs, download link, backup preconditions, and numbered install/launch steps.
3. **Coverage and compatibility**: included, excluded, and untested scope; supported builds and environments.
4. **Uninstall / upgrade**: tested recovery path and link to recovery details.
5. **Build from source**: prerequisites, working directory, minimal verified commands, and expected outputs.
6. **Contribute**: translation/data entry point, tests, and bug-report fields.
7. **Technical navigation**: concise links to owning documents rather than duplicated rules.
8. **Licensing and credits**: actual license split, commercial-asset boundaries, and upstream attributions.

Omit irrelevant sections and place critical limitations next to the affected quick-start step rather than burying such caveats at the bottom.

## 3. Claims, Commands, and Links

- Map support and completion claims to [ACCEPTANCE.md](ACCEPTANCE.md); avoid vague "fully supports" claims.
- Place copyable commands in fenced code blocks with prerequisites and working directory stated; label unexecuted commands as examples rather than verified runs.
- Use relative links for repository files and real URLs for releases/issues; verify exact path case, anchors, reference links, and image targets.
- Publish badges only when targets exist and stay accurate; label mockups and screenshots accurately.
- Keep developer-machine absolute paths, secrets, transient logs, and unsubstantiated slogans out of `README.md`.

## 4. Maintenance and Checklist

Keep detailed rules in specialized documents and release history in release notes. Explanatory README prose is exempt from in-game punctuation rules, while quoted game translations and examples must follow the locale policy with incorrect/before examples clearly labeled.

- [ ] A new reader immediately understands what the project is and whether it is playable now.
- [ ] Supported, untested, and unsupported inputs are clearly distinguished.
- [ ] Quick-start steps match current files and the shipped package.
- [ ] Installation, upgrade, and recovery assumptions are explicit.
- [ ] Coverage statements match inventory and verification gates.
- [ ] Local links, path case, anchors, and images resolve cleanly.
- [ ] Unexecuted commands, placeholders, and plans are explicitly labeled.
- [ ] Licensing, credits, and issue-report fields reflect actual contents.

## 5. Reusable Authoring Prompt

```text
Write or revise this repository's README.md for its actual current state.
First inspect the repository instructions, build entry points, dependency files,
release artifacts and acceptance evidence. Follow docs/README_STANDARD.md.
Identify the reader and distinguish template/research/test-release/supported-release.
Keep verified facts, untested behavior and plans visibly separate.
Use the recommended reader-first order, omit irrelevant sections, and link to
the owning documents instead of copying detailed rules.
Use only real commands, paths and URLs. Check exact path case, anchors and images.
Run relevant commands in disposable copies and record inputs, outputs and exit status;
label examples and untested steps. Do not invent releases, badges or game QA.
Use tool/document evidence for a template; use game acceptance evidence for a patch.
Keep ordinary README prose separate from the in-game punctuation policy; follow
that policy in quoted game translations and label incorrect/before examples.
Describe translation, review and runtime coverage separately with known scope.
Include tested installation, upgrade/recovery and developer entry points as applicable.
Preserve locale-neutral engineering and actual license/credit boundaries.
Check the README acceptance list, then report the changed sections, checks run,
literal results and remaining unknowns. Preserve unrelated user work.
```
