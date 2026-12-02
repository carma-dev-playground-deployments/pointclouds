# carma playground deployment

This repository holds the build of one playground from the `dev` branch of [cismet/carma](https://github.com/cismet/carma). Which playground it is: look for this repository's name as `prj` of the `dev` target in `deployment-config.json` of cismet/carma, or find it on the dashboard.

- Address: `https://carma-dev-playground-deployments.github.io/<repository>/`, also in the website field of this repository
- All playground deployments with their carma commit: https://carma-dev-playground-deployments.github.io/

## How it works

- `deployment.yml` in cismet/carma builds the playgrounds that a push to `dev` touches and replaces the `gh-pages` branch of each with the new build. The commit message there names the carma commit: `deploy: cismet/carma@<sha>`.
- A single playground can also be deployed by hand: Actions, Deployment, Run workflow, with the carma project name and target `dev`. Target `live` deploys into this same repository.
- A new playground needs its repository before the first deploy: create it from [deployment_template](https://github.com/carma-dev-playground-deployments/deployment_template) with all branches and turn on GitHub Pages for `gh-pages`.

Nothing here is edited by hand; the source code is in cismet/carma. This file comes from deployment_template, the template every playground deployment repository is created from.

## License

MIT, see `LICENSE`.
