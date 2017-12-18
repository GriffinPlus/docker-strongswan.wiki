# Certificate Authorities

The Certificate Authority (CA) is an institution that expresses trust to other participants in your Public Key Infrastructure (PKI). As all participants in a PKI, certificate authorities have a private key and a certificate. The private key is kept secret by the owning party, while the CA certificate is distributed to everybody dealing with the certificate authority. Certificates contain information about the identity of a participant in the PKI and some metadata, e.g. things that can be done with the certificate. A certificate can be thought of as the digital identity of an individual or company. The private key can be used to sign some piece of data digitally or decrypt something that was encrypted using the corresponding public key (part of the certificate). The certificate can used to encrypt something and to check whether a signature is valid to ensure that the signed piece of data is authentic.

Trust in a PKI is implemented by signing certificates digitally. The anchor of trust is the *root certificate*, the certificate of the top-most certificate authority that can issue certificates to other participants in the PKI and express its trust in owners of the generated certificates. A *root certificate authority* issuing a certificate that may be used to issue other certificates creates an *intermediate certificate*. The owning party is then able to act as a certificate authority by itself. This way expressing trust can be delegated to some other party in the PKI. This is often done to shield the private key of the *root certificate authority* in daily business. If the private key of an *intermediate certificate authority* is compromised, the *root certificate authority* only needs to revoke the certificate of the *intermediate certificate authority*. Compromising the private key of the *root certificate authority* renders the entire PKI insecure and therefore useless.

## Certificate Authorities and the VPN Server

The VPN server makes use of public key cryptography to authenticate itself to clients (server certificate) and to authenticate clients that want to use the VPN server (client certificates).

The *server certificate* identifies the VPN server and allows VPN clients to check the authenticity of the server. It is necessary to ensure that a client is talking to the server of its choice. Clients connecting to the VPN server get the certificate of the server and have to decide whether the server is authentic. If the server certificate was issued by a certificate authority the client trusts, the client trusts the server as well.

A *client certificate* identifies a VPN client and allows the VPN server to check the authenticity of the client. Only client's with a valid client certificate may create VPN tunnels.

This container assists to establish a PKI in your environment, if you do not have it yet. The internal CA is the ideal fit, if you want to get the VPN server up and running as fast and easy as possible. Optionally the container can be configured to use an external CA. This approach is something for people that either have an already running PKI or simply want to take direct control of security related operations.

### Internal Certificate Authority
TODO

### External Certificate Authority
TODO
