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
- **Images.** Public, so Add can pull them without a pull secret. Tag them `<semver>-ocp<minor>`, for example `1.2.0-ocp4.22`. Publish both minors (`-ocp4.21` and `-ocp4.22`) from one build, so they share a digest. Never list a tag that isn't public, and never overwrite a published tag.
- **No environment hardcoding.** No hostnames, IPs, StorageClasses, VLANs, CIDRs, cluster URLs or tokens in code, manifests, catalog entries or docs. Omit the field (cluster default), read the live cluster, or ask the user at Add.
- **Supported kinds only.** Bundles may use only the kinds the storefront can apply (`KIND_MODELS` in the storefront's `src/utils/k8s-models.ts`). No SCCs, admission policies or webhooks. Never change an existing binding's `roleRef` or a Deployment's selector in a later release.
- **Nothing in namespaces that may not exist.** Every namespace your bundle puts objects in must be created by the bundle or exist on every cluster. A bundle that needs, say, `openshift-storage` on a cluster without ODF can't be installed there at all.
- **Backends use backend-security-kit** ([guide](https://github.com/openshift-community-tools/oct-storefront/blob/main/docs/extension-standard.md#35-a-backend-with-backend-security-kit)). The ConsolePlugin proxy forwards the user's token (`authorization: UserToken`), and every route has a permission check. List `AUTH_MODE` in the Deployment's `communitytools.io/preserve-env` annotation, so an update never undoes an admin's choice. Don't put it in a ConfigMap the bundle resets.
- **Declare `spec.security` honestly** ([guide](https://github.com/openshift-community-tools/oct-storefront/blob/main/docs/extension-standard.md#36-declare-specsecurity)). Use a level no lower than the one the bundle derives, list every Route, and give every RBAC rule a `why`. Name images the backend starts at runtime. When the bundle changes beyond image tags, check the declaration still fits, then run `yarn security-check --mark-reviewed <tool>`. Never add to the security baseline to make CI pass without saying why.
- **Render the bundle with the storefront's script, never by hand** ([guide](https://github.com/openshift-community-tools/oct-storefront/blob/main/docs/extension-standard.md#37-release-images-bundle-tag-catalog-pull-request)). Run `scripts/render-module-bundle.sh` from the storefront, in your module checkout. It writes `deploy/bundle.yaml` with every image pinned by digest. Commit the bundle alone, run the script again to print the catalog rows, then tag `v<semver>` on that commit. CI refuses `--preview` output.
- **Published releases never change.** Never move a tag, overwrite an image, or edit a published row's `deployURL` or `deploySHA256`. Fix a mistake with a new version.

## Where the repository lives

- **Plugin-only tools** can live in any public repository.
- **Tools with a backend or companions** publish their digest-pinned `deploy/bundle.yaml` from a repository in the `openshift-community-tools` GitHub organization. CI accepts bundles only from there.
- **Outside authors** develop in their own repository, then [open an issue on oct-storefront](https://github.com/openshift-community-tools/oct-storefront/issues) asking the maintainers to host the tool in the organization.

## Proposing an extension

Open a pull request in [oct-storefront](https://github.com/openshift-community-tools/oct-storefront) that adds `catalog/tools/<id>.yaml`: one `CommunityTool`, named after `metadata.name`, with one `versions` row per OpenShift minor. Then:

```bash
python3 scripts/gen-catalog.py                    # regenerates catalog/community.yaml; commit both files
scripts/validate-catalog.sh                       # catalog checks, including that every tag is public
yarn security-check --strict --local-bundles      # module bundles, before the tag is pushed
```

A new release of an existing tool is the same kind of pull request, with new rows at the top of `versions`. That is the whole change: a tool release needs no storefront release. After the pull request merges, maintainers publish the rows to the public API, and clusters see them within about an hour. Details: [Release](https://github.com/openshift-community-tools/oct-storefront/blob/main/docs/extension-standard.md#37-release-images-bundle-tag-catalog-pull-request) and [Updating an existing extension](https://github.com/openshift-community-tools/oct-storefront/blob/main/docs/extension-standard.md#5-updating-an-existing-extension).

Leave these to the maintainers: the storefront version and its own catalog rows, publishing rows to the public API, and anything that needs credentials.

## Before you say you're done

- `yarn verify` passes in every repository you changed.
- Add must go Ready: the plugin pod runs and the page opens. A finished Add alone doesn't prove that.
- Don't push, tag, publish images or run `oc apply` unless your user asks.
