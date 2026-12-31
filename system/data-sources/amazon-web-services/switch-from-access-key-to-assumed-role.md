# Switch from access key to assumed role

This topic describes how to switch your existing AWS accounts using an access key to use an assumed role.&#x20;

Using an assumed role is the recommended method to connect your AWS account to FinOps for Cloud. For more information about the differences between access keys and assumed roles, see [Amazon Web Services](./).

### Switch from using an access key to an assumed role

{% hint style="info" %}
Switching from an access key to an assumed role is permanent. After you make this change, you can’t switch back to using an access key for this data source.

* If you want to use an access key again, you must delete the data source and recreate it with access key credentials. This will delete all existing data for this data source and require a full reimport of the resource and billing data.
* If you are changing an AWS Organizations management account, this will also affect the billing data of any member account data sources linked to that management account.
{% endhint %}

To switch from using an access key to an assumed role:

{% stepper %}
{% step %}
**Create a new IAM role**

If you are currently using access keys, you may not have configured an IAM role with a trust policy. To do this, follow the instructions in [Create a new IAM role](configure-aws-access.md#create-a-new-iam-role).&#x20;
{% endstep %}

{% step %}
**Update your AWS data source in FinOps for Cloud**

To update your data source:

1. Go to **Data sources** in FinOps for Cloud.
2. Select the AWS data source you want to change to an assumed role.
3. Select **Update credentials**.
4. Under **Authentication**, toggle the authentication type to **Assumed role**.
5. In **Assumed Role Name**, enter a name for your assumed role.
6. Select **Save**.
{% endstep %}
{% endstepper %}

After switching from an access key to an assumed role, billing imports and resource discovery for the relevant account will continue without interruption.
