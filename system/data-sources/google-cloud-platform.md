# Google Cloud Platform

This topic describes how to connect your Google Cloud Platform (GCP) account to SoftwareOne's FinOps for Cloud.&#x20;

When connecting your account, you must provide billing data details, such as the dataset name and table.

### Enable billing export <a href="#enable-billing-export" id="enable-billing-export"></a>

To enable billing data export, see [Set up Cloud Billing data export to BigQuery](https://cloud.google.com/billing/docs/how-to/export-data-bigquery-setup) in the Google Cloud documentation.

After billing data export is enabled, a new table is displayed in your BigQuery project. Note the names of the dataset and table, as you need them when connecting your cloud account to FinOps for Cloud.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/gcp_billingdata_export.png" alt=""><figcaption><p>Billing data export showing the dataset and table names.</p></figcaption></figure></div>

### Create a role for FinOps for Cloud <a href="#prepare-a-role-for-optscale" id="prepare-a-role-for-optscale"></a>

FinOps for Cloud requires read-only access to your Google Cloud environment. The role grants permissions to read billing and resource data only.

You can create the role using the Google Cloud CLI or the Google Cloud Console.

#### Required permissions

The role requires the following permissions:

{% code overflow="wrap" %}
```
bigquery.jobs.create
bigquery.tables.getData
compute.addresses.list
compute.disks.list
compute.firewalls.list
compute.globalAddresses.list
compute.images.list
compute.instances.list
compute.machineTypes.get
compute.machineTypes.list
compute.networks.list
compute.regions.list
compute.snapshots.list
compute.zones.list
iam.serviceAccounts.list
monitoring.timeSeries.list
storage.buckets.get
storage.buckets.getIamPolicy
storage.buckets.list
```
{% endcode %}

#### Google Cloud CLI

To create the role using <a href="https://cloud.google.com/sdk/gcloud" target="_blank">Google Cloud CLI</a>, run the following command.&#x20;

Before running the command, replace `<YOUR_PROJECT_ID>` with your own Google Cloud project ID.

{% code overflow="wrap" %}
```
gcloud iam roles update optscale_connection_role \
  --project=<YOUR_PROJECT_ID> \
  --permissions=bigquery.jobs.create,bigquery.tables.getData,compute.addresses.list,compute.disks.list,compute.firewalls.list,compute.globalAddresses.list,compute.images.list,compute.instances.list,compute.machineTypes.get,compute.machineTypes.list,compute.networks.list,compute.regions.list,compute.snapshots.list,compute.zones.list,iam.serviceAccounts.list,monitoring.timeSeries.list,storage.buckets.get,storage.buckets.getIamPolicy,storage.buckets.list
```
{% endcode %}

#### Google Cloud Console

To create the role using Google Cloud Console:

1. Sign in to the <a href="https://console.cloud.google.com/welcome" target="_blank">Google Cloud Console</a>.
2. In the Search bar, enter **Roles**, and open the <a href="https://console.cloud.google.com/iam-admin/roles" target="_blank">Roles page</a>.
3. Select **Create Role**.
4. Provide the role title and description.
5. Select **Add permissions** and add the permissions listed under [Required permissions](google-cloud-platform.md#required-permissions).
6. Select **Add**, then select **Create**.

### Update an existing role <a href="#create-service-account" id="create-service-account"></a>

If you have already connected your Google Cloud account to FinOps for Cloud, you don't need to create a new role. Instead, you can update your existing role.

#### Google Cloud CLI

To update the existing role, run the following command.

Before running the command, replace `<YOUR_PROJECT_ID>` with your own Google Cloud project ID.

{% code overflow="wrap" %}
```
gcloud iam roles update optscale_connection_role \
  --project=<YOUR_PROJECT_ID> \
  --permissions=bigquery.jobs.create,bigquery.tables.getData,compute.addresses.list,compute.disks.list,compute.firewalls.list,compute.globalAddresses.list,compute.images.list,compute.instances.list,compute.machineTypes.get,compute.machineTypes.list,compute.networks.list,compute.regions.list,compute.snapshots.list,compute.zones.list,iam.serviceAccounts.list,monitoring.timeSeries.list,storage.buckets.get,storage.buckets.getIamPolicy,storage.buckets.list
```
{% endcode %}

### Create a service account <a href="#create-service-account" id="create-service-account"></a>

To learn about service accounts, see [Service accounts](https://cloud.google.com/iam/docs/service-accounts) in the Google Cloud documentation.

To create a service account:

1. In your GCP console, select [Service Accounts](https://console.cloud.google.com/iam-admin/serviceaccounts), then select **Create Service Account**.
2. Enter a service account name and optionally enter a description.
3. Select **Create and continue**.
4. Select the [role you created](google-cloud-platform.md#prepare-a-role-for-optscale), then select **Continue**.
5. Select **Done**.

### Generate an API key for your service account <a href="#generate-api-key-for-your-service-account" id="generate-api-key-for-your-service-account"></a>

To generate an API key for your service account:

1. Find your service account in the service accounts list.
2. Select the account name to open the account details page.
3. Go to the **Keys** tab.
4. Select **Add key** > **Create new key**.

The service account API key will be downloaded as a JSON file. Use this file when connecting your cloud account to FinOps.

### Connect the data source in FinOps for Cloud <a href="#connect-data-source-in-optscale" id="connect-data-source-in-optscale"></a>

Use the newly downloaded service account credentials JSON file with the billing dataset details to connect your GCP cloud account to FinOps for Cloud. Select **Connect** to complete the setup.
