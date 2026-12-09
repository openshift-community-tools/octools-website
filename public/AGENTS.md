# AGENTS.md: building OpenShift Community Tools extensions

A short brief for coding agents asked to build or change an OCT extension. OCT is a community project, not officially supported by Red Hat; don't describe it as official Red Hat software.

## Read first

1. **The guide:** [Building an OCT extension](https://github.com/openshift-community-tools/oct-storefront/blob/main/docs/extension-standard.md). It is the source of truth; this file only summarizes the rules.
2. [Choosing a shape](https://github.com/openshift-community-tools/oct-storefront/blob/main/docs/extension-standard.md#2-choosing-a-shape), then [Step by step](https://github.com/openshift-community-tools/oct-storefront/blob/main/docs/extension-standard.md#3-step-by-step-from-zero-to-installed).
3. The scaffold and the template: copy [oct-hello-world](https://github.com/openshift-community-tools/oct-hello-world), the plugin scaffold, into a new `oct-<name>` repository. Then add what you need from the [extension template](https://github.com/openshift-community-tools/oct-storefront/tree/main/docs/extension-template): a catalog entry, `deploy/` examples and an optional Go backend on backend-security-kit v0.3.0.
4. The [checklist](https://github.com/openshift-community-tools/oct-storefront/blob/main/docs/extension-standard.md#6-checklist) and [common mistakes and how CI reports them](https://github.com/openshift-community-tools/oct-storefront/blob/main/docs/extension-standard.md#7-common-mistakes-and-how-ci-reports-them). Use them before you say you're done.
5. [Module-owned bundles](https://github.com/openshift-community-tools/oct-storefront/blob/main/AGENTS.md#module-owned-bundles) and the [security model](https://github.com/openshift-community-tools/oct-storefront/blob/main/docs/security-model.md).
6. The `AGENTS.md` of the repository you are working in, if it has one.

Map of all docs: https://octools.net/llms.txt

## Non-negotiable rules

- **Naming.** Use `oct-<name>` everywhere: repository, plugin ID, images, ConsolePlugin, catalog `metadata.name` and `spec.consolePlugin`. The i18n namespace is `plugin__oct-<name>`.
- **Images.** Public, so Add can pull them without a pull secret. Tag them `<semver>-ocp<minor>`, for example `1.2.0-ocp4.22`. Publish both minors (`-ocp4.21` and `-ocp4.22`) from one build, so they share a digest; a tool that supports only some minors sets `spec.minOpenShift`/`spec.maxOpenShift` and publishes and lists only those ([OpenShift minors](https://github.com/openshift-community-tools/oct-storefront/blob/main/docs/extension-standard.md#82-openshift-minors)). Never list a tag that isn't public, and never overwrite a published tag.
- **No environment hardcoding.** No hostnames, IPs, StorageClasses, VLANs, CIDRs, cluster URLs or tokens in code, manifests, catalog entries or docs. Omit the field (cluster default), read the live cluster, or ask the user at Add.
- **Supported kinds only.** Bundles may use only the kinds the storefront can apply (`KIND_MODELS` in the storefront's `src/utils/k8s-models.ts`). No SCCs. Never change an existing binding's `roleRef` or a Deployment's selector in a later release.
- **Admission objects only for your own CRDs** (storefront 1.9.0; rows need `minStorefront: "1.9.0"`, which the render script prints). A bundle may guard its own custom resources with webhooks or a ValidatingAdmissionPolicy, and nothing else ([guide 3.4](https://github.com/openshift-community-tools/oct-storefront/blob/main/docs/extension-standard.md#34-write-deploy-manifests-the-storefront-can-apply)): every rule names, without wildcards, the group and plural of a CRD in the same bundle, in a group of your own (never a reserved one such as `*.k8s.io`, `*.openshift.io` or a platform operator's, even for a CRD you copied into the bundle), and not a CRD already on the cluster that isn't your tool's. A webhook calls a ClusterIP Service with a selector in a namespace the bundle creates, never a `url`, with `sideEffects: None`. Never reuse the name of an existing admission object or of the storefront's admission policy pack: the storefront never takes one over. The storefront refuses the whole bundle otherwise, and CI fails it.
- **Nothing in namespaces that may not exist.** Every namespace your bundle puts objects in must be created by the bundle or exist on every cluster that can use the tool: an always-present platform namespace such as `openshift`, or an operator's namespace only when the tool requires that operator anyway (Windows Builder needs OpenShift Virtualization and has Roles in `openshift-virtualization-os-images`). Otherwise the backend grants itself access there at runtime with the caller's token. A bundle that needs, say, `openshift-storage` on a cluster without ODF can't be installed there at all.
- **Backends use backend-security-kit** ([guide](https://github.com/openshift-community-tools/oct-storefront/blob/main/docs/extension-standard.md#35-a-backend-with-backend-security-kit)). The ConsolePlugin proxy forwards the user's token (`authorization: UserToken`), and every route has a permission check. List `AUTH_MODE` in the Deployment's `communitytools.io/preserve-env` annotation, so an update never undoes an admin's choice. Don't put it in a ConfigMap the bundle resets. The plugin calls the backend with the console SDK's `consoleFetchJSON` and its `.post`, `.put`, `.patch` and `.delete`, which send the CSRF header the console proxy requires for writes; never a plain `fetch()` write.
- **Declare `spec.security` honestly** ([guide](https://github.com/openshift-community-tools/oct-storefront/blob/main/docs/extension-standard.md#36-declare-specsecurity)). Use a level no lower than the one the bundle derives, list every Route, and give every RBAC rule a `why`. Name images the backend starts at runtime. List in `privileged.runtimeCreates` what the tool creates at runtime outside its own namespace, cluster-scoped objects and RBAC grants (objects in its own namespace need no entry). Quote `name`, `cleanup` and `why` there when they contain a comma or a colon. When the bundle changes beyond image tags, check the declaration still fits, then run `yarn security-check --mark-reviewed <tool>` (with `--local-bundles` before a module release's tag is pushed). Never add to the security baseline to make CI pass without saying why.
- **Render the bundle with the storefront's script, never by hand** ([guide](https://github.com/openshift-community-tools/oct-storefront/blob/main/docs/extension-standard.md#37-release-images-bundle-tag-catalog-pull-request)). Run `scripts/render-module-bundle.sh` from the storefront, in your module checkout, in the organization's repository once it is there (below). It writes `deploy/bundle.yaml` with every image pinned by digest. Commit the bundle alone, run the script again to print the catalog rows, then tag `v<semver>` on that commit. CI refuses `--preview` output.
- **Published releases never change.** Never move a tag, overwrite an image, or edit a published row's `deployURL` or `deploySHA256`. Fix a mistake with a new version.

## Where the repository lives, and who releases

- **Plugin-only tools** can live in any public repository, with images in any public registry.
- **Tools with a backend or companions** are released from a repository in the `openshift-community-tools` GitHub organization, with images in `quay.io/openshift-community-tools`. CI accepts bundles only from there, and the catalog rows always point there.
  1. **Develop and test in your own repository,** with images in a public registry of your own. Test with `render-module-bundle.sh --preview`, or install `deploy/` by hand on a test cluster.
  2. **When the tool is ready, [open an issue on oct-storefront](https://github.com/openshift-community-tools/oct-storefront/issues) asking for hosting.** A maintainer creates the repository in `openshift-community-tools` and gives you write access; push your history there (pushed commits keep their SHAs). A GitHub transfer also works if you want to keep issues and stars; a maintainer arranges the permission it needs. The maintainer also creates its Quay repositories under `quay.io/openshift-community-tools`.
  3. **The steps that need the organization's access** are done by a maintainer, or by the author where given it: merging and pushing the `v*` tag in the organization's repository, pushing release images to `quay.io/openshift-community-tools`, and merging the catalog pull request. Open the catalog pull request from your fork of oct-storefront.
  4. **Render the real bundle and tag only once the repository is in the organization,** since the rows always point at `github.com/openshift-community-tools/<repo>`.

Details: [Where your repository lives, and who releases](https://github.com/openshift-community-tools/oct-storefront/blob/main/docs/extension-standard.md#where-your-repository-lives-and-who-releases).

**Packaged upstream projects.** To offer a project whose code stays in its author's repository, a packaging repository `oct-<name>` in the organization pins the upstream (for example as a git submodule) and releases a module-owned bundle that may run the upstream's own public images. Its catalog entry sets `spec.upstream` (`git`, `author`, `issues`: https URLs and the author's name), and its rows name the upstream's plugin image pinned by digest. Render with `--upstream`. Details: [Packaged upstream projects](https://github.com/openshift-community-tools/oct-storefront/blob/main/docs/extension-standard.md#packaged-upstream-projects).

## Proposing an extension

Open a pull request in [oct-storefront](https://github.com/openshift-community-tools/oct-storefront), from your fork, that adds `catalog/tools/<id>.yaml`: one `CommunityTool`, named after `metadata.name`, with one `versions` row per OpenShift minor it supports. Then:

```bash
python3 scripts/gen-catalog.py                                    # 1. regenerate catalog/community.yaml; commit both files
yarn security-check --strict --local-bundles                      # 2. security checks (module bundles before the tag is public)
yarn security-check --local-bundles --mark-reviewed oct-<name>    #    only on declaration drift, after checking
                                                                  #    spec.security; then run 2 again
scripts/validate-catalog.sh                                       # 3. catalog checks, including that every tag is public
yarn verify                                                       # 4. type check, tests, build
```

Run them in this order, from the clone of your fork you rendered with (it keeps the bundle in `.cache/oct-bundles/`), and push the tag before opening the pull request: CI reads the bundle from its `deployURL`.

A new release of an existing tool is the same kind of pull request, with new rows at the top of `versions`. That is the whole change, plus two cases: an existing tool whose manifests the storefront bundles also bumps the plugin image in `catalog/deploy/oct-<name>.yaml`, and a new tool adds its tile SVG (`src/assets/tiles/oct-<name>.svg`) and its entry in `src/utils/tile-icons.ts`. A tool release needs no storefront release. After the pull request merges, maintainers publish the rows to the public API, and clusters see them within about an hour. Details: [Release](https://github.com/openshift-community-tools/oct-storefront/blob/main/docs/extension-standard.md#37-release-images-bundle-tag-catalog-pull-request) and [Updating an existing extension](https://github.com/openshift-community-tools/oct-storefront/blob/main/docs/extension-standard.md#5-updating-an-existing-extension).

Leave these to the maintainers: the storefront version and its own catalog rows, and publishing rows to the public API. For a tool hosted in the organization, release images, the `v*` tag and merging need the organization's access: a maintainer does them, or the author where given it.

## Before you say you're done

- `yarn verify` passes in every repository you changed.
- Add must go Ready: the plugin pod runs and the page opens. A finished Add alone doesn't prove that.
- Don't push, tag, publish images or run `oc apply` unless your user asks.
