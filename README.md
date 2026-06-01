# Cyber Security Internship - Task 2: Phishing Email Analysis

## Objective
To analyze a suspicious email sample, identify key phishing indicators, and understand the core concepts of email-based social engineering[span_2](start_span)[span_2](end_span).

---

## 📧 Phishing Email Sample (Analyzed)

- **Subject:** URGENT: Your Bank Account Has Been Suspended!
- **Sender:** Security Team <support@bänk-of-america-security-update.com>
- **To:** victim@user.com
- **Date:** June 1, 2026

### Email Body:
> Dear Customer,
>
> We detected unusual login attempts on your account from an unknown IP address. For your security, your online access has been temperorily suspended.
>
> You must verify your identity within 24 hours, otherwise your account will be permanently locked and a fine of $150 will be charged.
>
> Please click the link below to update your credentials immediately:
> [Click Here to Verify Your Account] (Hidden Destination URL: `http://www.total-scam-website.com/login.php`)
>
> Thank you,
> Customer Care Service

---

## 🔍 Identified Phishing Indicators (Traits)

Based on the guidelines in "task 2.pdf", here are the specific phishing traits found in the email above[span_3](start_span)[span_3](end_span):

1. **Spoofed Sender Address & Look-alike Domain:**
   The domain `bänk-of-america-security-update.com` uses a homograph attack (the character 'ä' instead of 'a') to trick users into thinking it is from a legitimate bank[span_4](start_span)[span_4](end_span).

2. **Urgent and Threatening Language:**
   The email creates artificial panic by using phrases like *"within 24 hours"*, *"permanently locked"*, and threatening a *"fine of $150"* to force the user to act without thinking[span_5](start_span)[span_5](end_span).

3. **Spelling and Grammar Errors:**
   The word `temperorily` is misspelled (correct spelling is *temporarily*). Standard corporate emails from major banks rarely contain such obvious typos[span_6](start_span)[span_6](end_span).

4. **Mismatched URL (Hyperlink Discrepancy):**
   While the display text says `Click Here to Verify Your Account`, hovering over the link reveals that it actually redirects to a completely different, malicious external site: `http://www.total-scam-website.com/login.php`[span_7](start_span)[span_7](end_span).

---

## 💬 Interview Questions & Answers

### 1. What is phishing?
Phishing is a form of cyberattack where attackers impersonate legitimate organizations (like banks, government agencies, or popular services) via email, text, or malicious websites to trick individuals into revealing sensitive information[span_8](start_span)[span_8](end_span).

### 2. How to identify a phishing email?
A phishing email can be identified by checking for look-alike sender domains, mismatched hyperlinks, spelling/grammar mistakes, generic greetings, and language that creates extreme urgency or fear[span_9](start_span)[span_9](end_span).

### 3. What is email spoofing?
Email spoofing is the creation of email messages with a forged sender address[span_10](start_span)[span_10](end_span). It is designed to mislead the recipient into thinking the email originated from a trusted source[span_11](start_span)[span_11](end_span).

### 4. Why are phishing emails dangerous?
They are dangerous because they can lead to credential theft (passwords), financial loss, identity theft, and can serve as a entry point for installing malware or ransomware on a system or network[span_12](start_span)[span_12](end_span).

### 5. How can you verify the sender’s authenticity?
You can verify authenticity by closely inspecting the sender's actual domain name, contacting the organization directly through official phone numbers/websites, and checking email authentication records like SPF (Sender Policy Framework), DKIM, and DMARC[span_13](start_span)[span_13](end_span).

### 6. What tools can analyze email headers?
Email headers can be analyzed using free online header analyzer tools such as MXToolbox Email Header Analyzer, Google Admin Toolbox Messageheader, and Microsoft Message Header Analyzer[span_14](start_span)[span_14](end_span).

### 7. What actions should be taken on suspected phishing emails?
Do not click on any links, do not open or download any attachments, report the email to your organization's IT security team (or use the built-in 'Report Phishing' option in your email client), and permanently delete the email[span_15](start_span)[span_15](end_span).

### 8. How do attackers use social engineering in phishing?
Attackers use social engineering by manipulating human psychology[span_16](start_span)[span_16](end_span). They exploit emotions like fear (account suspension), greed (winning a lottery), or curiosity (fake package tracking) to trick the victim into bypassing standard security practices[span_17](start_span)[span_17](end_span).

---
*Task completed as per the guidelines of Elevate Labs Cyber Security Internship[span_18](start_span)[span_18](end_span).*

README.md
