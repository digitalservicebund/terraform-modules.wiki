# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "stackit_identity_federation" {
  source = "git::https://github.com/digitalservicebund/terraform-modules.git?ref=stackit-identity-federation/v1.0.0"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >1.10.0 |
| <a name="requirement_stackit"></a> [stackit](#requirement\_stackit) | >=0.101.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_stackit"></a> [stackit](#provider\_stackit) | 0.110.0 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [stackit_authorization_project_role_assignment.this](https://registry.terraform.io/providers/stackitcloud/stackit/latest/docs/resources/authorization_project_role_assignment) | resource |
| [stackit_service_account.this](https://registry.terraform.io/providers/stackitcloud/stackit/latest/docs/resources/service_account) | resource |
| [stackit_service_account_federated_identity_provider.github_actions](https://registry.terraform.io/providers/stackitcloud/stackit/latest/docs/resources/service_account_federated_identity_provider) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_additional_assertions"></a> [additional\_assertions](#input\_additional\_assertions) | Additional assertions that are appended (combined with AND) to the "aud" and "sub" assertions of every federated identity provider, e.g. to further restrict access by "repository\_owner" or "workflow\_ref". | <pre>list(object({<br/>    item     = string<br/>    operator = string<br/>    value    = string<br/>  }))</pre> | `[]` | no |
| <a name="input_federation_name_prefix"></a> [federation\_name\_prefix](#input\_federation\_name\_prefix) | Prefix used to build the name of the federated identity providers created for each entry in github\_subjects. | `string` | `"github-actions"` | no |
| <a name="input_github_repository"></a> [github\_repository](#input\_github\_repository) | The GitHub repository the service account should be usable from, in the form "org/repo", e.g. "digitalservicebund/terraform-modules". Also accepts the immutable subject format "org@org-id/repo@repo-id" used by repositories created after July 15, 2026 (or opted in to immutable subject claims), e.g. "digitalservicebund@123456/terraform-modules@456789". An optional leading "repo:" prefix is also accepted and won't be duplicated. | `string` | n/a | yes |
| <a name="input_github_subjects"></a> [github\_subjects](#input\_github\_subjects) | List of GitHub Actions OIDC token subject claim suffixes that are allowed to use the service account. Supported formats: "ref:refs/heads/<branch>", "ref:refs/tags/<tag>", "environment:<environment>" and "pull\_request". A separate, narrowly scoped federated identity provider is created for each entry. | `list(string)` | <pre>[<br/>  "ref:refs/heads/main"<br/>]</pre> | no |
| <a name="input_issuer"></a> [issuer](#input\_issuer) | The OIDC issuer URL of the identity provider. Defaults to GitHub's public OIDC issuer, override for GitHub Enterprise Server. | `string` | `"https://token.actions.githubusercontent.com"` | no |
| <a name="input_name"></a> [name](#input\_name) | Name of the service account | `string` | n/a | yes |
| <a name="input_project_id"></a> [project\_id](#input\_project\_id) | ID of the STACKIT project that the service account is created in | `string` | n/a | yes |
| <a name="input_resource_id"></a> [resource\_id](#input\_resource\_id) | The resource (project, folder or organization) ID the roles are assigned on. Defaults to var.project\_id. | `string` | `null` | no |
| <a name="input_roles"></a> [roles](#input\_roles) | Roles to assign to the service account, e.g. ["editor"]. Custom roles are supported as well. Available roles (including custom ones) for a resource can be queried using stackit-cli: `stackit curl https://authorization.api.stackit.cloud/v2/<resourceType>/<resourceId>/roles`, e.g. `stackit curl https://authorization.api.stackit.cloud/v2/project/<project_id>/roles`. | `list(string)` | n/a | yes |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_service_account_email"></a> [service\_account\_email](#output\_service\_account\_email) | Email of the created service account |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2026-08-19)

- :twisted_rightwards_arrows:**[PR #104](https://github.com/digitalservicebund/terraform-modules/pull/104)** - chore(pipeline): Add automated release for terraform modules PL-65

<!-- techpivot/terraform-module-releaser:release-pr:1:digitalservicebund/terraform-modules#104 -->