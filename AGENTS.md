# AGENTS.md

Instructions for AI agents in this repository.

## Workflow

- Build, test and lint only inside the dev container (`devcontainer exec --workspace-folder . <command>`). `.bazelversion` pins Bazel.
- `main` requires a pull request and the `build_test_and_format` check, and allows squash merges only. Work on a branch from `origin/main`, commit, push, then `gh pr create` and at once `gh pr merge --auto --squash <n>`. A direct merge is not allowed. GitHub refuses auto-merge on a pull request that is already clean, so leave such a pull request to the owner.
- Run `git status` before a branch switch. If `MODULE.bazel.lock` shows as modified, restore it with `git checkout -- MODULE.bazel.lock`, and never switch while Bazel builds.
- One Bazel module major per pull request. After a squash merge of a stacked branch, rebuild the next branch from `main` by cherry-picking only its own commit. Delete a merged local branch (`git cherry origin/main <branch>` shows `-` for a squash-merged single commit).
- Regenerate pip lock files with `bazel run <pkg>:requirements.update -- --upgrade`, never by hand. After a rules_jvm_external format change, repin Maven with `REPIN=1 bazel run @maven//:pin`.
- CI runs format, lock, build, test and every lint aspect (`tools/lint/scripts/aspect_lint.sh //...`). Run the same four in the container before you push.
- Test a dev container feature change with `devcontainer build --image-name <tmp>` from a scratch checkout, never by rebuilding the running container. A plain `docker run` of a docker-in-docker image needs `-v /var/lib/docker -v /var/lib/containerd`.
- A Renovate pull request with no check: search for `action_required` runs (`gh run list --branch <branch>`), then tick its rebase box. The Renovate dashboard is issue #111.
