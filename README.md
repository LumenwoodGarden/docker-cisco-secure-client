# Docker Cisco Secure Client

The official Cisco Secure Client sucks to install and use on some systems. This docker build puts it in its own container, where it doesn't interfere with the rest of the system. The container runs a SOCKS5 proxy so the traffic that needs to go through the VPN can get proxied to it.

Since the Cisco Secure Client is proprietary software, I can't redistribute it. You are expected to bring your own version.

## Installation

1. Pull the repository.
2. Put your version of Cisco Secure Client in `csc/vendor`.
3. Update the `CSC_VERSION` argument in `compose.yaml` to your version.
4. Set up the `.env` file like in [serjs/socks5-server](https://github.com/serjs/socks5-server).
5. Build the container.
6. Use the CLI inside the container as usual.

## Why?

There is little reason to use this use this over something like [ethack/docker-vpn](https://github.com/ethack/docker-vpn) other than really needing to use the provided version of Cisco Secure Client.

## Credits

- [serjs/socks5-server](https://github.com/serjs/socks5-server)
- [Cisco post on using CSC in Docker](https://www.cisco.com/c/en/us/support/docs/security/secure-client-5/223124-configure-secure-client-vpn-for-use-in.html)
