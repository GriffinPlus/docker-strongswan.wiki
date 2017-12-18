# Overview
This is a Docker image deriving from the [base-supervisor](https://github.com/cloudycube/docker-base-supervisor) image. It adds the popular VPN software [StrongSwan](https://www.strongswan.org/) that allows you to create a VPN tunnel from common IPSec capable VPN clients right into your Docker stack. This can be useful, if you want to access your services remotely, but don't want your services (especially administration panels) to be visible on the public internet. This greatly reduces attack vectors malicious people can use to gain access to your system.

This image provides the following features:
- Full Support for IPv4 and IPv6
- Internal Certificate Authority
  - Automatic and Self-Maintaining (no need to handle cryptographic stuff manually)
  - Creates a self-signed server certificate for StrongSwan
  - Creates client certificates to authenticate VPN clients
- Internal DNS forwarder provides name resolution services to VPN clients using...
  - Docker's embedded DNS, so containers can be accessed by their name
  - a set of configurable external DNS servers requests are forwarded to
- Communication between VPN clients (optional)
- Internet access over the VPN (optional)
  - IPv4: Masquerading
  - IPv6: Masquerading / Global Unicast Address (GUA)
