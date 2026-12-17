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





