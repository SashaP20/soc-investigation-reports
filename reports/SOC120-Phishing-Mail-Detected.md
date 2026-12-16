# SOC120 - Phishing Mail Detected - Internal to Internal


## 1. Alert Details
![Alert Details](../images/SOC120/alert-details.png)

- SMTP Address: 172.16.20.3
- Sender: john@letsdefend[.]io
- Recipient: susie@letsdefend[.]io
- Device Action: Allowed


## 2. Email Analysis
![Email Details](../images/SOC120/email-details.png)
- Content: short, benign message asking to arrange a meeting.
- Attachment: none.
- Links: none.


## 3. Verdict
- verdict: False Positive. Legitimate internal email with no attachment, no links and no suspicious content.
