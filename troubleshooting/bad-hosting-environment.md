---
description: Tell whether your server is the cause of a failed install, a white screen or a timeout, and what to ask your host for.
---

# Hosting Problems

Low server limits cause failed installs, white screens and timeouts, and no theme setting works around them. Kalium reports them on the **System Status** card of **Kalium** -> **Dashboard** and in **Tools** -> **Site Health** -> **Info**. See [Dashboard](../getting-started/dashboard.md).

### The card says Memory limit is too low

PHP gives each page less than 128 MB, the least Kalium runs on. The card reads the limit your visitors' pages get, which can be lower than the one WordPress gives the admin.

1. Ask your host to raise `memory_limit` to 256 MB. That's also what a starter site install needs.
2. Reload **Kalium** -> **Dashboard** and check that the row is gone.

### The card says Theme API server is inaccessible

Your server can't reach Kalium's API server, `api.kaliumtheme.com`, because the host or a firewall blocks outgoing requests. License activation, theme updates, bundled plugin downloads and starter sites all need it.

1. Go to **Tools** -> **Site Health** -> **Info** -> **Kalium Theme**.
2. Read **API server**. **Not reachable** comes with the reason.
3. Copy **Server IP address**. It's the address your server's requests leave from.
4. Ask your host to allow outgoing HTTPS requests to `api.kaliumtheme.com`, and send them the reason and the address.

### An install, an import or an update stops partway

The request ran out of memory or time.

1. Read your limits in **Tools** -> **Site Health** -> **Info** -> **Server**.
2. Ask your host to raise the memory limit and the time limit. [How to upgrade PHP version and increase server limits](../getting-started/server-requirements.md#how-to-upgrade-php-version-and-increase-server-limits) has the values and a message you can send them.
3. Run it again.

For a starter site, the install checks the server first and names what's short. See [Starter Site Import Problems](starter-site-imports.md).

### My host won't raise the limits

Some plans cap these values, and a setting in `wp-config.php` or `.htaccess` can't go above the cap. Ask for a plan that meets the [Server Requirements](../getting-started/server-requirements.md), or move to a [host we recommend](https://kaliumtheme.com/recommendations/).
