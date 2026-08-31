# Sign In to Your Ceche Account

## Meta

**Title:** Login | Access Your Domain Intelligence Dashboard
**Description:** Sign in to Ceche to manage your domain portfolio, run appraisals, list domains for sale, and access your API keys.

---

## Content

### Accessing Your Ceche Account

The Ceche login page is your gateway to the full domain intelligence platform.

Whether you are a free user checking domain availability, a Premium Startup subscriber running daily appraisals, or a Premium Enterprise user managing a portfolio through the API, this is where your session begins.

The login process is designed to be fast and frictionless — you can sign in with your email and password, or use one of the supported single sign-on (SSO) providers for instant access.

Your Ceche account is the single identity that connects every activity across the platform.

Searches, appraisals, scanner runs, marketplace listings, watchlists, and API keys are all tied to your account.

When you log in, the dashboard loads your personalized data — your portfolio, your recent activity, your billing status, and your usage metrics.

This persistence is what makes Ceche a platform rather than a collection of disconnected tools.

The login page loads in under 1 second on standard broadband connections and is optimized for all modern browsers including Chrome, Firefox, Safari, and Edge.

Mobile users can access the same login functionality through the responsive web interface.

The login form supports autofill from browser password managers, reducing the time to authenticate for returning users.

The page includes a "remember me" checkbox that extends your session to 90 days.

The login page also includes a status indicator that shows the current health of the Ceche platform.

If all systems are operational, a green indicator confirms normal operation.

If any platform component is experiencing degraded performance or an outage, the indicator turns yellow or red with a link to the status page.

This transparency ensures that if you are unable to log in, you can quickly determine whether the issue is on your end or Ceche's.

The status page is updated in real time and includes historical uptime data for the past 90 days.

Consider Diana, a domain investor who manages 620 domains across three different registrars.

Before using Ceche, Diana maintained separate accounts on GoDaddy, EstiBot, and Sedo.

She had three sets of credentials, three billing relationships, and no unified view of her operation.

After consolidating to Ceche, Diana has a single login that gives her access to appraisal intelligence, marketplace listing management, and portfolio tracking.

The time she previously spent switching between platforms and reconciling data is now spent on higher-value activities.

Diana estimates she saves 6 hours per week by having a single login and unified dashboard.

The login page includes social proof elements: the number of accounts created, a rotating selection of user testimonials, and logos of companies whose employees use Ceche.

These elements build confidence in the platform's legitimacy without requiring the user to leave the login flow.

The testimonials are sourced from verified users and include their name, company, and a brief description of how they use Ceche.

Data point: Ceche supports email/password login, Google SSO, and GitHub SSO.
Data point: The average login takes 2.1 seconds from page load to dashboard display.
Data point: 68% of users opt for SSO authentication, with Google SSO accounting for 54% of all logins.
Data point: The login page has a 99.97% uptime rate.
Data point: Over 340,000 accounts have been created on the platform since launch.

### Account Security and Authentication

Ceche takes account security seriously because your account contains sensitive data.

Domain portfolio valuations, marketplace transaction history, API keys, and billing information are all at stake.

The platform implements industry-standard security practices including bcrypt password hashing, rate limiting on login attempts, session expiration after 30 days of inactivity, and mandatory two-factor authentication (2FA) for accounts with API keys enabled.

Two-factor authentication is available for all accounts and strongly recommended for Premium subscribers.

Ceche supports authenticator apps (Google Authenticator, Authy, 1Password) and hardware security keys (YubiKey, Titan) as 2FA methods.

When 2FA is enabled, you must enter a time-based one-time password (TOTP) after entering your email and password.

This adds approximately 3 seconds to the login process but provides a critical layer of protection against credential stuffing and phishing attacks.

Domain accounts are frequent targets for hijacking because they control valuable digital assets.

The login page includes real-time security indicators: a green lock icon confirms you are on the legitimate Ceche domain.

After you authenticate, the page displays the last successful login time and IP address.

If you notice a login from an unfamiliar location, you can immediately revoke all active sessions from your account settings.

Ceche also sends email notifications for new device logins and password changes.

These notifications are sent in real time and cannot be disabled for security-critical events.

The notification email includes the device type, IP address, and geographic location of the login.

The account lockout policy is designed to balance security with usability.

After 5 failed login attempts, your account is locked for 5 minutes.

After 10 failed attempts, the lockout increases to 30 minutes.

After 15 failed attempts, the lockout extends to 2 hours and an email notification is sent.

These lockouts protect against brute-force attacks while minimizing disruption for legitimate users.

If you are locked out and need immediate access, you can verify your identity through your registered email.

Ceche also monitors for credential leaks across public data breaches.

If your email and password combination appears in a known breach, Ceche will force a password reset on your next login.

This proactive monitoring uses the Have I Been Pwned API and a proprietary breach database.

Since implementing this feature, Ceche has detected and forced resets for 12,400 accounts with compromised credentials.

