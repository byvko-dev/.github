# byvko-dev/.github

Shared GitHub Actions workflows for the byvko-dev org.

`build-image.yml` builds one Dockerfile on the cluster's BuildKit (through the in-cluster
runners, `runs-on: byvko-dev`) and pushes it to `ghcr.io/byvko-dev/<image>`. App repos
call it per image; change the build here and every repo picks it up on its next run.
Runners and BuildKit are defined in [cluster-gitops](https://github.com/Cufee/cluster-gitops).
