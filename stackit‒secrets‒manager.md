# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "stackit_secrets_manager" {
  source = "git::https://github.com/digitalservicebund/terraform-modules.git?ref=stackit-secrets-manager/v1.0.9"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.12.0 |
| <a name="requirement_stackit"></a> [stackit](#requirement\_stackit) | >=0.65.0 |
| <a name="requirement_vault"></a> [vault](#requirement\_vault) | >=5.3.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_stackit"></a> [stackit](#provider\_stackit) | 0.121.0 |
| <a name="provider_vault"></a> [vault](#provider\_vault) | 5.13.0 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [stackit_secretsmanager_instance.this](https://registry.terraform.io/providers/stackitcloud/stackit/latest/docs/resources/secretsmanager_instance) | resource |
| [stackit_secretsmanager_user.external_secrets](https://registry.terraform.io/providers/stackitcloud/stackit/latest/docs/resources/secretsmanager_user) | resource |
| [stackit_secretsmanager_user.terraform](https://registry.terraform.io/providers/stackitcloud/stackit/latest/docs/resources/secretsmanager_user) | resource |
| [vault_generic_endpoint.config](https://registry.terraform.io/providers/hashicorp/vault/latest/docs/resources/generic_endpoint) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_kubernetes_namespace"></a> [kubernetes\_namespace](#input\_kubernetes\_namespace) | The Kubernetes namespace where you want to create the SecretStore manifest for External Secrets Operator. | `string` | `"[replace with your namespace]"` | no |
| <a name="input_max_versions"></a> [max\_versions](#input\_max\_versions) | Specifies how many previous secret versions are retained. | `number` | `3` | no |
| <a name="input_name"></a> [name](#input\_name) | Name of the secrets manager instance | `string` | n/a | yes |
| <a name="input_project_id"></a> [project\_id](#input\_project\_id) | ID of the project that the secrets manager is created in | `string` | n/a | yes |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_external_secrets_password"></a> [external\_secrets\_password](#output\_external\_secrets\_password) | Password to be used by external secrets provider |
| <a name="output_external_secrets_secret_manifest"></a> [external\_secrets\_secret\_manifest](#output\_external\_secrets\_secret\_manifest) | Kubernetes Secret manifest containing the password for the External Secrets user. Please use kubeseal to create a sealed secret from this manifest. |
| <a name="output_external_secrets_secret_store_manifest"></a> [external\_secrets\_secret\_store\_manifest](#output\_external\_secrets\_secret\_store\_manifest) | Kubernetes SecretStore manifest for External Secrets to connect to STACKIT Secrets Manager. Use a null\_resource to store this output in a file. |
| <a name="output_external_secrets_username"></a> [external\_secrets\_username](#output\_external\_secrets\_username) | Username to be used by external secrets provider |
| <a name="output_instance_id"></a> [instance\_id](#output\_instance\_id) | Instance ID of the secrets manager instance |
| <a name="output_terraform_password"></a> [terraform\_password](#output\_terraform\_password) | Password to be used by terraform. |
| <a name="output_terraform_username"></a> [terraform\_username](#output\_terraform\_username) | Username to be used by terraform. |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.9` (2026-11-19)

- :twisted_rightwards_arrows:**[PR #151](https://github.com/digitalservicebund/terraform-modules/pull/151)** - chore(terraform): bump terraform version to 1.12.0

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#151 -->

## `v1.0.8` (2026-11-19)

- :twisted_rightwards_arrows:**[PR #150](https://github.com/digitalservicebund/terraform-modules/pull/150)** - ci: test modules against min required and latest terraform version, remove .terraform-version files PL-385

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#150 -->

## `v1.0.7` (2026-11-02)

- :twisted_rightwards_arrows:**[PR #142](https://github.com/digitalservicebund/terraform-modules/pull/142)** - chore(deps): bump stackitcloud/stackit in /stackit-identity-federation
- chore(deps): bump stackitcloud/stackit in /stackit-identity-federation<br><br>Bumps [stackitcloud/stackit](https://github.com/stackitcloud/terraform-provider-stackit) in `/stackit-identity-federation` from 0.117.0 to 0.121.0.<br><br><br>Updates `stackitcloud/stackit` from 0.117.0 to 0.121.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.117.0...v0.121.0)<br><br>Updates `stackitcloud/stackit` from 0.117.0 to 0.121.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.117.0...v0.121.0)<br><br>Updates `stackitcloud/stackit` from 0.117.0 to 0.121.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.117.0...v0.121.0)<br><br>Updates `stackitcloud/stackit` from 0.117.0 to 0.121.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.117.0...v0.121.0)<br><br>Updates `stackitcloud/stackit` from 0.117.0 to 0.121.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.117.0...v0.121.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.121.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.121.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.121.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.121.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.121.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#142 -->

## `v1.0.6` (2026-10-26)

- :twisted_rightwards_arrows:**[PR #137](https://github.com/digitalservicebund/terraform-modules/pull/137)** - chore(deps): bump hashicorp/vault in /stackit-object-storage
- chore(deps): bump hashicorp/vault in /stackit-object-storage<br><br>Bumps [hashicorp/vault](https://github.com/hashicorp/terraform-provider-vault) in `/stackit-object-storage` from 5.12.0 to 5.13.0.<br><br><br>Updates `hashicorp/vault` from 5.12.0 to 5.13.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-vault/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-vault/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-vault/compare/v5.12.0...v5.13.0)<br><br>Updates `hashicorp/vault` from 5.12.0 to 5.13.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-vault/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-vault/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-vault/compare/v5.12.0...v5.13.0)<br><br>Updates `hashicorp/vault` from 5.12.0 to 5.13.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-vault/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-vault/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-vault/compare/v5.12.0...v5.13.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: hashicorp/vault<br>  dependency-version: 5.13.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform-modules/hashicorp/vault<br>- dependency-name: hashicorp/vault<br>  dependency-version: 5.13.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform-modules/hashicorp/vault<br>- dependency-name: hashicorp/vault<br>  dependency-version: 5.13.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform-modules/hashicorp/vault<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#137 -->

## `v1.0.5` (2026-10-26)

- :twisted_rightwards_arrows:**[PR #125](https://github.com/digitalservicebund/terraform-modules/pull/125)** - chore(deps): bump stackitcloud/stackit in /stackit-identity-federation
- chore(deps): bump stackitcloud/stackit in /stackit-identity-federation<br><br>Bumps [stackitcloud/stackit](https://github.com/stackitcloud/terraform-provider-stackit) in `/stackit-identity-federation` from 0.114.0 to 0.117.0.<br><br><br>Updates `stackitcloud/stackit` from 0.114.0 to 0.117.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.114.0...v0.117.0)<br><br>Updates `stackitcloud/stackit` from 0.114.0 to 0.117.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.114.0...v0.117.0)<br><br>Updates `stackitcloud/stackit` from 0.114.0 to 0.117.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.114.0...v0.117.0)<br><br>Updates `stackitcloud/stackit` from 0.114.0 to 0.117.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.114.0...v0.117.0)<br><br>Updates `stackitcloud/stackit` from 0.114.0 to 0.117.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.114.0...v0.117.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.117.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.117.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.117.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.117.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.117.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#125 -->

## `v1.0.4` (2026-10-23)

- :twisted_rightwards_arrows:**[PR #124](https://github.com/digitalservicebund/terraform-modules/pull/124)** - chore(deps): bump hashicorp/vault in /stackit-object-storage
- chore(deps): bump hashicorp/vault in /stackit-object-storage<br><br>Bumps [hashicorp/vault](https://github.com/hashicorp/terraform-provider-vault) in `/stackit-object-storage` from 5.11.0 to 5.12.0.<br><br><br>Updates `hashicorp/vault` from 5.11.0 to 5.12.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-vault/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-vault/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-vault/compare/v5.11.0...v5.12.0)<br><br>Updates `hashicorp/vault` from 5.11.0 to 5.12.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-vault/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-vault/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-vault/compare/v5.11.0...v5.12.0)<br><br>Updates `hashicorp/vault` from 5.11.0 to 5.12.0<br>- [Release notes](https://github.com/hashicorp/terraform-provider-vault/releases)<br>- [Changelog](https://github.com/hashicorp/terraform-provider-vault/blob/main/CHANGELOG.md)<br>- [Commits](https://github.com/hashicorp/terraform-provider-vault/compare/v5.11.0...v5.12.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: hashicorp/vault<br>  dependency-version: 5.12.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform-modules/hashicorp/vault<br>- dependency-name: hashicorp/vault<br>  dependency-version: 5.12.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform-modules/hashicorp/vault<br>- dependency-name: hashicorp/vault<br>  dependency-version: 5.12.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform-modules/hashicorp/vault<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#124 -->

## `v1.0.3` (2026-10-01)

- :twisted_rightwards_arrows:**[PR #121](https://github.com/digitalservicebund/terraform-modules/pull/121)** - chore(deps): bump stackitcloud/stackit in /stackit-identity-federation
- chore(deps): bump stackitcloud/stackit in /stackit-identity-federation<br><br>Bumps [stackitcloud/stackit](https://github.com/stackitcloud/terraform-provider-stackit) in `/stackit-identity-federation` from 0.113.0 to 0.114.0.<br><br><br>Updates `stackitcloud/stackit` from 0.113.0 to 0.114.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.113.0...v0.114.0)<br><br>Updates `stackitcloud/stackit` from 0.113.0 to 0.114.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.113.0...v0.114.0)<br><br>Updates `stackitcloud/stackit` from 0.113.0 to 0.114.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.113.0...v0.114.0)<br><br>Updates `stackitcloud/stackit` from 0.113.0 to 0.114.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.113.0...v0.114.0)<br><br>Updates `stackitcloud/stackit` from 0.113.0 to 0.114.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.113.0...v0.114.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.114.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.114.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.114.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.114.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.114.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#121 -->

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