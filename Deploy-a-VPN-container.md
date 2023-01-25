# Gluetun VPN client

[Gluetun VPN client](https://github.com/qdm12/gluetun) is a lightweight swiss-knife-like VPN client to multiple VPN service providers. It is based on Apline and supports both OpenVPN and Wireguard. I use this VPN client to connect to my [Surfshark](https://surfshark.com/) VPN for any download.

# Surfshark

1. Go to VPN -> Manual Setup
2. Setup method: Desktop or Mobile
3. Choose a protocol: Wireguard
4. Wireguard credential: I don't have a key pair
5. Name the key pair: Docker VPN
6. Generate a new key pair
7. Choose a location you want to route your traffic
> * Location: United States・San Francisco
> * Server address: us-sfo.prod.surfshark.com
> * Server IP: 93.115.200.46
> * Server public key: <key>
8. Download the configuration file
9. Configuration File:
> #
> # Use this configuration with WireGuard client
> #
> [Interface]
> Address = 10.14.0.2/16
> PrivateKey = <your Private key>
> DNS = 162.252.172.57, 149.154.159.92
> [Peer]
> PublicKey = 7SpGSSI78hf8jy689ec5Ql0/Gsq0LLHDmjEFsGUWl1k=
> AllowedIPs = 0.0.0.0/0
> Endpoint = 93.115.200.46:51820

# Setup VPN Container

1. Create a docker-compose.yml file
```
version: "3"
services:
  gluetun:
    image: qmcgaw/gluetun
    cap_add:
      - NET_ADMIN
    environment:
      - VPN_SERVICE_PROVIDER=surfshark
      - VPN_TYPE=wireguard
      - WIREGUARD_PRIVATE_KEY=<Insert your private key from the configuration file>
      - WIREGUARD_ADDRESSES=10.14.0.2/16
      - SERVER_HOSTNAMES=us-sfo.prod.surfshark.com
```

