# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "stackit_state_bucket" {
  source = "git::https://github.com/digitalservicebund/terraform-modules.git?ref=stackit-state-bucket/v1.1.6"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.12.0 |
| <a name="requirement_aws"></a> [aws](#requirement\_aws) | >=6.28.0 |
| <a name="requirement_null"></a> [null](#requirement\_null) | >=3.0.0 |
| <a name="requirement_stackit"></a> [stackit](#requirement\_stackit) | >=0.65.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_null"></a> [null](#provider\_null) | 3.3.2 |

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_object_storage"></a> [object\_storage](#module\_object\_storage) | github.com/digitalservicebund/terraform-modules | stackit-object-storage/v1.1.0 |

## Resources

| Name | Type |
|------|------|
| [null_resource.backend_config](https://registry.terraform.io/providers/hashicorp/null/latest/docs/resources/resource) | resource |
| [null_resource.envrc_file](https://registry.terraform.io/providers/hashicorp/null/latest/docs/resources/resource) | resource |
| [null_resource.onepassword](https://registry.terraform.io/providers/hashicorp/null/latest/docs/resources/resource) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_create_onepassword_item"></a> [create\_onepassword\_item](#input\_create\_onepassword\_item) | Create a 1Password item containing the credentials for the state bucket. Needs the 1Password CLI. | `bool` | `true` | no |
| <a name="input_onepassword_vault"></a> [onepassword\_vault](#input\_onepassword\_vault) | The 1Password vault where the state bucket credentials item will be created in. | `string` | `"Employee"` | no |
| <a name="input_password_version"></a> [password\_version](#input\_password\_version) | Bump this value to rotate the STACKIT Object Storage credentials used by the state bucket. | `number` | `1` | no |
| <a name="input_project_id"></a> [project\_id](#input\_project\_id) | The ID of the project where the bucket will be created. | `string` | n/a | yes |
| <a name="input_state_bucket_name"></a> [state\_bucket\_name](#input\_state\_bucket\_name) | The name of the state bucket. | `string` | n/a | yes |
| <a name="input_write_backend_config_file"></a> [write\_backend\_config\_file](#input\_write\_backend\_config\_file) | Write the backend.tf file containing the configuration to connect to the state bucket. | `bool` | `true` | no |
| <a name="input_write_envrc_file"></a> [write\_envrc\_file](#input\_write\_envrc\_file) | Write a .envrc file containing the environment variables to read the state bucket credentials from 1Password. | `bool` | `true` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_access_key"></a> [access\_key](#output\_access\_key) | Access key id to access the backend bucket. Export this value as AWS\_ACCESS\_KEY\_ID to access the bucket. |
| <a name="output_backend_file"></a> [backend\_file](#output\_backend\_file) | Content of the backend configuration file for Terraform. |
| <a name="output_envrc_file"></a> [envrc\_file](#output\_envrc\_file) | Content of the .envrc file to set environment variables for accessing the backend bucket. |
| <a name="output_onepassword_command"></a> [onepassword\_command](#output\_onepassword\_command) | The 1Password CLI command that needs to be executed to add the bucket credentials to 1Password. |
| <a name="output_secret_access_key"></a> [secret\_access\_key](#output\_secret\_access\_key) | Secret access key to access the backend bucket. Export this value as AWS\_SECRET\_ACCESS\_KEY to access the bucket. |
| <a name="output_terraform_credentials_group_id"></a> [terraform\_credentials\_group\_id](#output\_terraform\_credentials\_group\_id) | The ID of the credentials group used by Terraform to manage the S3 bucket. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.1.6` (2026-12-10)

- :twisted_rightwards_arrows:**[PR #156](https://github.com/digitalservicebund/terraform-modules/pull/156)** - feat(devguard): add DevGuard workflow configuration for IaC, SAST, and secret scanning PL-343
- chore(pipeline): update action comments to clarify actions.lock handling and add Checkov configuration

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#156 -->

## `v1.1.5` (2026-12-07)

- :twisted_rightwards_arrows:**[PR #148](https://github.com/digitalservicebund/terraform-modules/pull/148)** - chore(deps): bump hashicorp/aws in /stackit-object-storage
- chore(deps): bump hashicorp/aws in /stackit-object-storage<br><br>Bumps [hashicorp/aws](https://github.com/hashicorp/terraform-provider-aws) in `/stackit-object-storage` from 6.71.0 to 6.72.0.<br><br><br>Updates `hashicorp/aws` from 6.71.0 to 6.72.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-aws/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-aws/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-aws/compare/v6.71.0...v6.72.0)<br><br>Updates `hashicorp/aws` from 6.71.0 to 6.72.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-aws/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-aws/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-aws/compare/v6.71.0...v6.72.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: hashicorp/aws<br>  dependency-version: 6.72.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: hashicorp/aws<br>  dependency-version: 6.72.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#148 -->

## `v1.1.4` (2026-12-07)

- :twisted_rightwards_arrows:**[PR #147](https://github.com/digitalservicebund/terraform-modules/pull/147)** - chore(deps): bump stackitcloud/stackit in /stackit-identity-federation
- chore(deps): bump stackitcloud/stackit in /stackit-identity-federation<br><br>Bumps [stackitcloud/stackit](https://github.com/stackitcloud/terraform-provider-stackit) in `/stackit-identity-federation` from 0.121.0 to 0.123.0.<br><br><br>Updates `stackitcloud/stackit` from 0.121.0 to 0.123.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.121.0...v0.123.0)<br><br>Updates `stackitcloud/stackit` from 0.121.0 to 0.123.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.121.0...v0.123.0)<br><br>Updates `stackitcloud/stackit` from 0.121.0 to 0.123.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.121.0...v0.123.0)<br><br>Updates `stackitcloud/stackit` from 0.121.0 to 0.123.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.121.0...v0.123.0)<br><br>Updates `stackitcloud/stackit` from 0.121.0 to 0.123.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.121.0...v0.123.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.123.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.123.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.123.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.123.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.123.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#147 -->

## `v1.1.3` (2026-11-19)

- :twisted_rightwards_arrows:**[PR #151](https://github.com/digitalservicebund/terraform-modules/pull/151)** - chore(terraform): bump terraform version to 1.12.0

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#151 -->

## `v1.1.2` (2026-11-19)

- :twisted_rightwards_arrows:**[PR #150](https://github.com/digitalservicebund/terraform-modules/pull/150)** - ci: test modules against min required and latest terraform version, remove .terraform-version files PL-385

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#150 -->

## `v1.1.1` (2026-11-17)

- :twisted_rightwards_arrows:**[PR #149](https://github.com/digitalservicebund/terraform-modules/pull/149)** - fix(state-bucket): remove unused password_version trigger from resource
- fix(state-bucket): update triggers to use password_version for conditional execution

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#149 -->

## `v1.1.0` (2026-11-06)

- :twisted_rightwards_arrows:**[PR #136](https://github.com/digitalservicebund/terraform-modules/pull/136)** - feat: add password_version variable for manual credential rotation
- feat: add password_version variable for manual credential rotation<br><br>PL-156<br><br># Conflicts:<br>#	stackit-state-bucket/main.tf
- feat: implement password_version validation and enhance credential rotation logic

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#136 -->

## `v1.0.15` (2026-11-02)

- :twisted_rightwards_arrows:**[PR #142](https://github.com/digitalservicebund/terraform-modules/pull/142)** - chore(deps): bump stackitcloud/stackit in /stackit-identity-federation
- chore(deps): bump stackitcloud/stackit in /stackit-identity-federation<br><br>Bumps [stackitcloud/stackit](https://github.com/stackitcloud/terraform-provider-stackit) in `/stackit-identity-federation` from 0.117.0 to 0.121.0.<br><br><br>Updates `stackitcloud/stackit` from 0.117.0 to 0.121.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.117.0...v0.121.0)<br><br>Updates `stackitcloud/stackit` from 0.117.0 to 0.121.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.117.0...v0.121.0)<br><br>Updates `stackitcloud/stackit` from 0.117.0 to 0.121.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.117.0...v0.121.0)<br><br>Updates `stackitcloud/stackit` from 0.117.0 to 0.121.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.117.0...v0.121.0)<br><br>Updates `stackitcloud/stackit` from 0.117.0 to 0.121.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.117.0...v0.121.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.121.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.121.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.121.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.121.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.121.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#142 -->

## `v1.0.14` (2026-11-02)

- :twisted_rightwards_arrows:**[PR #143](https://github.com/digitalservicebund/terraform-modules/pull/143)** - chore(deps): bump hashicorp/aws in /stackit-object-storage
- chore(deps): bump hashicorp/aws in /stackit-object-storage<br><br>Bumps [hashicorp/aws](https://github.com/hashicorp/terraform-provider-aws) in `/stackit-object-storage` from 6.67.0 to 6.70.0.<br><br><br>Updates `hashicorp/aws` from 6.67.0 to 6.70.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-aws/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-aws/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-aws/compare/v6.67.0...v6.70.0)<br><br>Updates `hashicorp/aws` from 6.67.0 to 6.70.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-aws/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-aws/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-aws/compare/v6.67.0...v6.70.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: hashicorp/aws<br>  dependency-version: 6.70.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: hashicorp/aws<br>  dependency-version: 6.70.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#143 -->

## `v1.0.13` (2026-11-02)

- :twisted_rightwards_arrows:**[PR #144](https://github.com/digitalservicebund/terraform-modules/pull/144)** - chore(deps): bump object_storage::github::digitalservicebund/terraform-modules::stackit-object-storage/v1.0.10 in /stackit-state-bucket
- chore(deps): bump object_storage::github::digitalservicebund/terraform-modules::stackit-object-storage/v1.0.10<br><br>Bumps [object_storage::terraform-modules](https://github.com/digitalservicebund/terraform-modules) in `/stackit-state-bucket` from 1.0.10 to 1.0.11.<br><br><br>Updates `object_storage::terraform-modules` from 1.0.10 to 1.0.11<br>- [Release notes](https://github.com/digitalservicebund/terraform-modules/releases)<br>- [Commits](https://github.com/digitalservicebund/terraform-modules/compare/stackit-object-storage/v1.0.10...stackit-object-storage/v1.0.11)<br><br>---<br>updated-dependencies:<br>- dependency-name: object_storage::github::digitalservicebund/terraform-modules::stackit-object-storage/v1.0.10<br>  dependency-version: 1.0.11<br>  dependency-type: direct:production<br>  update-type: version-update:semver-patch<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#144 -->

## `v1.0.12` (2026-10-26)

- :twisted_rightwards_arrows:**[PR #138](https://github.com/digitalservicebund/terraform-modules/pull/138)** - chore(deps): bump object_storage::github::digitalservicebund/terraform-modules::stackit-object-storage/v1.0.6 in /stackit-state-bucket
- chore(deps): bump object_storage::github::digitalservicebund/terraform-modules::stackit-object-storage/v1.0.6<br><br>Bumps [object_storage::terraform-modules](https://github.com/digitalservicebund/terraform-modules) in `/stackit-state-bucket` from 1.0.6 to 1.0.10.<br><br><br>Updates `object_storage::terraform-modules` from 1.0.6 to 1.0.10<br>- [Release notes](https://github.com/digitalservicebund/terraform-modules/releases)<br>- [Commits](https://github.com/digitalservicebund/terraform-modules/compare/stackit-object-storage/v1.0.6...stackit-object-storage/v1.0.10)<br><br>---<br>updated-dependencies:<br>- dependency-name: object_storage::github::digitalservicebund/terraform-modules::stackit-object-storage/v1.0.6<br>  dependency-version: 1.0.10<br>  dependency-type: direct:production<br>  update-type: version-update:semver-patch<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#138 -->

## `v1.0.11` (2026-10-26)

- :twisted_rightwards_arrows:**[PR #126](https://github.com/digitalservicebund/terraform-modules/pull/126)** - chore(deps): bump hashicorp/aws in /stackit-object-storage
- chore(deps): bump hashicorp/aws in /stackit-object-storage<br><br>Bumps [hashicorp/aws](https://github.com/hashicorp/terraform-provider-aws) in `/stackit-object-storage` from 6.63.0 to 6.66.0.<br><br><br>Updates `hashicorp/aws` from 6.63.0 to 6.66.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-aws/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-aws/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-aws/compare/v6.63.0...v6.66.0)<br><br>Updates `hashicorp/aws` from 6.63.0 to 6.66.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-aws/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-aws/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-aws/compare/v6.63.0...v6.66.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: hashicorp/aws<br>  dependency-version: 6.66.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: hashicorp/aws<br>  dependency-version: 6.66.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#126 -->

## `v1.0.10` (2026-10-26)

- :twisted_rightwards_arrows:**[PR #125](https://github.com/digitalservicebund/terraform-modules/pull/125)** - chore(deps): bump stackitcloud/stackit in /stackit-identity-federation
- chore(deps): bump stackitcloud/stackit in /stackit-identity-federation<br><br>Bumps [stackitcloud/stackit](https://github.com/stackitcloud/terraform-provider-stackit) in `/stackit-identity-federation` from 0.114.0 to 0.117.0.<br><br><br>Updates `stackitcloud/stackit` from 0.114.0 to 0.117.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.114.0...v0.117.0)<br><br>Updates `stackitcloud/stackit` from 0.114.0 to 0.117.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.114.0...v0.117.0)<br><br>Updates `stackitcloud/stackit` from 0.114.0 to 0.117.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.114.0...v0.117.0)<br><br>Updates `stackitcloud/stackit` from 0.114.0 to 0.117.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.114.0...v0.117.0)<br><br>Updates `stackitcloud/stackit` from 0.114.0 to 0.117.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.114.0...v0.117.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.117.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.117.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.117.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.117.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.117.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#125 -->

## `v1.0.9` (2026-10-23)

- :twisted_rightwards_arrows:**[PR #123](https://github.com/digitalservicebund/terraform-modules/pull/123)** - chore(deps): bump hashicorp/null in /stackit-state-bucket
- chore(deps): bump hashicorp/null in /stackit-state-bucket<br><br>Bumps [hashicorp/null](https://github.com/hashicorp/terraform-provider-null) in `/stackit-state-bucket` from 3.3.1 to 3.3.2.<br><br><br>Updates `hashicorp/null` from 3.3.1 to 3.3.2<br>- [Release notes](https://github.com/hashicorp/terraform-provider-null/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-null/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-null/compare/v3.3.1...v3.3.2)<br><br>---<br>updated-dependencies:<br>- dependency-name: hashicorp/null<br>  dependency-version: 3.3.2<br>  dependency-type: direct:production<br>  update-type: version-update:semver-patch<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#123 -->

## `v1.0.8` (2026-10-23)

- :twisted_rightwards_arrows:**[PR #130](https://github.com/digitalservicebund/terraform-modules/pull/130)** - chore(deps): bump object_storage::github::digitalservicebund/terraform-modules::stackit-object-storage/v1.0.3 in /stackit-state-bucket
- chore(deps): bump object_storage::github::digitalservicebund/terraform-modules::stackit-object-storage/v1.0.3<br><br>Bumps [object_storage::terraform-modules](https://github.com/digitalservicebund/terraform-modules) in `/stackit-state-bucket` from 1.0.3 to 1.0.6.<br><br><br>Updates `object_storage::terraform-modules` from 1.0.3 to 1.0.6<br>- [Release notes](https://github.com/digitalservicebund/terraform-modules/releases)<br>- [Commits](https://github.com/digitalservicebund/terraform-modules/compare/stackit-object-storage/v1.0.3...stackit-object-storage/v1.0.6)<br><br>---<br>updated-dependencies:<br>- dependency-name: object_storage::github::digitalservicebund/terraform-modules::stackit-object-storage/v1.0.3<br>  dependency-version: 1.0.6<br>  dependency-type: direct:production<br>  update-type: version-update:semver-patch<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#130 -->

## `v1.0.7` (2026-10-01)

- :twisted_rightwards_arrows:**[PR #121](https://github.com/digitalservicebund/terraform-modules/pull/121)** - chore(deps): bump stackitcloud/stackit in /stackit-identity-federation
- chore(deps): bump stackitcloud/stackit in /stackit-identity-federation<br><br>Bumps [stackitcloud/stackit](https://github.com/stackitcloud/terraform-provider-stackit) in `/stackit-identity-federation` from 0.113.0 to 0.114.0.<br><br><br>Updates `stackitcloud/stackit` from 0.113.0 to 0.114.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.113.0...v0.114.0)<br><br>Updates `stackitcloud/stackit` from 0.113.0 to 0.114.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.113.0...v0.114.0)<br><br>Updates `stackitcloud/stackit` from 0.113.0 to 0.114.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.113.0...v0.114.0)<br><br>Updates `stackitcloud/stackit` from 0.113.0 to 0.114.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.113.0...v0.114.0)<br><br>Updates `stackitcloud/stackit` from 0.113.0 to 0.114.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.113.0...v0.114.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.114.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.114.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.114.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.114.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.114.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#121 -->

## `v1.0.6` (2026-10-01)

- :twisted_rightwards_arrows:**[PR #120](https://github.com/digitalservicebund/terraform-modules/pull/120)** - chore(deps): bump hashicorp/aws in /stackit-object-storage
- chore(deps): bump hashicorp/aws in /stackit-object-storage<br><br>Bumps [hashicorp/aws](https://github.com/hashicorp/terraform-provider-aws) in `/stackit-object-storage` from 6.61.0 to 6.62.0.<br><br><br>Updates `hashicorp/aws` from 6.61.0 to 6.62.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-aws/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-aws/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-aws/compare/v6.61.0...v6.62.0)<br><br>Updates `hashicorp/aws` from 6.61.0 to 6.62.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-aws/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-aws/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-aws/compare/v6.61.0...v6.62.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: hashicorp/aws<br>  dependency-version: 6.62.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: hashicorp/aws<br>  dependency-version: 6.62.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#120 -->

## `v1.0.5` (2026-08-31)

- :twisted_rightwards_arrows:**[PR #116](https://github.com/digitalservicebund/terraform-modules/pull/116)** - ci(pipeline): remove skip_ci from terraform README update commit message
- chore(stackit-state-bucket): adjust spacing in module source block for consistency

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#116 -->

## `v1.0.4` (2026-08-25)

- :twisted_rightwards_arrows:**[PR #111](https://github.com/digitalservicebund/terraform-modules/pull/111)** - chore(deps): bump stackitcloud/stackit in /stackit-identity-federation
- chore(deps): bump stackitcloud/stackit in /stackit-identity-federation<br><br>Bumps [stackitcloud/stackit](https://github.com/stackitcloud/terraform-provider-stackit) in `/stackit-identity-federation` from 0.110.0 to 0.111.0.<br><br><br>Updates `stackitcloud/stackit` from 0.110.0 to 0.111.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.110.0...v0.111.0)<br><br>Updates `stackitcloud/stackit` from 0.110.0 to 0.111.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.110.0...v0.111.0)<br><br>Updates `stackitcloud/stackit` from 0.110.0 to 0.111.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.110.0...v0.111.0)<br><br>Updates `stackitcloud/stackit` from 0.110.0 to 0.111.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.110.0...v0.111.0)<br><br>Updates `stackitcloud/stackit` from 0.110.0 to 0.111.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.110.0...v0.111.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.111.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.111.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.111.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.111.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.111.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#111 -->

## `v1.0.3` (2026-08-25)

- :twisted_rightwards_arrows:**[PR #112](https://github.com/digitalservicebund/terraform-modules/pull/112)** - chore(deps): bump hashicorp/aws in /stackit-object-storage
- chore(deps): bump hashicorp/aws in /stackit-object-storage<br><br>Bumps [hashicorp/aws](https://github.com/hashicorp/terraform-provider-aws) in `/stackit-object-storage` from 6.58.0 to 6.60.0.<br><br><br>Updates `hashicorp/aws` from 6.58.0 to 6.60.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-aws/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-aws/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-aws/compare/v6.58.0...v6.60.0)<br><br>Updates `hashicorp/aws` from 6.58.0 to 6.60.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-aws/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-aws/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-aws/compare/v6.58.0...v6.60.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: hashicorp/aws<br>  dependency-version: 6.60.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: hashicorp/aws<br>  dependency-version: 6.60.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#112 -->

## `v1.0.2` (2026-08-25)

- :twisted_rightwards_arrows:**[PR #113](https://github.com/digitalservicebund/terraform-modules/pull/113)** - chore(deps): bump hashicorp/vault in /stackit-object-storage
- chore(deps): bump hashicorp/vault in /stackit-object-storage<br><br>Bumps [hashicorp/vault](https://github.com/hashicorp/terraform-provider-vault) in `/stackit-object-storage` from 5.10.1 to 5.11.0.<br><br><br>Updates `hashicorp/vault` from 5.10.1 to 5.11.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-vault/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-vault/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-vault/compare/v5.10.1...v5.11.0)<br><br>Updates `hashicorp/vault` from 5.10.1 to 5.11.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-vault/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-vault/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-vault/compare/v5.10.1...v5.11.0)<br><br>Updates `hashicorp/vault` from 5.10.1 to 5.11.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-vault/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-vault/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-vault/compare/v5.10.1...v5.11.0)<br><br>Updates `hashicorp/vault` from 5.10.1 to 5.11.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-vault/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-vault/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-vault/compare/v5.10.1...v5.11.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: hashicorp/vault<br>  dependency-version: 5.11.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: hashicorp/vault<br>  dependency-version: 5.11.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: hashicorp/vault<br>  dependency-version: 5.11.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: hashicorp/vault<br>  dependency-version: 5.11.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#113 -->

## `v1.0.1` (2026-08-25)

- :twisted_rightwards_arrows:**[PR #114](https://github.com/digitalservicebund/terraform-modules/pull/114)** - chore(deps): bump hashicorp/null in /stackit-state-bucket
- chore(deps): bump hashicorp/null in /stackit-state-bucket<br><br>Bumps [hashicorp/null](https://github.com/hashicorp/terraform-provider-null) in `/stackit-state-bucket` from 3.3.0 to 3.3.1.<br><br><br>Updates `hashicorp/null` from 3.3.0 to 3.3.1<br>- [Release notes](https://github.com/hashicorp/terraform-provider-null/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-null/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-null/compare/v3.3.0...v3.3.1)<br><br>---<br>updated-dependencies:<br>- dependency-name: hashicorp/null<br>  dependency-version: 3.3.1<br>  dependency-type: direct:production<br>  update-type: version-update:semver-patch<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#114 -->

## `v1.0.0` (2026-08-19)

- :twisted_rightwards_arrows:**[PR #104](https://github.com/digitalservicebund/terraform-modules/pull/104)** - chore(pipeline): Add automated release for terraform modules PL-65

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#104 -->