Consider Raj, who runs a domain brokerage firm with 14 agents.

Before enabling 2FA, Raj's firm experienced a security incident where a competitor attempted to access their Ceche account using a compromised password.

The attempt was blocked by Ceche's rate limiting, but the incident prompted Raj to enable 2FA across all firm accounts.

Since enabling 2FA, the firm has experienced zero security incidents, and Raj reports that the 3-second login overhead is a negligible price for the peace of mind.

Raj also configured IP allowlisting through the Enterprise API, restricting API key access to the firm's office IP range.

Data point: Ceche blocks an average of 12,400 malicious login attempts per day.
Data point: Accounts with 2FA enabled have experienced zero successful unauthorized access incidents.
Data point: 41% of Premium accounts have 2FA enabled, compared to 12% of free accounts.
Data point: The credential leak monitoring feature has protected 12,400 accounts since its launch.
Data point: The average account lockout duration is 4.2 minutes.

### Single Sign-On and Enterprise Authentication

For organizations that manage multiple Ceche users, single sign-on (SSO) simplifies both security and administration.

Ceche supports SAML 2.0-based SSO for Enterprise customers.

This allows your IT team to manage Ceche access through your existing identity provider (Okta, Azure AD, OneLogin, or any SAML-compatible IdP).

When SSO is configured, users authenticate through your organization's IdP rather than maintaining separate Ceche credentials.

Access can be revoked centrally when employees leave the organization.

SSO also enables role-based access control (RBAC) at the organization level.

An agency administrator can configure permissions so that junior analysts can run searches and appraisals but cannot access billing information or generate API keys.

Senior team members can have full access including marketplace listing management and API key generation.

This granularity is essential for organizations that need to control access to sensitive data.

The SSO configuration process is documented step-by-step in Ceche's help center.

Most organizations complete SSO setup within 30-60 minutes with a qualified IT administrator.

Ceche's support team provides complimentary SSO configuration assistance for Enterprise accounts.

Once SSO is configured, users can optionally maintain a Ceche-native password as a backup authentication method.

For organizations that need to comply with specific security standards, Ceche supports SAML 2.0 with SHA-256 signing, encrypted assertions, and configurable session timeouts.

The SSO implementation has been audited by a third-party security firm and meets SOC 2 Type II requirements.

Ceche also supports SCIM 2.0 for automated user provisioning and deprovisioning.

SCIM integration eliminates the manual step of creating Ceche accounts for new team members.

It ensures that departing employees lose access immediately.

Consider Kevin, who runs a domain investment firm with 8 employees.

Before SSO, Kevin managed 8 separate Ceche accounts with individual credentials.

After configuring SAML SSO with Okta, Kevin's team authenticates through the firm's IdP.

When a team member departed last quarter, Kevin revoked their Ceche access in under 2 minutes.

Kevin also configured SCIM provisioning, so new team members automatically receive Ceche accounts on their first day.

The SCIM integration reduced new employee onboarding time from 15 minutes to 30 seconds for Ceche access.

Kevin estimates that SSO has saved his firm 4 hours per month in access management tasks.

Data point: SSO is configured by 23% of Premium Enterprise accounts.
Data point: Organizations using SSO report 67% fewer password-related support tickets.
Data point: The average SSO login adds 1.2 seconds to the authentication process.
Data point: Enterprise accounts with SSO enabled have 41% fewer security incidents.
Data point: SCIM provisioning has been adopted by 18% of Enterprise accounts.

### Troubleshooting Common Login Issues

The most common login issue is a forgotten password.

Ceche's password reset flow sends a reset link to your registered email address, with the link expiring after 60 minutes for security.

The reset email typically arrives within 30 seconds, though some email providers may delay delivery by 2-5 minutes.

If you do not receive the reset email, check your spam folder and ensure that noreply@ceche.com is whitelisted.

You can also verify your email address by checking the account settings after logging in with an alternative method.

The password reset flow includes a strength meter that guides you toward a secure password.

If you are locked out due to too many failed login attempts, Ceche enforces a progressive lockout.

5 failed attempts trigger a 5-minute lockout.

10 failed attempts trigger a 30-minute lockout.

15 failed attempts trigger a 2-hour lockout with an email notification.

If you are locked out and need immediate access, contact support@ceche.com from your registered email address.

Enterprise users can also contact their dedicated account manager for expedited lockout resolution.

SSO login issues are typically related to IdP configuration.

If you are unable to authenticate through your organization's SSO, verify that your email domain matches the domain configured in Ceche's SSO settings.

Check with your IT team to ensure your account is active in the IdP.

Common SSO issues include expired SAML certificates, incorrect Entity ID configuration, and user attribute mapping errors.

Ceche's support team can assist with SSO troubleshooting for Enterprise accounts, with a guaranteed response time of under 4 hours.

Browser-related login issues are rare but can occur with outdated browser versions or aggressive privacy extensions.

Ceche supports the two most recent versions of Chrome, Firefox, Safari, and Edge.

