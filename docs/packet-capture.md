# Packet captures when the logs lie

Logs tell you what a program thought happened. A capture tells you what actually
crossed the wire. They disagree more often than you'd expect.

Two problems this solves immediately:

- **"It resolves but won't connect."** DNS answered, so the name is fine. The
  failure is a TCP reset, a firewall drop, or a TLS handshake against the wrong
  certificate.
- **"The device shouldn't be talking to that."** A smart plug, a camera, or a TV
  phoning somewhere you didn't configure.

## The three commands worth memorising

```bash
# what can I capture on?
tshark -D

# narrow at capture time. This is the important discipline: filter in the
# kernel, not in the display filter, or you'll capture the whole LAN and
# then have to read it.
tshark -i <iface> -f "port 53" -a duration:30

# decode one conversation in full
tshark -i <iface> -Y "dns" -V
```

## Reading a result without drowning

```bash
# protocol breakdown of a capture file - always start here
tshark -r capture.pcapng -q -z io,phs

# just the DNS questions, no answers
tshark -r capture.pcapng -Y "dns.flags.response == 0" \
  -T fields -e frame.number -e ip.src -e dns.qry.name

# what a host is resolving over time
tshark -r capture.pcapng -Y "dns" -T fields -e dns.qry.name | sort | uniq -c | sort -rn
```

The last one is the one that surprises people. A single device resolving a
telemetry domain every 30 seconds is obvious in that output and invisible in
application logs.

## Rules I hold to

- **Filter at capture time.** `-f` is a BPF filter evaluated in the kernel. `-Y`
  is a display filter applied after everything is already in memory. Use `-f`
  when you know what you're looking for; use `-Y` only when you deliberately want
  the context.
- **Always cap it.** `-a duration:N` or `-c N`. An uncapped capture on a busy
  interface fills a disk faster than you think.
- **Never publish a capture.** A pcap contains real addresses, MAC addresses,
  hostnames, DNS history and, on a shared network, other people's traffic
  including family members'. Write about what you learned from it. Don't ship it.
- **Screenshots are the same problem.** A screenshot of Wireshark has the same
  addresses in it, plus a window title. If you need a visual, build a capture
  against a synthetic interface or redact it properly.

## The permission bit that trips people up

Packet capture needs privileges. Modern packages grant `dumpcap` file
capabilities rather than making it setuid root:

```bash
getcap /usr/bin/dumpcap
# cap_net_admin,cap_net_raw=eip
```

If `tshark` says *"Couldn't run dumpcap in child process: Permission denied"*,
the fix is group membership, not `sudo`:

```bash
sudo usermod -aG wireshark "$USER"
```

Group membership is evaluated at login. The current shell won't see it — start a
new session before concluding the fix didn't work.
