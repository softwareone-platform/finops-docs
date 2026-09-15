---
description: >-
  The final step in configuring your AWS account for FinOps for Cloud is to add
  the AWS data source.
---

# Add your AWS account to FinOps for Cloud

### Adding a management or standalone AWS account

The steps to add a management account or a standalone account are similar.

* If you are adding a management account, choose the **Management** account type.
* If you are adding a standalone account or a member account without a management account, choose the **Standalone** account type.

When you add a management or standalone account, you must enter the details of the role to assume (or IAM user and access key) and the details of the billing export.

{% hint style="info" %}
When setting up AWS data sources using an **Assumed Role**, providing an **External ID** is optional. If you decide to use this field, you must include the generated value in the  `Condition` block of your AWS IAM role trust policy using `sts:ExternalId`. For information on how to create a new IAM role, see [Create a new IAM role](configure-aws-access.md#create-a-new-iam-role).
{% endhint %}

<div data-with-frame="true"><figure><img src="../../../.gitbook/assets/image (4).png" alt="" width="563"><figcaption><p>Adding a management account to FinOps for Cloud using an assumed role</p></figcaption></figure></div>

### Adding a member AWS account

The steps to add a member account that already has its management account added to FinOps for Cloud are simpler.

<figure><img src="../../../.gitbook/assets/image (1).png" alt=""><figcaption><p>Adding a member account to FinOps for Cloud using an assumed role</p></figcaption></figure>
