# Phishing-Email-Analyser
I checked an email from my Spam folder to see if it was phishing.

## 1. Email Headers
The sender is no-reply@sampark.gov.in. SPF, DKIM and DMARC passed.
![Headers](Headers.png)

## 2. Link Check
The "View in browser" link goes to jan-sampark.nic.in.VirusTotal 
result: [number] of [total] flagged it.
![Link](Link.png)

## 3. Phishing Indicators
I saw no request for a password, OTP or money in the visible email.It was in Spam because I had unsubscribed.
![Email](Indicators.png)

## Verdict
Likely legitimate.

## What I Learned
An email in the Spam folder is not always phishing. I learned to check headers and links before deciding.
