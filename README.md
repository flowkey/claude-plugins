# flowkey Claude plugins

A Claude Code plugin marketplace for flowkey. Merging to `main` updates every developer's Claude Code within a session
or two: the plugins carry no `version`, so installs follow the latest commit.

## Plugins

- `swift-style`: flowkey's Swift style. Only its name and description sit in Claude's context until Claude writes,
  edits or reviews a `.swift` file or a C header that Swift imports; then `SKILL.md` loads, and `c-interop.md` when the
  code calls C through pointers.

## Changing a rule

Edit `plugins/swift-style/skills/swift-style/SKILL.md` (or `c-interop.md`) and open a pull request. Keep `SKILL.md`
under 500 lines; move detail into a file beside it that `SKILL.md` links to, so it loads only when needed. Check the
manifests with `claude plugin validate .`.

To try a change before merging: `claude --plugin-dir plugins/swift-style`.

## Rollout

An organization Owner adds this repository under claude.ai → Organization settings → Plugins & skills → Marketplaces
and enables `swift-style`. That makes the plugin available for install, not installed: each developer signed in to
Claude Code with their flowkey account runs `/plugin`, opens the flowkey marketplace and installs `swift-style` once.
claude.ai reads the repository through the organization's GitHub connection, so developers need no git credentials.

Without the organization's marketplace, add the repository by hand:

```
/plugin marketplace add flowkey/claude-plugins
/plugin install swift-style@flowkey
```
