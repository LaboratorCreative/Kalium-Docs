---
description: What counts as an installation, and which plan you need.
---

# Activation Scope

The activation scope of Kalium decides which plan fits your needs: it defines what counts as an active installation, and which installations the license doesn't count.

An active installation refers to the number of live websites where Kalium has been activated using the license. Each plan specifies a limit on the number of sites where the theme can be activated. This limit ensures that the license is used in accordance with the terms of the selected plan.

### Staging Environment

The licensing mechanism doesn't count a staging environment towards your activation limit, so you can set up a staging site for testing or development without affecting the number of active installations covered by the license.

#### TLDs that are considered as dev or staging <a href="#tlds_that_are_considered_as_dev_or_staging" id="tlds_that_are_considered_as_dev_or_staging"></a>

* `*.dev`
* `*.dev.cc` (DesktopServer)
* `*.test`
* `*.local`
* `*.staging`
* `*.example`
* `*.invalid`
* `*.myftpupload.com` (GoDaddy)
* `*.cloudwaysapps.com` (Cloudways)
* `*.wpsandbox.pro` (WPSandbox)
* `*.ngrok.io` (tunneling)
* `*.mystagingwebsite.com` (Pressable)
* `*.tempurl.host` (WPMU DEV)
* `*.wpmudev.host` (WPMU DEV)
* `*.websitepro-staging.com` (Vendasta)
* `*.websitepro.hosting` (Vendasta)
* `*.instawp.xyz` (InstaWP)

#### Subdomains that are considered as dev or staging: <a href="#subdomains_that_are_considered_as_dev_or_staging" id="subdomains_that_are_considered_as_dev_or_staging"></a>

* `local.*`
* `dev.*`
* `test.*`
* `stage.*`
* `staging.*`
* `stagingN.*` (SiteGround; `N` is an unsigned int)
* `*.wpengine.com` (WP Engine)
* `dev-*.pantheonsite.io` (Pantheon)
* `test-*.pantheonsite.io` (Pantheon)
* `staging-*.kinsta.com` (Kinsta)
* `staging-*.kinsta.cloud` (Kinsta)

Additionally, if your domain is `localhost` (with any port), it will also be treated as a localhost domain.

### Activation Scope on a Multi-Site Network

Kalium is compatible with multi-site networks, allowing you to use the theme across multiple sites within the same network. Each unique domain outside of the staging or development list is counted towards your activation limit. If your multi-site setup includes different domains, each one will require a separate license to comply with the activation scope.
