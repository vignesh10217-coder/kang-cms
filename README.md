# Kang CMS

[![English](https://img.shields.io/badge/Language-English-blue.svg)](README.md)
[![Español](https://img.shields.io/badge/Language-Español-green.svg)](README.es.md)
[![العربية](https://img.shields.io/badge/Language-العربية-yellow.svg)](README.ar.md)
[![中文](https://img.shields.io/badge/Language-中文-red.svg)](README.zh.md)
[![Français](https://img.shields.io/badge/Language-Français-purple.svg)](README.fr.md)
[![Deutsch](https://img.shields.io/badge/Language-Deutsch-orange.svg)](README.de.md)
[![हिंदी](https://img.shields.io/badge/Language-हिंदी-lightblue.svg)](README.hi.md)
[![日本語](https://img.shields.io/badge/Language-日本語-pink.svg)](README.ja.md)
[![Português](https://img.shields.io/badge/Language-Português-darkgreen.svg)](README.pt.md)
[![Русский](https://img.shields.io/badge/Language-Русский-cyan.svg)](README.ru.md)

Kang CMS is a rebranded build of [Bludit](https://www.bludit.com/) 4.0.0-alpha-1 by Diego Najar. It stores site data in JSON files and supports Markdown and HTML. You can run it without a separate database server.

## Installation

1. Extract `kang-cms.zip` and copy the `kang-cms` folder to your PHP web server. Include the hidden `.htaccess` file.
2. Use PHP 8.0 or newer with the mbstring, json, gd, dom, session and fileinfo extensions. Make sure PHP can write to `bl-content` and the installer can set up URL rewriting.
3. Visit the installation directory, for example `https://example.com/kang-cms/`. Choose a language and set a password for the admin account.
4. Open `/admin/` under your site URL. Use **Settings → General** to change your site title, slogan and social links.

For a local preview, open the extracted folder in a terminal and run the following command.

```bash
php -S 127.0.0.1:8000
```

Open [the installer](http://127.0.0.1:8000/install.php) to finish setup.

## Updates and compatibility

The built-in updater downloads standard Bludit releases. Installing one can overwrite the Kang CMS name, icons, translations and theme changes. Back up the whole site and reapply the branding when you upgrade. Existing sites keep their saved titles, posts and settings.

The original `bl-*` paths, plugin interfaces, language keys, version identifiers and authorship credits remain in place for compatibility.

## Reverse proxies

> **Note — running behind Cloudflare, nginx, Apache or another reverse proxy:** Kang CMS reads the client IP from `REMOTE_ADDR` only. Proxy headers like `X-Forwarded-For` or `CF-Connecting-IP` are **not** trusted at the PHP layer because any client can forge them. If your site sits behind a reverse proxy, configure the webserver to rewrite `REMOTE_ADDR` to the real client IP before PHP sees it — otherwise the login brute-force blocklist will block the proxy itself (locking out every visitor after enough failed logins) and visitor statistics will count all traffic as a single visitor.
>
> - **Apache** — enable [`mod_remoteip`](https://httpd.apache.org/docs/current/mod/mod_remoteip.html) and list your upstream's IP ranges with `RemoteIPTrustedProxy`. For Cloudflare, use the header `CF-Connecting-IP` and the IP ranges published at [cloudflare.com/ips-v4](https://www.cloudflare.com/ips-v4) and [cloudflare.com/ips-v6](https://www.cloudflare.com/ips-v6).
> - **nginx** — use the built-in [`ngx_http_realip_module`](https://nginx.org/en/docs/http/ngx_http_realip_module.html) with `set_real_ip_from` + `real_ip_header`.
>
> No configuration is needed for direct / localhost / intranet deployments.

## License

[MIT license](LICENSE) · Copyright © 2015–2023 Diego Najar
