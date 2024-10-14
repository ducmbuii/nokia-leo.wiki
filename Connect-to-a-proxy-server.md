KaiOS supports connecting and routing web traffic through a proxy server, which can be helpful in some situations.

Before you start, make sure you have [a debug-enabled KaiOS 2.5 phone](https://wiki.bananahackers.net/devices) with debugging mode turned on, a computer, and that you have [ADB and WebIDE](https://wiki.bananahackers.net/development/webide) ready.

> Note: On the Nokia 6300 4G and 8000 4G, you have to [root your phone](https://github.com/bmndc/nokia-leo/blob/docs/root.md) before you can open the Device Preferences page in WebIDE.

## For Browser app only (`system.gaiamobile.org`)

Connect your phone to WebIDE, and sideload [CrossTweak](https://gitlab.com/suborg/crosstweak) or [Wallace Toolbox](https://gitlab.com/suborg/wallace-toolbox). In the main menu, press 8 to configure the host address and port number, which the app will validate for you. Press 7 to turn the connection on or off.

Alternatively, [open Device Preferences in the right sidebar](https://raw.githubusercontent.com/bmndc/nokia-leo/refs/heads/docs/assets/images/proxy.png), and search for these keys. If they don't exist, create them with the appropriate types:

| name | type | default | description |
| ---- | ---- | ------- | ----------- |
| `network.proxy.browsing.enabled` | Boolean | N/A | Turn proxy connection on or off |
| `network.proxy.browsing.host` | String | N/A | Host address of the proxy server, e.g., `192.168.1.25` |
| `network.proxy.browsing.port` | Integer | N/A | Port number of the proxy server, e.g., `8080` |
| `network.proxy.browsing.app_origins` | String | `app://system.gaiamobile.org` | Config which apps can use this proxy; `app` URIs are separated by commas | 

A proxy connection should start up right away without you having to restart your phone.

## For all apps (system-wide)

[Open Device Preferences in the right sidebar](https://raw.githubusercontent.com/bmndc/nokia-leo/refs/heads/docs/assets/images/proxy.png), search and fill in these keys:

| name | type | default | description | ref |
| ---- | ---- | ------- | ----------- | --- |
| `network.proxy.(protocol)` | String | '' | Host address of the proxy server, e.g., `192.168.1.25` |  |
| `network.proxy.(protocol)_port` | Integer | 0 | Port number of the proxy server, e.g., `8080` | [a] |

On KaiOS, protocol can be either `http`, `ftp`, `socks` or `ssl`.

Once you're done, reboot the phone (or restart B2G by doing a Deep Memory Cleaning) for the changes to take effect.

> When I used `mitmproxy` to monitor the Internet traffic over SOCKS5, I set `network.proxy.socks` to my computer's IPv4 address on the local network, and `network.proxy.socks_port` to whatever port `mitmproxy` opened, 8080 by default.

## Configuration

### Domain whitelist

| name | type | default | description | ref |
| ---- | ---- | ------- | ----------- | --- |
| `network.proxy.no_proxies_on` | String | `localhost, 127.0.0.1` | Domains and addresses to connect directly instead of through proxy; separated by commas | [b] |

### Automatic proxy configuration

| name | type | default | description | ref |
| ---- | ---- | ------- | ----------- | --- |
| `network.proxy.type` | Integer | 2 | 0: no proxy<br>1: manual proxy configuration<br>2: automatic proxy configuration<br>4: auto-detect proxy settings<br>5: use system proxy settings | [c] |
| `network.proxy.autoconfig_url` | String | *(see below)* | Points to a central PAC file which you can use to administer proxy settings for a network or organization | [d] |

```
data:text/plain,function FindProxyForURL(url, host) { if (shExpMatch(host, 'localhost') || shExpMatch(host, '127.0.0.1')) { return 'DIRECT'; } return 'DIRECT'; }
```

[a]: https://kb.mozillazine.org/Network.proxy.(protocol)_port
[b]: https://kb.mozillazine.org/Network.proxy.no_proxies_on
[c]: https://kb.mozillazine.org/Network.proxy.type
[d]: https://kb.mozillazine.org/Network.proxy.autoconfig_url