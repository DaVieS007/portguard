# TrackitIT-PortGuard

**Current version: 1.4.4**

## What Is PortGuard?

TrackitIT-PortGuard is a lightweight, security-focused TCP gateway that sits in front of your sensitive services and keeps them invisible to everyone you don't trust.

Exposing remote-access services such as **RDP** and **SSH** directly to the internet invites a constant stream of port scans, brute-force logins and exploit attempts. PortGuard closes that door. It listens on the public port in place of your service, checks every incoming connection, and only passes it to the real server if the source IP address is trusted. Everyone else is refused, rate-limited, blacklisted, or quietly sent somewhere harmless.

The idea is similar to port knocking, but it is safer and much easier to live with: there are no secret packet sequences and no client-side tools. Trust can come from a dynamic DNS name, an IP list, your own HTTP endpoint, or a simple browser login page.

PortGuard runs as an unprivileged daemon on FreeBSD, Linux (x86 and ARM64) and Windows. It is built on a low-level, virtual-machine-like framework that runs at the speed of native C/C++. It can protect services on the same machine or on any host it can reach on the network.

## Hardening RDP and SSH

RDP and SSH are the most attacked remote-access protocols, and they are what PortGuard is built to protect.

### Hide the real service

- Bind the real service to a private address only (for example, `sshd` on `127.0.0.1:22`) and let PortGuard face the internet. Attackers can't reach the service directly at all.
- Only trusted source IPs are forwarded (`auth_target`). Scanners and brute-force bots never see a login prompt.
- Unauthenticated connections can be refused outright (`unauth_target = disable`) or sent to a separate decoy or honeypot server (`unauth_target = host:port`), so you can watch what attackers try without risking production.

### Let legitimate admins in, wherever they are

- **Roaming admins:** point a dynamic DNS name at your home or office connection (`dns_auth`), and that IP is trusted automatically.
- **One-click access from anywhere:** log in on the built-in web portal (`web_auth`) from a browser or phone, and your current IP is trusted for a set time (`session_duration_min`). Then open your SSH or RDP client as usual.
- **Fixed sites:** list office IPs and subnets in a text file (`text_auth`).

### Stop brute force and flooding

- Limit concurrent connections per IP (`max_connections_per_ip`). For RDP, a value of 5 or fewer is plenty.
- Ban sources that connect too often (`max_connections_per_minute`).
- Blacklist abusive sources automatically for a set time (`auto_blacklist_sec`).
- Make a denied source wait before it can retry (`min_wait_retry`).
- Slow down automated tools with an initial delay before the connection is passed through (`connection_delay`).
- Drop idle sessions automatically (`idle_timeout_ms`).

### Verify that the traffic really is RDP

PortGuard can inspect the first packet of each connection and reject anything that doesn't look like the expected protocol:

- `match_first_bytes = 030000` accepts only connections that start with an RDP (TPKT) header.
- `match_first_datalen = 19-47` requires the first packet's length to be within the normal range.
- `drop_packet_if_contains` drops connections whose first packet contains a known malicious byte pattern.

Non-RDP probes, malformed packets and many exploit payloads are dropped before they ever reach Windows. See `proxy_5` in the sample configuration for a complete RDP example, and `proxy_1` for SSH.

## Features

### Trusted-source authentication
- **DNS authentication** (`dns_auth`): trusts the current A/AAAA records of up to 100 dynamic DNS names, resolved through a DNS server you choose.
- **IP list authentication** (`text_auth`): a plain text file of trusted IP addresses and subnets.
- **HTTP authentication** (`http_auth`): asks your own web service whether an IP is allowed (`?IP=$IP`), with optional TLS certificate verification.
- **Built-in web login portal** (`web_auth`): password-protected login page with HTTPS support, adjustable session length and fully customizable text, so you can translate it.
- **Trackit enterprise integration** (`trackit_global_auth`, `trackit_prefix_auth`): central trust management for Trackit-2019 enterprise users.

### Flexible proxying
- Up to 100 independent proxy rules, each with its own port, targets and limits.
- IPv4 and IPv6 listeners.
- Separate targets for trusted and untrusted clients: forward, refuse, send to the web login portal, or redirect to another server.
- Works with any TCP service: RDP, SSH, VNC, SMB, NFS, web servers and more.

### TLS
- Adds TLS encryption in front of plain, unencrypted services (TLS termination), using your own certificate, chain and key.
- Can force HTTPS on the web login portal.

### Flood and DoS protection
- Per-IP connection limits and per-minute connection-rate limits.
- Automatic, time-limited blacklisting of abusive sources.
- Retry back-off for denied clients.
- Idle-connection timeout and an optional initial connection delay.

