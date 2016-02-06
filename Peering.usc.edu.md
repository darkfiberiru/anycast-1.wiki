**COPIED OFF WEBSITE peering.usc.edu**

Peering with Us

PEERING is a system that enables safe, secure, and tightly controlled access for researchers and educators to the Internet routing system. The system is in part funded by grants from NSF and GENI. Learn more about the PEERING testbed here.

PEERING has points of prescence (PoPs) at multiple Internet Exchange Points and universities. We have an open peering policy, and welcome peering requests from all organizations. Our 95th percentile traffic utilization is very low (often zero when no experiments are running), and we can cap our traffic towards peers as required.

Setting up a Peering Session

Peering ASN:
47065 (we control 6 other ASNs as well, see below)

IXP Peering Fabric IP Addresses:
Amsterdam Internet Exchange (AMS-IX)
80.249.208.45 (IPv4)
2001:7f8:1::a504:7065:1 (IPv6)

Phoenix-IX
206.41.105.42 (IPv4)
2001:504:3B::42 (IPv6)

Announcement Notes
Announcements for the prefixes we control can originate from our peering ASN (47065) or any of 47065's downstream ASNs (61574, 61575, 61576, 263842, 263843, and 263844).
In some cases, we may execute experiments in which we include another organization's ASN in an announced AS path (known as AS path poisoning). However, we will originate all announcements from one of our ASNs, and any poisoned ASN will be surrounded by our own ASNs.

Preferred Filters (Cisco / Quagga-style, support all announcements described above)

ip as-path access-list PEERING-ASES permit ^47065$
ip as-path access-list PEERING-ASES permit ^47065_(.+_)*(47065|61574|61575|61576|263842|263843|263844)$

ip prefix-list PEERING-IPS permit 184.164.224.0/19 le 32
ip prefix-list PEERING-IPS permit 138.185.228.0/22 le 32
ip prefix-list PEERING-IPS permit 204.9.168.0/22 le 32
ipv6 prefix-list PEERING-IPS-V6 permit 2804:269c::/32 le 64
ASNs and IP Resources

ASNs:
We establish all peering sessions from ASN 47065.
We control 6 additional ASNs: 61574, 61575, 61576, 263842, 263843, 263844.
Any of our 7 ASNs can orignate announcements for the prefixes listed below.

Prefixes:
We control 3 IPv4 prefixes, and 1 IPv6 prefix:
184.164.224.0/19
138.185.228.0/22
204.9.168.0/22
2804:269c::/32
