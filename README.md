# Fake-Email Using GoPhish and Kali Linux

A guide on setting up and executing a phishing simulation using GoPhish on a Kali Linux environment.

## Prerequisites
- [ ] **Kali Linux:** Installed in a VM or a dual-boot setup.
- [ ] **Target Organization Info:** Ensure the target has no or a weak DMARC policy (over 80% of organizations currently fall into this category).
- [ ] **Mail Server:** A working mail server (this guide uses Google/Gmail).

## Steps Involved

### 1. Environment Setup
- [ ] Start Kali Linux.
- [ ] Open up GoPhish.
- [ ] Insert your credentials for GoPhish.

### 2. Campaign Configuration
- [ ] Select the email template you want to use.
- [ ] *Customize it to better suit the target.*
- [ ] Create the sending profiles.

### 3. Generating App Passwords (Google)
To secure the sending profile password:

- [ ] Open [accounts.google.com](https://accounts.google.com)
- [ ] Search for **App Passwords**.
- [ ] Enter the App name, then create a new password.
- [ ] Copy and paste it into the GoPhish password field.
- [ ] **Note:** Ensure the email used matches the one used to generate the password.

### 4. Launching the Campaign
- [ ] **Add Users:** Add the users you want to victimize.
- [ ] **User Info:** Include their email addresses and relevant information.
- [ ] Launch the campaign.
