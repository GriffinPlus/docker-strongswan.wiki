# Usage

Although the container comes with a set of sensible default settings, it is recommended to set some settings explicitly to suit your needs:
```
docker run \
  --env VPN_HOSTNAMES="vpn.my-domain.com" \
  --env CLIENT_SUBNET_IPV4="10.0.0.0/24" \
  --env CLIENT_SUBNET_IPV6="fc00:DEAD:BEEF::/112" \
  cloudycube/strongwan
```
Please replace the FQDN via which the VPN server is reachable from the internet and the subnets from which client IP addresses are assigned.

## Environment Variables

### ALLOW_INTERNET_ACCESS

Determines whether VPN clients are allowed to access the internet.

- `true`, `1` => VPN clients are allowed to access the internet.
- `false`, `0` => VPN clients are not allowed to access the internet.

Default Value: `true`

### ALLOW_INTER_CLIENT_COMMUNICATION

Determines whether VPN clients are allowed to communicate with each other.

- `true`, `1` => VPN clients are allowed to communicate with each other.
- `false`, `0` => VPN clients are not allowed to communicate with each other.

Default Value: `false`

### CLIENT_SUBNET_IPV4

Determines the subnet from which IPv4 addresses are assigned to VPN clients.

Default: `10.0.0.0/24`

### CLIENT_SUBNET_IPV6

Determines the subnet from which IPv6 addresses are assigned to VPN clients.

Default: `fc00:DEAD:BEEF::/112`

### DNS_SERVERS

Determines the DNS servers to forward name resolution requests to, if `USE_DOCKER_DNS` is `false`.

Default Value: `8.8.8.8, 8.8.4.4, 2001:4860:4860::8888, 2001:4860:4860::8844` (Google Public DNS)

### STARTUP_VERBOSITY

Determines the verbosity of the *CloudyCube Container Startup System* (see [here](https://github.com/cloudycube/docker-base-supervisor) for details).

- 0 => Only errors are logged.
- 1 => Errors and warnings are logged.
- 2 => Errors, warnings and notes are logged.
- 3 => All messages are logged.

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

Fully qualified hostnames of the VPN server. The internal Certificate Authority will create a server certificate for these hostname telling clients that they are connected to the desired VPN server. Multiple hostnames must be comma-separated.

Default Value: *hostname of the container*

