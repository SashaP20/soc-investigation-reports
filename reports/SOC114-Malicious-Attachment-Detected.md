# SOC114 - Malicious Attachment Detected - Phishing Alert

## 1. Alert Details
![Alert Details](../images/SOC114/alert-details.png)

- Email Subject: Invoice
- Sender: accounting@cmail[.]carleton[.]ca
- Recipient: richard@letsdefend[.]io
- SMTP Address: 49.234.43[.]39
- Device Action: Allowed
- MITRE ATT&CK: T1598.001

## 2. Email Analysis
![Email Details](../images/SOC114/email-details.png)

- Content: suspicious message, attachment with password "infected".
- Attachment: c9ad9506bcccfaa987ff9fc11b91698d
- Email Security action: Unknown

## 3. Attachment Analysis
![Attachment Analysis](../images/SOC114/virustotal-analysis.png)

- VirusTotal: 36/62 vendors flagged the file as malicious
- Exploit: CVE-2017-11882 (Microsoft Office Equation Editor); the file drops and executes another file.
- Verdict: Malicious

![VirusTotal relations](../images/SOC114/virustotal-relations.png)

- Contacted URL: hxxp://andaluciabeach[.]net/image/network.exe
- Contacted domain: www.andaluciabeach[.]net


## 4. Delivery and Execution check

- device action is allowed, so the email was delivered to the recipient.
- The malicious email was deleted from the recipient's mailbox.

![Raw log](../images/SOC114/raw-log.png)
![Log Management proxy event](../images/SOC114/log-management.png)

- Log Management shows a Proxy sent from 172.16.17[.]45 at 2021-01-31 15:15:45 to 5.135.143[.]133:433
- The raw log shows EQNEDT32.EXE (parent process: excel.exe) sending a GET request to hxxp://andaluciabeach[.]net/image/network.exe; the request was allowed.
- Result: Opened. The attachment was opened and exploited
  
## 5. Containment

![EDR containment](../images/SOC114/edr-containment.png)

- Host 172.16.17[.]45 was isolated using EDR.
  

## 6. Indicators of Compromise
- Sender: accounting@cmail[.]carleton[.]ca
- Sender Domain: cmail[.]carleton[.]ca
- SMTP IP: 49.234.43[.]39
- MD5: c9ad9506bcccfaa987ff9fc11b91698d
- SHA-256: 44e65a641fb970031c5efed324676b5018803e0a768608d3e186152102615795
- URL: hxxp://andaluciabeach[.]net/image/network.exe
- Domain: www.andaluciabeach[.]net
- Victim host: 172.16.17[.]45

## 7. Verdict and Recommendations

- Verdict: True Positive. Phishing email with a malicious attachment exploiting CVE-2017-11882; the host requested the payload URL. host contained.
- Recommendations:
- Block the sender, sender domain and the file hash.
- Investigate the contained host for network.exe or other dropped files before reconnecting it.
- Patch Microsoft Office against CVE-2017-11882.
