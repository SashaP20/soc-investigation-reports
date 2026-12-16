# SOC140 - Phishing Mail Detected - Suspicious Task Scheduler

## 1. Alert Details
![SOC140 alert details](../images/SOC140/alert-details.png)
- SMTP Address: 189.162.189.159
- Device Action: Blocked
- Email Address: aaronlou@cmail.carleton.ca
- Destination Address: mark@letsdefend.io
- Event Time: 2021-03-21 12:26:57 (UTC+3)

## 2. Email Analysis
![Email details](../images/SOC140/email-details.png)
- Content: generic, urgent message ("Open it now") with the password "infected"; suspicious.
- Attachment: 72c812cf21909a48eb9cceb9e04b865d
- Email Security action: Unknown (Delivery not confirmed).

## 3. Attachment Analysis
![VirusTotal Detection](../images/SOC140/virustotal-detection.png)
