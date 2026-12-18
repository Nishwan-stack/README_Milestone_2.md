# Milestone 2: Everyday Security and Phishing Checks

**Project:** EdBytes Cybersecurity Internship  
**Milestone:** 2  
**Purpose:** Identify phishing warning signs, practise everyday account-security habits, and test password hashing with dummy data.

> **Safety note:** All examples and values in this report are fictional. No real accounts, passwords, personal information, or financial data were used.

## 1. Fictional Message Analysis

### Message 1: Urgent Payment Request

- **Fictional message:** A message demands urgent payment to a bank account that does not match the expected recipient.
- **Suspicious feature:** The urgent payment demand and mismatched bank-account details may be signs of payment fraud or phishing.
- **Uncertainty:** A genuine organisation may sometimes change payment details, but the change must be confirmed independently using a previously known, trusted contact method. Do not rely on the contact details in the suspicious message.

### Message 2: College Password Request

- **Fictional message:** A message claiming to be from a college asks for the user's password through `college-login.example.invalid`.
- **Suspicious feature:** It requests a password through an unfamiliar domain. Legitimate support staff should not ask users to disclose their passwords.
- **Uncertainty:** The message might be related to a genuine college login issue, but the sender and domain are not verified. Contact the college through its known official website or help desk instead.

### Message 3: Unexpected Invoice Attachment

- **Fictional message:** An unexpected attachment claims to be an invoice.
- **Suspicious feature:** The attachment was not expected and could contain malicious content or lead to a fraudulent payment request.
- **Uncertainty:** A real supplier may send an invoice unexpectedly, so the sender and invoice should be confirmed through a known contact channel. Do not open the attachment until it has been verified.

## 2. Personal-Security Checklist

1. **Unique passwords:** Use a password manager to generate and store a different, strong password for every account.
2. **Multi-factor authentication (MFA):** Enable app-based MFA on important accounts wherever possible. Prefer phishing-resistant methods when available.
3. **Software updates:** Keep operating systems, browsers, and applications updated. Enable automatic security updates where practical.
4. **Link checks:** Inspect the actual destination before opening a link. When in doubt, type the organisation's known official address into the browser instead of following the message link.
5. **Account recovery:** Keep recovery email addresses current and store backup recovery codes securely. Never share recovery codes with anyone.

## 3. Testing — Dummy Data Only

The supplied `hash-demo.py` uses Python's standard library to demonstrate PBKDF2-HMAC-SHA256 password hashing with randomly generated salts. The tests below use only dummy values.

### Ordinary Case: Correct Dummy Password

- **Dummy password:** `dummy-practice-value`
- **What I checked:** The hash generated from the correct dummy value and the same salt was compared with the stored demonstration hash.
- **Expected result:** Verification returns `True`.
- **Result:** PASS — the correct dummy value matched.
- **What I learned:** Verification succeeds when the correct value and the same salt are used.

### Boundary / Failure Case: Incorrect Dummy Password

- **Dummy password entered:** `wrong-dummy`
- **What I changed:** I replaced the correct dummy value with an incorrect value while keeping the comparison salt the same.
- **What I checked:** Whether the incorrect value produced a matching hash.
- **Expected result:** Verification returns `False`.
- **Result:** PASS — the incorrect dummy value did not match.
- **What I learned:** A wrong password should fail verification. The demonstration also generates two different random salts, so the same password produces different hashes when different salts are used.

### Other Observations from the Script

- `Different salts: True` — two independently generated salts are different.
- `Different hashes: True` — the same dummy password produces different derived hashes with those different salts.
- `Correct value: True` — the correct dummy value verifies with its original salt.
- `Wrong value: False` — the incorrect dummy value does not verify.

**Note:** This is an educational demonstration, not a complete production authentication system.

## 4. Conclusion

In this milestone, I reviewed three fictional messages and identified warning signs while recognising that a message's appearance alone does not prove who sent it. I prepared five practical personal-security actions and tested password hashing with dummy data. The tests showed why random salts and correct password verification are important.

## 5. Submission Safety Checklist

- [ ] Review the report and make sure it reflects the work actually completed.
- [ ] Include only fictional examples and dummy test values.
- [ ] Do not upload real passwords, recovery codes, tokens, personal contact details, or private records.
- [ ] If including `hash-demo.py`, check that it contains dummy values only.
- [ ] If sharing a report link, set it to view-only and test access in a private browser window.
