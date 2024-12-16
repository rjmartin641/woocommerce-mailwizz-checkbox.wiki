**Common Issues and Solutions:**

**Checkbox Not Appearing:**

Ensure WooCommerce is active and that your theme’s checkout template is standard.
Check for conflicts with other plugins that modify the checkout page.

**Subscribers Not Added to MailWizz:**

Verify your API Key and Endpoint in WooCommerce > Settings > MailWizz.
Check your PHP error logs if Debug Mode is enabled.
Make sure the MailWizz API credentials have the correct permissions to add subscribers.

**No Debug Logs:**

Ensure mailwizz_debug_mode is enabled.
Check your site’s wp-content/debug.log or hosting error logs.

**Pre-Check Not Working:**

Make sure the “Check newsletter subscription checkbox by default” option is enabled and saved.
Confirm by running wp option get mailwizz_newsletter_checkbox_default_checked in WP-CLI. It should return “yes”.