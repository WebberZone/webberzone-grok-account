=== WebberZone Grok Account ===
Contributors: webberzone, ajaydsouza
Tags: ai, grok, xai, ai client, connectors
Requires at least: 7.0
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.1.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Use your SuperGrok or X Premium subscription for Grok text and image generation in the WordPress AI Client, instead of an xAI API key.

== Description ==

WebberZone Grok Account adds a "Grok Account" provider to the WordPress AI Client. Instead of pasting an xAI API key, you sign in with your xAI account and usage counts against your SuperGrok or X Premium plan.

= Maintenance =

This single-provider plugin is in maintenance. WebberZone will ship security fixes and changes required when xAI changes or blocks the integration; there are no planned new features. Existing Grok-only installs can keep using it. For new sites that need ChatGPT and Grok together, use [WebberZone AI Account Connector](https://github.com/WebberZone/webberzone-ai-account-connector).

= Features =

* Sign in from Settings → Connectors using a one-time device code (the standard OAuth device flow). No API key, no command-line helper, no public REST endpoint.
* Text generation with the Grok models available to your plan, including chat history, structured JSON output and function calling.
* Image generation with Grok Imagine.
* Tokens are stored encrypted and refreshed automatically.
* No other plugin required: builds on the OpenAI-compatible classes in the WordPress AI Client.

= Not supported =

* Video, speech and embeddings.
* Image editing (sending an image to modify).

= Before you connect =

This plugin uses the public OAuth client used by Grok CLI-style coding agents to call the xAI API.

* xAI may change or block this integration. Some plans can sign in but receive HTTP 403 when generating content. An xAI API key is the documented alternative.
* WordPress features on the site can use your Grok plan allowance while the account is connected. Connect only on a site you control.
* Review the [xAI Terms of Service](https://x.ai/legal/terms-of-service) before signing in.

== Installation ==

1. Upload this plugin to `/wp-content/plugins/webberzone-grok-account` and activate it.
2. Go to Settings → Connectors, click "Sign in with xAI" on the Grok Account card, and follow the prompts.
3. If the AI plugin shows a connector approval notice, approve Grok Account for the plugins that should use it.

== Frequently Asked Questions ==

= Which subscriptions work? =

SuperGrok, or X Premium with Grok access. If sign-in works but generation returns HTTP 403, your plan does not include API access through this sign-in.

= Where are my tokens stored? =

In the `wzgka_tokens` option, encrypted with a key derived from your site's authentication salts. Define `AUTH_KEY` and `AUTH_SALT` in wp-config.php; if they are missing, WordPress stores generated salts in the database and the plugin warns you on Settings → Connectors.

Deactivating keeps the connection. Disconnecting or uninstalling deletes the tokens and revokes the sign-in with xAI; on multisite, uninstalling cleans up every site. If xAI does not confirm the revocation, Settings → Connectors asks you to sign out of all sessions in your account settings. Changing the salts makes the stored tokens unreadable but does not revoke them, so disconnect before you change them.

== External Services ==

* The plugin contacts api.github.com to check for updates from GitHub releases. WordPress may include your site URL in the HTTP User-Agent. Return false from the `wzgka_enable_update_checks` filter to disable update checks.

== Changelog ==

= 1.1.0 =

Release date: 1 December 2026

**Added**

* WordPress can check for and install updates from GitHub releases.
* Grok image generation supports aspect ratio and orientation requests from WordPress AI features.

= Earlier versions =

For the changelog of earlier versions, please refer to the [releases page on GitHub](https://github.com/WebberZone/webberzone-grok-account/releases).

== Upgrade Notice ==

= 1.1.0 =
Install webberzone-grok-account.zip from GitHub Releases to get future updates in WordPress.
