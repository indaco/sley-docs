---
title: "Tag Manager Plugin"
description: "Automatically create and manage git tags synchronized with version bumps. Supports annotated tags, GPG signing, and push automation"
head:
  - - meta
    - name: keywords
      content: sley, tag manager, git tags, version tags, GPG signing, annotated tags, automation, tag creation
---

# {{ $frontmatter.title }}

The tag manager plugin provides git tag management for your version workflow. It supports both manual tagging via `sley tag` commands and automatic tagging during version bumps.

<PluginMeta :enabled="false" type="automation">
While disabled by default, tag-manager is included in the recommended configuration created by <code>sley init --yes</code>.
</PluginMeta>

::: warning Required for `sley tag` commands
All `sley tag` subcommands (`create`, `list`, `push`, `delete`) require `enabled: true`. Without it, commands will fail with an error.
:::

## How It Works

The plugin operates in two modes depending on the `auto-create` setting:

### Manual mode (`auto-create: false`, default)

With just `enabled: true`, you get access to the `sley tag` commands for manual tag management. `sley bump` does no tag validation and creates no tag, with two exceptions: a module can set `auto-create: true` in its own `.sley.yaml`, and `sley bump` stops if the `.sley.yaml` of a module that it bumps is invalid. `sley tag create`, `sley tag list`, and `sley tag push` without a tag name also stop on an invalid module `.sley.yaml`, see [Per-Module Config Overrides](#per-module-config-overrides).

### Automatic mode (`auto-create: true`)

With both `enabled: true` and `auto-create: true`, the plugin integrates with the bump workflow. Steps 3 to 5 occur only for a version that gets a tag (see [Pre-release Tagging Behavior](#pre-release-tagging-behavior)):

1. **Before bump**: stops if git cannot create the target tag, or if a file cannot be released (see below)
2. **After bump**: runs post-bump actions (changelog, dependency sync, etc.)
3. **Commit**: stages and commits all changed files that git does not ignore, also untracked files, using the `commit-message-template`
4. **Tag**: creates a git tag pointing to the release commit
5. Optionally pushes the tag to the remote repository

With `bump --all`, sley makes one release commit for all modules, then creates the tag of each module on that commit. Modules that have the same tag name share one tag. If there is nothing to commit, sley creates the tags on the current commit.

For a version that gets a tag, the run stops with exit code 1 before sley writes a file in these cases:

- git ignores changes (`assume-unchanged` or `skip-worktree`) to a version file, or to a file that `dependency-check` syncs.
- The repository has an unmerged path. Resolve the merge conflict first.

A version file that `.gitignore` excludes and git does not track cannot go into a commit. The same applies to a symbolic link that goes to or through such a file. After the bump, sley creates no tag for that module and exits 1. The other modules get their release. Exception: `bump auto` for one version file, without `--module`, `--modules`, `--pattern` or `--all`, does not stage that file. It commits the other changed files and creates the tag. The exception is only for a file that `.gitignore` excludes, not for a file in a submodule.

A version file that `git add` refuses, for example a file in a git submodule, also gets no tag, and sley exits 1. For a file in a submodule or outside the repository, git stages nothing. In other cases, for example a tracked file in an ignored directory, git can stage the file and still report an error. For a symbolic link, sley stages the link and its target together. If `git add` refuses one of them, the module gets no tag. Before sley creates a tag, it makes sure that the commit has the new version. For a symbolic link, it reads the target of the link. The commit must also not keep an older link, or a normal file with another version, where the link is now. If the commit does not have the new version, sley creates no tag for that module and exits 1.

A pre-release that gets no tag does not need its file in the commit. If git ignores that file or its changes, and the run releases another module, sley prints a warning and exits 0. If `git add` refuses that file, and the commit has no old version of it, sley prints a warning and exits 0. If the commit has an old version of the file that `git add` refused, sley exits 1.

Modules with the same tag name share one tag:

- If the commit has an old version of one of these modules, sley does not create the tag. The message of the release commit can still name it.
- If the version file of a module is not in the commit at all (ignored and untracked, or in a submodule), sley creates the tag for the other modules.

With `--format json` or `--quiet`, sley does not print the commit and tag lines.

::: info
In automatic mode, sley commits all modified and untracked files that git does not ignore, then creates the tag, so the tag points to the release commit. The commit is not limited to the files of the bump. With `push: true`, the push of the tag also publishes this commit, and all earlier local commits that are not on the remote. A module that sets `auto-create: true` does the same, also when the root does not.
:::

## Configuration

Enable and configure in `.sley.yaml`:

::: tip Complete Example
View the [tag-manager.yaml example](https://github.com/indaco/sley/blob/main/docs/plugins/examples/tag-manager.yaml) for all available options.
:::

```yaml
plugins:
  tag-manager:
    enabled: true

    # Tag settings
    prefix: "v"
    annotate: true
    # Set to true to also tag pre-releases
    tag-prereleases: false

    # Automatic tagging during bump
    auto-create: true
    push: false
    # Commit message before tagging
    commit-message-template: "chore(release): {tag}"

    # Tag message
    message-template: "Release {version}"

    # GPG signing (optional)
    sign: false
    # Optional GPG key ID (uses git default if empty)
    signing-key: ""
```

### Configuration Options

| Option                    | Type   | Default                   | Description                                                                          |
| ------------------------- | ------ | ------------------------- | ------------------------------------------------------------------------------------ |
| `enabled`                 | bool   | false                     | Enable the plugin (required for `sley tag` commands)                                 |
| `prefix`                  | string | `"v"`                     | Prefix for tag names (supports `{module_path}` for monorepos)                        |
| `annotate`                | bool   | true                      | Create annotated tags (vs lightweight)                                               |
| `tag-prereleases`         | bool   | false                     | Create tags for pre-release versions                                                 |
| `auto-create`             | bool   | false                     | Automatically validate and create tags during bumps                                  |
| `push`                    | bool   | false                     | Push tags to remote after creation                                                   |
| `commit-message-template` | string | `"chore(release): {tag}"` | Template for the commit message created before tagging (auto-create only)            |
| `message-template`        | string | `"Release {version}"`     | Template for tag message with placeholders                                           |
| `sign`                    | bool   | false                     | Create GPG-signed tags (implies annotated)                                           |
| `signing-key`             | string | `""`                      | GPG key ID for signing (uses git default if empty; in a module, empty means not set) |

### Pre-release Tagging Behavior

The `tag-prereleases` option controls whether git tags are created for pre-release versions (e.g., `1.0.0-alpha.1`, `2.0.0-rc.1`):

- **`false` (default)**: Tags are only created for stable releases
- **`true`**: Tags are created for all versions, including pre-releases

With `auto-create: true`, this option also applies to `sley bump`. When it is `false`, a bump to a pre-release writes the files but makes no release commit and no tag. sley then prints one line to tell you this, but not with `--quiet` or `--format json`. A module can set its own value in its `.sley.yaml`. When the `tag-manager` section of a module does not set `tag-prereleases`, `sley bump` uses the root value. In a run with many modules, the release commit of the other modules also includes the files of the pre-release module.

The files stay uncommitted. A `release-gate` rule that requires a clean worktree then stops the next bump until you commit them. The next changelog starts at the last tag.

`sley tag create` does not use this option.

### GPG Signing

The `sign` option enables GPG-signed tags using `git tag -s`.

```yaml
plugins:
  tag-manager:
    enabled: true
    sign: true # Enable GPG signing
    signing-key: "ABC123DEF456" # Optional: specific key ID
```

### Message Templates

Available placeholders:

| Placeholder     | Description                              | Example          |
| --------------- | ---------------------------------------- | ---------------- |
| `{version}`     | Full version string                      | `1.2.3-alpha.1`  |
| `{tag}`         | Full tag name with prefix                | `v1.2.3-alpha.1` |
| `{prefix}`      | Tag prefix                               | `v`              |
| `{module_path}` | Module relative path (empty for root)    | `cobra`          |
| `{date}`        | Current date (YYYY-MM-DD)                | `2024-06-15`     |
| `{major}`       | Major version number                     | `1`              |
| `{minor}`       | Minor version number                     | `2`              |
| `{patch}`       | Patch version number                     | `3`              |
| `{prerelease}`  | Pre-release identifier (empty if stable) | `alpha.1`        |
| `{build}`       | Build metadata (empty if none)           | `build.123`      |

### Commit Message Template

When `auto-create: true`, sley commits all changed files that git does not ignore before it creates the tag. This includes untracked files and changes that are not from the bump. The `commit-message-template` option controls the commit message for that commit. It supports the same placeholders as `message-template`.

```yaml
plugins:
  tag-manager:
    enabled: true
    auto-create: true
    commit-message-template: "release: {version} [{date}]"
```

With a bump of more than one module (`--all`, `--modules`, `--pattern`), one commit covers all modules. Each placeholder has the distinct non-empty values of the modules, joined with `, `. Use `{version}`, not `{major}.{minor}.{patch}`.

When the template is the default and the run has more than one tag, sley uses a short subject and lists the tags in the body:

```text
chore(release): 2 tags

api/v1.0.6
web/v2.0.6
```

::: warning
A custom template keeps its subject, which can be long with many modules. A `commit-msg` hook that limits the length of the subject can reject the commit. Then sley creates no tag, and the new versions stay in the version files.
:::

## Tag Formats

| Version       | Prefix     | Tag Name         |
| ------------- | ---------- | ---------------- |
| 1.2.3         | `v`        | `v1.2.3`         |
| 1.2.3         | `release-` | `release-1.2.3`  |
| 1.2.3         | (empty)    | `1.2.3`          |
| 1.0.0-alpha.1 | `v`        | `v1.0.0-alpha.1` |

### Monorepo Tag Formats with `{module_path}`

For monorepos and multi-module projects, use the `{module_path}` template variable in the `prefix` to produce path-prefixed tags scoped to each module:

```yaml
plugins:
  tag-manager:
    enabled: true
    prefix: "{module_path}/v"

workspace:
  discovery:
    enabled: true
```

With this configuration, tags are automatically scoped per module:

| Module                  | Version | Tag Name              |
| ----------------------- | ------- | --------------------- |
| Root (`.version`)       | 1.2.3   | `v1.2.3`              |
| `cobra/.version`        | 0.3.0   | `cobra/v0.3.0`        |
| `services/api/.version` | 2.1.0   | `services/api/v2.1.0` |

::: tip How it works

- For the **root module**, `{module_path}` resolves to an empty string and the leading `/` is trimmed automatically, producing `v1.2.3`.
- For **submodules**, `{module_path}` resolves to the module's relative directory path (e.g., `cobra`, `services/api`).
- The `{module_path}` variable can also be used in `message-template` and `commit-message-template`.
  :::

::: warning Workspace required
If `prefix` contains `{module_path}` but workspace discovery is not enabled, sley emits a configuration warning. The variable is then the directory of the `.version` file. It is empty when that file is in the current directory.
:::

### Per-Module Config Overrides

Instead of (or in addition to) `{module_path}`, each module can have its own `.sley.yaml` with a different `prefix`:

```yaml
# cobra/.sley.yaml
plugins:
  tag-manager:
    enabled: true
    prefix: "cobra/v"
```

A module can set each tag-manager option. An option that the module does not set comes from the root. `enabled` always comes from the root. If no module `.sley.yaml` exists, the root config is used.

To stop the automatic tags of a module, set `auto-create: false` in its `.sley.yaml`.

In `sley bump`, a commit for one module uses the `commit-message-template` of that module, and a commit for two or more modules uses the template of the root. A tag that two or more modules share keeps the prefix of its modules. For `push`, `sign`, `annotate`, `signing-key` and `message-template`, it uses the value of the modules when they all agree, and the root value when they do not. When all agree on `push: true` but not on `sign`, `push` comes from the root. A root with `push: true` and `sign: false` still pushes such a tag unsigned, also when a module has `sign: true`. These rules count the modules that get a tag in the run, not all modules in the commit. A shared tag also counts a module that fails or is refused. `sley bump` reads the root `.sley.yaml` when it starts, so a change that a pre-bump hook makes to it has no effect on that run. It reads the settings of each module once, after the pre-bump hooks and before it writes the version. A later change of a module `.sley.yaml`, also by a post-bump hook, does not change the commit and tag settings or the post-bump extensions of that run. In a module, an empty value means "not set".

`sley tag create --all` uses the same rule for a shared tag. It makes no commit, and it counts each selected module whose version it can read: `auto-create` and `tag-prereleases` have no effect there. `--push` wins. `--message` wins for annotated and signed tags.

`sley tag create`, `sley tag list` and `sley tag push` without a tag name stop with an error when the `.sley.yaml` of the module that they use is invalid. With `--all`, `tag create` checks all modules first and makes no tag.

## Usage

### Manual Tagging with `sley tag`

With `enabled: true` (the default mode), use `sley tag` commands to manage tags independently from bumps:

```bash
# Create a tag for the current version
sley tag create

# Create and push in one step
sley tag create --push

# Create with custom message
sley tag create --message "Release v1.2.3 with new features"

# List existing version tags
sley tag list
sley tag list --limit 10

# Push a tag to remote
sley tag push              # Push tag for current version
sley tag push v1.2.3       # Push specific tag

# Delete a tag
sley tag delete v1.2.3
sley tag delete v1.2.3 --remote  # Also delete from remote
```

With `--remote`, sley deletes the remote tag first. If that step fails, the local tag stays. While the remote still has the tag, you can run the same command again. If the remote does not have the tag, delete the local tag without `--remote`.

### Monorepo Tagging

In a multi-module workspace, use `--module` to tag individual modules:

```bash
# Tag each module independently
sley tag --module myapp create         # → v1.0.0 (root)
sley tag --module cobra create         # → cobra/v0.3.0
sley tag --module kong create          # → kong/v0.2.0

# List tags for a specific module
sley tag --module cobra list           # → cobra/v0.1.0, cobra/v0.2.0, cobra/v0.3.0

# Push a module's tag
sley tag --module cobra push
```

### Tag All Modules (`tag create --all`)

Use `--all` to create tags for every module in the workspace:

```bash
sley tag create --all
#   ✓ root: v1.0.0
#   ✓ cobra: cobra/v0.3.0
#   ✓ services/api: services/api/v2.1.0
#   i Skipped kong/v0.2.0 - tag already exists
```

Behavior:

- Iterates **all** modules (not just the first)
- Per-module config is loaded from the module's `.sley.yaml` (if present) and merged with root
- Prefix is interpolated per module using `{module_path}`
- **Duplicate tags are skipped** with an info message (not fatal)
- Individual module failures do not stop other modules, except an invalid module `.sley.yaml`: it stops the run before the first tag
- A summary error is reported if any modules failed: `X of Y module(s) failed tag creation`

To recover from a partial failure, re-run `sley tag create --all`. Existing tags are skipped; only missing ones are created.

### Typical Manual Workflow

```bash
# 1. Bump version
sley bump minor
# => 1.3.0 (no tag created with auto-create: false)

# 2. Merge changelog (if using changelog-generator plugin)
sley changelog merge

# 3. Commit all changes
git add .
git commit -m "chore: release v1.3.0"

# 4. Create and push tag (points to the release commit)
sley tag create --push
```

### Automatic Tagging

With `auto-create: true`, the plugin integrates directly into the bump workflow:

```bash
sley bump patch
# => 1.2.4 (tag: v1.2.4)

# With push: true
sley bump minor
# => 1.3.0 (tag: v1.3.0, pushed)
```

### Tag Validation (Fail-Fast)

When `auto-create: true`, the plugin validates tag availability **before** bumping:

```bash
# If v1.3.0 already exists:
sley bump minor
# Error: tag v1.3.0 already exists
# Version file remains unchanged
```

The bump also stops before it changes the version file in these cases:

- git refuses the tag name, for example when the module directory name starts with `.` or contains `..`.
- The tag name starts with `-`.
- A different tag uses a part of the tag path. For example, the tag `cobra` prevents the tag `cobra/v1.0.0`, and so does the tag `cobra/v1.0.0/x`.

::: info
Tag validation only applies to automatic mode. In manual mode, `sley tag create` validates at the time you run it.
:::

## Integration with Other Plugins

```yaml
plugins:
  commit-parser: true
  tag-manager:
    enabled: true
    auto-create: true
    prefix: "v"
    push: true
```

Flow (with `auto-create: true`): commit-parser analyzes -> tag-manager validates -> version updated -> changes committed -> tag created and pushed

## Common errors

### `"<tag>" is not a valid tag name`

git refuses the tag name, or the name starts with `-`. The name contains the `prefix` and, with `{module_path}`, the directory of the `.version` file. Change the prefix or the directory name. Also use this check when you give `--path`: a path that goes through a symbolic link can give a name with `..`.

### `tag <tag> cannot be created: tag "<other>" exists`

git cannot store both tags. Delete or rename the other tag, or change the `prefix`.

### `Error: tag-manager plugin is not enabled`

**Cause:** Running `sley tag` commands without enabling the plugin in your configuration.
**Solution:** Enable the tag-manager plugin in `.sley.yaml`:

```yaml
plugins:
  tag-manager:
    enabled: true
```

### `Error: tag v1.2.3 already exists`

**Cause:** The target tag already exists in the repository.
**Solution:** Delete the existing tag or use a different version.

```bash
# Delete local tag
git tag -d v1.2.3

# Delete remote tag
git push origin :refs/tags/v1.2.3

# Then retry the bump
sley bump patch
```

### `Error: failed to create tag: not a git repository`

**Cause:** Running sley outside a git repository.
**Solution:** Initialize git with `git init` or navigate to a git repository.

```bash
git init
git add .version
git commit -m "Initial commit"
sley bump patch
```

### `Error: gpg: signing failed: No secret key`

**Cause:** GPG signing enabled but no key configured.
**Solution:** Configure GPG key with `git config user.signingkey YOUR_KEY_ID` or disable signing.

```bash
# Option 1: Configure GPG key
git config user.signingkey YOUR_KEY_ID

# Option 2: Disable signing temporarily
# In .sley.yaml:
plugins:
  tag-manager:
    sign: false
```

For more troubleshooting help, see the [Troubleshooting Guide](/guide/troubleshooting/).

## See Also

- [Commit Parser](/plugins/commit-parser) - Auto-determine bump type from commits
- [Changelog Generator](/plugins/changelog-generator) - Generate changelogs before tagging
- [Pre-release Versions](/guide/pre-release) - Configure pre-release tagging
- [CI/CD Integration](/guide/ci-cd) - Automate tagging in pipelines
- [CLI Reference](/reference/cli#tag) - Manual tag management commands
- [Troubleshooting](/guide/troubleshooting/) - Common git tag issues
