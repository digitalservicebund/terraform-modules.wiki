# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "stackit_postgres_db" {
  source = "git::https://github.com/digitalservicebund/terraform-modules.git?ref=stackit-postgres-db/v2.2.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >=1.12.0 |
| <a name="requirement_local"></a> [local](#requirement\_local) | >=2.6.1 |
| <a name="requirement_stackit"></a> [stackit](#requirement\_stackit) | >=0.105.0 |
| <a name="requirement_vault"></a> [vault](#requirement\_vault) | >=5.3.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_local"></a> [local](#provider\_local) | 2.9.1 |
| <a name="provider_stackit"></a> [stackit](#provider\_stackit) | 0.123.0 |
| <a name="provider_vault"></a> [vault](#provider\_vault) | 5.13.0 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [local_file.config_map_manifest](https://registry.terraform.io/providers/hashicorp/local/latest/docs/resources/file) | resource |
| [local_file.external_secret_manifest](https://registry.terraform.io/providers/hashicorp/local/latest/docs/resources/file) | resource |
| [stackit_authorization_project_role_assignment.postgres_flex_metrics_access](https://registry.terraform.io/providers/stackitcloud/stackit/latest/docs/resources/authorization_project_role_assignment) | resource |
| [stackit_postgresflex_database.database](https://registry.terraform.io/providers/stackitcloud/stackit/latest/docs/resources/postgresflex_database) | resource |
| [stackit_postgresflex_instance.this](https://registry.terraform.io/providers/stackitcloud/stackit/latest/docs/resources/postgresflex_instance) | resource |
| [stackit_postgresflex_user.admin](https://registry.terraform.io/providers/stackitcloud/stackit/latest/docs/resources/postgresflex_user) | resource |
| [stackit_postgresflex_user.user](https://registry.terraform.io/providers/stackitcloud/stackit/latest/docs/resources/postgresflex_user) | resource |
| [vault_kv_secret_v2.postgres_admin_credentials](https://registry.terraform.io/providers/hashicorp/vault/latest/docs/resources/kv_secret_v2) | resource |
| [vault_kv_secret_v2.postgres_user_credentials](https://registry.terraform.io/providers/hashicorp/vault/latest/docs/resources/kv_secret_v2) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_acls"></a> [acls](#input\_acls) | List of ACL IDs to associate with the database instance. This should be the cluster Egress IP Range only! | `list(string)` | n/a | yes |
| <a name="input_additional_users"></a> [additional\_users](#input\_additional\_users) | List of additional database users to create. Names must be unique. Example: [{ name = "user1", secret\_manager\_path = "custom/path/user1" }, { name = "user2" }]. If secret\_manager\_path is omitted for a user, a default path is used. | <pre>list(object({<br/>    name                = string<br/>    secret_manager_path = optional(string)<br/>    owner_of            = optional(string)<br/>  }))</pre> | `[]` | no |
| <a name="input_admin_user"></a> [admin\_user](#input\_admin\_user) | Specified the name of the Postgres Database Owner and (optionally) a custom Secret Manager path. Example: { name = "admin", secret\_manager\_path = "custom/path/admin" }. If secret\_manager\_path is omitted, a default path is used. If admin\_user is not specified, a user with the same name as the instance will be created. | <pre>object({<br/>    name                = string<br/>    secret_manager_path = optional(string)<br/>  })</pre> | <pre>{<br/>  "name": null<br/>}</pre> | no |
| <a name="input_backup_schedule"></a> [backup\_schedule](#input\_backup\_schedule) | Backup schedule in cron format. Defaults to daily at 3am UTC. | `string` | `"0 3 * * *"` | no |
| <a name="input_config_map_manifest"></a> [config\_map\_manifest](#input\_config\_map\_manifest) | Path where the config map manifest will be stored at | `string` | `null` | no |
| <a name="input_database_names"></a> [database\_names](#input\_database\_names) | List of database names to create. If empty, defaults to a single database named after the instance. | `set(string)` | `[]` | no |
| <a name="input_disk_size"></a> [disk\_size](#input\_disk\_size) | Size of the instance disk volume. Its value range is from 5 GB to 4000 GB. | `number` | n/a | yes |
| <a name="input_disk_type"></a> [disk\_type](#input\_disk\_type) | Specifies the storage performance class. e.g. premium-perf6-stackit | `string` | `"premium-perf6-stackit"` | no |
| <a name="input_enable_manifest_creation"></a> [enable\_manifest\_creation](#input\_enable\_manifest\_creation) | Set to true to create an External Secret manifest for Kubernetes to access the created credentials. | `bool` | `true` | no |
| <a name="input_engine_version"></a> [engine\_version](#input\_engine\_version) | Specifies the postgres version. | `string` | `"17"` | no |
| <a name="input_external_secret_manifest"></a> [external\_secret\_manifest](#input\_external\_secret\_manifest) | Path where the external secret manifest will be stored at | `string` | `null` | no |
| <a name="input_external_secret_store_name"></a> [external\_secret\_store\_name](#input\_external\_secret\_store\_name) | Name of the Kubernetes SecretStore referenced by the generated ExternalSecret. | `string` | `"secret-store"` | no |
| <a name="input_flavor_id"></a> [flavor\_id](#input\_flavor\_id) | Postgres Flex flavor ID. Format: '<cpu>.<ram>' for 1 replica, '<cpu>.<ram>-replica' for 3 replicas. Examples: "2.4", "2.4-replica", "4.16", "4.16-replica". | `string` | n/a | yes |
| <a name="input_kubernetes_namespace"></a> [kubernetes\_namespace](#input\_kubernetes\_namespace) | Kubernetes namespace where the External Secret manifest will be applied. | `string` | `null` | no |
| <a name="input_manage_user_password"></a> [manage\_user\_password](#input\_manage\_user\_password) | Set true to add the user password into the STACKIT Secrets Manager. | `bool` | `true` | no |
| <a name="input_metrics_role_id"></a> [metrics\_role\_id](#input\_metrics\_role\_id) | Organization-wide Role ID for Postgres Flex Prometheus Metrics Reader | `string` | `null` | no |
| <a name="input_metrics_sa_email"></a> [metrics\_sa\_email](#input\_metrics\_sa\_email) | Service account email for Postgres Flex Metrics Service Account from STACKIT Platform Project | `string` | `null` | no |
| <a name="input_name"></a> [name](#input\_name) | Specifies the name of the Postgres instance. | `string` | n/a | yes |
| <a name="input_project_id"></a> [project\_id](#input\_project\_id) | The ID of the STACKIT project where the database will be created. | `string` | n/a | yes |
| <a name="input_retention_days"></a> [retention\_days](#input\_retention\_days) | Backup retention in days. Must be between 32 and 90. | `number` | `32` | no |
| <a name="input_secret_manager_instance_id"></a> [secret\_manager\_instance\_id](#input\_secret\_manager\_instance\_id) | Instance ID of the STACKIT Secret Manager, in which the database user password will be stored if manage\_user\_password is true. | `string` | `""` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_address"></a> [address](#output\_address) | Database host address |
| <a name="output_credentials"></a> [credentials](#output\_credentials) | Map of user keys to passwords. Empty if managed in Secrets Manager. |
| <a name="output_instance_id"></a> [instance\_id](#output\_instance\_id) | Postgres Flex instance ID |
| <a name="output_project_id"></a> [project\_id](#output\_project\_id) | STACKIT project ID of the Postgres Flex instance |
| <a name="output_secret_manager_mount"></a> [secret\_manager\_mount](#output\_secret\_manager\_mount) | Secrets Manager mount holding the user credentials. Null if manage\_user\_password is false. |
| <a name="output_secret_manager_secret_names"></a> [secret\_manager\_secret\_names](#output\_secret\_manager\_secret\_names) | List of secret paths created in STACKIT Secrets Manager |
| <a name="output_users"></a> [users](#output\_users) | Map of username to its Postgres Flex user\_id and Secrets Manager secret\_path (null if manage\_user\_password is false). |

<!-- END_TF_DOCS -->

# Changelog

## `v2.2.0` (2026-12-17)

- :twisted_rightwards_arrows:**[PR #159](https://github.com/digitalservicebund/terraform-modules/pull/159)** - feat(stackit-postgres-db): add enable_manifest_creation variable

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#159 -->

## `v2.1.3` (2026-12-07)

- :twisted_rightwards_arrows:**[PR #147](https://github.com/digitalservicebund/terraform-modules/pull/147)** - chore(deps): bump stackitcloud/stackit in /stackit-identity-federation
- chore(deps): bump stackitcloud/stackit in /stackit-identity-federation<br><br>Bumps [stackitcloud/stackit](https://github.com/stackitcloud/terraform-provider-stackit) in `/stackit-identity-federation` from 0.121.0 to 0.123.0.<br><br><br>Updates `stackitcloud/stackit` from 0.121.0 to 0.123.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.121.0...v0.123.0)<br><br>Updates `stackitcloud/stackit` from 0.121.0 to 0.123.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.121.0...v0.123.0)<br><br>Updates `stackitcloud/stackit` from 0.121.0 to 0.123.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.121.0...v0.123.0)<br><br>Updates `stackitcloud/stackit` from 0.121.0 to 0.123.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.121.0...v0.123.0)<br><br>Updates `stackitcloud/stackit` from 0.121.0 to 0.123.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.121.0...v0.123.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.123.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.123.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.123.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.123.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.123.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#147 -->

## `v2.1.2` (2026-11-19)

- :twisted_rightwards_arrows:**[PR #150](https://github.com/digitalservicebund/terraform-modules/pull/150)** - ci: test modules against min required and latest terraform version, remove .terraform-version files PL-385

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#150 -->

## `v2.1.1` (2026-11-11)

- :twisted_rightwards_arrows:**[PR #146](https://github.com/digitalservicebund/terraform-modules/pull/146)** - fix(formatting): update stackit postgres to generate manifest that is not butchered by prettier PL-401
- Merge branch 'main' into prettier_butcher

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#146 -->

## `v2.1.0` (2026-11-06)

- :twisted_rightwards_arrows:**[PR #145](https://github.com/digitalservicebund/terraform-modules/pull/145)** - feat(stackit-postgres-db): Add more outputs
- feat(stackit-postgres-db): add project_id, instance_id, secret_manager_mount and users outputs<br><br>Expose instance and per-user details (user_id, secret_path) so consumers like password rotation scripts no longer need to parse the terraform state.

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#145 -->

## `v2.0.9` (2026-11-02)

- :twisted_rightwards_arrows:**[PR #142](https://github.com/digitalservicebund/terraform-modules/pull/142)** - chore(deps): bump stackitcloud/stackit in /stackit-identity-federation
- chore(deps): bump stackitcloud/stackit in /stackit-identity-federation<br><br>Bumps [stackitcloud/stackit](https://github.com/stackitcloud/terraform-provider-stackit) in `/stackit-identity-federation` from 0.117.0 to 0.121.0.<br><br><br>Updates `stackitcloud/stackit` from 0.117.0 to 0.121.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.117.0...v0.121.0)<br><br>Updates `stackitcloud/stackit` from 0.117.0 to 0.121.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.117.0...v0.121.0)<br><br>Updates `stackitcloud/stackit` from 0.117.0 to 0.121.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.117.0...v0.121.0)<br><br>Updates `stackitcloud/stackit` from 0.117.0 to 0.121.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.117.0...v0.121.0)<br><br>Updates `stackitcloud/stackit` from 0.117.0 to 0.121.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.117.0...v0.121.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.121.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.121.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.121.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.121.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.121.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#142 -->

## `v2.0.8` (2026-10-27)

- :twisted_rightwards_arrows:**[PR #141](https://github.com/digitalservicebund/terraform-modules/pull/141)** - fix(stackit-postgres-db): reference correct variable in external secret precondition
- fix(stackit-postgres-db): reference correct variable in external secret precondition<br><br>- Replace stale 'manifest_filename' with 'external_secret_manifest' in error message<br><br>- Add test for missing manifest path and namespace together<br><br>- Set kubernetes_namespace in external_secret_manifest_missing test to isolate the case<br><br>- Fix misleading assertion message and comment in tests

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#141 -->

## `v2.0.7` (2026-10-27)

- :twisted_rightwards_arrows:**[PR #140](https://github.com/digitalservicebund/terraform-modules/pull/140)** - Bug(stackit-postgres-db): Terraform v1.12.0 is the min required version

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#140 -->

## `v2.0.6` (2026-10-26)

- :twisted_rightwards_arrows:**[PR #137](https://github.com/digitalservicebund/terraform-modules/pull/137)** - chore(deps): bump hashicorp/vault in /stackit-object-storage
- chore(deps): bump hashicorp/vault in /stackit-object-storage<br><br>Bumps [hashicorp/vault](https://github.com/hashicorp/terraform-provider-vault) in `/stackit-object-storage` from 5.12.0 to 5.13.0.<br><br><br>Updates `hashicorp/vault` from 5.12.0 to 5.13.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-vault/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-vault/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-vault/compare/v5.12.0...v5.13.0)<br><br>Updates `hashicorp/vault` from 5.12.0 to 5.13.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-vault/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-vault/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-vault/compare/v5.12.0...v5.13.0)<br><br>Updates `hashicorp/vault` from 5.12.0 to 5.13.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-vault/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-vault/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-vault/compare/v5.12.0...v5.13.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: hashicorp/vault<br>  dependency-version: 5.13.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform-modules/hashicorp/vault<br>- dependency-name: hashicorp/vault<br>  dependency-version: 5.13.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform-modules/hashicorp/vault<br>- dependency-name: hashicorp/vault<br>  dependency-version: 5.13.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform-modules/hashicorp/vault<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#137 -->

## `v2.0.5` (2026-10-26)

- :twisted_rightwards_arrows:**[PR #125](https://github.com/digitalservicebund/terraform-modules/pull/125)** - chore(deps): bump stackitcloud/stackit in /stackit-identity-federation
- chore(deps): bump stackitcloud/stackit in /stackit-identity-federation<br><br>Bumps [stackitcloud/stackit](https://github.com/stackitcloud/terraform-provider-stackit) in `/stackit-identity-federation` from 0.114.0 to 0.117.0.<br><br><br>Updates `stackitcloud/stackit` from 0.114.0 to 0.117.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.114.0...v0.117.0)<br><br>Updates `stackitcloud/stackit` from 0.114.0 to 0.117.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.114.0...v0.117.0)<br><br>Updates `stackitcloud/stackit` from 0.114.0 to 0.117.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.114.0...v0.117.0)<br><br>Updates `stackitcloud/stackit` from 0.114.0 to 0.117.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.114.0...v0.117.0)<br><br>Updates `stackitcloud/stackit` from 0.114.0 to 0.117.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.114.0...v0.117.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.117.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.117.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.117.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.117.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.117.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#125 -->

## `v2.0.4` (2026-10-23)

- :twisted_rightwards_arrows:**[PR #124](https://github.com/digitalservicebund/terraform-modules/pull/124)** - chore(deps): bump hashicorp/vault in /stackit-object-storage
- chore(deps): bump hashicorp/vault in /stackit-object-storage<br><br>Bumps [hashicorp/vault](https://github.com/hashicorp/terraform-provider-vault) in `/stackit-object-storage` from 5.11.0 to 5.12.0.<br><br><br>Updates `hashicorp/vault` from 5.11.0 to 5.12.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-vault/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-vault/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-vault/compare/v5.11.0...v5.12.0)<br><br>Updates `hashicorp/vault` from 5.11.0 to 5.12.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-vault/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-vault/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-vault/compare/v5.11.0...v5.12.0)<br><br>Updates `hashicorp/vault` from 5.11.0 to 5.12.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-vault/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-vault/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-vault/compare/v5.11.0...v5.12.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: hashicorp/vault<br>  dependency-version: 5.12.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform-modules/hashicorp/vault<br>- dependency-name: hashicorp/vault<br>  dependency-version: 5.12.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform-modules/hashicorp/vault<br>- dependency-name: hashicorp/vault<br>  dependency-version: 5.12.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform-modules/hashicorp/vault<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#124 -->

## `v2.0.3` (2026-10-16)

- :twisted_rightwards_arrows:**[PR #131](https://github.com/digitalservicebund/terraform-modules/pull/131)** - fix(postgres): make secret-store name adjustable
- fix(postgres): make secret-store name adjustable<br><br>PL-331

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#131 -->

## `v2.0.2` (2026-10-01)

- :twisted_rightwards_arrows:**[PR #122](https://github.com/digitalservicebund/terraform-modules/pull/122)** - chore(deps): bump hashicorp/local in /stackit-object-storage
- chore(deps): bump hashicorp/local in /stackit-object-storage<br><br>Bumps [hashicorp/local](https://github.com/hashicorp/terraform-provider-local) in `/stackit-object-storage` from 2.9.0 to 2.9.1.<br><br><br>Updates `hashicorp/local` from 2.9.0 to 2.9.1<br>- [Release notes](https://github.com/hashicorp/terraform-provider-local/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-local/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-local/compare/v2.9.0...v2.9.1)<br><br>Updates `hashicorp/local` from 2.9.0 to 2.9.1<br>- [Release notes](https://github.com/hashicorp/terraform-provider-local/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-local/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-local/compare/v2.9.0...v2.9.1)<br><br>---<br>updated-dependencies:<br>- dependency-name: hashicorp/local<br>  dependency-version: 2.9.1<br>  dependency-type: direct:production<br>  update-type: version-update:semver-patch<br>  dependency-group: terraform<br>- dependency-name: hashicorp/local<br>  dependency-version: 2.9.1<br>  dependency-type: direct:production<br>  update-type: version-update:semver-patch<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#122 -->

## `v2.0.1` (2026-10-01)

- :twisted_rightwards_arrows:**[PR #121](https://github.com/digitalservicebund/terraform-modules/pull/121)** - chore(deps): bump stackitcloud/stackit in /stackit-identity-federation
- chore(deps): bump stackitcloud/stackit in /stackit-identity-federation<br><br>Bumps [stackitcloud/stackit](https://github.com/stackitcloud/terraform-provider-stackit) in `/stackit-identity-federation` from 0.113.0 to 0.114.0.<br><br><br>Updates `stackitcloud/stackit` from 0.113.0 to 0.114.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.113.0...v0.114.0)<br><br>Updates `stackitcloud/stackit` from 0.113.0 to 0.114.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.113.0...v0.114.0)<br><br>Updates `stackitcloud/stackit` from 0.113.0 to 0.114.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.113.0...v0.114.0)<br><br>Updates `stackitcloud/stackit` from 0.113.0 to 0.114.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.113.0...v0.114.0)<br><br>Updates `stackitcloud/stackit` from 0.113.0 to 0.114.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.113.0...v0.114.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.114.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.114.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.114.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.114.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.114.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#121 -->

## `v2.0.0` (2026-09-02)

- :twisted_rightwards_arrows:**[PR #117](https://github.com/digitalservicebund/terraform-modules/pull/117)** - feat(stackit-postgres-db)!: migrate to non-deprecated provider API
- feat(stackit-postgres-db)!: migrate to non-deprecated provider API<br><br>BREAKING CHANGE: The inputs `cpu`, `memory`, and `replicas` have been<br>removed. Instance sizing must now be configured via the new required<br>input `flavor_id` (format: "<cpu>.<ram>", e.g. "2.4").
- feat(stackit-postgres-db)!: migrate to non-deprecated provider API<br><br>BREAKING CHANGE: The inputs `cpu`, `memory`, and `replicas` have been<br>removed. Instance sizing must now be configured via the new required<br>input `flavor_id` (format: "<cpu>.<ram>", e.g. "2.4").
- chore(stackit-postgres-db): set minimum stackit provider to 0.105.0<br><br>`flavor_id` is available since stackit provider v0.105.0

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#117 -->

## `v1.0.2` (2026-08-25)

- :twisted_rightwards_arrows:**[PR #111](https://github.com/digitalservicebund/terraform-modules/pull/111)** - chore(deps): bump stackitcloud/stackit in /stackit-identity-federation
- chore(deps): bump stackitcloud/stackit in /stackit-identity-federation<br><br>Bumps [stackitcloud/stackit](https://github.com/stackitcloud/terraform-provider-stackit) in `/stackit-identity-federation` from 0.110.0 to 0.111.0.<br><br><br>Updates `stackitcloud/stackit` from 0.110.0 to 0.111.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.110.0...v0.111.0)<br><br>Updates `stackitcloud/stackit` from 0.110.0 to 0.111.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.110.0...v0.111.0)<br><br>Updates `stackitcloud/stackit` from 0.110.0 to 0.111.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.110.0...v0.111.0)<br><br>Updates `stackitcloud/stackit` from 0.110.0 to 0.111.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.110.0...v0.111.0)<br><br>Updates `stackitcloud/stackit` from 0.110.0 to 0.111.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.110.0...v0.111.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.111.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.111.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.111.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.111.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.111.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#111 -->

## `v1.0.1` (2026-08-25)

- :twisted_rightwards_arrows:**[PR #113](https://github.com/digitalservicebund/terraform-modules/pull/113)** - chore(deps): bump hashicorp/vault in /stackit-object-storage
- chore(deps): bump hashicorp/vault in /stackit-object-storage<br><br>Bumps [hashicorp/vault](https://github.com/hashicorp/terraform-provider-vault) in `/stackit-object-storage` from 5.10.1 to 5.11.0.<br><br><br>Updates `hashicorp/vault` from 5.10.1 to 5.11.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-vault/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-vault/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-vault/compare/v5.10.1...v5.11.0)<br><br>Updates `hashicorp/vault` from 5.10.1 to 5.11.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-vault/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-vault/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-vault/compare/v5.10.1...v5.11.0)<br><br>Updates `hashicorp/vault` from 5.10.1 to 5.11.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-vault/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-vault/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-vault/compare/v5.10.1...v5.11.0)<br><br>Updates `hashicorp/vault` from 5.10.1 to 5.11.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-vault/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-vault/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-vault/compare/v5.10.1...v5.11.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: hashicorp/vault<br>  dependency-version: 5.11.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: hashicorp/vault<br>  dependency-version: 5.11.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: hashicorp/vault<br>  dependency-version: 5.11.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: hashicorp/vault<br>  dependency-version: 5.11.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#113 -->

## `v1.0.0` (2026-08-19)

- :twisted_rightwards_arrows:**[PR #104](https://github.com/digitalservicebund/terraform-modules/pull/104)** - chore(pipeline): Add automated release for terraform modules PL-65

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#104 -->