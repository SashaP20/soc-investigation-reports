# SOC140 - Phishing Mail Detected - Suspicious Task Scheduler

## 1. Alert Details
![SOC140 alert details](../images/SOC140/alert-details.png)
- SMTP Address: 189.162.189[.]159
- Device Action: Blocked
- Email Sender: aaronlou@cmail.carleton[.]ca
- Recipient: mark@letsdefend.io
- Event Time: 2021-03-21 12:26:57 (UTC+3)

## 2. Email Analysis
![Email details](../images/SOC140/email-details.png)
- Content: generic, urgent message ("Open it now") with the password "infected"; suspicious.
- Attachment: 72c812cf21909a48eb9cceb9e04b865d
- Email Security action: Unknown (Delivery not confirmed).

## 3. Attachment Analysis
![VirusTotal Detection](../images/SOC140/virustotal-detection.png)
- SHA-256: 39fb927c32221134a423760c5d1f58bca4cbbcc87c891c79e390a22b63608eb4
- VirusTotal: 32/62 vendors flagged the file as malicious
- Verdict: Malicious


## 4. Delivery check
- Device action in the alert is blocked, so the email was not delivered to the recipient.
- The Email Security view lists the action as unknown; no evidence of delivery or user interaction was found.
- No containment was required.


## 5. IOCs
- Sender: aaronluo@cmail.carleton[.]ca
- Sender domain: cmail.carleton[.]ca
- SMTP IP: 189.162.189.159
- MD5: 72c812cf21909a48eb9cceb9e04b865d
- SHA256: 39fb927c32221134a423760c5d1f58bca4cbbcc87c891c79e390a22b63608eb4

## 6. Verdict and Recommendations
- Verdict: True Positive. Phishing email with a malicious password-protected attachment, blocked before delivery.
- Recommendations:
  - Block the sender, the sender domain and the file hash.
  - Confirm in Email Security that no copy reached other mailboxes.
  - Remind users not to open attachments from unknown senders.
