# Overview
This is a Docker image deriving from the [base-supervisor](https://github.com/cloudycube/docker-base-supervisor) image. It adds the popular VPN software [StrongSwan](https://www.strongswan.org/) that allows you to create a VPN tunnel from common IPSec capable clients right into your Docker stack. This can be useful, if you want to access your services remotely, but don't want your services (especially administration panels) to be visible on the public internet. This greatly reduces attack vectors malicious people can use to gain access to your system.

This image provides the following features:
- Support for IPv4 and IPv6
- Self-Maintaining internal Certificate Authority
  - Creates a self-signed server certificate for StrongSwan
  - Creates client certificates that can be used by clients to authenticate
- Internal BIND9 DNS server provides name resolution services to VPN clients
  a) Can use docker's embedded DNS, so containers can be accessed by their name, or...
  b) a set of configurable external DNS servers requests are forwarded to
- Internet access via the VPN tunnel

This image belongs to a set of Docker images created for project [CloudyCube](https://www.falk-online.eu/projekte/cloudycube). The homepage is in German only, but you will find everything needed to get it working here as well.
