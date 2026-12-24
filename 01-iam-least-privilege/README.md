# Project 01 – AWS IAM Least Privilege

## Objective
Implement and validate the Principle of Least Privilege using AWS IAM identity policies and permissions boundaries.

## Environment
- Cloud Provider: AWS
- Service: AWS IAM
- Storage: Amazon S3
- Region: us-east-2
- IAM User: `iam-lab-analyst`
- Identity Policy: `IAMLabAnalystPolicy`
- Permissions Boundary: `IAMLabPermissionsBoundary`

## Security Implementation

The IAM user was granted read-only access to a specific S3 bucket.

Allowed actions:
- `s3:ListBucket`
- `s3:GetObject`

The permissions boundary restricts the maximum permissions available to the user.

## Validation Results

| IAM Action | Expected Result | Actual Result |
|---|---|---|
| s3:ListBucket | Allow | Allow |
| s3:GetObject | Allow | Allow |
| s3:PutObject | Deny | Deny |
| s3:DeleteObject | Deny | Deny |

## Security Findings

1. The user can list the contents of the designated S3 bucket.
2. The user can download objects.
3. Upload attempts are rejected.
4. Delete attempts are rejected.
5. The permissions boundary prevents actions outside its allowed permissions.

## Conclusion

The implementation successfully demonstrates AWS IAM Least Privilege.

The user can access only the resources and operations required for the lab, while unauthorized write and delete operations are denied.

## Skills Demonstrated

- AWS IAM policy analysis
- JSON policy interpretation
- Permissions boundaries
- Amazon S3 access control
- AWS CLI validation
- AccessDenied troubleshooting
- Least Privilege implementation
