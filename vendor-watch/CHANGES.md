# Vendor-change candidates — human review required

No production commands are auto-replaced. Review the changed vendor release/advisory and amend the correct runbooks in this PR.

## Terraform CLI releases

- Result: First baseline: review before accepting
- Previous observed: `none`
- New observed: `v1.17.2`
- Vendor document: https://github.com/hashicorp/terraform/releases/tag/v1.17.2
- Upstream release-note lines mentioning CLI/security/breaking changes (unverified candidates):
- Action: inspect breaking changes, deprecations, flags, authentication, support matrix, examples; amend runbooks and re-generate offline catalog; obtain review.

## Terraform AWS provider releases

- Result: First baseline: review before accepting
- Previous observed: `none`
- New observed: `v6.74.0`
- Vendor document: https://github.com/hashicorp/terraform-provider-aws/releases/tag/v6.74.0
- Upstream release-note lines mentioning CLI/security/breaking changes (unverified candidates):
- resource/aws_networksecuritymanager_scope: Retry creation while the account is being onboarded to Network Security Manager ([#51209](https://github.com/hashicorp/terraform-provider-aws/issues/51209))
- resource/aws_route53domains_delegation_signer_record: Fix resources created before v6.70.0 being removed from state on refresh ([#50944](https://github.com/hashicorp/terraform-provider-aws/issues/50944))
- Action: inspect breaking changes, deprecations, flags, authentication, support matrix, examples; amend runbooks and re-generate offline catalog; obtain review.

## Terraform AzureRM provider releases

- Result: First baseline: review before accepting
- Previous observed: `none`
- New observed: `v5.15.0`
- Vendor document: https://github.com/hashicorp/terraform-provider-azurerm/releases/tag/v5.15.0
- Upstream release-note lines mentioning CLI/security/breaking changes (unverified candidates):
- Action: inspect breaking changes, deprecations, flags, authentication, support matrix, examples; amend runbooks and re-generate offline catalog; obtain review.

## Terraform Google provider releases

- Result: First baseline: review before accepting
- Previous observed: `none`
- New observed: `v8.12.0`
- Vendor document: https://github.com/hashicorp/terraform-provider-google/releases/tag/v8.12.0
- Upstream release-note lines mentioning CLI/security/breaking changes (unverified candidates):
- Action: inspect breaking changes, deprecations, flags, authentication, support matrix, examples; amend runbooks and re-generate offline catalog; obtain review.

