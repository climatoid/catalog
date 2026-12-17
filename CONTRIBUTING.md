# Contributing to Climatoid

This repository is the open catalog behind [Climatoid](https://github.com/climatoid/climatoid):
datasets, workflows and guides for climate research, stored as plain files.
The website reads from here, so anything merged here appears on the site.

There are two ways to contribute. Pick whichever suits you.

## 1. Fill in a form (no git needed)

You only need a free GitHub account.

| I want to…            | Form                                                                                          |
| --------------------- | --------------------------------------------------------------------------------------------- |
| Add a dataset         | [Add a dataset](https://github.com/climatoid/climatoid-content/issues/new?template=add-dataset.yml)       |
| Share a workflow      | [Share a workflow](https://github.com/climatoid/climatoid-content/issues/new?template=add-workflow.yml)   |
| Write a guide         | [Write a guide](https://github.com/climatoid/climatoid-content/issues/new?template=add-guide.yml)         |
| Find data I need      | [Request a dataset](https://github.com/climatoid/climatoid-content/issues/new?template=request-dataset.yml) |

A maintainer reviews the submission, may ask questions in the issue, and turns it
into a catalog entry. You are credited in the commit.

## 2. Open a pull request

If you are comfortable with git:

1. Fork this repository.
2. Copy [`datasets/era5.yaml`](datasets/era5.yaml) to `datasets/<id>.yaml` and edit it.
3. Open a pull request. One dataset per pull request keeps review fast.

### Dataset fields

| Field                  | Required | Notes                                                                 |
| ---------------------- | -------- | --------------------------------------------------------------------- |
| `id`                   | yes      | Lowercase, hyphens only. Must match the file name.                    |
| `name`                 | yes      | Name as the provider uses it.                                         |
| `provider`             | yes      | Organisation that produces the data.                                  |
| `type`                 | yes      | `reanalysis`, `satellite`, `in-situ`, `gridded-observations`, `model`, `other` |
| `domains`              | yes      | List, e.g. `[hydrology, remote-sensing]`.                             |
| `coverage`             | yes      | `global` or a named region.                                           |
| `resolution.spatial`   | no       | e.g. `"0.25° (~31 km)"`. Quote values containing `°`.                 |
| `resolution.temporal`  | no       | e.g. `hourly`, `daily`, `monthly`.                                    |
| `period`               | no       | e.g. `"1981–present"`.                                                |
| `formats`              | no       | List, e.g. `[netcdf, zarr]`.                                          |
| `access`               | yes      | Link to the download or query page.                                   |
| `license`              | no       | SPDX identifier where possible, e.g. `CC-BY-4.0`.                     |
| `citation`             | yes      | The reference the provider asks users to cite.                        |
| `doi`                  | no       | DOI of the dataset or its reference paper.                            |
| `notes`                | no       | Practical tips: access quirks, known biases, preprocessing.           |

Workflow and guide formats will be documented here as those sections launch.
Until then, please use the forms.

## What we accept

- **Open data only.** Free to access, possibly after a free registration.
- **Your own words.** Don't copy text from papers or provider pages; link and cite them.
- **Accurate and sourced.** Resolutions, periods and licences should match the provider's documentation.

## Review

Every submission is reviewed in public. We check the facts against the provider's
documentation and keep the catalog consistent. Disagreements are discussed in the
issue or pull request.

## Licence

By contributing, you agree that your contribution is published under
[CC BY 4.0](LICENSE). Code in workflows keeps the licence its author chooses
(MIT by default).

## Questions

Ask in [Discussions](https://github.com/climatoid/climatoid-content/discussions).
Please follow our [Code of Conduct](https://github.com/climatoid/climatoid/blob/main/CODE_OF_CONDUCT.md).
