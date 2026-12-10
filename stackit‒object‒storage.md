# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "stackit_object_storage" {
  source = "git::https://github.com/digitalservicebund/terraform-modules.git?ref=stackit-object-storage/v1.1.5"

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
| <a name="requirement_local"></a> [local](#requirement\_local) | >=2.6.1 |
| <a name="requirement_stackit"></a> [stackit](#requirement\_stackit) | >=0.65.0 |
| <a name="requirement_vault"></a> [vault](#requirement\_vault) | >=5.3.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_aws"></a> [aws](#provider\_aws) | 6.73.0 |
| <a name="provider_local"></a> [local](#provider\_local) | 2.9.1 |
| <a name="provider_stackit"></a> [stackit](#provider\_stackit) | 0.123.0 |
| <a name="provider_vault"></a> [vault](#provider\_vault) | 5.13.0 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [aws_s3_bucket_lifecycle_configuration.bucket_lifecycle](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_lifecycle_configuration) | resource |
| [aws_s3_bucket_policy.bucket_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/s3_bucket_policy) | resource |
| [local_file.external_secret_manifest](https://registry.terraform.io/providers/hashicorp/local/latest/docs/resources/file) | resource |
| [stackit_objectstorage_bucket.bucket](https://registry.terraform.io/providers/stackitcloud/stackit/latest/docs/resources/objectstorage_bucket) | resource |
| [stackit_objectstorage_credential.credential](https://registry.terraform.io/providers/stackitcloud/stackit/latest/docs/resources/objectstorage_credential) | resource |
| [stackit_objectstorage_credential.terraform_credentials](https://registry.terraform.io/providers/stackitcloud/stackit/latest/docs/resources/objectstorage_credential) | resource |
| [stackit_objectstorage_credentials_group.terraform_credentials_group](https://registry.terraform.io/providers/stackitcloud/stackit/latest/docs/resources/objectstorage_credentials_group) | resource |
| [stackit_objectstorage_credentials_group.user_credentials_group](https://registry.terraform.io/providers/stackitcloud/stackit/latest/docs/resources/objectstorage_credentials_group) | resource |
| [vault_kv_secret_v2.bucket_credentials](https://registry.terraform.io/providers/hashicorp/vault/latest/docs/resources/kv_secret_v2) | resource |
| [aws_iam_policy_document.combined_policy](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |
| [aws_iam_policy_document.disable_access_for_other_credentials_groups](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |
| [aws_iam_policy_document.public_read](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |
| [aws_iam_policy_document.read_only](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |
| [aws_iam_policy_document.read_write](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |
| [aws_iam_policy_document.write_only](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/iam_policy_document) | data source |
| [stackit_objectstorage_credentials_group.existing_terraform_credentials_group](https://registry.terraform.io/providers/stackitcloud/stackit/latest/docs/data-sources/objectstorage_credentials_group) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_bucket_name"></a> [bucket\_name](#input\_bucket\_name) | The name of the bucket. | `string` | n/a | yes |
| <a name="input_credentials"></a> [credentials](#input\_credentials) | Bucket credentials to create. Map of credential name to an object with the credential's role and (optionally) a custom Secret Manager path. Example: { admin = { role = "superuser", secret\_manager\_path = "object-storage/bucket-name/admin" } }. If secret\_manager\_path is omitted, a default path is used. | <pre>map(object({<br/>    role                = string<br/>    secret_manager_path = optional(string)<br/>  }))</pre> | <pre>{<br/>  "default": {<br/>    "role": "superuser"<br/>  }<br/>}</pre> | no |
| <a name="input_enable_manifest_creation"></a> [enable\_manifest\_creation](#input\_enable\_manifest\_creation) | Set to true to create an External Secret manifest for Kubernetes to access the created credentials. | `bool` | `true` | no |
| <a name="input_enable_policy_creation"></a> [enable\_policy\_creation](#input\_enable\_policy\_creation) | Set to false in case you want to create your own policy. WARNING: If you disable this, all credentials in the same STACKIT project have access to your bucket. | `bool` | `true` | no |
| <a name="input_enable_public_read"></a> [enable\_public\_read](#input\_enable\_public\_read) | Set to true to grant public read access (s3:GetObject) to all objects in the bucket. Only works if enable\_policy\_creation is enabled. WARNING: This exposes all data in the bucket to the public internet! | `bool` | `false` | no |
| <a name="input_external_secret_manifest"></a> [external\_secret\_manifest](#input\_external\_secret\_manifest) | Path where the external secret manifest will be stored at | `string` | `null` | no |
| <a name="input_kubernetes_namespace"></a> [kubernetes\_namespace](#input\_kubernetes\_namespace) | Kubernetes namespace where the External Secret manifest will be applied. | `string` | `null` | no |
| <a name="input_manage_credentials"></a> [manage\_credentials](#input\_manage\_credentials) | Set true to add the credentials into the STACKIT Secrets Manager. The credentials will be at `object-storage/[bucket name]/[credential name]` | `bool` | `false` | no |
| <a name="input_object_expiration_days"></a> [object\_expiration\_days](#input\_object\_expiration\_days) | Lifespan of stored data. Data will be deleted after specified value in days. Default value is null (no automatic deletion) | `number` | `null` | no |
| <a name="input_password_version"></a> [password\_version](#input\_password\_version) | Bump this value to rotate the Terraform access credentials for the bucket. | `number` | `1` | no |
| <a name="input_project_id"></a> [project\_id](#input\_project\_id) | The ID of the project where the bucket will be created. | `string` | n/a | yes |
| <a name="input_secret_manager_instance_id"></a> [secret\_manager\_instance\_id](#input\_secret\_manager\_instance\_id) | Instance ID of the STACKIT Secret Manager, in which the database user password will be stored if manage\_credentials is true. | `string` | `null` | no |
| <a name="input_terraform_credentials_group_id"></a> [terraform\_credentials\_group\_id](#input\_terraform\_credentials\_group\_id) | ID of the credentials group that is used by Terraform to manage the bucket. A credential of this credential group must be used in the AWS provider config. Set to `null` if you want to create a new credential group. | `string` | n/a | yes |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_bucket_name"></a> [bucket\_name](#output\_bucket\_name) | n/a |
| <a name="output_credentials"></a> [credentials](#output\_credentials) | Credentials to access the S3 bucket. Only available if `manage_credentials` is false |
| <a name="output_terraform_credentials"></a> [terraform\_credentials](#output\_terraform\_credentials) | Credentials to manage buckets via Terraform. Use these credentials when configuring the AWS provider. This will be empty if `terraform_credentials_group_id` is provided. |
| <a name="output_terraform_credentials_group_id"></a> [terraform\_credentials\_group\_id](#output\_terraform\_credentials\_group\_id) | The ID of the credentials group used by Terraform to manage the S3 bucket. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.1.5` (2026-12-10)

- :twisted_rightwards_arrows:**[PR #156](https://github.com/digitalservicebund/terraform-modules/pull/156)** - feat(devguard): add DevGuard workflow configuration for IaC, SAST, and secret scanning PL-343
- chore(pipeline): update action comments to clarify actions.lock handling and add Checkov configuration

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#156 -->

## `v1.1.4` (2026-12-07)

- :twisted_rightwards_arrows:**[PR #148](https://github.com/digitalservicebund/terraform-modules/pull/148)** - chore(deps): bump hashicorp/aws in /stackit-object-storage
- chore(deps): bump hashicorp/aws in /stackit-object-storage<br><br>Bumps [hashicorp/aws](https://github.com/hashicorp/terraform-provider-aws) in `/stackit-object-storage` from 6.71.0 to 6.72.0.<br><br><br>Updates `hashicorp/aws` from 6.71.0 to 6.72.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-aws/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-aws/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-aws/compare/v6.71.0...v6.72.0)<br><br>Updates `hashicorp/aws` from 6.71.0 to 6.72.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-aws/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-aws/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-aws/compare/v6.71.0...v6.72.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: hashicorp/aws<br>  dependency-version: 6.72.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: hashicorp/aws<br>  dependency-version: 6.72.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#148 -->

## `v1.1.3` (2026-12-07)

- :twisted_rightwards_arrows:**[PR #147](https://github.com/digitalservicebund/terraform-modules/pull/147)** - chore(deps): bump stackitcloud/stackit in /stackit-identity-federation
- chore(deps): bump stackitcloud/stackit in /stackit-identity-federation<br><br>Bumps [stackitcloud/stackit](https://github.com/stackitcloud/terraform-provider-stackit) in `/stackit-identity-federation` from 0.121.0 to 0.123.0.<br><br><br>Updates `stackitcloud/stackit` from 0.121.0 to 0.123.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.121.0...v0.123.0)<br><br>Updates `stackitcloud/stackit` from 0.121.0 to 0.123.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.121.0...v0.123.0)<br><br>Updates `stackitcloud/stackit` from 0.121.0 to 0.123.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.121.0...v0.123.0)<br><br>Updates `stackitcloud/stackit` from 0.121.0 to 0.123.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.121.0...v0.123.0)<br><br>Updates `stackitcloud/stackit` from 0.121.0 to 0.123.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.121.0...v0.123.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.123.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.123.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.123.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.123.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.123.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#147 -->

## `v1.1.2` (2026-11-19)

- :twisted_rightwards_arrows:**[PR #151](https://github.com/digitalservicebund/terraform-modules/pull/151)** - chore(terraform): bump terraform version to 1.12.0

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#151 -->

## `v1.1.1` (2026-11-19)

- :twisted_rightwards_arrows:**[PR #150](https://github.com/digitalservicebund/terraform-modules/pull/150)** - ci: test modules against min required and latest terraform version, remove .terraform-version files PL-385

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#150 -->

## `v1.1.0` (2026-11-06)

- :twisted_rightwards_arrows:**[PR #136](https://github.com/digitalservicebund/terraform-modules/pull/136)** - feat: add password_version variable for manual credential rotation
- feat: add password_version variable for manual credential rotation<br><br>PL-156<br><br># Conflicts:<br>#	stackit-state-bucket/main.tf
- feat: implement password_version validation and enhance credential rotation logic

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#136 -->

## `v1.0.16` (2026-11-02)

- :twisted_rightwards_arrows:**[PR #142](https://github.com/digitalservicebund/terraform-modules/pull/142)** - chore(deps): bump stackitcloud/stackit in /stackit-identity-federation
- chore(deps): bump stackitcloud/stackit in /stackit-identity-federation<br><br>Bumps [stackitcloud/stackit](https://github.com/stackitcloud/terraform-provider-stackit) in `/stackit-identity-federation` from 0.117.0 to 0.121.0.<br><br><br>Updates `stackitcloud/stackit` from 0.117.0 to 0.121.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.117.0...v0.121.0)<br><br>Updates `stackitcloud/stackit` from 0.117.0 to 0.121.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.117.0...v0.121.0)<br><br>Updates `stackitcloud/stackit` from 0.117.0 to 0.121.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.117.0...v0.121.0)<br><br>Updates `stackitcloud/stackit` from 0.117.0 to 0.121.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.117.0...v0.121.0)<br><br>Updates `stackitcloud/stackit` from 0.117.0 to 0.121.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.117.0...v0.121.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.121.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.121.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.121.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.121.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.121.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#142 -->

## `v1.0.15` (2026-11-02)

- :twisted_rightwards_arrows:**[PR #143](https://github.com/digitalservicebund/terraform-modules/pull/143)** - chore(deps): bump hashicorp/aws in /stackit-object-storage
- chore(deps): bump hashicorp/aws in /stackit-object-storage<br><br>Bumps [hashicorp/aws](https://github.com/hashicorp/terraform-provider-aws) in `/stackit-object-storage` from 6.67.0 to 6.70.0.<br><br><br>Updates `hashicorp/aws` from 6.67.0 to 6.70.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-aws/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-aws/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-aws/compare/v6.67.0...v6.70.0)<br><br>Updates `hashicorp/aws` from 6.67.0 to 6.70.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-aws/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-aws/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-aws/compare/v6.67.0...v6.70.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: hashicorp/aws<br>  dependency-version: 6.70.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: hashicorp/aws<br>  dependency-version: 6.70.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#143 -->

## `v1.0.14` (2026-10-26)

- :twisted_rightwards_arrows:**[PR #137](https://github.com/digitalservicebund/terraform-modules/pull/137)** - chore(deps): bump hashicorp/vault in /stackit-object-storage
- chore(deps): bump hashicorp/vault in /stackit-object-storage<br><br>Bumps [hashicorp/vault](https://github.com/hashicorp/terraform-provider-vault) in `/stackit-object-storage` from 5.12.0 to 5.13.0.<br><br><br>Updates `hashicorp/vault` from 5.12.0 to 5.13.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-vault/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-vault/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-vault/compare/v5.12.0...v5.13.0)<br><br>Updates `hashicorp/vault` from 5.12.0 to 5.13.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-vault/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-vault/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-vault/compare/v5.12.0...v5.13.0)<br><br>Updates `hashicorp/vault` from 5.12.0 to 5.13.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-vault/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-vault/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-vault/compare/v5.12.0...v5.13.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: hashicorp/vault<br>  dependency-version: 5.13.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform-modules/hashicorp/vault<br>- dependency-name: hashicorp/vault<br>  dependency-version: 5.13.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform-modules/hashicorp/vault<br>- dependency-name: hashicorp/vault<br>  dependency-version: 5.13.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform-modules/hashicorp/vault<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#137 -->

## `v1.0.13` (2026-10-26)

- :twisted_rightwards_arrows:**[PR #126](https://github.com/digitalservicebund/terraform-modules/pull/126)** - chore(deps): bump hashicorp/aws in /stackit-object-storage
- chore(deps): bump hashicorp/aws in /stackit-object-storage<br><br>Bumps [hashicorp/aws](https://github.com/hashicorp/terraform-provider-aws) in `/stackit-object-storage` from 6.63.0 to 6.66.0.<br><br><br>Updates `hashicorp/aws` from 6.63.0 to 6.66.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-aws/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-aws/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-aws/compare/v6.63.0...v6.66.0)<br><br>Updates `hashicorp/aws` from 6.63.0 to 6.66.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-aws/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-aws/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-aws/compare/v6.63.0...v6.66.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: hashicorp/aws<br>  dependency-version: 6.66.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: hashicorp/aws<br>  dependency-version: 6.66.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#126 -->

## `v1.0.12` (2026-10-26)

- :twisted_rightwards_arrows:**[PR #125](https://github.com/digitalservicebund/terraform-modules/pull/125)** - chore(deps): bump stackitcloud/stackit in /stackit-identity-federation
- chore(deps): bump stackitcloud/stackit in /stackit-identity-federation<br><br>Bumps [stackitcloud/stackit](https://github.com/stackitcloud/terraform-provider-stackit) in `/stackit-identity-federation` from 0.114.0 to 0.117.0.<br><br><br>Updates `stackitcloud/stackit` from 0.114.0 to 0.117.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.114.0...v0.117.0)<br><br>Updates `stackitcloud/stackit` from 0.114.0 to 0.117.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.114.0...v0.117.0)<br><br>Updates `stackitcloud/stackit` from 0.114.0 to 0.117.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.114.0...v0.117.0)<br><br>Updates `stackitcloud/stackit` from 0.114.0 to 0.117.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.114.0...v0.117.0)<br><br>Updates `stackitcloud/stackit` from 0.114.0 to 0.117.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.114.0...v0.117.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.117.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.117.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.117.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.117.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.117.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#125 -->

## `v1.0.11` (2026-10-23)

- :twisted_rightwards_arrows:**[PR #124](https://github.com/digitalservicebund/terraform-modules/pull/124)** - chore(deps): bump hashicorp/vault in /stackit-object-storage
- chore(deps): bump hashicorp/vault in /stackit-object-storage<br><br>Bumps [hashicorp/vault](https://github.com/hashicorp/terraform-provider-vault) in `/stackit-object-storage` from 5.11.0 to 5.12.0.<br><br><br>Updates `hashicorp/vault` from 5.11.0 to 5.12.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-vault/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-vault/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-vault/compare/v5.11.0...v5.12.0)<br><br>Updates `hashicorp/vault` from 5.11.0 to 5.12.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-vault/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-vault/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-vault/compare/v5.11.0...v5.12.0)<br><br>Updates `hashicorp/vault` from 5.11.0 to 5.12.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-vault/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-vault/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-vault/compare/v5.11.0...v5.12.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: hashicorp/vault<br>  dependency-version: 5.12.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform-modules/hashicorp/vault<br>- dependency-name: hashicorp/vault<br>  dependency-version: 5.12.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform-modules/hashicorp/vault<br>- dependency-name: hashicorp/vault<br>  dependency-version: 5.12.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform-modules/hashicorp/vault<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#124 -->

## `v1.0.10` (2026-10-16)

- :twisted_rightwards_arrows:**[PR #132](https://github.com/digitalservicebund/terraform-modules/pull/132)** - feat(stackit-object-storage): Add s3:AbortMultipartUpload permission to write-only policy
- Add s3:AbortMultipartUpload permission to write-only policy<br><br>Otherwise, multipart uploads could create partial content that can not be removed.

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#132 -->

## `v1.0.9` (2026-10-08)

- :twisted_rightwards_arrows:**[PR #129](https://github.com/digitalservicebund/terraform-modules/pull/129)** - Use only not_actions and remove actions from policy
- Remove actions from policy<br><br>A not_actions list does not allow an actions list. It's, differently than how I understood the docs, not a restriction on the actions list but stands on it's own. And only either actions or not_actions can be used. So this means that this policy now denies all actions except the once in not_actions.

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#129 -->

## `v1.0.8` (2026-10-07)

- :twisted_rightwards_arrows:**[PR #128](https://github.com/digitalservicebund/terraform-modules/pull/128)** - Fix write-only policy

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#128 -->

## `v1.0.7` (2026-10-07)

- :twisted_rightwards_arrows:**[PR #127](https://github.com/digitalservicebund/terraform-modules/pull/127)** - Add write-only bucket policy
- Add write-only bucket policy<br><br>In neuris we need to create a bucket where a service is only allowed to write files but not read existing files. (It's a backup of files we get from our data-provider and are only allowed to access again in special situations; so our services should not have access to the files in normal operations)<br><br>RISDEV-12509
- Fix accidentally deleted character
- Fix placement of }
- Change policy to Deny all except s3:PutObject

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#127 -->

## `v1.0.6` (2026-10-01)

- :twisted_rightwards_arrows:**[PR #122](https://github.com/digitalservicebund/terraform-modules/pull/122)** - chore(deps): bump hashicorp/local in /stackit-object-storage
- chore(deps): bump hashicorp/local in /stackit-object-storage<br><br>Bumps [hashicorp/local](https://github.com/hashicorp/terraform-provider-local) in `/stackit-object-storage` from 2.9.0 to 2.9.1.<br><br><br>Updates `hashicorp/local` from 2.9.0 to 2.9.1<br>- [Release notes](https://github.com/hashicorp/terraform-provider-local/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-local/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-local/compare/v2.9.0...v2.9.1)<br><br>Updates `hashicorp/local` from 2.9.0 to 2.9.1<br>- [Release notes](https://github.com/hashicorp/terraform-provider-local/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-local/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-local/compare/v2.9.0...v2.9.1)<br><br>---<br>updated-dependencies:<br>- dependency-name: hashicorp/local<br>  dependency-version: 2.9.1<br>  dependency-type: direct:production<br>  update-type: version-update:semver-patch<br>  dependency-group: terraform<br>- dependency-name: hashicorp/local<br>  dependency-version: 2.9.1<br>  dependency-type: direct:production<br>  update-type: version-update:semver-patch<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#122 -->

## `v1.0.5` (2026-10-01)

- :twisted_rightwards_arrows:**[PR #121](https://github.com/digitalservicebund/terraform-modules/pull/121)** - chore(deps): bump stackitcloud/stackit in /stackit-identity-federation
- chore(deps): bump stackitcloud/stackit in /stackit-identity-federation<br><br>Bumps [stackitcloud/stackit](https://github.com/stackitcloud/terraform-provider-stackit) in `/stackit-identity-federation` from 0.113.0 to 0.114.0.<br><br><br>Updates `stackitcloud/stackit` from 0.113.0 to 0.114.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.113.0...v0.114.0)<br><br>Updates `stackitcloud/stackit` from 0.113.0 to 0.114.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.113.0...v0.114.0)<br><br>Updates `stackitcloud/stackit` from 0.113.0 to 0.114.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.113.0...v0.114.0)<br><br>Updates `stackitcloud/stackit` from 0.113.0 to 0.114.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.113.0...v0.114.0)<br><br>Updates `stackitcloud/stackit` from 0.113.0 to 0.114.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.113.0...v0.114.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.114.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.114.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.114.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.114.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.114.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#121 -->

## `v1.0.4` (2026-10-01)

- :twisted_rightwards_arrows:**[PR #120](https://github.com/digitalservicebund/terraform-modules/pull/120)** - chore(deps): bump hashicorp/aws in /stackit-object-storage
- chore(deps): bump hashicorp/aws in /stackit-object-storage<br><br>Bumps [hashicorp/aws](https://github.com/hashicorp/terraform-provider-aws) in `/stackit-object-storage` from 6.61.0 to 6.62.0.<br><br><br>Updates `hashicorp/aws` from 6.61.0 to 6.62.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-aws/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-aws/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-aws/compare/v6.61.0...v6.62.0)<br><br>Updates `hashicorp/aws` from 6.61.0 to 6.62.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-aws/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-aws/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-aws/compare/v6.61.0...v6.62.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: hashicorp/aws<br>  dependency-version: 6.62.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: hashicorp/aws<br>  dependency-version: 6.62.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#120 -->

## `v1.0.3` (2026-08-25)

- :twisted_rightwards_arrows:**[PR #111](https://github.com/digitalservicebund/terraform-modules/pull/111)** - chore(deps): bump stackitcloud/stackit in /stackit-identity-federation
- chore(deps): bump stackitcloud/stackit in /stackit-identity-federation<br><br>Bumps [stackitcloud/stackit](https://github.com/stackitcloud/terraform-provider-stackit) in `/stackit-identity-federation` from 0.110.0 to 0.111.0.<br><br><br>Updates `stackitcloud/stackit` from 0.110.0 to 0.111.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.110.0...v0.111.0)<br><br>Updates `stackitcloud/stackit` from 0.110.0 to 0.111.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.110.0...v0.111.0)<br><br>Updates `stackitcloud/stackit` from 0.110.0 to 0.111.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.110.0...v0.111.0)<br><br>Updates `stackitcloud/stackit` from 0.110.0 to 0.111.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.110.0...v0.111.0)<br><br>Updates `stackitcloud/stackit` from 0.110.0 to 0.111.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.110.0...v0.111.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.111.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.111.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.111.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.111.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.111.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#111 -->

## `v1.0.2` (2026-08-25)

- :twisted_rightwards_arrows:**[PR #112](https://github.com/digitalservicebund/terraform-modules/pull/112)** - chore(deps): bump hashicorp/aws in /stackit-object-storage
- chore(deps): bump hashicorp/aws in /stackit-object-storage<br><br>Bumps [hashicorp/aws](https://github.com/hashicorp/terraform-provider-aws) in `/stackit-object-storage` from 6.58.0 to 6.60.0.<br><br><br>Updates `hashicorp/aws` from 6.58.0 to 6.60.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-aws/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-aws/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-aws/compare/v6.58.0...v6.60.0)<br><br>Updates `hashicorp/aws` from 6.58.0 to 6.60.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-aws/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-aws/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-aws/compare/v6.58.0...v6.60.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: hashicorp/aws<br>  dependency-version: 6.60.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: hashicorp/aws<br>  dependency-version: 6.60.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#112 -->

## `v1.0.1` (2026-08-25)

- :twisted_rightwards_arrows:**[PR #113](https://github.com/digitalservicebund/terraform-modules/pull/113)** - chore(deps): bump hashicorp/vault in /stackit-object-storage
- chore(deps): bump hashicorp/vault in /stackit-object-storage<br><br>Bumps [hashicorp/vault](https://github.com/hashicorp/terraform-provider-vault) in `/stackit-object-storage` from 5.10.1 to 5.11.0.<br><br><br>Updates `hashicorp/vault` from 5.10.1 to 5.11.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-vault/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-vault/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-vault/compare/v5.10.1...v5.11.0)<br><br>Updates `hashicorp/vault` from 5.10.1 to 5.11.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-vault/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-vault/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-vault/compare/v5.10.1...v5.11.0)<br><br>Updates `hashicorp/vault` from 5.10.1 to 5.11.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-vault/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-vault/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-vault/compare/v5.10.1...v5.11.0)<br><br>Updates `hashicorp/vault` from 5.10.1 to 5.11.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-vault/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-vault/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-vault/compare/v5.10.1...v5.11.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: hashicorp/vault<br>  dependency-version: 5.11.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: hashicorp/vault<br>  dependency-version: 5.11.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: hashicorp/vault<br>  dependency-version: 5.11.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: hashicorp/vault<br>  dependency-version: 5.11.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#113 -->

## `v1.0.0` (2026-08-19)

- :twisted_rightwards_arrows:**[PR #104](https://github.com/digitalservicebund/terraform-modules/pull/104)** - chore(pipeline): Add automated release for terraform modules PL-65

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#104 -->