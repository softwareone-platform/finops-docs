# Reimport billing

The **Billing Reimport** option is available on the details page of a data source in FinOps for Cloud.&#x20;

This feature allows you to manually reimport your billing data starting from a specific date into FinOps for Cloud. You can manually reimport data if:

* Your billing data has not been imported as expected.
* You have made configuration or permission-related changes that require reimporting data to reflect those updates.
* You need historical billing data from months that were not previously imported.&#x20;

### Perform a billing reimport

{% hint style="warning" %}
Before performing a billing reimport, note the following points:

* Importing billing data from the specified date overwrites the existing billing records. This can cause discrepancies or interruptions in current billing data.
* The reimport process is irreversible. Once the process has been initiated, it cannot be stopped. Additionally, the process could take some time to complete, depending on the amount of data.
* The new billing data will be imported during the next billing import report processing.
{% endhint %}

To manually trigger a billing data reimport:

1. Go to **Data sources**.&#x20;
2. Select a data source.&#x20;
3. On the data source details page, select **Billing reimport**.
4. Choose the start date from which you want historical data imported, then select **Set**.
5. Select **Schedule import** to start the reimport process.

<div data-with-frame="true"><figure><img src="../../../.gitbook/assets/aws_billing_reimport.png" alt=""><figcaption><p>Schedule import option.</p></figcaption></figure></div>
