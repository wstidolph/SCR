# Santa Cruz Randonneurs - Website Ownership & Account Transfer Guide

This guide is designed for **Wayne Stidolph** and **Lois Springsteen** (and future club administrators) to transition the hosting, source code, and domain management of the Santa Cruz Randonneurs website from Wayne's personal accounts to club-controlled administrator accounts.

---

## 🎯 Transition Goal
To migrate the website assets away from `wstidolph` personal accounts and host them under accounts tied to a club email address (such as `admin@santacruzrandonneurs.org` or `lois@santacruzrandonneurs.org`). 

Later, when Lois relinquishes the role, she can hand over the account credentials (via a password manager) to the next administrator without needing to repeat this migration.

---

## 🗺️ Migration Overview
The transfer process is divided into 6 phases:
1. [Phase 1: Establish the Admin Password Manager (Handoff Core)](#phase-1-establish-the-admin-password-manager)
2. [Phase 2: Migrate the GitHub Code Repository](#phase-2-migrate-the-github-code-repository)
3. [Phase 3: Migrate Static Hosting (Cloudflare Pages or Another Host)](#phase-3-migrate-static-hosting-cloudflare-pages-or-another-host)
4. [Phase 4: Transfer Custom Domain, DNS & Email Safety](#phase-4-transfer-custom-domain-dns--email-safety)
5. [Phase 5: Transfer Third-Party Services & Post-Transfer Cleanup](#phase-5-transfer-third-party-services--post-transfer-cleanup)
6. [Phase 6: Future Admin Handoff Checklist](#phase-6-future-admin-handoff-checklist)

---

## 🔑 Phase 1: Establish the Admin Password Manager
Before creating any accounts, establish a secure, shared vault to store credentials:
1. **Choose a Password Manager**: Use a secure password manager like **Bitwarden** (free, open-source), **1Password**, or **LastPass**.
2. **Create the Administrator Vault**:
   - Create an account using the club email address (e.g. `admin@santacruzrandonneurs.org` or `lois@santacruzrandonneurs.org`).
   - Write down the **Master Password** and the **2FA Recovery Codes** and store them in a secure physical location (like a club safe or physical binder).
3. **Record All Credentials**: Every account created in the following steps must be immediately recorded inside this vault.

---

## 🐱 Phase 2: Migrate the GitHub Code Repository
This step moves the website code from Wayne's GitHub account to a new club account.

### Step 1: Create the Club GitHub Account
1. Go to **[github.com/signup](https://github.com/signup)**.
2. Sign up using the club email address. Create a username like `sc-randonneurs-admin` or `scr-admin`.
3. Save the username and password in the Admin Password Manager.

### Step 2: Choose Your Migration Method

Choose **Method A** (Recommended for club longevity) or **Method B**:

* **Method A vs. Method B at a glance**:
  * **Method A (Transfer to an Organization or another personal account)** preserves all GitHub Issues, Pull Requests, commit history, and automatic URL redirects from `github.com/wstidolph/SCR` to the new repository URL.
  * **Method B (Fork)** creates an independent copy under the new owner's account, but does **not** copy GitHub Issues and leaves the repository labeled as a fork of `wstidolph/SCR`.

#### Method A: Create a GitHub Organization & Transfer Ownership (Recommended)
Creating an "Organization" is free and allows multiple personal GitHub accounts to share ownership of the repository. If Wayne wants to help in the future, he can remain a member without sharing passwords. (Alternatively, Wayne can transfer the repository directly to the new owner's personal GitHub account.)
1. Logged into the new club GitHub account, go to: **[github.com/organizations/plan](https://github.com/organizations/plan)**.
2. Choose the **Free** plan.
3. Name the organization (e.g., `santa-cruz-randonneurs` or `scr-randonneurs`).
4. **Invite Wayne**: Invite Wayne's personal GitHub account (`wstidolph`) as an **Owner** (temporarily, so he can execute the transfer).
5. **Transfer the repository**: 
   - Wayne logs into his personal account, goes to the repository page (`github.com/wstidolph/SCR`), and navigates to **Settings > Danger Zone** (at the bottom).
   - Click **Transfer ownership**.
   - Enter the new organization name (or new owner's GitHub username) as the target.
   - Once accepted, the repository will reside permanently at `github.com/santa-cruz-randonneurs/SCR` (or under the new owner's account).
6. **Optional cleanup**: Once the transfer and new hosting are verified working, Wayne (`wstidolph`) can be removed from the organization or downgraded from **Owner** if desired.

#### Method B: Fork the Repository to the New Owner's Account
If you prefer a clean break via your own personal/club account without transferring the original repo:
1. Logged into the new club GitHub account, go to **[github.com/wstidolph/SCR](https://github.com/wstidolph/SCR)**.
2. Click the **Fork** button in the top right.
3. This creates a duplicate copy of the repository in the club account (e.g., `github.com/scr-admin/SCR`).
4. *Note: Moving forward, all updates must be pushed to this new fork instead of Wayne's original repository, and any open GitHub Issues will need to be re-created if needed.*

---

## ☁️ Phase 3: Migrate Static Hosting (Cloudflare Pages or Another Host)
Because this website compiles to plain static HTML/CSS/JS files with no database, it can be hosted on **Cloudflare Pages** (Option A) or almost any other static hosting provider (Option B).

### Option A: Cloudflare Pages (Current Setup)

#### Step 1: Create the Club Cloudflare Account
1. Go to **[dash.cloudflare.com/sign-up](https://dash.cloudflare.com/sign-up)**.
2. Register using the club email address.
3. Save the credentials in the Admin Password Manager.

#### Step 2: Set Up Cloudflare Pages
1. In the Cloudflare dashboard, click **Workers & Pages** in the left sidebar.
2. Click **Create** and select the **Pages** tab.
3. Click **Connect to Git**.
4. Authenticate with the new club GitHub account created in Phase 2.
5. Select the repository (either the transferred organization repo or the fork).
6. Configure the build settings:
   - **Framework Preset**: Select `None` or `Eleventy` (if available).
   - **Build Command**: Enter `npm run build`.
   - **Build Output Directory**: Enter `_site`.
7. Click **Save and Deploy**.
8. Cloudflare will build the site and provide a free staging domain (e.g., `scr-admin.pages.dev`). Check this URL to make sure the website looks correct!

---

### Option B: Using a Different Static Hosting Provider (Netlify, GitHub Pages, Vercel, etc.)
If the new owner prefers another static host, connect the GitHub repository from Phase 2 and use these universal Eleventy build settings:
- **Runtime / Node Version**: Node.js LTS (v20 or v22+)
- **Install Command**: `npm install` (or `npm ci`)
- **Build Command**: `npm run build`
- **Output / Publish Directory**: `_site`

> [!IMPORTANT]
> **Legacy Redirects (`src/_redirects`)**: This project includes `src/_redirects` (43 legacy Drupal 301 redirect rules, copied to `_site/_redirects` during build).
> - **Cloudflare Pages** and **Netlify** read `_site/_redirects` automatically—no extra setup needed.
> - **Other hosts ignore `_redirects`**: If you host on **GitHub Pages**, **Vercel** (requires `vercel.json`), **Apache/cPanel** (requires `.htaccess`), or **AWS S3/CloudFront**, you will need to translate those rules into that host's native redirect format if you want old Drupal URLs (such as `/node/20`, `/pages/rules` without a trailing slash, etc.) to keep redirecting.

---

## 🌐 Phase 4: Transfer Custom Domain, DNS & Email Safety
To make the live domain (`santacruzrandonneurs.org`) point to the new static host:

### Step 1: Add Custom Domain on the New Host
1. On **Cloudflare Pages**: Go to **Workers & Pages** > select your project > **Custom Domains** tab > click **Set up a custom domain**.
   On **another host** (Netlify, Vercel, GitHub Pages, etc.): Add `santacruzrandonneurs.org` and `www.santacruzrandonneurs.org` in that provider's Custom Domain settings and note the DNS records (`A`, `ALIAS`, or `CNAME`) it asks you to configure.
2. Enter `santacruzrandonneurs.org` (and repeat for `www.santacruzrandonneurs.org`).

### Step 2: Update Registrar DNS (or Transfer the Domain)
Whoever currently manages the `santacruzrandonneurs.org` domain registrar (e.g., Namecheap, GoDaddy, Cloudflare, or Squarespace—not necessarily Wayne) should perform one of the following:

> [!CAUTION]
> **Protect Club Email Before Changing Nameservers!**
> If you switch the domain's **nameservers** to a new Cloudflare account (Option A below), **export or copy all existing email DNS records (`MX`, `SPF`/`TXT`, `DKIM`, `DMARC`) into the new Cloudflare DNS zone BEFORE changing the nameservers at the registrar.** Switching nameservers without copying `MX` and mail `TXT` records will immediately break `@santacruzrandonneurs.org` email delivery (such as `lois@santacruzrandonneurs.org`).

* **Option A (Using Cloudflare DNS)**: Copy all existing DNS records (especially `MX`, `TXT`/SPF/DKIM/DMARC, and any non-web subdomains) into the new club Cloudflare DNS dashboard first, then update the **Custom Nameservers** at the registrar to point to the new Cloudflare nameservers.
* **Option B (Keeping Current DNS / Using Another Host)**: If you are hosting on Netlify, Vercel, GitHub Pages, or keeping DNS at the existing registrar, simply update the web `A`/`ALIAS` (apex `@`) and `CNAME` (`www`) records to point to your new host. This leaves existing `MX` email records untouched.
* **Option C (Full Registrar Transfer)**: Initiate a domain registrar transfer so domain billing and registration reside directly under an account tied to the club email address.

---

## 🧹 Phase 5: Transfer Third-Party Services & Post-Transfer Cleanup
Before declaring the migration complete, verify external integrations and retire old references:

1. **Contact Form (Web3Forms)**:
   - `src/contact/index.html` currently has an active Web3Forms `access_key` configured. If that key is tied to Wayne's email address, go to **[web3forms.com](https://web3forms.com/)**, generate a new free access key using the club admin email, and replace the `value="..."` attribute on the `access_key` input in `src/contact/index.html` (see the [Maintenance Guide](maintenance_guide.md#2-activating-or-updating-the-contact-form-email-address)).
   - Submit a test message on the live Contact page to confirm delivery to the club inbox.
2. **PayPal & SmartWaiver Verification**:
   - Confirm that the PayPal hosted button (`hosted_button_id` `VFZ57D927JVGU` in `src/pages/paypal.html`) and the SmartWaiver link in `src/pages/registration.html` point to club-controlled accounts, and test a registration flow before announcing the cutover.
3. **Update Repository Documentation**:
   - Once the new GitHub repository and live hosting URL are active, update any remaining references to `wstidolph/SCR` and `scr-5d6.pages.dev` in `README.md`, `git_npm_setup.md`, and `maintenance_guide.md`.
4. **Retire the Old Staging Site**:
   - After confirming `santacruzrandonneurs.org` resolves cleanly to the new host, disconnect or delete Wayne's staging Cloudflare Pages project (`scr-5d6.pages.dev`) so duplicate copies of the site are not left online.

---

## 📋 Phase 6: Future Admin Handoff Checklist
When Lois is ready to hand over the website to the next Santa Cruz Randonneurs administrator, follow this checklist to complete the transition:

- [ ] **Transfer Password Manager Access**: Invite the new admin to the vault, or change the master email and Master Password of the Admin Password Manager.
- [ ] **Update Multi-Factor Authentication (2FA)**:
  - If 2FA is tied to Lois's phone number, log into GitHub, your static host (Cloudflare/Netlify/etc.), and the Domain Registrar to update the phone number or transfer authenticator app seeds to the new admin.
- [ ] **Update Contact Form Recipient (if email changed)**: Generate a new Web3Forms `access_key` for the new admin email and update `src/contact/index.html` if submissions should route to a different inbox.
- [ ] **Review SSH and Deploy Keys**: Remove any personal SSH keys from the GitHub account profile settings that belonged to the previous admin, and add the new admin's keys.
- [ ] **Update Billing Information**: Update credit card/payment details on the hosting provider or Domain Registrar if paid features (such as domain registration renewals) are active.
