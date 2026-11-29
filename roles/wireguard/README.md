# WireGuard server

Bootstrap a native IPv4 WireGuard server on Debian/Ubuntu or Fedora/RHEL-family Linux with systemd and a kernel supporting WireGuard. Requires ansible-core 2.14+ and the ansible.posix collection. Run with root privileges.

    ansible-galaxy collection install ansible.posix
    ansible-playbook -i inventories/production/hosts create-wireguard.yml --limit SERVER

## Existing servers

The role intentionally does not replace an existing wg0.conf, change its port/address, modify peers, replace its firewall hooks, restart wg0, or change SELinux policy. It checks for a discrepancy between the running and stored public key and fails rather than restarting if they differ. Back up /etc/wireguard (mode 0700) and the live configuration securely before migration: the previous role could have overwritten the on-disk key or peers. This role cannot recover previously lost clients. Existing firewall rules/hooks and permissive SELinux domains need a separate, planned migration.

## Fresh installations

The defaults preserve the existing gw_port variable and 10.0.0.0/24 addressing. Set wireguard_external_interface if the default route is not the WAN. Debian-family uses IPv4 iptables hooks; do not combine them with independently managed firewall rules without review. RedHat-family uses a dedicated wg-vpn firewalld zone and forwarding/masquerade policy (requires firewalld with policy support). Set wireguard_external_zone to the WAN zone if not public. Initial firewalld setup starts/reloads the firewall: review SSH access and any runtime-only rules first. No SELinux permissive changes are made.

The role is server-only; client creation remains in wireguard-peer, whose existing limitations are unchanged. Public keys are exported per host, and the legacy .keys/wg-srv-public is updated only in a single-host play. Run with --limit SERVER before using the old peer playbook. Private keys are not exported or logged.

Check mode explicitly skips provisioning. Validate on a disposable VPS first, then run twice and verify wg show, client connectivity and NAT. Do not use the existing peer role to add multiple clients until its addressing and block markers are corrected.
