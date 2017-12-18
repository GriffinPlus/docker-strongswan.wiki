# Usage

Although the container comes with a set of sensible default settings, it is recommended to set some settings explicitly to suit your needs:
```
docker run \
  --env VPN_HOSTNAMES="vpn.my-domain.com" \
  --env CLIENT_SUBNET_IPV4="10.0.0.0/24" \
  --env CLIENT_SUBNET_IPV6="fd00:DEAD:BEEF::/112" \
  cloudycube/strongwan
```
Please replace the FQDN via which the VPN server is reachable from the internet and the subnets from which client IP addresses are assigned. In the example above the VPN server will take `10.0.0.1` and `fc00:DEAD:BEEF::1` as its own internal address and assign IPv4 addresses from `10.0.0.2` to `10.0.0.254` and IPv6 addresses from `fd00:DEAD:BEEF::2` to `fd00:DEAD:BEEF::FF` to connecting VPN clients.

## Environment Variables

### ALLOW_INTERNET_ACCESS

Determines whether VPN clients are allowed to access the internet.

- `true`, `1` => VPN clients are allowed to access the internet.
- `false`, `0` => VPN clients are not allowed to access the internet.

Default Value: `true`

### ALLOW_INTERCLIENT_COMMUNICATION

Determines whether VPN clients are allowed to communicate with each other.

- `true`, `1` => VPN clients are allowed to communicate with each other.
- `false`, `0` => VPN clients are not allowed to communicate with each other.

Default Value: `false`

### CLIENT_SUBNET_IPV4

Determines the subnet from which IPv4 addresses are assigned to VPN clients. The subnet should be one of the following or a subnet of one of them to avoid conflicts with global addresses:
- 10.0.0.0/8
- 172.16.0.0/12
- 192.168.0.0/16

Default: `10.0.0.0/24`

### CLIENT_SUBNET_IPV6

Determines the subnet from which IPv6 addresses are assigned to VPN clients. The subnet should be in the range of randomly assigned *Unique Local Adresses (ULA)* (fd::/8) and follow the blueprint of these ULAs: `fdxx xxxx xxxx yyyy zzzz zzzz zzzz zzzz`, where *x* is a random site id, *y* is a subnet id within the site and *z* is a hosts address within that subnet. This guarantees that the chosen subnet does not conflict with global addresses and makes it very unlikely to conflict with other subnets at your site.

Default: `fd00:DEAD:BEEF::/112`

### DNS_SERVERS

Determines the DNS servers name resolution requests are forwarded to, if `USE_DOCKER_DNS` is `false`.

Default Value: `8.8.8.8, 8.8.4.4, 2001:4860:4860::8888, 2001:4860:4860::8844` (Google Public DNS)

### STARTUP_VERBOSITY

Determines the verbosity of the *CloudyCube Container Startup System* (see [here](https://github.com/cloudycube/docker-base-supervisor) for details).

- 0 => Only errors are logged.
- 1 => Errors and warnings are logged.
- 2 => Errors, warnings and notes are logged.
- 3 => All messages (incl. debug) are logged.

Default Value: `2`

### USE_DOCKER_DNS

Determines whether the built-in DNS server forwards name resolution requests to Docker's embedded DNS server.

- `true`, `1` => Docker's Embedded DNS Server is used (containers in user-defined networks can be accessed by their name).
- `false`, `0` => External DNS servers are used (see [DNS_SERVERS](#dns_servers)).

Default Value: `true`

### USE_INTERNAL_PKI

Determines whether to use the internal Certificate Authority (CA) for creating a certificate for the VPN server and its clients.

- `true`, `1` => The internal Certificate Authority is used.
- `false`, `0` => An external Certificate Authority is used.

Default Value: `true`

### VPN_HOSTNAMES

Determines the fully qualified hostnames of the VPN server. The internal Certificate Authority will create a server certificate for these hostnames telling clients that they are connected to the desired VPN server. Multiple hostnames must be comma-separated.

Default Value: *hostname of the container*

