# OpenWrt PPPoE DDNS Hotplug Client

A lightweight POSIX shell client for updating **cPanel Dynamic DNS** records when an OpenWrt PPPoE connection comes up. It supports IPv4, IPv6, or both, using the cPanel DDNS webcall URL without a background daemon or scheduled polling.

## Features

- Runs on OpenWrt `ifup` hotplug events.
- Updates IPv4 on `wan` and IPv6 on `wan_6` independently.
- Forces the corresponding IP family with `wget -4` or `wget -6`.
- Resolves the current Layer 3 device through OpenWrt's `network_get_device` helper, rather than assuming a physical WAN port.
- Waits up to 10 seconds for an eligible global IPv6 address, excluding `deprecated`, `temporary`, and `tentative` addresses.
- Retries failed HTTP requests up to three times with two-second pauses.
- Checks the DDNS server response and records successes and failures through syslog.

## Requirements

- OpenWrt with `/etc/hotplug.d/iface/` and `/lib/functions/network.sh`.
- POSIX-compatible `/bin/sh` (tested target: OpenWrt 25.10 with BusyBox `ash`).
- `ip`, `awk`, `tr`, `logger`, and a `wget` implementation supporting `-4`, `-6`, `-q`, `-T`, and `-O`.
- A configured cPanel Dynamic DNS hostname and its private **webcall URL**.
- IPv4 and/or IPv6 connectivity to the cPanel webcall endpoint for the enabled mode.

> **Important:** IPv6 support in the local script does not guarantee that your hosting provider's webcall endpoint is reachable over IPv6. Confirm this before enabling IPv6 updates in production.

## Installation

1. Save the script as `/etc/hotplug.d/iface/99-pppoe-ddns`.
2. Edit its configuration variables:

   ```sh
   DDNS_URL="https://example.com/ddns-api"  # Replace with your private cPanel webcall URL
   MODE="dual"                              # ipv4, ipv6, or dual
   IPV4_IFACE="wan"
   IPV6_IFACE="wan_6"
   TIMEOUT=5
   IPV6_WAIT_MAX=10
   ```

3. Set permissions and check shell syntax:

   ```sh
   chmod 755 /etc/hotplug.d/iface/99-pppoe-ddns
   sh -n /etc/hotplug.d/iface/99-pppoe-ddns
   ```

The script runs automatically when the relevant logical interface comes up. **No cron entry or daemon is required.** Interface names may differ between installations; check them with `ifstatus wan` and `ifstatus wan_6`.

## How it works

1. Ignore events other than `ifup` and interfaces not enabled by `MODE`.
2. Determine the actual Layer 3 device with `network_get_device` (for example, `pppoe-wan`, even when PPPoE is carried over `br-lan`).
3. Read the local global WAN address for the selected IP family. For IPv6, poll for an eligible address for up to 10 seconds.
4. Request the configured cPanel webcall URL using `wget -4` or `wget -6`. The server determines the address from the request's source IP; the address is **not** appended to the URL.
5. Compare the response to the expected `ipv4: <address>` or `ipv6: <address>` text. Retry **transport failures** up to three times; an unexpected response is logged as an error without retrying.

With `TIMEOUT=5`, three timed-out requests and two two-second pauses take approximately 19 seconds, excluding any additional command overhead. The IPv6 address wait, if needed, occurs before the HTTP requests.

## Verification and troubleshooting

Inspect the active interfaces and Layer 3 devices:

```sh
ifstatus wan
ifstatus wan_6
. /lib/functions/network.sh
network_get_device DEVICE wan
printf 'wan device: %s\n' "$DEVICE"
network_get_device DEVICE wan_6
printf 'wan_6 device: %s\n' "$DEVICE"
```

Check the installed HTTP client's options and recent DDNS logs:

```sh
wget --help
logread -e pppoe-ddns
```

Some OpenWrt `wget` builds print their usage text and an unrecognized-option message for `--help`; check the displayed option list for `-4` and `-6`.

A successful IPv4 update may produce a message similar to:

```text
DDNS update succeeded (IPv4: 203.0.113.10)
```

**Avoid triggering a PPPoE reconnect solely to test the script** if the connection is in use. A manual webcall also changes the DNS record, so treat it as an actual update, not a read-only check.

## Limitations

- The script handles `ifup` only. It does **not** refresh records on `ifupdate` events, on address changes without a new `ifup`, or periodically.
- Retries apply to failed HTTP requests, not unexpected successful HTTP responses. A prolonged outage may leave a stale record until another qualifying `ifup` event.
- The response check is intentionally strict. IPv4 response matching has been observed to work in the original deployment; the exact IPv6 response format has **not yet been verified** against the hosting provider. Equivalent IPv6 addresses with different textual formatting may not compare equal.
- The local WAN address and the actual HTTP source address can differ with NAT or source-address selection. The response comparison detects such a mismatch but cannot correct it.
- Both address families use the same configured webcall URL. The endpoint must support the selected protocol and the expected update behavior.

## Security

The cPanel webcall URL acts as a secret: **do not commit a real URL to a public GitHub repository**, include it in issue reports, or paste it into logs. Keep a placeholder in the published script and configure the private URL only on the router. If exposed, regenerate or replace it in cPanel.

## Scope

Designed for an OpenWrt PPPoE router using separate logical `wan` and `wan_6` interfaces. The script depends on OpenWrt netifd and is not intended as a generic Linux DDNS client.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.