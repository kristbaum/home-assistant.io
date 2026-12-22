---
description: Instructions on how to integrate OpenWrt devices into Home Assistant.
ha_release: 0.7.6
ha_domain: ubus
related:
  - docs: /integrations/device_tracker/
    title: Device tracker
  - docs: /integrations/person/
    title: Person
---

The **OpenWrt (ubus)** {% term integration %} offers presence detection by looking at the Wi-Fi clients connected to an [OpenWrt](https://openwrt.org/) device. It talks to the device through [ubus](https://openwrt.org/docs/techref/ubus), the OpenWrt system bus, and reads the client list of each wireless access point (`hostapd`).

With this integration, you can use the presence of phones, tablets, and other devices on your Wi-Fi to see who is home and to trigger automations. For example, you can turn the lights off when everyone leaves home.

## Supported devices

The integration works with OpenWrt devices that provide a wireless access point. The instructions on this page are for OpenWrt 25.12, the release series OpenWrt currently supports.

{% important %}
Set up the integration on the OpenWrt devices that provide your Wi-Fi, not on devices that only act as routers. If you have several OpenWrt access points, add one integration entry for each of them.
{% endimportant %}

## Prerequisites

Before you set up the integration, give Home Assistant a read-only login on each OpenWrt device you want to add. You need SSH access to the device as `root`.

1. Connect to the OpenWrt device over SSH and paste the following block. It installs the ubus RPC packages, creates a system user `hass` that can't log in over SSH, installs an access control list (ACL) named `aioubus` that only allows reading, and creates a ubus login for `hass`.

   ```bash
   # Copy-paste setup for a read-only "hass" login on OpenWrt 25.12 (ash/busybox).
   # Paste into an SSH session as root, then run `passwd hass` on its own.
   # Idempotent; extends a login from the old Home Assistant docs instead of
   # adding a second one. Does not touch root.
   apk update && apk add rpcd-mod-file rpcd-mod-iwinfo rpcd-mod-luci uhttpd-mod-ubus arp-scan
   grep -q '^hass:' /etc/passwd || {
     echo 'hass:x:10001:10001:hass:/var/run/hass:/bin/false' >> /etc/passwd
     echo 'hass:x:0:0:99999:7:::' >> /etc/shadow
     echo 'hass:x:10001:' >> /etc/group
   }
   cat > /usr/share/rpcd/acl.d/aioubus.json <<'ACL'
   {
   	"aioubus": {
   		"description": "Read-only access for aioubus / Home Assistant",
   		"read": {
   			"ubus": {
   				"luci-rpc": [ "getHostHints", "getDHCPLeases", "getWirelessDevices", "getNetworkDevices", "getBoardJSON" ],
   				"iwinfo": [ "assoclist" ],
   				"hostapd.*": [ "get_clients" ],
   				"dhcp": [ "ipv4leases" ],
   				"system": [ "board" ],
   				"uci": [ "get" ],
   				"file": [ "read", "exec" ]
   			},
   			"uci": [ "dhcp", "wireless", "firewall" ],
   			"file": {
   				"/tmp/dhcp.leases": [ "read" ],
   				"/usr/bin/arp-scan": [ "exec" ],
   				"/sbin/ip -4 neigh show": [ "exec" ]
   			}
   		}
   	}
   }
   ACL
   grep -qxF /usr/share/rpcd/acl.d/aioubus.json /etc/sysupgrade.conf ||
     echo /usr/share/rpcd/acl.d/aioubus.json >> /etc/sysupgrade.conf
   s=$(uci -q show rpcd | sed -n "s/^rpcd\.\([^.]*\)\.username='hass'$/\1/p" | head -n 1)
   [ -n "$s" ] || { s=aioubus; uci set rpcd."$s"=login; uci set rpcd."$s".username=hass; uci set rpcd."$s".password='$p$hass'; }
   uci -q get rpcd."$s".read | grep -qw aioubus || uci add_list rpcd."$s".read=aioubus
   uci commit rpcd && /etc/init.d/rpcd reload
   ```

   Running the block again changes nothing. It doesn't change the `root` account. The ACL also covers the calls of [aioubus](https://github.com/kristbaum/aioubus), the library this integration uses, so the same login keeps working as the integration starts to use more of them.

2. Set a password for the `hass` user. Run this on its own, not as part of the block above:

   ```bash
   passwd hass
   ```

Until you set a password, the `hass` login accepts no password. The block keeps the ACL file when you upgrade the OpenWrt firmware, by adding it to `/etc/sysupgrade.conf`.

### Upgrading from an older setup

If you followed an earlier version of these instructions, with an ACL file `/usr/share/rpcd/acl.d/hass.json`, paste the block again. It adds the `aioubus` ACL to your existing `hass` login and keeps its password. You can then remove the old ACL file and its line in `/etc/sysupgrade.conf`.

{% include integrations/config_flow.md %}

{% configuration_basic %}
Host:
  description: The IP address of your OpenWrt device, for example, `192.168.1.1`.
Username:
  description: The username for the account you created on your OpenWrt device, `hass` if you used the block above. Use this dedicated user rather than `root`, so Home Assistant only has the access it needs.
Password:
  description: The password you set with `passwd hass`.
Uses an SSL certificate:
  description: Connects to your OpenWrt device over HTTPS instead of HTTP. By default, off.
Verify SSL certificate:
  description: Checks the SSL certificate of your OpenWrt device when you connect over HTTPS. OpenWrt uses a self-signed certificate by default, so you might need to turn this off. By default, on.
DHCP software:
  description: "The DHCP software used in your OpenWrt device: `dnsmasq`, `odhcpd`, or `none`. Use `none` if neither service is used on the device, for example, if it's a bridged access point."
{% endconfiguration_basic %}

If you configured multiple OpenWrt devices, add the integration once for each device.

If you set up this integration in YAML before, Home Assistant imports that configuration automatically. You can then remove the `ubus` entries from your {% term "`configuration.yaml`" %} file.

## Supported functionality

The integration creates a {% term "device tracker" %} entity for each Wi-Fi client it sees connected to your OpenWrt device. The entity is **Home** while the client is connected and **Away** when it's not. Each tracked client also gets its own device in Home Assistant, named after its DHCP hostname, or after its MAC address if no hostname is known.

## Tracking people

New device tracker entities are disabled by default, because most clients on a network, like TVs or smart plugs, aren't worth tracking. To track a person with one of these devices:

1. Go to {% my integrations title="**Settings** > **Devices & services**" %} and select **OpenWrt (ubus)**.
2. Select the device you want to track, then [enable](/docs/configuration/customizing-entities/#disabling-or-enabling-an-entity) its device tracker entity.
3. Go to {% my people title="**Settings** > **People**" %}, select the person, and add the device tracker entity with **Pick device to track**.
4. Select **Save**.

## Data updates

The integration {% term polling polls %} each OpenWrt device every 30 seconds for the clients that are connected and authorized on its access points. A client that is connected to two bands of the same device counts once. Device names come from the DHCP leases. They are read when the integration starts and again when a client without a name appears, at most every 10 minutes for clients that never get one.

The OpenWrt device decides when a client counts as gone: its access point drops a client that has been inactive for a while (5 minutes by default, the `max_inactivity` option of the wireless interface).

## Known limitations

- Only Wi-Fi clients connected to the access points of the OpenWrt device are detected. Wired devices and clients of other access points are not.
- If you add several OpenWrt access points, a device that moves from one access point to another keeps the entity of the access point that saw it first. That entity can show **Away** while the device is connected to the other access point.

## Troubleshooting

### Enable debug logging

If the integration doesn't behave as expected, enable debug logging to see more detail:

1. Go to {% my integrations title="**Settings** > **Devices & services**" %} and select **OpenWrt (ubus)**.
2. Select the three dots {% icon "mdi:dots-vertical" %} menu and select **Enable debug logging**.
3. Reproduce the problem and wait at least one minute.
4. Select **Disable debug logging**. Your browser downloads the log file.

If you prefer, you can also enable debug logging in your {% term "`configuration.yaml`" %} file:

```yaml
logger:
  logs:
    homeassistant.components.ubus: debug
    aioubus: debug
```

### Symptom: "Invalid authentication" during setup

#### Resolution

- Check the username and password.
- Make sure you ran `passwd hass` on the OpenWrt device. Until then, the `hass` login accepts no password.
- Make sure a `config login` section for the user exists: `uci show rpcd | grep username` on the OpenWrt device should list `hass`.

### Symptom: "Failed to connect" during setup

#### Resolution

- Make sure Home Assistant can reach the OpenWrt device at the host you entered.
- Make sure the `uhttpd-mod-ubus` package is installed and `uhttpd` is running.
- Many OpenWrt devices with LuCI redirect HTTP to HTTPS. Turn on **Uses an SSL certificate**, and turn off **Verify SSL certificate** if the device uses its default self-signed certificate.

### Symptom: The log shows "Access denied"

The integration can log in, but the OpenWrt device refuses the requests.

#### Resolution

1. Paste the block from [Prerequisites](#prerequisites) again. It reinstalls the ACL and adds it to the `hass` login if it's missing.
2. Check which permissions the `hass` user gets. Run the following command on the OpenWrt device, with the password of the `hass` user. The `access-group` section of the response should contain `aioubus`:

   ```bash
   ubus call session login '{"username": "hass", "password": "YOUR_PASSWORD"}'
   ```

3. Check the system log on the OpenWrt device for errors from `rpcd` or `uhttpd`:

   ```bash
   logread | grep -E "rpcd|uhttpd"
   ```

### Symptom: The log shows "No hostapd data"

The integration can log in, but no wireless access points are found.

#### Resolution

Check that the OpenWrt device provides Wi-Fi. The following command, run on the device, should list at least one `hostapd` object, for example `hostapd.phy0-ap0`:

```bash
ubus list "hostapd.*"
```

If the list is empty, the device doesn't run a wireless access point, for example, because it only acts as a router. Set up the integration on your OpenWrt access points instead.

### Symptom: Devices are named by their MAC address

#### Resolution

- Check that **DHCP software** matches the DHCP server running on the OpenWrt device. You can only set this when you add the integration, so delete and re-add the integration to change it.
- If you use dnsmasq with a custom lease file, run `uci get dhcp.@dnsmasq[0].leasefile` on the device. The ACL allows reading only the default file, `/tmp/dhcp.leases`.
- Some devices don't send a hostname to the DHCP server. These devices are always named by their MAC address. You can rename them in Home Assistant.

## Removing the integration

This integration follows standard integration removal.

{% include integrations/remove_device_service.md %}

After deleting the integration, you can remove the login from your OpenWrt device. Run the following commands on the device:

```bash
rm -f /usr/share/rpcd/acl.d/aioubus.json /usr/share/rpcd/acl.d/hass.json
sed -i -e '\|^/usr/share/rpcd/acl.d/aioubus.json$|d' -e '\|^/usr/share/rpcd/acl.d/hass.json$|d' /etc/sysupgrade.conf
s="$(uci show rpcd | sed -n "s/^rpcd\.\([^.]*\)\.username='hass'$/\1/p")"
[ -n "$s" ] && uci delete "rpcd.$s" && uci commit rpcd
sed -i '/^hass:/d' /etc/passwd /etc/shadow /etc/group
/etc/init.d/rpcd reload
```
