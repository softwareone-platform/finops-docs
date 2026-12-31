# Create tagging policy

Organization Managers create new tagging policies using the **Add** option on the **Tagging policies** page.&#x20;

Multiple policies can be created; for example, one policy can apply to all resources, while another can target specific resource types.

After you enter the policy details and set the filters, you can save the policy to start monitoring. This ensures that the policy is applied to the appropriate resources, helping to maintain compliance with the organization's tagging standards.

### Create a new tagging policy

To create a new tagging policy:

1. Go to **Tagging policies**.
2. Select **Add**.&#x20;
3. On the **Create tagging policy** page, enter a policy name and select the date and time when the policy must start.

<div data-with-frame="true"><figure><img src="../../.gitbook/assets/create_tagging_policies.png" alt=""><figcaption><p>Create a new tagging policy.</p></figcaption></figure></div>

4. Choose whether the policy requires certain tags, prohibits certain tags, or defines a correlation between tags.
5. Enter the values in the additional fields according to your selected tagging rule.
   * If you selected the **Required tag** option, specify tags that must be present.
   * If you selected the **Prohibited tag** option, specify tags that must not be present.
   * If you selected the **Tags correlation** option, specify the primary and correlated tags.
6. (Optional) Use filters to apply additional tagging rules.
7. Select **Save** to finish creating the policy.&#x20;

When the policy is created, FinOps for Cloud sends an email to the Organization Manager each time the policy is violated.&#x20;
