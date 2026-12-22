# Stakater Cloud Orchestrator Documentation

This repository contains the source for the documentation for Stakater Cloud Orchestrator. It is built using [MkDocs](https://github.com/mkdocs/mkdocs) which is based on Python. It is also versioned using [mike](https://github.com/jimporter/mike).

## GitHub Actions

This repository has [GitHub action workflow](./.github/workflows/) which checks the quality of the documentation and builds the [`Dockerfile`](./Dockerfile) image on Pull Requests. On a push to the `main` branch, it will create a GitHub release and push the built image to an image repository.

## How to make changes

1. Fork the repository
1. Make a pull request
1. Workflow will run QA checks, make sure all jobs have succeeded before requesting a review
1. Pull requests builds are published for review on `https://stakater.github.io/template-operator-docs/<branch-name>/`
1. On merge of a pull request, the documentation is published on [`docs.stakater.com`](https://docs.stakater.com)

> [!NOTE]
> For MkDocs overrides, it is important to know that you should only make changes in the [`theme_override`](./theme_override/) and the [`content`](./content/) directory.
>
> Be mindful of only changing the [`theme_override/mkdocs.yml`](./theme_override/mkdocs.yml) file since there are more than one such file.
>
> Before deploying or deleting a version, make sure to specify the correct latest version in the workflow files.
>
> Make sure the latest doc version is also specified in the versioned branches.

### Synced pages

[`content/service-provider-guide/console/ui-extensions-reference.md`](./content/service-provider-guide/console/ui-extensions-reference.md) is not written here. It is the extension contract of the `cloud-orchestrator-console` repository, which is the single source for it: each console release compares the two and, if they differ, opens or updates a pull request from the `sync/console-ui-extensions` branch.

- To change the page, change the contract in the console repository. An edit made here is overwritten by the next sync.
- The links at the bottom of the page point into this repository, so they live here, in [`sync/console-ui-extensions-footer.md`](./sync/console-ui-extensions-footer.md). The sync appends that file to the page.
- On a sync pull request, select **Dev only (stays on main)** in the docs target comment. The contract follows the console's `main` branch, which is ahead of the console that the latest release ships, so the change reaches readers with the next docs version.
- If a sync pull request fails a check because another page links to a heading the contract renamed, do not push the fix to the sync branch: the next sync overwrites it. The fix cannot go to `main` alone either, because the renamed heading is not there yet. Create a branch from the sync branch, fix the link there and open that as a pull request to `main`. When it merges, the next sync finds nothing to change and closes its own pull request. To close it at once, re-run the console's `sync-docs` job.

### Update git submodule

This project contains a git submodule and if you need to update it, use this command:

```bash
git submodule update --init --recursive --remote
```

View the [`.gitmodules`](./.gitmodules) file to see linked git submodules.

## Build locally

There are at least two options to get fast continuous feedback during local development:

1. Build and run the docs using the Dockerfile image
1. Run the commands locally

### Build Dockerfile image and run container

Build Dockerfile test image:

```bash
docker build . -t test -f Dockerfilelocal
```

Run test container:

```bash
docker run -p 8080:8080 test
```

Then access the docs on [`localhost:8080`](localhost:8080).

### Run commands locally

Use [`virtualenvwrapper`](https://virtualenvwrapper.readthedocs.io/en/latest/install.html) to set up Python virtual environment.

Install [Python 3](https://www.python.org/downloads/).

Install python environment dependencies if you are using any other than what is defined in `theme_common`.

Then run below script to prepare theme from local and common theme resources. It will output to `dist/_theme` directory and create `mkdocs.yml` file in root directory. We are also installing the python dependencies coming from `theme_common` here.

```bash
./prepare_theme.sh
```

Finally, serve the docs using the built-in web server which is based on Python http server - note that the production build will use `nginx` instead:

```bash
mike serve
```

or

```bash
python3 -m mike serve
```

Then, you can make changes in `content` or `dist/_theme` folder. Please note that `dist/_theme` is a build folder and any changes made here will be lost if you do not move them to the `theme_common` or the `theme_override` folder.

### QA Checks

You can run QA checks locally. They are also run as part of pull request builds.

To run markdown linting:

```bash
brew install markdownlint-cli
markdownlint -c .markdownlint.yaml content
```

To run spell checking:

```bash
brew install vale
vale sync
vale content
```
