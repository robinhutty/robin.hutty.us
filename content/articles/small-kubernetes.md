---
title: "Kubernetes for small(-ish) usage"
date: 2026-12-21
modified: 2026-12-22T17:13:12
categories: infrastructure
tags: IaC,vcs,k8s,helm,ci,cd,ci/cd,checklist,tutorial,consulting
type: docs
draft: false
---

# Project "Kick-off"

Application Lead[^lead]: "I guess Kubernetes is the obvious choice of 'destination', right? You can help with that, right? Can we run k8s in Docker on the laptops, CI/CD to EKS/GKE/AKE for production and have it all Just Work? It's just a side thing for now until we get traction/approval."

Me, as the lead infrastructure/platform engineer and general Tech Consultant: "I can definitely help with that; I'll have some questions[^consult] for you to help refine exactly what you want/need and then, based on your answers, I'll adapt I've done before in similar situations. Want me to come back with a project plan for discussion/approval or shall I just get cracking and show you the results by `$date`?"

That is the gist of most project kick-off meetings that I've had in the last few years.

This article documents one approach that is trying to strike the balance between "Ship _something_" and "Be perfect".
It is suitable for small-ish teams of developers making small-ish applications with small-ish usage.

[^consult]: One of the most important aspects of [software?] engineering, _in general_, is understanding what it is that you're actually trying to achieve (with concrete definition(s) of success) which requires asking questions; but the questioning has to be organized so as to avoid overwhelm.
<!--TODO: Write about Consulting Questions -->

<!-- TOC -->

<!-- TOC -->

## Tech Stack: Application

Since this article is concerned with platform/infrastructure tech but not the application, I'll use an application that I hope is not _so_ trivial that it's useless but not so complex that it obscures the argument.
TODO: link the tiny-app.

1. Static assets (HTML/CSS/JS/media files) served by [Caddy][caddy].
2. One (or more) containerized golang web application(s).
3. [Postgresql][pgsql] database.

## Tech Stack: Infrastructure

* The code forge is where it all starts; in this case[^forge] [GitHub][gh].
	- [GitHub Actions][gha] for workflow/pipelines
	- [GitHub Container Registry][ghcr][^ghcr] as an artifact registry for container images and Helm Charts.
* Kubernetes is the deployment destination: [k3s][k3s] via [k3d][k3d][^k3d] for local development, "higher" environments deploy to [AWS EKS][eks][^mini].
* [Helm][helm] as a package manager for Kubernetes applications.
* [Traefik][traefik] as a reverse proxy([Gateway][traefik-gw]) to expose the service to the outside.
* [OpenTofu][tofu][^tf] for provisioning/configuring cloud-based resources.

## DevX

* [Homebrew][brew]: Package Manager for MacOS and Linux[^windows].
* [docker buildx][buildx]: CLI for building OCI (container) images
* [tenv][tenv]: OpenTofu version manager.
* [act][act]: Run/test [GitHub Actions][gha] workflows locally.
* [prek][prek]: Fast git hook manager[^prek]/framework for managing multi-language pre-commit hooks.
* [markdownlint-cli2][mdcli2]: Linter for Markdown files, run by [prek][prek] and [GitHub Actions][gha].
* [golangci-lint][golangci-lint]: linting/formatting for golang.
* [tflint][tflint][^tflint]: Linter for TF/HCL.

### Getting Started

#### Set up for Application Development

1. Install [Homebrew][brew][^linux].
2. Install software packages listed in the [Brewfile](./Brewfile)
	```console
	$ brew bundle install --file=./Brewfile
	```
3. Ensure you have an SSH keypair[^keypair].
4. Ensure that you have a [GitHub Token][gh-token][^gh-token] and that it is available to communicate with [GitHub][gh][^gh-verify].
5. Install the shims for [prek]:
	```console
	$ prek install
	```
6. Set up a k8s cluster[^k8s-traefik], `<mysys>`:
	```console
	$ export mysys=<YOUR_SYSTEM_NAME>
	$ k3d cluster create $mysys \
  		--port 80:80@loadbalancer \
  		--port 443:443@loadbalancer \
  		--port 8000:8000@loadbalancer \
  		--k3s-arg "--disable=traefik@server:0"
	$ k3d cluster start $mysys
	...
	INFO[0012] Started cluster '<mysys>'
	$ k3d kubeconfig get $mysys > ${mysys}-kubeconfig
	$ kubectl get node
	NAME                   STATUS   ROLES           AGE     VERSION
	k3d-<mysys>-server-0   Ready    control-plane   2d15h   v1.35.5+k3s1
	```
