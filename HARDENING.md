<!-- markdownlint-disable -->

# Hardening Report: ika-rwth-aachen--docker-ros/v1.12.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **ika-rwth-aachen--docker-ros/v1.12.0** was hardened automatically. 2 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml composite steps reference actions by mutable tag/branch instead of a full 40-char commit SHA: line 198 'uses: actions/checkout@v3'; line 220 'uses: docker/setup-qemu-action@v2'; line 223 'uses: docker/login-action@v3'; line 230 'uses: docker/setup-buildx-action@v3'; lines 234, 240, 246 'uses: ASzc/change-string-case-action@v6'; line 305 'uses: ros-industrial/industrial_ci@master'; line 325 'uses: gacts/github-slug@v1'.

Locations:

- `action.yml:198`
- `action.yml:220`
- `action.yml:223`
- `action.yml:230`
- `action.yml:234`
- `action.yml:240`
- `action.yml:246`
- `action.yml:305`
- `action.yml:325`

### script-injection (severity: high)

Rule (b): the 'Set up docker-ros' step expands an environment variable without quotes inside a composite action run: block: 'cp -r ${GITHUB_ACTION_PATH} docker/docker-ros'. The runner sets GITHUB_ACTION_PATH, so the real risk is low (a path with spaces or glob characters would break). The check's guidance says to treat env vars in composite run: blocks as untrusted and double-quote them: cp -r "${GITHUB_ACTION_PATH}" docker/docker-ros.

Locations:

- `action.yml:210`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection

**Notes:**

I pinned all 9 `uses:` references in action.yml to full commit SHAs and kept the original tag as a trailing comment. They are: actions/checkout v3, docker/setup-qemu-action v2, docker/login-action v3, docker/setup-buildx-action v3, ASzc/change-string-case-action v6 (used 3 times), ros-industrial/industrial_ci master and gacts/github-slug v1. Each SHA came from lookup_action_sha. The industrial_ci SHA is the current tip of `master`, not a release, so it may not match the version upstream v1.12.0 was tested against. In the 'Set up docker-ros' step I put double quotes around `${GITHUB_ACTION_PATH}` in the `cp -r` command. Nothing was run to test these changes.

### Iteration 2

**Fixes applied:** github-env-injection

**Notes:**

In scripts/ci.sh, each value written to $GITHUB_OUTPUT (RUN_IMAGE, DEV_IMAGE, SLIM_IMAGE, INDUSTRIAL_CI_IMAGE) is now passed through printf '%s' ... | tr -d '\n\r' first, so a newline can no longer add extra step outputs. The output names and everything else in the script are unchanged. The script was not run or tested.

