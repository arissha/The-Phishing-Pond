# TryHackMe — The Phishing Pond — Writeup

## Introduction
This is a write-up for TryHackMe's **The Phishing Pond** Room. This document serves as a comprehensive walkthrough outlining the practical core skills needed to successfully evaluate email security headers, attachment formats, and body structures to complete the exercise. 



---

## Tools / Skills Needed
* Phishing email analysis
* Domain verification and indicator of compromise (IoC) detection
* Security awareness defense validation

This room functions as a practical quiz designed to test our capability to identify phishing emails. To begin, launch the target instance machine on TryHackMe and navigate to the provided internal training URL.

<img width="388" height="398" alt="image" src="https://github.com/user-attachments/assets/c51924bc-0ee5-4d0a-958d-ec048e0cddeb" />


We launch the URL and are then greeted with a welcome page which gives us all the information we need to start the training.

---

## Walkthrough

### Level 1: Legit (This Is Not Phishing)
* **Indicators:** The email originates from a fully authenticated internal domain matching the target recipient structure. The message is entirely informational, tracking standard sprint progress with no artificial urgency markers or active links.
<br>
[Level 1 Screen]
<br>
<img width="476" height="223" alt="image" src="https://github.com/user-attachments/assets/9b2b9b5c-855d-4dd5-9be2-6b532c992eae" />


---

### Level 2: Phishing
* **Indicators:** The text explicitly requests the user to download an external file attachment and manually enable system macros to view hidden text contents. This represents a classic delivery mechanism for malicious binary payloads.
* **Core Reason Selected:** *Asks to enable macros in an attachment*

[Level 2 Screen]
<br>
<img width="460" height="220" alt="image" src="https://github.com/user-attachments/assets/d2eb3233-4112-48fb-a806-74a114a74e53" />



---

### Level 3: Legit (This Is Not Phishing)
* **Indicators:** Sent via an authorized organizational alias regarding a routine physical company event. The body lacks manipulative transactional links or document download requirements.

[Level 3 Screen]
<br>
<img width="469" height="197" alt="image" src="https://github.com/user-attachments/assets/28c899fe-6847-4974-b0e8-21bbdf75958d" />

---

### Level 4: Legit (This Is Not Phishing)
* **Indicators:** Standard administrative service advisory notice sent from a legitimate internal infrastructure email address warning about weekend system maintenance. No critical data or user actions are solicited.

[Level 4 Screen] <br>

<img width="469" height="197" alt="image" src="https://github.com/user-attachments/assets/b0ea3220-db32-4700-b2d8-a383fa999ed9" />

---

### Level 5: Phishing
* **Indicators:** Strong presence of artificial urgency constraints ("within 48 hours") combined with an external, unverified system domain structure hosting a foreign URL designed strictly for credential harvesting.

[Level 5 Screen] <br>
<img width="459" height="194" alt="image" src="https://github.com/user-attachments/assets/eeeb75b9-eb9c-4b71-afc1-0d69af81b089" />




---

### Level 6: Legit (This Is Not Phishing)
* **Indicators:** Low-risk peer-to-peer internal conversation layout matching a verified corporate email format without malicious anchors or external action requests.

[Level 6 Screen] <br>
<img width="469" height="214" alt="image" src="https://github.com/user-attachments/assets/e5202a76-fb21-495a-b123-a5703da76331" />


---

### Level 7: Phishing
* **Indicators:** An invoice notice wrapped inside a compressed zip archive requiring password extraction followed by an explicit request to run macros. This is a signature defensive evasion strategy to slip past corporate automated firewall filters.
* **Core Reason Selected:** *Contains an attachment and asks to enable macros*

[Level 7 Screen]
<br>
<img width="460" height="194" alt="image" src="https://github.com/user-attachments/assets/d37e615a-5f27-4feb-93f6-6e117c7872a0" />
<br>
<img width="469" height="250" alt="image" src="https://github.com/user-attachments/assets/0e7e638e-3578-4377-a45b-4052ede061cf" />


---

### Level 8: Phishing
* **Indicators:** Untrusted recruitment domain requesting critical Personally Identifiable Information (PII), national ID data, and corporate banking credentials prior to any verified internal application infrastructure setup.
* **Core Reason Selected:** *Asks for sensitive personal identification and banking details*

[Level 8 Screen]
<br>
<img width="465" height="208" alt="image" src="https://github.com/user-attachments/assets/7020af88-56eb-4365-8acd-a970be2fb661" />
<br>
<img width="469" height="263" alt="image" src="https://github.com/user-attachments/assets/2a232297-c316-4c39-9409-6dee28a42439" />


---

### Level 9: Phishing
* **Indicators:** Financial transaction baiting demanding rapid bill settlements via an unverified external hyperlinked payment gateway processor.

[Level 9 Screen]
<br>
<img width="449" height="182" alt="image" src="https://github.com/user-attachments/assets/06826f74-9bb9-433c-8d51-7768ee99fec2" />



---

### Level 10: Legit (This Is Not Phishing)
* **Indicators:** Official communication from the verified internal team alias (`events@tryhackme.com`) outlining an organizational security conference invitation. The structure lists genuine networking events and keynote information, requesting a standard internal RSVP with no malicious redirects.
![Level 10 Screen]
<br>
<img width="459" height="185" alt="image" src="https://github.com/user-attachments/assets/b24498b6-cda2-45e4-b4f3-5304fd2b4631" />


---

## Flag Capture
Congratulations! You have successfully completed the testing sequence and navigated the evaluation engine with zero structural failures to output the final flag.

* **Captured Flag:** `THM{i_phish_you_not}`

<br>
<img width="767" height="689" alt="image" src="https://github.com/user-attachments/assets/c48bea68-7194-41d3-88bf-ce9946ab9387" />
