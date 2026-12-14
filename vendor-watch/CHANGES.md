# Vendor-change candidates — human review required

No production commands are auto-replaced. Review the changed vendor release/advisory and amend the correct runbooks in this PR.

## Terraform CLI releases

- Result: First baseline: review before accepting
- Previous observed: `none`
- New observed: `v1.17.3`
- Vendor document: https://github.com/hashicorp/terraform/releases/tag/v1.17.3
- Upstream release-note lines mentioning CLI/security/breaking changes (unverified candidates):
- Action: inspect breaking changes, deprecations, flags, authentication, support matrix, examples; amend runbooks and re-generate offline catalog; obtain review.

## Terraform AWS provider releases

- Result: First baseline: review before accepting
- Previous observed: `none`
- New observed: `v6.75.0`
- Vendor document: https://github.com/hashicorp/terraform-provider-aws/releases/tag/v6.75.0
- Upstream release-note lines mentioning CLI/security/breaking changes (unverified candidates):
- BREAKING CHANGES:
- data-source/aws_efs_file_system: List tags with `ListTagsForResource` instead of the deprecated `DescribeTags` API. Requires the `elasticfilesystem:ListTagsForResource` IAM permission ([#49938](https://github.com/hashicorp/terraform-provide
- resource/aws_efs_file_system: List tags with `ListTagsForResource` instead of the deprecated `DescribeTags` API. Requires the `elasticfilesystem:ListTagsForResource` IAM permission ([#49938](https://github.com/hashicorp/terraform-provider-a
- data-source/aws_efs_access_point: Fix `DescribeTags ... ValidationException: 1 validation error detected: Value '...' at 'fileSystemId' failed to satisfy constraint: Member must satisfy regular expression pattern: ...` errors by listing tag
- resource/aws_efs_access_point: Fix `DescribeTags ... ValidationException: 1 validation error detected: Value '...' at 'fileSystemId' failed to satisfy constraint: Member must satisfy regular expression pattern: ...` errors by listing tags w
- Action: inspect breaking changes, deprecations, flags, authentication, support matrix, examples; amend runbooks and re-generate offline catalog; obtain review.

## Terraform AzureRM provider releases

- Result: First baseline: review before accepting
- Previous observed: `none`
- New observed: `v5.16.0`
- Vendor document: https://github.com/hashicorp/terraform-provider-azurerm/releases/tag/v5.16.0
- Upstream release-note lines mentioning CLI/security/breaking changes (unverified candidates):
- Action: inspect breaking changes, deprecations, flags, authentication, support matrix, examples; amend runbooks and re-generate offline catalog; obtain review.

## Terraform Google provider releases

- Result: First baseline: review before accepting
- Previous observed: `none`
- New observed: `v8.12.0`
- Vendor document: https://github.com/hashicorp/terraform-provider-google/releases/tag/v8.12.0
- Upstream release-note lines mentioning CLI/security/breaking changes (unverified candidates):
- Action: inspect breaking changes, deprecations, flags, authentication, support matrix, examples; amend runbooks and re-generate offline catalog; obtain review.

