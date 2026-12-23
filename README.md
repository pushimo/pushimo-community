<h1 align="center">Pushimo Community for Push Notifications</h1>

<p align="center">
<a href="https://pushimo.com/">
<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/hero-mobile-dark.svg">
  <source media="(max-width: 600px)" srcset="assets/hero-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" alt="Pushimo Community: alerts from the Pushimo API, Cloudflare, Laravel, WordPress and Zapier arrive on a phone as push notifications" width="100%">
</picture>
</a>
</p>

<p align="center">
  <a href="https://pushimo.com/"><img src="assets/badge-website.svg" alt="Pushimo website" height="26"></a>
  <a href="https://pushimo.com/docs/"><img src="assets/badge-docs.svg" alt="Pushimo documentation" height="26"></a>
  <a href="https://pushimo.com/api/"><img src="assets/badge-api.svg" alt="Pushimo push notification REST API" height="26"></a>
  <a href="https://pushimo.com/status/"><img src="assets/badge-status.svg" alt="Pushimo service status" height="26"></a>
  <a href="https://github.com/orgs/pushimo/discussions"><img src="assets/badge-discussions.svg" alt="Pushimo community discussions" height="26"></a>
</p>

[Pushimo](https://pushimo.com/) sends **push notifications to your own phone and computer** from any website, app, script or server. This is the official community for developers and users: get help with the push notification API, share your integrations and tell us what to build next.

**[Discussions](#community-discussions)** · **[Quick start](#send-your-first-push-notification)** · **[Integrations](#integrations)** · **[SDKs](#sdks-and-github-repositories)** · **[Apps](#get-the-pushimo-app)** · **[Support](#support)** · **[Feedback](#feedback)** · **[Contribute](#contribute)** · **[FAQ](#faq)**

## Community discussions

Everything happens in [GitHub Discussions](https://github.com/orgs/pushimo/discussions). Pick a place to start:

<p>
<a href="https://github.com/orgs/pushimo/discussions/new?category=q-a"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-ask-dark.svg"><img src="assets/card-ask-light.svg" alt="Ask a question about Pushimo setup, the API or the SDKs" width="370"></picture></a>
<a href="https://github.com/orgs/pushimo/discussions/new?category=ideas"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-idea-dark.svg"><img src="assets/card-idea-light.svg" alt="Suggest an idea or a new Pushimo integration" width="370"></picture></a>
<a href="https://github.com/orgs/pushimo/discussions/new?category=show-and-tell"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-show-dark.svg"><img src="assets/card-show-light.svg" alt="Show your push notification setup to the community" width="370"></picture></a>
<a href="https://github.com/orgs/pushimo/discussions/categories/announcements"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-news-dark.svg"><img src="assets/card-news-light.svg" alt="Read Pushimo releases and announcements" width="370"></picture></a>
</p>

## Send your first push notification

1. [Create a free account](https://pushimo.com/signup/) and link [the app](#get-the-pushimo-app) to it.
2. Create an API key in your dashboard.
3. Run this, and your phone rings:

```sh
curl https://api.pushimo.com/v1/push \
  -H "Authorization: Bearer $PUSHIMO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "source": "My server",
    "title": "Backup finished",
    "message": "All files are safe."
  }'
```

<details>
<summary><b>JavaScript</b></summary>

```js
import { Pushimo } from "pushimo";

const pushimo = new Pushimo({ source: "My server" }); // reads PUSHIMO_API_KEY
await pushimo.send({ title: "Backup finished", message: "All files are safe." });
```

</details>

<details>
<summary><b>Python</b></summary>

```python
from pushimo import Pushimo

client = Pushimo(source="My server")  # reads PUSHIMO_API_KEY
client.send("Backup finished", message="All files are safe.")
```

</details>

Every field, limit and error is in the [API documentation](https://pushimo.com/docs/#send). No code? Use a [GET link](https://pushimo.com/docs/#get-links) or [forward an email](https://pushimo.com/mail-to-push/).

## Integrations

Each link is a step-by-step guide.

- **Servers and monitoring:** [Docker](https://pushimo.com/docker-container-down-notifications/), [Grafana](https://pushimo.com/grafana-alerts-notifications/), [Uptime Kuma](https://pushimo.com/uptime-kuma-notifications/), [Proxmox](https://pushimo.com/proxmox-backup-notifications/), [cPanel](https://pushimo.com/cpanel-email-alerts-to-phone/), [Cloudflare](https://pushimo.com/cloudflare-health-check-push-notifications/), [AWS CloudWatch](https://pushimo.com/aws-cloudwatch-alerts-push-notifications/)
- **Websites and stores:** [WordPress](https://pushimo.com/wordpress/), [WooCommerce](https://pushimo.com/woocommerce-new-order-notifications/), [PrestaShop](https://pushimo.com/prestashop/), [Magento 2](https://pushimo.com/magento/), [Stripe](https://pushimo.com/stripe-payment-notifications/)
- **Automation:** [n8n](https://pushimo.com/n8n-push-notifications/), [Zapier](https://pushimo.com/zapier-push-notifications/), [Make](https://pushimo.com/make-com-push-notifications/), [webhooks](https://pushimo.com/webhooks-to-push-notifications/)
- **Developer tools:** [GitHub Actions](https://pushimo.com/github-actions-failure-notification/), [Linux command line](https://pushimo.com/linux-command-line-push-notifications/), [Claude and other AI assistants](https://pushimo.com/ai-tools/)
- **Home and devices:** [Home Assistant](https://pushimo.com/home-assistant-push-notifications/), [Arduino and ESP32](https://pushimo.com/arduino-esp32-push-notifications/), [Synology NAS](https://pushimo.com/synology-nas-push-notifications/)

[See all integrations](https://pushimo.com/integrations/) or [ask for a new one](https://github.com/orgs/pushimo/discussions/new?category=ideas).

## SDKs and GitHub repositories

| Official SDK | Install |
|---|---|
| [JavaScript and TypeScript](https://github.com/pushimo/pushimo-javascript) | `npm install pushimo` |
| [Python](https://github.com/pushimo/pushimo-python) | `pip install pushimo` |
| [PHP](https://github.com/pushimo/pushimo-php) | `composer require pushimo/pushimo-php` |
| [Laravel](https://github.com/pushimo/pushimo-laravel) | `composer require pushimo/pushimo-laravel` |
| [Symfony](https://github.com/pushimo/pushimo-symfony) | `composer require pushimo/pushimo-symfony` |
| [Go](https://github.com/pushimo/pushimo-go) | `go get github.com/pushimo/pushimo-go` |
| [.NET](https://github.com/pushimo/pushimo-dotnet) | `dotnet add package Pushimo` |

**Modules:** [Laravel notification dashboard](https://github.com/pushimo/pushimo-laravel-dashboard), [PrestaShop module](https://github.com/pushimo/pushimo-prestashop), [Magento 2 extension](https://github.com/pushimo/pushimo-magento2)

**Ready-to-use recipes:** [website downtime alerts](https://github.com/pushimo/website-downtime-alerts), [GitHub Actions failure notification](https://github.com/pushimo/github-actions-failure-notification), [Uptime Kuma push notifications](https://github.com/pushimo/uptime-kuma-push-notifications), [Proxmox backup notifications](https://github.com/pushimo/proxmox-backup-notifications)

[Browse every Pushimo repository](https://github.com/pushimo)

## Get the Pushimo app

<p>
<a href="https://play.google.com/store/apps/details?id=com.pushimo.pushimo"><img src="assets/google-play.svg" alt="Get the Pushimo Android app on Google Play" height="54"></a>
<a href="https://apps.microsoft.com/detail/9pfj5571dwj7"><img src="assets/microsoft-store.svg" alt="Get Pushimo Desktop for Windows from the Microsoft Store" height="54"></a>
<a href="https://chromewebstore.google.com/detail/pushimo-push-notification/aelmpgklkmhbbhjadafaahodmankkobc"><img src="assets/chrome-web-store.svg" alt="Add the Pushimo extension from the Chrome Web Store" height="54"></a>
<a href="https://pushimo.com/notify/?app=ios"><img src="assets/iphone-notify-me.svg" alt="Get notified when the Pushimo iPhone app is on the App Store" height="54"></a>
</p>

The iPhone app is not on the App Store yet. Leave your email and we will tell you the day it is. All apps are on the [download page](https://pushimo.com/download/).

## Support

- **Setup or code question:** [ask in Q&A](https://github.com/orgs/pushimo/discussions/new?category=q-a). Include what you tried, the error code and the SDK version.
- **Quick answer:** check the [FAQ](https://pushimo.com/faq/) and the [documentation](https://pushimo.com/docs/).
- **Pushes not arriving:** check the [service status](https://pushimo.com/status/) first.
- **Account, billing or security:** write to [support@pushimo.com](mailto:support@pushimo.com), never in public.

> [!WARNING]
> Never post your API key or User Key. If a key was shared by mistake, revoke it in your dashboard and create a new one.

## Feedback

Pushimo gets better when you tell us what is missing. [Open an idea](https://github.com/orgs/pushimo/discussions/new?category=ideas) and describe the alert you want to receive, where it comes from and what you use today. Vote on the ideas you need too.

## Contribute

- **Answer a question** in [Discussions](https://github.com/orgs/pushimo/discussions). It helps the next person with the same problem.
- **Share a recipe:** post your script, workflow or dashboard in [Show and tell](https://github.com/orgs/pushimo/discussions/new?category=show-and-tell), with your keys removed.
- **Report a bug** by opening an issue in the repository it belongs to, with the steps to reproduce it.
- **Improve the code:** each SDK has its own contributing guide. For a large change, open an issue first.

Please be kind, stay on topic and keep private data out of your posts.

## FAQ

### What is Pushimo?

Pushimo is a push notification service for alerts from the systems you own or manage. They reach your phone and computer and stay in one inbox. It is not made for marketing campaigns.

### Is Pushimo free?

Yes. The API Free plan includes 100 notifications a month, and the WordPress plugin has its own Free plan with 1,000. No card is needed. See [pricing](https://pushimo.com/pricing/).

### How do I send a push notification to my phone from a script?

Send one POST request to `https://api.pushimo.com/v1/push` with your API key, a source and a title. The [example above](#send-your-first-push-notification) works from any terminal, server or cron job.

### Which devices can receive notifications?

Android phones and Windows computers. For iPhone and Mac, follow the [download page](https://pushimo.com/download/).

---

<p align="center">
  <a href="https://pushimo.com/">Website</a> · <a href="https://pushimo.com/docs/">Documentation</a> · <a href="https://pushimo.com/api/">API</a> · <a href="https://pushimo.com/integrations/">Integrations</a> · <a href="https://pushimo.com/download/">Download</a> · <a href="https://pushimo.com/blog/">Blog</a> · <a href="https://github.com/orgs/pushimo/discussions">Discussions</a>
</p>
