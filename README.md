# TikTok Pixel by Open Tracked

A Google Tag Manager web template for the TikTok Pixel. It is the [official TikTok template](https://github.com/tiktok/gtm-template-pixel) with automatic data added by [Open Tracked](https://opentracked.io). All of the official fields are still there.

## Set up

1. Install the TikTok Pixel base code on your site first, as with the official TikTok template.
2. Add a tag from this template and enter your **Pixel ID**.
3. Choose the event, or use `{{Event}}` to take it from your data layer. `purchase` is sent as `Purchase`.
4. In **Event ID** (under De-duplication) use the same variable your server event uses, so TikTok counts the event once.

## Fill data automatically from the data layer

This box is ticked by default. While it is on, the tag reads:

- products, value, currency and order ID from GA4, Universal Analytics, Open Tracked, Stape and other common data layer formats,
- name, email, phone and address from many common spellings (a full name is split into first and last name).

It also adds `event_time` and saves the TikTok click ID from the page address in the `ttclid` cookie.

A value you type in the tag replaces the automatic one, so each parameter is sent once. An external ID is always sent: yours if you give one, otherwise one kept in the `external_id` cookie for a year.

Customer details are sent to TikTok and nowhere else. Use the tag only where you have the consent your visitors' laws require.

## Support

support.openserver@gmail.com

## License

Apache License 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
