|Topic|Key concepts|Reading|Hands-on / exercise|Status|
|---|---|---|---|---|
|The stack|OSI vs TCP/IP layers, what each layer does|Kurose ch. 1|Draw the stack from memory; identify which layer each tool works at|Not started|
|TCP vs UDP|3-way handshake, reliability mechanisms, when to use UDP|Kurose ch. 3|Use tcpdump or Wireshark to capture a TCP handshake|Not started|
|HTTP/HTTPS|Methods, status codes, headers, cookies, HTTP/1.1 vs /2 vs /3, TLS handshake|MDN HTTP docs + Kurose ch. 2|curl -v https://google.com — read everything it shows|Not started|
|DNS & load balancing|Recursive vs authoritative, record types (A, AAAA, CNAME, MX), L4 vs L7 LB|Julia Evans How DNS Works zine|dig +trace google.com — walk through the output|Not started|
|Latency & throughput|Jeff Dean numbers, RTT, why CDNs help, geographic latency|Memorize "Latency Numbers Every Programmer Should Know"|Time a few cross-region requests yourself with curl -w|Not started|
|Practical debugging toolkit|curl, dig, traceroute, ss, tcpdump, Wireshark|man pages + a Julia Evans zine on each|Capture and inspect 10 minutes of your own browser traffic|Not started|

## Progress

- [ ] The stack
- [ ] TCP vs UDP
- [ ] HTTP/HTTPS
- [ ] DNS & load balancing
- [ ] Latency & throughput
- [ ] Practical debugging toolkit