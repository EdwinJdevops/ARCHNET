# Reusable UK Trade IAM check

This first reusable workflow supports the UK Trade environment-pipelines module layout verified in CI. It runs the same native Terraform renderer and CreateRole mutation control as the original 73-line workflow.

For another repository, create this caller and replace ARCHNET_COMMIT with a reviewed full ARCHNET commit SHA:

    name: IAM policy regression
    on: pull_request
    permissions:
      contents: read
    jobs:
      policy:
        uses: EdwinJdevops/ARCHNET/.github/workflows/reusable-uktrade-iam.yml@ARCHNET_COMMIT
        with:
          revision: 40708174258425b82d845951245a311de7a73f0a

The caller selects a full immutable UK Trade source revision. It passes no secrets. The reusable job installs providers, then uses a Linux network namespace and an empty environment for each plan-only test. The changed policy must fail specifically with ARCHNET_CREATE_ROLE_MISSING.

The caller is nine nonblank lines, compared with 73 lines previously copied by an adopter. The implementation and module-specific assumptions still require maintenance inside ARCHNET. This is a configuration-size comparison, not a measured reduction in human setup time or independent adoption.

Only use revisions compatible with the documented UK Trade input and policy layout. Testing arbitrary modules, arbitrary assertions and arbitrary mutation commands is outside this version's supported interface. Dependency setup runs upstream Terraform initialization with network access on an ephemeral GitHub-hosted runner. Use reviewed source revisions and no cloud credentials.
