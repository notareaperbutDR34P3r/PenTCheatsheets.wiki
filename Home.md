# Convenient commands for your pentesting needs / red-teaming, OSCP and CTFs.

## Reconnaissance / Enumeration

### Extracting Live IPs from Nmap Scan

`nmap 10.1.1.1 --open -oG scan-results; cat scan-results | grep "/open" | cut -d " " -f 2 > exposed-services-ips`

### Simple Port Knocking

`for x in 7000 8000 9000; do nmap -Pn –host_timeout 201 –max-retries 0 -p $x 1.1.1.1; done`



