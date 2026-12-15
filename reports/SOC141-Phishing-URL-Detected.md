# SOC141 - Phishing URL Detected

![SOC141 alert details](../images/SOC141/alert-details.png)

## 1. Alert Details
- Username: ellie
- Hostname: EmilyComp
- Source IP: 172.16.17.49
- User agent: Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/79.0.3945.88 Safari/537.36
- Request URL: hxxp://mogagrocol[.]ru/wp-content/plugins/akismet/fv/index.php?email=ellie@letsdefend.io
- Device Action: Allowed
- Destination Address: 91.189.114.8
- Destination Hostname: mogagrocol[.]ru


## 2. Log Analysis
I search Log Management for the destination IP 91.189.114.8 to check whether other hosts connected to it and to review the connection details.

Proxy Log:
![Proxy Log](../images/SOC141/log-proxy.png)

Firewall Log:
![Firewall Log](../images/SOC141/log-firewall.png)

**findings:**
- 2 events found.
- Both originate from 172.16.17.49 (EmilyComp), source port 55662, destination port 80.
- The firewall and proxy logs show the same connection.
- No other internal host connected to this destination.


## 3. URL Analysis

  ![VirusTotal URL request](../images/SOC141/virustotal-url.png).
  - The request URL was analyzed in virustotal: 11/93 vendors flagged it as malicious
  - The scan shows the domain currently resolving to 195.24.68.4 this differs from the IP seen in the 2021 logs. which is expected as DNS records change over time.
  - Verdict: Malicious.


 ## 4. Access Verification
 The malicious URL was accessed from the internal network. The proxy allowed the request, and both proxy and firewall logs show the connection from EmilyComp(172.16.17.49)

## 5. Containment
![EDR containment](../images/SOC141/edr-containment.png).

The affected host EmilyComp (172.16.17.49) was isolated from the network.


## 6. Indicators of compromise
- URL: hxxp://mogagrocol[.]ru/wp-content/plugins/akismet/fv/index.php?email=ellie@letsdefend.io
- Domain: mogagrocol[.]ru
- IP: 91.189.114.8 (seen in 2021 logs)
- IP: 195.24.68.4 (current resolution)

## 7. Verdict
True Positive. User ellie (EmilyComp, 172.16.17.49) accessed a phishing URL on mogagrocol[.]ru (91.189.114.8). The proxy allowed the request, and proxy and firewall logs confirm the connection. VirusTotal flagged the URL as malicious (11/93).
No other internal host connected to this destination.
The host was contained via EDR. IOCs were added as articacts.

