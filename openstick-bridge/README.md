# OpenStick Debian Bridge (`openstick-bridge`)

HTTP/JSON API + Web UI + IPv4/IPv6 IP Passthrough (Bridge) daemon for Qualcomm MSM8916 USB sticks running Debian (`ModemManager` + `NetworkManager` + `qmicli`), compatible with `luci-app-5gmodem`.

## Included files
- `modem_ctrl.py` — ModemManager + QMI telemetry (RSRP/RSRQ/SINR/RSSI, EARFCN, PCI, CID, eNB ID, TAC, neighbors, TA distance), SIM info (`IMSI`, `ICCID`), LTE/3G band selection, radio mode switch, SMS, and GSM AT+CUSD USSD over `/dev/wwan0at0`.
- `net_mode.py` — IPv4 + IPv6 IP Passthrough (Bridge) on `usb0` via `dnsmasq` (DHCP + Option 121) + `proxy_arp` + `nftables` DNAT/SNAT (stick stays reachable at `192.168.5.1` and retains internet access).
- `server.py` — Local HTTP server (`:80`) implementing `/api/login`, `/api/status`, `/api/radio`, `/api/bands`, `/api/sms*`, `/api/ussd`, `/api/network-mode`, `/api/usb-mode`.
- `openstick-bridge.service` — systemd unit for `/opt/openstick-bridge/server.py`.
- `95-openstick-bridge` — NetworkManager dispatcher hook to re-apply bridge rules on `wwan0` / `usb0` changes.
