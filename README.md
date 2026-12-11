# BillyPix Web Configuration Tag 

This is the repository for the BillyPix Web Configuration Tag that needs to run before any event can be send with the [Billy Grace - Web Event Tag](https://github.com/Billy-Grace/billypix-web-event-tag).



## Consent (Google Consent Mode)

Tick **Use Google Consent Mode** to let the tag read the visitor's consent choice from Google Consent Mode (set by the site's cookie banner / CMP) and pass it on to the pixel:

- Before `init`, the tag sends `BillyPix('consent', 'default', {...})` with the current state of `analytics_storage`, `ad_storage`, `ad_user_data` and `ad_personalization`.
- When the visitor changes their choice later on the page, the tag sends `BillyPix('consent', 'update', {...})`.
- If `analytics_storage` is declined, the pixel still sends events, but without a user ID and without creating the user ID cookie.

When using this option, leave **Advanced Settings > Consent Settings > Additional Consent Checks** on **Not set**, otherwise the tag never runs for visitors that declined.

Only enable it when Consent Mode is set up in the container: Google Tag Manager reports a consent type that was never set as granted.

The checkbox is off by default, so existing tags keep working exactly as before.

## Open Source

The BillyPix Web Configuration Tag is developed and maintained by [Billy Grace](https://www.billygrace.com) under the Apache 2.0 license.