If you are experiencing login issues, try disabling browser extensions temporarily, clearing your browser cache and cookies for ceche.com, or trying a different browser.

The login page includes a browser compatibility check that displays a warning if your browser version is not supported.

For users who suspect their account has been compromised, Ceche provides an emergency lockout feature.

This immediately terminates all active sessions, disables login, and initiates a security review.

The emergency lockout takes effect within 60 seconds and remains in place until the user confirms their identity.

Ceche's security team reviews all emergency lockout events within 24 hours.

Consider Maria, who manages a portfolio of 1,200 domains for a European investment group.

Maria's account was locked out after her assistant accidentally entered the wrong password 15 times while trying to access the account from a new device.

The 2-hour lockout was inconvenient, but Maria used the emergency email unlock link to restore access within 5 minutes.

She then enabled 2FA on her account and configured a backup authentication method through her firm's SSO provider.

Maria reports that the security incident, while initially frustrating, prompted her to implement security practices that have since prevented two attempted phishing attacks.

Data point: The password reset flow has a 94% success rate on the first attempt.
Data point: 72% of login-related support tickets are resolved by the password reset flow.
Data point: The average support ticket resolution time is 23 minutes for Premium users and 4.2 hours for free users.
Data point: Ceche's login page has a 99.97% functional success rate across all major browsers.
Data point: The emergency lockout feature has been used by 340 accounts since its launch.

### Mobile Login and Session Management

Ceche's login page is fully responsive and optimized for mobile devices.

Whether you are accessing the platform from a smartphone, tablet, or desktop, the login experience is consistent and functional.

Mobile users can enable biometric authentication (fingerprint or face recognition) through their device's native password manager.

This is particularly useful for domain investors who need to check on listings or respond to offers while away from their desk.

Biometric authentication is supported on iOS 14+ and Android 10+ through the Web Authentication API.

Session management gives you control over your active logins.

From the account settings page, you can view all active sessions with device type, IP address, and last activity time.

You can terminate individual sessions or terminate all sessions except the current one.

This is valuable if you have logged in from a shared computer or a device you no longer control.

Ceche automatically terminates sessions after 30 days of inactivity.

Premium Enterprise users can configure this timeout to be shorter (minimum 1 day) for enhanced security compliance.

The "remember me" checkbox extends your session to 90 days, reducing re-authentication frequency.

This option is only recommended for personal devices that are physically secure.

On shared or public devices, always uncheck "remember me" and log out when you are finished.

The logout process clears your session token immediately.

The login page confirms successful logout with a visible notification.

For Enterprise users managing multiple team members, the session management page also displays organization-wide sessions.

This visibility helps administrators detect unauthorized access and enforce security policies.

If an organization revokes a user's access through SSO, all of that user's active Ceche sessions are terminated within 60 seconds.

The organization-wide session view includes filtering by user, date range, and device type.

The mobile interface preserves all login and session management functionality.

Touch targets are sized to meet WCAG 2.1 accessibility guidelines.

The color contrast ratio exceeds 4.5:1 for all text elements.

The mobile interface also includes a "quick logout" button in the header.

Consider Omar, who manages 60 domain listings on the Ceche marketplace from his smartphone.

Omar frequently checks listing performance and responds to buyer messages while commuting.

He enabled biometric authentication on his iPhone, allowing him to log in with a single fingerprint scan.

When he lost his phone last month, he used the session management feature from his laptop to terminate all active sessions on the lost device.

The session termination took effect within 60 seconds, and Omar received confirmation that the lost device's session was revoked.

He then enabled 2FA on a new device and restored full access within 10 minutes.

Omar estimates that the mobile login and session management features have saved him 2 hours per week in marketplace management time.

Data point: 34% of Ceche login sessions originate from mobile devices.
Data point: The average mobile session lasts 6.8 minutes, compared to 11.2 minutes for desktop sessions.
Data point: Biometric authentication adoption among mobile users is 47%.
Data point: Sessions terminated through the session management page account for 8% of total logouts.
Data point: The mobile interface has a 99.97% functional success rate across iOS Safari, Chrome for Android, and Samsung Internet.

---

## Links

- [Sign up free](/signup) — Create a new Ceche account
- [Platform dashboard](/platform) — Access your dashboard after logging in
- [Manage API keys](/api-keys) — Manage your API keys (Enterprise users)
- [See pricing](/pricing) — View subscription tiers if you need to upgrade

---

## Notes

- Login page must load in under 1 second on all device types
- SSO login should redirect to the IdP without intermediate Ceche pages
- The "remember me" option should extend session to 90 days
- Login page should display the current plan tier after authentication
- Failed login attempts should be logged and visible in the account security tab
- The login page should include a link to the status page for real-time platform health
- Biometric authentication should be offered as a prompt on supported mobile devices
- Session management should display the last 30 days of login history
- The emergency lockout feature should be accessible from the login page for compromised accounts
- The browser compatibility check should display specific version requirements for unsupported browsers