7. Create a `traefik-values.yaml`:
      ```yaml
      # traefik-values.yaml
      ingressRoute:
        dashboard:
          enabled: true
          matchRule: Host(`dashboard.localhost`)
          entryPoints:
            - web
      providers:
        kubernetesGateway:
          enabled: true
      gateway:
        listeners:
          web:
            namespacePolicy:
              from: All
      ```
8. Install `traefik`:
	```console
	# Gateway API CRDs are no longer shipped with the Traefik Helm chart.
	$ kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.7.0/standard-install.yaml
	$ helm install traefik oci://ghcr.io/traefik/helm/traefik -f traefik-values.yaml --wait
	```
9. Verify:
	```console
	$ kubectl describe GatewayClass traefik
	```
10. Visit <http://dashboard.localhost/dashboard/> since `traefik` is proxying traffic to its own [dashboard](https://doc.traefik.io/traefik/reference/install-configuration/api-dashboard/).
11. Look into other `traefik` configuration in their [Helm Chart Examples](https://github.com/traefik/traefik-helm-chart/blob/master/EXAMPLES.md) and [default values file](https://github.com/traefik/traefik-helm-chart/blob/master/traefik/values.yaml).
12. You can stop your kubernetes cluster with `k3d cluster stop $mysys` (and similarly, delete it with `k3d cluster delete $mysys`).

<!-- TODO
#### Set up for Infrastructure Development

Follow the [above](#getting-started-for-application-development) and then, replacing `<mysys>` with a brief "slug" for you system/project:
-->

[^forge]: This kind of project could just as easily use another codeforge, such as [GitLab][glab] or [Forgejo][fj].
[^ghcr]: Publish with `helm registry login ghcr.io -u ${GITHUB_USERNAME}; helm package my_chart_dir/mychart && helm push mychar-<x.y.z>.tgz oci://ghcr.io/${GITHUB_USERNAME}`, use with [login] and `helm install mychart oci://ghcr.io/${GITHUB_USERNAME}/mychart --version <x.y.z>`.
[^gh-token]: `export GITHUB_TOKEN=github_pat_...`. See the GitHub [Personal Access Token docs][gh-token]. You can create Personal Access Tokens at <https://github.com/settings/personal-access-tokens>; as an Application Developer will need grant the Token permission _at least_ the following: Actions(ro), Commit statuses(ro), Contents(rw), Discussions(rw), Environments(ro), Issues(rw), Pull Requests(rw), Variables(ro). If you are developing GitHub Actions Workflows programmatically via the [gh cli][gh-cli], you will also need Workflows(rw).
[^gh-verify]: You can run `gh auth status` and should see "Logged in to github.com account <YOUR_GITHUB_USERNAME> (GITHUB_TOKEN)".
[^k3d]: Particularly suitable for CI since it's so fast (compared to Kind/Minikube, for example)
[^k8s-traefik]: See <https://doc.traefik.io/traefik/getting-started/kubernetes/#getting-started-with-kubernetes-and-traefik>
[^keypair]: Add an SSH key to your GitHub account: See <https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account> for details.
[^linux]: If you are on linux (not macOS), you will need to explicitly install [Docker Desktop][docker] because the Homebrew/Brewfile approach is not available for linux.
[^mini]: Using [MiniStack][ministack] for initial development. If it works well/provides sufficient services, we'll continue to use ministack for development (and CI?) until the entire thing doesn't fit on a developer laptop.
[^tf]: [OpenTofu][tofu] is a FOSS Infrastructure as Code technology which started as a fork of Terraform from HashiCorp (later IBM). As of 2026, it's still a drop-in replacement, more or less. The [OpenTofu FAQ][tofu-faq] is a good starting point if you're concerned about the details.

[gh]: <https://github.com>
[gh-cli]: <https://cli.github.com>
[gh-token]: <https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-fine-grained-personal-access-token>
[gha]: <https://docs.github.com/en/actions>
[ghcr]: <https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry>
[argo]: <https://argo-cd.readthedocs.io/>
[docker]: <https://www.docker.com/products/docker-desktop/>
[buildx]: <https://docs.docker.com/reference/cli/docker/buildx/>
[k3s]: <https://github.com/rancher/k3s>
[k3d]: <https://k3d.io/>
[eks]: <https://aws.amazon.com/eks/>
[helm]: <https://helm.sh/>
[traefik]: <https://doc.traefik.io/>
[traefik-gw]: <https://doc.traefik.io/traefik/reference/install-configuration/providers/kubernetes/kubernetes-gateway/>
[tofu]: <https://opentofu.org/>
[tenv]: <https://tofuutils.github.io/tenv/>
[tool-version]: <https://asdf-vm.com/manage/configuration.html#tool-versions>
[glab]: <https://gitlab.com>
[fj]: <https://forgejo.org>
[caddy]: <https://caddyserver.com/docs/>
[pgsql]: <https://www.postgresql.org/docs/>
[ministack]: <https://ministack.org/docs/>

[stacker]: <https://stackerbuild.io/>
[harbor]: <https://goharbor.io/>
[zot]: <https://zotregistry.dev>

[brew]: <https://brew.sh/>
[act]: <https://nektosact.com>
[prek]: <https://prek.j178.dev/>
[pre-commit]: <https://pre-commit.com/>
[golangci-lint]: <https://golangci-lint.run/>
[httpbin]: <https://github.com/postmanlabs/httpbin>
[hurl]: <https://hurl.dev/docs>
[mdcli2]: <https://github.com/DavidAnson/markdownlint-cli2>
[playwright]: <https://playwright.dev/>
[postman]: <https://learning.postman.com/docs/getting-started/quick-start/>
[sql-lint]: <https://sql-lint.readthedocs.io/>
[tflint]: <https://github.com/terraform-linters/tflint/>
[^tflint]: [Homebrew][brew] users on macOS can install tflint with `brew install --cask terraform-linters/tap/tflint`, but it is a "Cask" and so not available in this way for Linux; use your system's package manager or <https://github.com/terraform-linters/tflint/releases>.

[event]: <https://eventmesh.apache.org/>
[^amqp]: <https://bloomberg.github.io/blazingmq/> or <https://www.rabbitmq.com/docs>?
[^lead]: Or Engineering Manager/TPM/Executive Sponsor.
[^prek]: A drop-in alternative to [pre-commit][pre-commit].
[^windows]: If you want to develop on Windows (or even _run_ [some of] your project on Microsoft Windows), you probably can[^choc]. This article is not aimed at that use case, but hopefully will give you a significant headstart to your "What?" if not your "How?" questions.
[^choc]: Most (all?) of this tooling is available for Windows, perhaps install from [Chocolatey](https://community.chocolatey.org/packages) or directly by using instructions provided by the authors.

## Further Work

(In no particular order)

* ADR/RFC workflow
* MMAO
	- Graphing Four Golden Signals, perhaps via Grafana: [for K8s](https://grafana.com/grafana/dashboards/21073-monitoring-golden-signals/) as well as for the application (e.g. <https://grafana.com/grafana/dashboards/23484-golang-monitoring-echo-gorm/>?)
	- [ELK](https://github.com/elastic)?
	- Load testing perhaps using [k6](https:/github.com/grafana/k6)?
	- <https://ntfy.sh/>
* git (branch/merge) workflow
* [ArgoCD][argo] for declarative/GitOps continuous delivery
* Later: [Event bus][event]/Message Queue[^amqp], Authn/Authz services, ...
* Improve DevX
	- Consider [Stacker][stacker] instead of `docker buildx`?
	- Consider [AutoK3s](https://github.com/cnrancher/autok3s) to simplify K8s management?
	- Migrate to [`.tool-versions`][tool-version] for pinning tools
* Multiple worker nodes for k3d/k3s?
* Consider [Zot Registry][zot] or [Harbor][harbor] instead of GHCR?
* `dependabot`, FOSSA, [sigstore](https://www.sigstore.dev/), etc.
* [IaC for the forge resources](https://registry.terraform.io/providers/integrations/github): organization/teams, repos, templates, [Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/about-github-pages), etc. (or possibly just scripting via the [gh cli][gh-cli] since the GitHub Provider for Terraform isn't complete?
* IaC for VMs: Ansible or [pyinfra](https://pyinfra.com/)?
* Improved CI
	- [hurl][hurl]: for correctness testing (and [httpbin][httpbin] to help develop Hurl tests?)
	- [Postman][postman] for pointy-clicky test-building?
	- [Playwright][playwright] for automated/programmatic end-to-end testing
	- [sql-lint][sql-lint]
	- [k3d for GitHub Actions](https://github.com/nolar/setup-k3d-k3s)
* HPA
* SAST/DAST
* Documentation
	- generate documentation via e.g. `terraform-docs`, openapi?
	- DevX docs: For application developers, pipeline/test developers, and DevX developers.
	- Architecture docs: `c4`/`bpmn` via `plantuml`? With images via `mermaid`/`kroki`?
