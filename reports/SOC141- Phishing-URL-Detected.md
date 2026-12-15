![SOC141 alert details](../images/SOC141/alert-details.png)

##1. Alert Details
- Username: ellie
- Hostname: EmilyComp
- Source IP: 172.16.17.49
- User agent: Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/79.0.3945.88 Safari/537.36
- Request URL: http://mogagrocol.ru/wp-content/plugins/akismet/fv/index.php?email=ellie@letsdefend.io
- Device Action: Allowed
- Destination Address: 91.189.114.8
- Destination Hostname: mogagrocol.ru


##2. Log Analysis
I search Log Management for the destination IP 91.189.114.8 to check whether other hosts connected to it and to review the connection details.

Proxy Log:
![Proxy Log](../images/SOC141/log-proxy.png)

Firewall Log:
![Proxy Log](../images/SOC141/log-firewall.png)

**findings:**
- 2 events found.
- Both originate from 172.16.17.49 (EmilyComp), source port 55662, destination port 80.
- The firewall and proxy logs show the same connection.
- No other internal host connected to this destination.
  
