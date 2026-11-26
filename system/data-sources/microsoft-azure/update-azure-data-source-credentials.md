# Update Azure data source credentials

Microsoft Azure data sources in FinOps for Cloud authenticate using a Microsoft Entra app registration and a client secret.

Client secrets have expiration dates and may need to be rotated according to your organization's security policies. When you create a new client secret in Microsoft Entra ID, you must update the corresponding FinOps for Cloud data source to use the new secret.

If the data source continues to use an expired or deleted secret, FinOps for Cloud can no longer authenticate with Azure, and data collection stops.

{% hint style="warning" %}
SoftwareOne recommends updating credentials before the current secret expires to avoid interruptions in data collection.
{% endhint %}

### Prerequisites

Before updating the data source credentials, ensure that:

* You have the **Organization Manager** role in FinOps for Cloud. For details, see [User management](../../user-management/).
* You have created a new client secret in Microsoft Entra ID. For details, see [Add and manage application credentials in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity-platform/how-to-add-credentials?tabs=certificate).
* You have copied the new client secret **Value**. This secret value is only displayed once.

### Update the client secret

To update the client secret used by an Azure data source:

1. Navigate to the **Data Sources** page.
2. Select the Azure data source you want to update.
3. On the data source details page, select **Update Credentials**.
4. Enter the new client **secret value**.&#x20;
5. Save the changes. The data source starts using the updated credentials immediately.

{% hint style="info" %}
When you update credentials, the data source is not recreated. Additionally, historical cost and usage data is preserved, and existing resource assignments, recommendations, and reports remain unchanged.
{% endhint %}

### Verify the update

To confirm the credentials are updated successfully in FinOps for Cloud:

1. Open the data source details page.
2. Confirm that the data source status is **Healthy**.
3. Verify that imports are completing successfully.
4. Check that recent cost and usage information appears as expected.

Newly collected data may take some time to appear, depending on the cloud provider's billing data availability.&#x20;

If authentication errors persist, verify that:

* You entered the client secret **Value**, not the Secret ID.&#x20;
* You updated the correct App Registration.
* The new client secret is still active in Microsoft Entra ID.
* The app registration has the required permissions.

If no new data appears, check the Azure App Registration permissions and verify whether the previous secret expired before the new credentials were added. If the issue persists, [contact support](../../../help-and-support/contact-support.md). &#x20;
