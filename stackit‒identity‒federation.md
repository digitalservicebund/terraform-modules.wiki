# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "stackit_identity_federation" {
  source = "git::https://github.com/digitalservicebund/terraform-modules.git?ref=stackit-identity-federation/v1.1.8"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.12.0 |
| <a name="requirement_stackit"></a> [stackit](#requirement\_stackit) | >=0.101.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_stackit"></a> [stackit](#provider\_stackit) | 0.123.0 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [stackit_authorization_folder_custom_role.this](https://registry.terraform.io/providers/stackitcloud/stackit/latest/docs/resources/authorization_folder_custom_role) | resource |
| [stackit_authorization_folder_role_assignment.this](https://registry.terraform.io/providers/stackitcloud/stackit/latest/docs/resources/authorization_folder_role_assignment) | resource |
| [stackit_authorization_organization_custom_role.this](https://registry.terraform.io/providers/stackitcloud/stackit/latest/docs/resources/authorization_organization_custom_role) | resource |
| [stackit_authorization_organization_role_assignment.this](https://registry.terraform.io/providers/stackitcloud/stackit/latest/docs/resources/authorization_organization_role_assignment) | resource |
| [stackit_authorization_project_custom_role.this](https://registry.terraform.io/providers/stackitcloud/stackit/latest/docs/resources/authorization_project_custom_role) | resource |
| [stackit_authorization_project_role_assignment.this](https://registry.terraform.io/providers/stackitcloud/stackit/latest/docs/resources/authorization_project_role_assignment) | resource |
| [stackit_service_account.this](https://registry.terraform.io/providers/stackitcloud/stackit/latest/docs/resources/service_account) | resource |
| [stackit_service_account_federated_identity_provider.github_actions](https://registry.terraform.io/providers/stackitcloud/stackit/latest/docs/resources/service_account_federated_identity_provider) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_additional_assertions"></a> [additional\_assertions](#input\_additional\_assertions) | Additional assertions that are appended (combined with AND) to the "aud" and "sub" assertions of every federated identity provider, e.g. to further restrict access by "repository\_owner" or "workflow\_ref". | <pre>list(object({<br/>    item     = string<br/>    operator = string<br/>    value    = string<br/>  }))</pre> | `[]` | no |
| <a name="input_custom_role_description"></a> [custom\_role\_description](#input\_custom\_role\_description) | Description of the custom role created from var.permissions. Defaults to a generated description mentioning the service account name. | `string` | `null` | no |
| <a name="input_federation_name_prefix"></a> [federation\_name\_prefix](#input\_federation\_name\_prefix) | Prefix used to build the name of the federated identity providers created for each entry in github\_subjects. | `string` | `"github-actions"` | no |
| <a name="input_folder_id"></a> [folder\_id](#input\_folder\_id) | ID of the STACKIT folder the custom role is created on and the roles are assigned on. Mutually exclusive with var.organization\_id. If neither is set, roles are created and assigned on var.project\_id. | `string` | `null` | no |
| <a name="input_github_repository"></a> [github\_repository](#input\_github\_repository) | The GitHub repository the service account should be usable from, in the form "org/repo", e.g. "digitalservicebund/terraform-modules". Also accepts the immutable subject format "org@org-id/repo@repo-id" used by repositories created after July 15, 2026 (or opted in to immutable subject claims), e.g. "digitalservicebund@123456/terraform-modules@456789". An optional leading "repo:" prefix is also accepted and won't be duplicated. | `string` | n/a | yes |
| <a name="input_github_subjects"></a> [github\_subjects](#input\_github\_subjects) | List of GitHub Actions OIDC token subject claim suffixes that are allowed to use the service account. Supported formats: "ref:refs/heads/<branch>", "ref:refs/tags/<tag>", "environment:<environment>" and "pull\_request". A separate, narrowly scoped federated identity provider is created for each entry. | `list(string)` | <pre>[<br/>  "ref:refs/heads/main"<br/>]</pre> | no |
| <a name="input_issuer"></a> [issuer](#input\_issuer) | The OIDC issuer URL of the identity provider. Defaults to GitHub's public OIDC issuer, override for GitHub Enterprise Server. | `string` | `"https://token.actions.githubusercontent.com"` | no |
| <a name="input_name"></a> [name](#input\_name) | Name of the service account | `string` | n/a | yes |
| <a name="input_organization_id"></a> [organization\_id](#input\_organization\_id) | ID of the STACKIT organization the custom role is created on and the roles are assigned on. Mutually exclusive with var.folder\_id. If neither is set, roles are created and assigned on var.project\_id. | `string` | `null` | no |
| <a name="input_permissions"></a> [permissions](#input\_permissions) | Permissions, e.g. ["iam.subject.get"], that are bundled into a custom role created by this module and assigned to the service account. Preferred over var.roles, because it allows granting least privilege. Can be combined with var.roles. | `list(string)` | `[]` | no |
| <a name="input_project_id"></a> [project\_id](#input\_project\_id) | ID of the STACKIT project that the service account is created in | `string` | n/a | yes |
| <a name="input_roles"></a> [roles](#input\_roles) | Existing roles to assign to the service account, e.g. ["editor"]. Custom roles are supported as well. Can be combined with var.permissions. Available roles (including custom ones) for a resource can be queried using stackit-cli: `stackit curl https://authorization.api.stackit.cloud/v2/<resourceType>/<resourceId>/roles`, e.g. `stackit curl https://authorization.api.stackit.cloud/v2/project/<project_id>/roles`. | `list(string)` | `[]` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_custom_role_name"></a> [custom\_role\_name](#output\_custom\_role\_name) | Name of the custom role created from var.permissions, null if no permissions were supplied |
| <a name="output_resource_id"></a> [resource\_id](#output\_resource\_id) | ID of the resource (project, folder or organization) the custom role and role assignments are created on |
| <a name="output_role_scope"></a> [role\_scope](#output\_role\_scope) | The level (project, folder or organization) the custom role and role assignments are created on |
| <a name="output_service_account_email"></a> [service\_account\_email](#output\_service\_account\_email) | Email of the created service account |

<!-- END_TF_DOCS -->

# Changelog

## `v1.1.8` (2026-12-07)

- :twisted_rightwards_arrows:**[PR #147](https://github.com/digitalservicebund/terraform-modules/pull/147)** - chore(deps): bump stackitcloud/stackit in /stackit-identity-federation
- chore(deps): bump stackitcloud/stackit in /stackit-identity-federation<br><br>Bumps [stackitcloud/stackit](https://github.com/stackitcloud/terraform-provider-stackit) in `/stackit-identity-federation` from 0.121.0 to 0.123.0.<br><br><br>Updates `stackitcloud/stackit` from 0.121.0 to 0.123.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.121.0...v0.123.0)<br><br>Updates `stackitcloud/stackit` from 0.121.0 to 0.123.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.121.0...v0.123.0)<br><br>Updates `stackitcloud/stackit` from 0.121.0 to 0.123.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.121.0...v0.123.0)<br><br>Updates `stackitcloud/stackit` from 0.121.0 to 0.123.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.121.0...v0.123.0)<br><br>Updates `stackitcloud/stackit` from 0.121.0 to 0.123.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.121.0...v0.123.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.123.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.123.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.123.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.123.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.123.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#147 -->

## `v1.1.7` (2026-11-19)

- :twisted_rightwards_arrows:**[PR #151](https://github.com/digitalservicebund/terraform-modules/pull/151)** - chore(terraform): bump terraform version to 1.12.0

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#151 -->

## `v1.1.6` (2026-11-19)

- :twisted_rightwards_arrows:**[PR #150](https://github.com/digitalservicebund/terraform-modules/pull/150)** - ci: test modules against min required and latest terraform version, remove .terraform-version files PL-385

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#150 -->

## `v1.1.5` (2026-11-02)

- :twisted_rightwards_arrows:**[PR #142](https://github.com/digitalservicebund/terraform-modules/pull/142)** - chore(deps): bump stackitcloud/stackit in /stackit-identity-federation
- chore(deps): bump stackitcloud/stackit in /stackit-identity-federation<br><br>Bumps [stackitcloud/stackit](https://github.com/stackitcloud/terraform-provider-stackit) in `/stackit-identity-federation` from 0.117.0 to 0.121.0.<br><br><br>Updates `stackitcloud/stackit` from 0.117.0 to 0.121.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.117.0...v0.121.0)<br><br>Updates `stackitcloud/stackit` from 0.117.0 to 0.121.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.117.0...v0.121.0)<br><br>Updates `stackitcloud/stackit` from 0.117.0 to 0.121.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.117.0...v0.121.0)<br><br>Updates `stackitcloud/stackit` from 0.117.0 to 0.121.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.117.0...v0.121.0)<br><br>Updates `stackitcloud/stackit` from 0.117.0 to 0.121.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.117.0...v0.121.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.121.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.121.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.121.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.121.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.121.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#142 -->

## `v1.1.4` (2026-10-26)

- :twisted_rightwards_arrows:**[PR #125](https://github.com/digitalservicebund/terraform-modules/pull/125)** - chore(deps): bump stackitcloud/stackit in /stackit-identity-federation
- chore(deps): bump stackitcloud/stackit in /stackit-identity-federation<br><br>Bumps [stackitcloud/stackit](https://github.com/stackitcloud/terraform-provider-stackit) in `/stackit-identity-federation` from 0.114.0 to 0.117.0.<br><br><br>Updates `stackitcloud/stackit` from 0.114.0 to 0.117.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.114.0...v0.117.0)<br><br>Updates `stackitcloud/stackit` from 0.114.0 to 0.117.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.114.0...v0.117.0)<br><br>Updates `stackitcloud/stackit` from 0.114.0 to 0.117.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.114.0...v0.117.0)<br><br>Updates `stackitcloud/stackit` from 0.114.0 to 0.117.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.114.0...v0.117.0)<br><br>Updates `stackitcloud/stackit` from 0.114.0 to 0.117.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.114.0...v0.117.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.117.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.117.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.117.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.117.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.117.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#125 -->

## `v1.1.3` (2026-10-01)

- :twisted_rightwards_arrows:**[PR #121](https://github.com/digitalservicebund/terraform-modules/pull/121)** - chore(deps): bump stackitcloud/stackit in /stackit-identity-federation
- chore(deps): bump stackitcloud/stackit in /stackit-identity-federation<br><br>Bumps [stackitcloud/stackit](https://github.com/stackitcloud/terraform-provider-stackit) in `/stackit-identity-federation` from 0.113.0 to 0.114.0.<br><br><br>Updates `stackitcloud/stackit` from 0.113.0 to 0.114.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.113.0...v0.114.0)<br><br>Updates `stackitcloud/stackit` from 0.113.0 to 0.114.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.113.0...v0.114.0)<br><br>Updates `stackitcloud/stackit` from 0.113.0 to 0.114.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.113.0...v0.114.0)<br><br>Updates `stackitcloud/stackit` from 0.113.0 to 0.114.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.113.0...v0.114.0)<br><br>Updates `stackitcloud/stackit` from 0.113.0 to 0.114.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.113.0...v0.114.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.114.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.114.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.114.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.114.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.114.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#121 -->

## `v1.1.2` (2026-08-25)

- :twisted_rightwards_arrows:**[PR #111](https://github.com/digitalservicebund/terraform-modules/pull/111)** - chore(deps): bump stackitcloud/stackit in /stackit-identity-federation
- chore(deps): bump stackitcloud/stackit in /stackit-identity-federation<br><br>Bumps [stackitcloud/stackit](https://github.com/stackitcloud/terraform-provider-stackit) in `/stackit-identity-federation` from 0.110.0 to 0.111.0.<br><br><br>Updates `stackitcloud/stackit` from 0.110.0 to 0.111.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.110.0...v0.111.0)<br><br>Updates `stackitcloud/stackit` from 0.110.0 to 0.111.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.110.0...v0.111.0)<br><br>Updates `stackitcloud/stackit` from 0.110.0 to 0.111.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.110.0...v0.111.0)<br><br>Updates `stackitcloud/stackit` from 0.110.0 to 0.111.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.110.0...v0.111.0)<br><br>Updates `stackitcloud/stackit` from 0.110.0 to 0.111.0<br>- [Release notes](https://github.com/stackitcloud/terraform-provider-stackit/releases)<br>- [Changelog](https://github.com/stackitcloud/terraform-provider-stackit/blob/main/RELEASE.md)<br>- [Commits](https://github.com/stackitcloud/terraform-provider-stackit/compare/v0.110.0...v0.111.0)<br><br>---<br>updated-dependencies:<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.111.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.111.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.111.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.111.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>- dependency-name: stackitcloud/stackit<br>  dependency-version: 0.111.0<br>  dependency-type: direct:production<br>  update-type: version-update:semver-minor<br>  dependency-group: terraform<br>...<br><br>Signed-off-by: dependabot[bot] <support@github.com>

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#111 -->

## `v1.1.1` (2026-08-24)

- :twisted_rightwards_arrows:**[PR #110](https://github.com/digitalservicebund/terraform-modules/pull/110)** - fix(stackit-identity-federation): implement support for custom roles at project, folder, and organization levels

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#110 -->

## `v1.1.0` (2026-08-21)

- :twisted_rightwards_arrows:**[PR #109](https://github.com/digitalservicebund/terraform-modules/pull/109)** - feat(permissions): introduce custom role creation for least privilege access PL-241
- feat(permissions): introduce custom role creation for least privilege access PL-241<br><br>Second attempt, because release action has not been triggered in #107

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#109 -->

## `v1.0.0` (2026-08-19)

- :twisted_rightwards_arrows:**[PR #104](https://github.com/digitalservicebund/terraform-modules/pull/104)** - chore(pipeline): Add automated release for terraform modules PL-65

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#104 -->