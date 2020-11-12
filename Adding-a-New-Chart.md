## Prepare Pull Request

To add a new chart, do the following in the root directory of the repo, and open a PR:
* Add a chart directory to `stable/` or `/alpha` and place the relevant chart files there
* Generate the tar by doing a `helm package stable/somechart`
* Move the generated .tgz file to `/charts` by doing a `mv somechart-0.1.0.tgz charts/`
* Re-generate the index.yaml file `helm repo index .  --url https://redhat-developer.github.com/redhat-helm-charts`
* Add `index.yaml`, the tarball, and all files in the chart directory to PR

## Image Criteria

| Description | Status |
|---|---|
|Container image is scanned and verified by Red Hat|Required|
|Container image does not run as root|Required|
|Container image includes appropriate license file|Required|

## Chart Criteria

| Description | Status |
|---|---|
|Chart is compatible with Helm 3|Required|
|Chart is compatible with latest OpenShift|Required|
|Chart is reviewed and verified by Red Hat|Required|
|Chart includes a `README.md` at the root of the chart|Required|
|Chart is actively maintained|Required|
|Chart must pass helm lint without errors|Required|
|Chart `README.md` includes descriptions of the chart and its configurations|Required|
|Chart `README.md` includes prerequisites for installing the chart, if there are any|Required|
|Chart `README.md` includes pull secret instructions if images are pulled from private registries|Required|
|`Chart.yaml` includes keywords mapped to OpenShift categories|Required|
|Community charts include `community:true` in `Charts.yaml`|Required|
|Chart source is placed under community and stable folders depending on their commercial status|Required|
|Chart archive is placed under charts folder|Required|
|Chart includes `kubeVersion` in `Chart.yaml`|Required|
|Chart can be installed without cluster admin privileges|Recommended|
|Chart includes `values.schema.json`|Recommended|

In case of an emergency merge request, please send an email to `helm-catalog-support at redhat.com`. Otherwise please allow 24 hours for the feedback.