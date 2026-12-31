# Network Interface Down

## Trigger
A host loses connectivity or an interface unexpectedly reports DOWN.

## Establish scope
Record host, interface, VLAN/network, source of alert and impact. Confirm whether this is a single host or a wider network event.

## Read-only checks

```bash
ip -br link
ip -br address
ip route
ip -s link show dev INTERFACE
networkctl status INTERFACE
nmcli device status
journalctl -b -u NetworkManager --no-pager
```

Use the network manager actually installed on the host. Some systems use systemd-networkd instead of NetworkManager.

## Diagnosis
Check administrative state versus carrier state, link errors, recent kernel messages, DHCP lease state, and switch/cloud network events. Verify the expected interface name and configuration ownership.

## Recovery plan
Use the host's approved network manager and change process. Before modifying a remote interface, arrange console or out-of-band access and preserve the current configuration. Avoid bouncing the only management interface.

## Verify
Confirm carrier, address, default route, DNS, and application connectivity from the relevant source network.

## Rollback
Restore the captured interface configuration and use console access if remote connectivity is lost.