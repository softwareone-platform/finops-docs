# Configure AWS access

Configuring access to your AWS account for FinOps for Cloud requires creating two policies for billing imports and resource discovery, plus a trusted role (recommended) or IAM user.

## AWS IAM Policies

FinOps for Cloud requires two policies, depending on the type of account being onboarded:

* **Billing import access policy** – This policy allows FinOps for Cloud to read cost and usage data from the configured S3 bucket. This policy is only required when you are onboarding an account that contains a cost and usage report.
* **Resource discovery access policy** – This policy allows FinOps for Cloud to discover new and changed resources in your AWS account more often than AWS updates the cost and usage reports. This allows FinOps for Cloud to show information about your spend that is more up-to-date than what is contained in the cost and usage report.

{% hint style="info" %}
Any service control policies configured in your organization may prevent FinOps for Cloud from importing your data. For more information, see [Service Control Policies](configure-aws-access.md#service-control-policies).
{% endhint %}

### Create a policy for billing imports

The billing import access policy is only required for accounts with cost and usage reports configured for FinOps for Cloud.

A suggested name for the policy is `FinOpsForCloudBillingImport`.

{% hint style="warning" %}
In the following policy, replace `<bucket_name>` with a valid name of your S3 bucket.
{% endhint %}

{% code lineNumbers="true" %}
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "FinOpsForCloudGetBillingFiles",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::<bucket_name>/*"
    },
    {
      "Sid": "FinOpsForCloudReadBillingBucket",
      "Effect": "Allow",
      "Action": [
        "s3:GetBucketLocation",
        "s3:ListBucket"
      ],
      "Resource": "arn:aws:s3:::<bucket_name>"
    }
  ]
}
```
{% endcode %}

### Create a policy for resource discovery

The resource discovery access policy is required for all accounts.

A suggested name for the policy is `FinOpsForCloudResourceDiscovery`.

{% code lineNumbers="true" %}
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "FinOpsforCloudGetResources",
            "Effect": "Allow",
            "Action": [
                "bcm-data-exports:GetExport",
                "bcm-data-exports:ListExports",
                "cloudwatch:GetMetricStatistics",
                "cur:DescribeReportDefinitions",
                "ec2:Describe*",
                "elasticloadbalancing:Describe*",
                "iam:GetAccessKeyLastUsed",
                "iam:GetLoginProfile",
                "iam:ListAccessKeys",
                "iam:ListUsers",
                "s3:GetAnalyticsConfiguration",
                "s3:GetBucketAcl",
                "s3:GetBucketLocation",
                "s3:GetBucketPolicy",
                "s3:GetBucketPolicyStatus",
                "s3:GetBucketPublicAccessBlock",
                "s3:GetBucketTagging",
                "s3:GetIntelligentTieringConfiguration",
                "s3:GetLifecycleConfiguration",
                "s3:GetMetricsConfiguration",
                "s3:GetObject",
                "s3:ListAllMyBuckets",
                "s3:ListBucket"
            ],
            "Resource": "*"
        }
    ]
}
```
{% endcode %}

## AWS IAM assumed role

FinOps for Cloud uses AWS AssumeRole to access your billing and resource data. You don't need to share your AWS access keys.

You create an IAM Role in your AWS account and configure a Trust Policy that allows FinOps for Cloud to assume the role.&#x20;

### Required information

To create the IAM role, you need the following values:

<table><thead><tr><th width="260.8890380859375">Value</th><th width="447.3333740234375">Description</th></tr></thead><tbody><tr><td>AWS Account ID </td><td>The ID of the AWS account you want to connect to FinOps for Cloud. For example, <code>123456789012</code>. For details on where to find this ID, see <a href="https://docs.aws.amazon.com/IAM/latest/UserGuide/console-account-id.html">Viewing your AWS account ID</a>.</td></tr><tr><td>FinOps for Cloud service user</td><td>This value is already included in the trust policy example under <a href="configure-aws-access.md#create-a-new-iam-role">Create a new IAM role</a>. Do not change it.</td></tr><tr><td>External ID</td><td>An additional security value used to validate the AssumeRole request. Providing this value is optional but recommended. If you don't use one, remove the <code>Condition</code> block from the trust policy.</td></tr></tbody></table>

{% hint style="info" %}
* Your AWS Account ID and the SoftwareOne AWS Account ID serve different purposes. Do not use your own AWS Account ID in place of the SoftwareOne AWS Account ID in the Trust Policy.
* When using the External ID, use exactly the same value in the AWS Trust Policy and in FinOps for Cloud. If the values don't match, AWS rejects the AssumeRole request.
{% endhint %}

### Create a new IAM role

To create a new IAM role for FinOps for Cloud, see [Create a role using custom trust policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create_for-custom.html) in the AWS IAM User Guide.

When creating the IAM role:

1. For **Trusted entity type**, select **Custom trust policy**.
2. Under **Custom trust policy**, copy and paste the following policy:

{% code lineNumbers="true" %}
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::654035049067:user/ffc-service-user"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {
          "sts:ExternalId": "<EXTERNAL_ID>"
        }
      }
    }
  ]
}
```
{% endcode %}

3. Replace `<EXTERNAL_ID>` with your External ID used during onboarding. Ensure that it matches the value configured in FinOps for Cloud.

{% hint style="warning" %}
Don't change the `Principal` value. It's the SoftwareOne service user that FinOps for Cloud uses to access your role.
{% endhint %}

4. Select **Next**.
5. Under **Permissions policies**, select the following policies:
   1. `FinOpsForCloudResourceDiscovery` (always required)
   2. `FinOpsForCloudBillingImport` (required only for management or standalone accounts with cost and usage reports buckets)
6. Under **Set permissions boundary,** select **Create role without a permissions boundary**. Then, select **Next**.
7. Under **Role name**, enter `FinOpsForCloudAccessRole`.&#x20;
8. Enter your own optional description and add any tags you require.
9. Select **Create role**.

If FinOps for Cloud cannot assume the AWS IAM role, check the following common configuration issues:

| Issue                                       | Fix                                                                                                                                                                                                              |
| ------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Incorrect `Principal` in the Trust Policy   | Make sure the `Principal` element contains the FinOps for Cloud service user, `arn:aws:iam::654035049067:user/ffc-service-user`, exactly as shown in the example. Don't replace it with your own AWS account ID. |
| External ID mismatch                        | Ensure the External ID in the trust policy matches the value configured in FinOps for Cloud.                                                                                                                     |
| Incorrect IAM role name                     | Verify that the role name configured in FinOps for Cloud matches the role created in AWS.                                                                                                                        |
| IAM role created in a different AWS account | Ensure the role was created in the AWS account you want to connect.                                                                                                                                              |

## AWS IAM user and access key

### Create a new IAM user

To create a new IAM user for FinOps for Cloud, see [Create an IAM user in your AWS account](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_create.html) in the AWS IAM User Guide.

When creating the user, use the following settings:

1. For **User name**, enter `FinOpsForCloudUser`.
2. In **Provide user access to the AWS Management Console**, select **No**.
3. Under **Set permissions**, select **Attach policies directly**.
   1. `FinOpsForCloudResourceDiscovery` (always required)
   2. `FinOpsForCloudBillingImport` (required only for accounts with cost and usage reports buckets)

### Create an access key for FinOps for Cloud

To create an access key for FinOps for Cloud, see [Create an access key for an IAM user](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-keys-admin-managed.html#admin-create-access-key) in the AWS IAM User Guide.

When creating the access key, choose **Third-party service** as your use case.

{% hint style="warning" %}
Be sure to store your access key and secret access key securely. This is your only chance to view or download the newly created access key, as it cannot be recovered later.
{% endhint %}

## Service Control Policies

When onboarding an AWS data source, FinOps for Clou**d** requires access to cost, usage, and resource data. This access is granted by attaching an IAM policy with the required permissions (Actions) to the IAM identity used by the assumed role.

In environments governed by AWS Service Control Policies (SCPs), it's important to understand how permission evaluation works:

* SCPs apply at the organisation level and define the maximum allowed permissions.
* Explicit Deny statements in an SCP always override IAM permissions, regardless of what is granted in the attached IAM policy.
* SCPs may restrict access based on conditions such as AWS Region or calling identity.

If an SCP denies any of the actions required for resource discovery, FinOps for Cloud cannot retrieve cost, usage, or resource information. This will result in incomplete or failed data ingestion.

### What you need to verify

To ensure successful onboarding and ongoing data collection:

* Confirm that the IAM identity used for the assumed role is not restricted by SCP Deny rules for any required actions.
* Review SCP conditions (such as region restrictions or principal constraints) that may unintentionally block access.
* Ensure that all required actions defined in the Resource Discovery IAM policy are effectively allowed after SCP evaluation.

If any required action is denied by an SCP, resource discovery fails, and FinOps for Cloud cannot function as expected.
