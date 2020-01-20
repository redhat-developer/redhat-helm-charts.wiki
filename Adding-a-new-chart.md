To add a new chart, do the following in the root directory of the repo, and open a PR :
* Add a chart directory to `stable/` or `/alpha`
* Generate the tar by doing a `helm package stable/somechart`
* Move the generated .tgz file to `/charts` by doing a `mv somechart-0.1.0.tgz charts/`
* Re-generate the index.yaml file `helm repo index .  --url https://redhat-developer.github.com/redhat-helm-charts`
`