### Packet inspection
- Match the first bytes of a connection against a protocol signature.
- Require an exact length or a length range for the first packet.
- Drop connections that contain specific byte patterns.
- Debug logging of the first bytes, to help you build your own rules.

### Safe by design
- Runs as an unprivileged user (`setuid_user`); no root privileges required.
- Small footprint: about 64 MB of disk space.
- Runs as a native service via systemd, rc.d or the Windows installer.

## Introduction

This is a personal project by Viktor Hlavaji (DaVieS), the author of nPulse.net.
nPulse.net is always willing to share knowledge and resources with others, and I have more than 10 years of experience building industry-class and enterprise-class software.

The number of daily attacks (not counting e-mail-based ones) has increased by 250% since 2020. Protecting services such as VNC, RDP, SMB, NFS and SSH is recommended, but it can be tricky.
My goal is to deliver quality products that prove you don't need an over-complicated network to stay safe.

For more information, please visit the website: [portguard.npulse.net](https://portguard.npulse.net)

## Screenshot

<img src="screenshots/demo.png" width="420" alt="Demo">

## License: Community Free-of-Charge Edition

- You may download, install and use this application free of charge and without limitations, including for commercial use.
- You may not modify, disassemble, resell or redistribute the binaries.
- You may publish screenshots and videos of the application for documentation, tutorials and how-tos.
- Please refer to the LICENSE file for more information.

## Cross-Platform Installation

### Minimum Requirements

- One of the following operating systems on the target machine:
  - FreeBSD 12 or later
  - Linux kernel 3.16 or later with glibc (libc6), on x86 (32/64-bit) or ARM64 (aarch64)
  - Windows 7 or later (with its own `setup.exe` installer)
- At least 64 MB of free space on `/var/lib` (or on your system drive) for the binaries
- A network interface

### On Windows

Windows has its own installer, `setup.exe`, so you don't need the shell steps below.

1. Log in to your Windows machine.
2. Download and extract the release ZIP file.
3. Open `installers\Windows` and run `setup.exe`.

### On Unix-like Systems

These steps apply to FreeBSD and Linux. On Linux, both x86 and ARM64 (aarch64) machines are supported.

#### 1) Log in to your machine and open a root shell

```
root@vmhost:~ #
```

#### 2) Download the latest release

On Linux:

```
wget https://portguard.npulse.net/release.zip
```

On FreeBSD:

```
fetch https://portguard.npulse.net/release.zip
```

#### 3) Extract the downloaded archive

```
unzip release.zip
```

```
Archive:  release.zip
   creating: release/
  extracting: release/CHANGELOG
  extracting: release/LICENSE
   creating: release/samples/
  extracting: release/samples/ip_allow.txt
  extracting: release/samples/index.php
  extracting: release/samples/main.conf
   creating: release/installers/
   creating: release/installers/FreeBSD/
   creating: release/installers/FreeBSD/lib/
  extracting: release/installers/FreeBSD/lib/freebsd.64
  extracting: release/installers/FreeBSD/lib/freebsd.32
  extracting: release/installers/FreeBSD/rc.conf.trackit
  extracting: release/installers/FreeBSD/setup.32
  extracting: release/installers/FreeBSD/setup.64
  extracting: release/installers/FreeBSD/trackit.init
   creating: release/installers/Linux/
   creating: release/installers/Linux/lib/
  extracting: release/installers/Linux/lib/centos.64
  extracting: release/installers/Linux/lib/centos.32
  extracting: release/installers/Linux/setup.64
  extracting: release/installers/Linux/trackit-portguard.service
  extracting: release/installers/Linux/setup.32
   creating: release/installers/Windows/
  extracting: release/installers/Windows/setup.exe
   creating: release/installers/OldLinux/
   creating: release/installers/OldLinux/lib/
  extracting: release/installers/OldLinux/lib/debian.64
  extracting: release/installers/OldLinux/lib/debian.32
  extracting: release/installers/OldLinux/setup.debian.32
  extracting: release/installers/OldLinux/setup.debian.64
  extracting: release/installers/OldLinux/trackit.init.debian
   creating: release/installers/RaspberryPI32/
   creating: release/installers/RaspberryPI32/lib/
  extracting: release/installers/RaspberryPI32/lib/debian.32
  extracting: release/installers/RaspberryPI32/setup.debian.32
  extracting: release/installers/RaspberryPI32/trackit.init.debian
```

#### 4) Run the installer for your platform

Change to the installers directory, list its contents, and run the matching setup script, for example `./FreeBSD/setup.64`:

```
cd release/installers && ls -la
./FreeBSD/setup.64
```

```
[N] 2023-01-26 12:07:38 | Kinga-Framework | 2023/01-11@build-229/FreeBSD64-L
[N] 2023-01-26 12:07:38 | Product Name    | Trackit-Client
[N] 2023-01-26 12:07:38 | Description     | Trackit-2023 PortGuard
[N] 2023-01-26 12:07:38 | License         | Licensed as Community/Free
[N] 2023-01-26 12:07:38 | Copyright       | Copyright for nPulse.net
[N] 2023-01-26 12:07:38 | Guardian | Create Process, PID: 52994
[N] 2023-01-26 12:07:38 | SW | VFS:BuiltIn Loaded
[N] 2023-01-26 12:07:38 | ThreadPool | 10/10 Threads initialised
[N] 2023-01-26 12:07:38 | LVM::MAIN | Initialising ..
[E] 2023-01-26 12:07:38 | CONF | Unable to load, file is not accessible: main.conf

----->>>    Please configure settings in main.conf file, then re-run this application!


[N] 2023-01-26 12:07:40 | SW | Program exited gracefully...
```

#### 5) Edit the configuration

Go to the installation directory (default: `/var/lib/nPulse/trackit-portguard`), then edit and save the `main.conf` configuration file.

#### 6) Start the service

Installation is now complete. You can start, stop or restart the service with `service` or `systemctl`:

```
service trackit-portguard restart
# or
systemctl restart trackit-portguard
```

### Sample Configuration

```ini
; Configuration file

core
{
        date_format = %Y/%m/%d  ; Date format, using the C API strftime()
        setuid_user = nobody    ; Unprivileged daemon user. Should not be `root`, although this is not enforced: you are the owner of your system
        time_format = %H:%M:%S  ; Time format, using the C API strftime()
        version = v32           ; Configuration file version
}

dns_auth
{
        dns_server_ip = 8.8.8.8         ; DNS server used for name resolution, instead of the system resolvers
        enable = no                     ; Enable this authentication type (yes/no)
        zone_1 = personal.dyndns.tld    ; DNS name whose A and AAAA records are fetched when a connection arrives; the right record type is chosen automatically
        zone_2 = personal2.dyndns.tld
        ; You can define up to 100 zones by adding an underscore and a number to the key (zone_1, zone_2, ...).
}

http_auth
{
        enable = no
        url = https://auth.realm.server.tld/?IP=$IP
        verfyTLS = yes
}

proxy_1 ; You can define up to 100 proxy groups by adding an underscore and a number to the section name (proxy_1, proxy_2, ...).
{
        auth_target = 127.0.0.1:22  ; Target for authenticated connections
        unauth_target = disable     ; Target for unauthenticated connections; "disable" refuses them

        auto_blacklist_sec = 600         ; Too many connections or any other harmful behaviour gets the source blacklisted for this many seconds
        enable = no                      ; Enable this proxy (yes/no)
        idle_timeout_ms = 60000          ; The connection is reset after this many milliseconds without any traffic
        ipv4_listen = 0.0.0.0            ; IPv4 listen address; leave empty to disable
        ipv6_listen = ::                 ; IPv6 listen address; leave empty to disable
        max_connections_per_ip = 20      ; Maximum number of concurrent connections from a single IP address
        min_wait_retry = 25              ; After a denied connection, further attempts are denied for this long; each new attempt restarts the countdown (default: 60 seconds)
        port = 2222                      ; TCP port to listen on
}

proxy_2 ; Sends all HTTP traffic to the built-in web_auth login page until the client authenticates, then passes it to the local web server
{
    auth_target = 127.0.0.1:8080      ; Target for authenticated connections
    unauth_target = web_auth          ; Unauthenticated connections go to the address and port defined in the web_auth section

    auto_blacklist_sec = 600    ; Too many connections or any other harmful behaviour gets the source blacklisted for this many seconds
    enable = no                 ; Enable this proxy (yes/no)
    idle_timeout_ms = 60000     ; The connection is reset after this many milliseconds without any traffic
    ipv4_listen = 0.0.0.0       ; IPv4 listen address; leave empty to disable
    ipv6_listen = ::            ; IPv6 listen address; leave empty to disable
    max_connections_per_ip = 50 ; Maximum number of concurrent connections from a single IP address
    port = 80                   ; TCP port to listen on
}

proxy_3 ; Sends all HTTPS traffic to a public server until the client authenticates, then to the private (authenticated) web server
{
    auth_target = private.webserver.tld:443    ; Target for authenticated connections
    unauth_target = public.webserver.tld:443   ; Target for unauthenticated connections

    auto_blacklist_sec = 600    ; Too many connections or any other harmful behaviour gets the source blacklisted for this many seconds
    enable = no                 ; Enable this proxy (yes/no)
    idle_timeout_ms = 60000     ; The connection is reset after this many milliseconds without any traffic
    ipv4_listen = 0.0.0.0       ; IPv4 listen address; leave empty to disable
    ipv6_listen = ::            ; IPv6 listen address; leave empty to disable
    max_connections_per_ip = 50 ; Maximum number of concurrent connections from a single IP address
    port = 443                  ; TCP port to listen on
}

proxy_4 ; Terminates HTTPS (TLS) and forwards to a plain HTTP target, adding TLS to an unencrypted service
{
    auth_target = 172.16.0.2:80 ; Non-TLS target
    auto_blacklist_sec = 600
    enable = no
    idle_timeout_ms = 60000
    ipv4_listen = 0.0.0.0
    ipv6_listen = ::
    max_connections_per_ip = 50
    port = 443
    ssl_cert = ssl/cert.pem    ; TLS certificate (.crt, .pem), relative or absolute path
    ssl_chain = ssl/chain.pem  ; TLS full chain (.crt, .pem), relative or absolute path
    ssl_key = ssl/pkey.pem     ; TLS private key; password-protected keys are not supported
    unauth_target = web_auth
    use_ssl = yes              ; Force TLS/SSL
}

proxy_5 ; Advanced example: filtering RDP traffic
{
    auth_target = winserver.tld:3389
    auto_blacklist_sec = 600
    enable = yes
    idle_timeout_ms = 60000
    ipv4_listen = 0.0.0.0
    ipv6_listen = ::
    max_connections_per_ip = 5
    max_connections_per_minute = 3 ; Maximum number of connections per minute before the source is banned
    min_wait_retry = 25
    port = 3389
    unauth_target = 192.168.1.250:3389

    debug_first_bytes = 39 ; Log the first 39 bytes (for debugging only!)
    match_first_bytes = 030000 ; The first packet must start with these 3 bytes (hexadecimal)
    ;match_first_datalen = 19 ; The first packet must be exactly 19 bytes long
    match_first_datalen = 19-47 ; The first packet must be between 19 and 47 bytes long
    drop_packet_if_contains = 3d 68 65 6c 6c 6f ; Drop the connection if the first packet contains "=hello" (hexadecimal)
    connection_delay = 2000 ; Initial delay: wait 2000 ms (2 seconds) before passing the connection through
}

security
{
        api_key = DBE4A775C1509CEAA36A8404C8F227108D74EF0722446E184EF43AABB2135AF0  ; Not used yet, reserved for future use; do not remove
        secret = E259D52C84A5B619164C5302C3B30BCCDE938A12BC102F3C521040698845FC42   ; Not used yet, reserved for future use; do not remove
}

text_auth
{
        enable = no    ; Enable this authentication type (yes/no)
        file = ips.txt ; Text file (relative or absolute path) listing trusted IP addresses, one per line; subnets are also supported
}

trackit_global_auth ; For enterprise users
{
        enable = no
        trackit_api_url = trackit.api.company.tld:3030/trackit_global_api_key
}

trackit_prefix_auth ; For enterprise users
{
        enable = no
        trackit_api_url = trackit.api.company.tld:3030/prefix/prefix_api_key
}

web_auth
{
        auto_blacklist_sec = 600      ; Too many connections or any other harmful behaviour gets the source blacklisted for this many seconds
        enable = no                   ; Enable this authentication type (yes/no)
        force_ssl = no                ; Force HTTPS connections
        ipv4_listen = 0.0.0.0         ; IPv4 listen address; leave empty to disable
        ipv6_listen = ::              ; IPv6 listen address; leave empty to disable

        ; Language section begin
        lang_access_denied = Access is denied
        lang_login_success = Login Accepted
        lang_login_text = Secure Login
        lang_login_text_auth = Your token is valid until [EXPDATE]
        lang_login_text_unauth = Please authorize yourself
        lang_password_text = Enter Password
        ; Language section end

        max_connections_per_ip = 50 ; Maximum number of concurrent connections from a single IP address
        password = SIcK7zIQ         ; Plain-text access password
        port = 8080                 ; Web server port
        session_duration_min = 15   ; After a successful login, the IP address stays trusted for this many minutes
        ssl_cert = ssl/cert.pem     ; TLS certificate (.crt, .pem), relative or absolute path
        ssl_chain = ssl/chain.pem   ; TLS full chain (.crt, .pem), relative or absolute path
        ssl_key = ssl/pkey.pem      ; TLS private key; password-protected keys are not supported
        use_ssl = yes               ; Enable TLS/SSL
}
```