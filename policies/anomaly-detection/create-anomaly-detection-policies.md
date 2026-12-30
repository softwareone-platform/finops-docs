# Create anomaly detection policies

Organization Managers can create new anomaly detection policies by defining the policy name and description, and the parameters under which anomalies will be identified.&#x20;

FinOps for Cloud supports two types of anomaly detection policies, including **Resource count** and **Expense**. To learn about these policy types, see [Anomaly Detection](./).

### Creating a new anomaly detection policy

To create a new anomaly detection policy:

1. Go to **Anomaly detection.**
2. Select **Add**. The **Create anomaly detection policy** page opens.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/create_anomaly_detection.png" alt=""><figcaption><p>The Create anomaly detection policy page in FinOps for Cloud.</p></figcaption></figure></div>

3. Enter a descriptive name for the policy and select the policy type:
   1. Select **Resource count** if you want the daily resource count to not exceed the average amount over the last evaluation period, according to the threshold percentage.
   2. Select **Expense** if you want FinOps for Cloud to detect when daily expenses exceed the average sum for the last evaluation period above the threshold percentage.
4. Enter the evaluation period in days and define the threshold percentage.
5. (Optional) Select any filters to be used to trigger policy alerts. You can apply multiple filters. If applicable, select **Show more** to view all filter options.
6. Select **Save** to finish creating the new policy.

Once the policy is created, FinOps for Cloud sends an email notification to the Organization Manager each time an anomaly is detected.
