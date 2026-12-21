# OpenVPN 3 Connect for Kali Linux

**[← Back to Fox Main Cheat Sheet](./README.md)**

The following commands should install `openvpn3` successfully on Kali Linux.

Update packages:

```shell
apt update
apt full-upgrade
```

Install secure apt transport over https and curl:

```shell
apt install apt-transport-https curl
```

Add sources.list, get the repo key for openvpn3 and install key:

```shell
mkdir -p /etc/apt/keyrings
curl -sSfL https://packages.openvpn.net/packages-repo.gpg >/etc/apt/keyrings/openvpn.asc
echo "deb [signed-by=/etc/apt/keyrings/openvpn.asc] https://packages.openvpn.net/openvpn3/debian trixie main" >>/etc/apt/sources.list.d/openvpn3.list
```

Update package list and install `openvpn3-client`:

```shell
apt update
apt install openvpn3-client
```

---

Import the configuration file, you only need to do this once:

```shell
openvpn3 config-import --persistent --config /path-to-file/config.ovpn
```

Allow compression:

```shell
openvpn3 config-manage --config /path-to-file/config.ovpn --allow-compression yes
```

To get a list of all available configuration profiles, run the following command:

```shell
openvpn3 configs-list
```

Start a new VPN session from an imported configuration profile:

```shell
openvpn3 session-start --config /path-to-file/config.ovpn
```

With `openvpn3 session-manage` you can run various commands to manage the session, but the most common ones are `--disconnect` or `--restart`:

```shell
openvpn3 session-manage --config /path-to-file/config.ovpn --restart
```

or

```shell
openvpn3 session-manage --config /path-to-file/config.ovpn --disconnect
```