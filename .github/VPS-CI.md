# VPS CI setup

GitHub Actions routes Linux CI to the repository-scoped `r1cco-ci` label. The listener runs as `runner` inside the unprivileged `ci-shift-patch-isolated` guest on r1cco.com. Register it with custom labels only. The guest has a private filesystem, workspace, caches and network namespace.

The guest can use all four VPS CPUs and has a 4 GiB memory limit. A host-managed job hook serializes heavy jobs across repositories and requires 6 GiB of free disk before admitting work. Include the shared lock wait in job timeouts. Where a job uses Docker, its rootless daemon and child containers share the guest resource limits. Inspect and clean up containers through that private daemon.

Require workflow approval for external contributors and keep fork code off this runner. Comment-triggered workflows must validate the contributor and PR source before executing code.

## Repository prerequisites and coverage

- Rootless Docker for PostgreSQL services and the Semgrep job container; administrator-provisioned Playwright Chromium system libraries. Workflows install browser binaries without sudo.

## Verification

Check the runner name in GitHub job details. Run the repository’s non-publishing checks, verify the required public endpoints and check the worker boundary from the job and from a child container wherever Docker is used.
