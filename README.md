# OpenFisca YAML Validator

_Validate the YAML parameters of an OpenFisca-based tax-benefit system_

## Usage

The reusable workflow `validate_yaml.yml` sends the validation request to the Tax-Benefit control center
(`/api/github/validate_yaml`), then polls the public task API (`/api/tasks/<id>`) until the task ends.
The job fails when the validation fails, and the errors are printed in the log and in the job summary.

Inputs:

* `parameters_path` (required): path of the parameters in the repository, e.g. `openfisca_france/parameters`.
* `wait` (optional, default `true`): wait for the validation result; `false` keeps the v2.1 fire-and-forget behaviour.
* `timeout_minutes` (optional, default `5`): maximum duration of the step when waiting, HTTP requests included (absolute deadline; each request is bounded by the time left).

Secret:

* `token` (required): the control-center token (usually the `CONTROL_CENTER_TOKEN` organisation secret).

Example (runs only when parameters change, and on every new commit of a pull request):

```yaml
on:
  push:
    branches: [master]
    paths: ["openfisca_xxx/parameters/**", "openfisca_xxx/units.yaml"]
  pull_request:
    types: [opened, synchronize, reopened]
    paths: ["openfisca_xxx/parameters/**", "openfisca_xxx/units.yaml"]
  workflow_dispatch:
jobs:
  validate_yaml:
    uses: tax-benefit/actions/.github/workflows/validate_yaml.yml@v2.2.0
    with:
      parameters_path: "openfisca_xxx/parameters"
    secrets:
      token: ${{ secrets.CONTROL_CENTER_TOKEN }}
```
