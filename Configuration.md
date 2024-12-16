Accessing the Settings:

Go to WooCommerce > Settings.
Click on the MailWizz tab at the top.
You will see the following fields:
MailWizz API Key: Your unique API Key for MailWizz.
MailWizz API Endpoint: The REST API endpoint URL for adding subscribers, typically https://yourmailwizz.com/api/v1/lists/{unique-list-id}/subscribers.
Debug Mode: Enable this to log actions and API responses to your WordPress error log.
Check newsletter subscription checkbox by default: If enabled, the checkout subscription box will be pre-checked.
Obtaining Your MailWizz API Credentials:

Log into your MailWizz dashboard.
Navigate to API Keys.
Generate or copy your existing API Key.
Identify the endpoint URL for adding subscribers to a specific list. This typically follows the pattern:
bash
`https://{your-mailwizz-installation}/api/v1/lists/{list-unique-id}/subscribers`

Saving Your Settings:

After entering your API Key, Endpoint, and desired preferences, click Save Changes at the bottom of the MailWizz settings page.
The plugin will now use these settings during the checkout process.