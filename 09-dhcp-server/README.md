# Home Lab 09 | Linux DHCP Server Administration

I configured a RHEL 9 server to assign IPv4 addresses to a Kali Linux client on an isolated VirtualBox network. I verified the DHCP handshake in the server journal and packet capture, reserved an address for the client, and tested what happened when the DHCP service stopped and returned.

## Lab environment

| Component | Configuration |
| --- | --- |
| RHEL server | ISC DHCP Server 4.4.2b1, managed by systemd as `dhcpd` |
| Server lab interface | `enp0s8` at `192.168.90.1/24` on the VirtualBox internal network `lab09-dhcp` |
| Server NAT interface | `enp0s3` at `10.0.2.15/24`, with a default route through `10.0.2.2` for package downloads |
| Kali client | `eth1` using automatic IPv4 configuration through the NetworkManager profile `network-lab` |
| Address plan | Dynamic pool `192.168.90.100–150`, client reservation `192.168.90.50`, default lease 600 seconds, maximum 1,200 seconds |

I cloned the Lab 08 baselines, assigned the server its static lab address, and installed the RHEL DHCP server package. The startup log showed DHCP listening on the lab interface and ignoring requests on the NAT interface. [Server addresses and routes](screenshots/address-plan.png) · [Package installation](screenshots/package-install.png) · [Service interfaces](screenshots/service-interface.png)

## Troubleshooting the first lease

Kali timed out on its first DHCP request. I watched UDP ports 67 and 68 on the server’s lab interface with `tcpdump` and saw no traffic during the attempt. I matched the MAC address of Kali’s `eth1` to its VirtualBox adapter and found that the client was still attached to the Lab 08 internal network, `network-lab`. The server was on `lab09-dhcp`.

I moved the client adapter to `lab09-dhcp` and reactivated its existing NetworkManager profile. Kali then received `192.168.90.100/24`. The empty capture helped narrow the problem to the connection between the VMs before I changed the server configuration. [Client timeout and adapter MAC](screenshots/client-timeout.png) · [Server capture during timeout](screenshots/quiet-capture.png) · [First dynamic lease](screenshots/dynamic-lease.png)

## Verifying the lease

The server journal shows all four messages for the same client on `enp0s8`. Kali broadcast a **Discover**, RHEL **Offered** `192.168.90.100`, Kali **Requested** that address, and RHEL **Acknowledged** it. The packet capture also shows the server identifier, a 600-second lease, and the subnet mask `255.255.255.0`. [Packet capture of the ACK](screenshots/packet-ack.png)

![Server journal showing DHCPDISCOVER, DHCPOFFER, DHCPREQUEST, and DHCPACK for the Kali client](screenshots/dhcp-exchange.png)

## Reserving a predictable address

I added a host reservation for the client’s virtual MAC in `/etc/dhcp/dhcpd.conf`. I chose an address outside the dynamic pool so it would be available exclusively for the reservation. The final configuration used in the lab was:

```conf
default-lease-time 600;
max-lease-time 1200;

subnet 192.168.90.0 netmask 255.255.255.0 {
    range 192.168.90.100 192.168.90.150;
    option subnet-mask 255.255.255.0;
}

host lab09-kali {
    hardware ethernet 08:00:27:07:8a:90;
    fixed-address 192.168.90.50;
}
```

I validated the configuration with `dhcpd -4 -t -cf /etc/dhcp/dhcpd.conf`, restarted the service, and reconnected Kali’s profile. Kali moved from the dynamic address to the reserved address while its interface remained configured for DHCP. [Pool syntax check](screenshots/pool-validation.png) · [Reservation and service restart](screenshots/reservation-config.png)

![Kali interface showing the original dynamic address and the reserved address after reconnecting](screenshots/reserved-address.png)

## Outage and recovery

| Test | Expected | Observed |
| --- | --- | --- |
| Stop DHCP on RHEL | Service becomes inactive | `systemctl is-active dhcpd` returned `inactive`. |
| Disconnect and reconnect Kali during the outage | A fresh address request fails | NetworkManager timed out and the IPv4 address check returned no address on `eth1`. |
| Restore DHCP and retry | Client receives the reserved address again | The profile activated and `eth1` recovered `192.168.90.50/24`. |

Disconnecting the client before the outage test forced a fresh request. An existing client can continue using an unexpired lease after the server stops. [Server stopped](screenshots/service-stopped.png) · [Client outage test](screenshots/outage.png)

![Kali showing the failed activation during the outage and successful recovery of its reserved address](screenshots/recovery.png)
