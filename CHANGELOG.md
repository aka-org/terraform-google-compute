# Changelog
All notable changes to this project will be documented in this file.

## 0.6.0
### CHANGED
- The Google provider constraint allows the 8 major, `>= 6.23, < 9` (was `< 8`); validated on 6.23.0 and 8.12.0. A caller on 7.x plans the same resources with the same values.
- `secret_data_wo_version` is a string from Google provider 8 on: `value_version` stays a number and is converted, so callers change nothing. Keep it at 1 or more: provider 8 reads 0 as unset.
### ADDED
- Tests (`tests/`, `terraform test`) that plan and apply the module against mocked providers; CI runs them on the lowest and newest supported Google provider.
- CI also runs weekly, and lints with TFLint's Google ruleset.
- Releases are made by CI from the changelog's newest version (`.github/workflows/release.yml`).
- The checks and the release step are aka-org/gcp-infra's shared workflows, called from this repository's.

## 0.5.0
### CHANGED
- The Google provider constraint is a range, `>= 6.23, < 8` (was exactly `6.8.0`); validated on 6.23.0 and 7.46.2. 6.23.0 is the first release with write-only secret values.
- **Breaking for callers passing `secret_values`:** secret values are no longer stored in Terraform state. `secret_values` is an ephemeral variable and versions are written through `secret_data_wo`. Pass the values from an ephemeral variable at plan and at apply; existing versions are replaced once on upgrade (same value, new version); a later value change needs the secret's `value_version` raised. See the README's "Secrets", also for the values older state files still hold.
### ADDED
- `secrets[].value_version` (default 1).
- The `random` provider is declared in `required_providers`; every submodule declares the providers it uses.
- CI: `terraform fmt`, `validate` on the lowest and newest supported provider, TFLint, and a check that the README's Inputs and Outputs tables match the code (generated with terraform-docs).
- README: "Secrets" and "Development".
### FIXED
- `secrets` defaults to `[]`, as documented (it was required).
- README: the `secrets` variable's name and the usage example.

## 0.4.0
### ADDED
- Add optional secret creation.

## 0.3.0
### ADDED
- Ignore changes to ip alias ranges of primary network interface.

## 0.2.0
### CHANGED
- VM service account id now contains a random suffix.

## 0.1.0
### ADDED
- Initial release of the terraform-google-compute module.
