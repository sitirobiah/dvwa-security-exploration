# 01 Brute Force

## Overview
This module tests the DVWA login form for brute force vulnerabilities.
The goal is to check whether the application limits the number of login
attempts, and whether an attacker can automate password guessing to gain
unauthorized access. The module is tested across all four DVWA security
levels to compare how each protection mechanism changes the attack.

---

## Low

### Testing Steps

1. Log in once manually with a random username and password to observe
   the request structure. Note that the login form uses the GET method,
   so the username and password appear directly in the URL.

   ![Manual login request showing GET parameters](../assets/screenshots/01-brute-force/01-low/01-manual-login-url.png)

2. Turn on Burp Suite as a proxy and route the browser traffic through
   it. Perform one login attempt and capture the request in
   **Proxy > HTTP history**.

   ![Burp proxy capturing the login request](../assets/screenshots/01-brute-force/01-low/02-burp-proxy-capture.png)

3. Send the captured request to **Intruder**, then mark the `password`
   parameter as the payload position (Sniper attack type).

   ![Intruder payload position set on the password parameter](../assets/screenshots/01-brute-force/01-low/03-intruder-positions.png)

4. Load a password wordlist under the **Payloads** tab, then start the
   attack.

   ![Intruder payloads tab with wordlist loaded](../assets/screenshots/01-brute-force/01-low/04-intruder-payloads.png)

5. Review the attack results. Sort by the **Length** column: most
   failed attempts return the same response length, while the correct
   password returns a different length because the login succeeds.

   ![Intruder attack results sorted by response length](../assets/screenshots/01-brute-force/01-low/05-intruder-results.png)

6. Confirm the finding by logging in manually with the discovered
   credentials.

   ![Successful login using the discovered password](../assets/screenshots/01-brute-force/01-low/06-successful-login.png)

### Test Results
- The application accepted an unlimited number of login attempts with
  no delay, lockout, or CAPTCHA.
- The correct password was identified by comparing response length
  across all attempts.
- Login succeeded using the credentials found through the attack.

### Source Code Note
- The login query concatenates `$username` and `$password` directly,
  with no escaping, no attempt counter, and no delay between requests.
- This test targeted the `password` parameter only (with `username`
  fixed as `admin`), since the lack of any attempt limit means a single
  parameter is already enough to demonstrate the vulnerability.

## Medium

### What Changes
The source adds `mysql_real_escape_string()` to sanitize input (so it is
no longer vulnerable to SQL injection through this form) and adds
`sleep(2)` after every failed login attempt. This does not stop brute
force — it only slows it down.

### Testing Steps

1. Switch the DVWA security level to Medium and repeat the same Intruder
   attack from Low.

   ![DVWA security level set to Medium](../assets/screenshots/01-brute-force/02-medium/01-set-security-medium.png)

2. Start the attack and observe the time per request. Each failed
   attempt now takes about 2 seconds longer than in Low.

   ![Intruder attack showing the 2-second delay per request](../assets/screenshots/01-brute-force/02-medium/02-intruder-delay.png)

3. Reduce the number of concurrent threads in Intruder (or accept the
   slower speed) and let the attack run until the correct password is
   found, identified the same way as before — a different response
   length.

   ![Intruder results for the Medium level attack](../assets/screenshots/01-brute-force/02-medium/03-intruder-results.png)

4. Confirm login with the discovered credentials.

   ![Successful login at Medium level](../assets/screenshots/01-brute-force/02-medium/04-successful-login.png)

### Test Results
- The attack still succeeded; the only difference was the time required.
- A wordlist that took seconds in Low took significantly longer in
  Medium due to the forced delay.
- No lockout occurred even after many consecutive failed attempts.

### Source Code Note
`sleep(2)` is a weak control: it increases attack time linearly but
does not block the attack, and it does not track failed attempts per
user or per IP.

---

## High

### What Changes
The source adds a **CSRF token** (`user_token`) that is generated on
every page load and must be submitted along with the login request.
A request with a missing or outdated token is rejected. This breaks a
naive replay-style Intruder attack, because the token value changes
every time the login page is loaded.

### Testing Steps

1. Switch the DVWA security level to High and inspect the login page
   source to locate the hidden `user_token` field.

   ![Page source showing the hidden user_token field](../assets/screenshots/01-brute-force/03-high/01-view-source-token.png)

2. Capture one login request in Burp and confirm that submitting it
   again unmodified fails, because the token has already expired after
   the page reload.

   ![Replayed request failing due to an expired token](../assets/screenshots/01-brute-force/03-high/02-token-replay-fail.png)

3. In Burp, go to **Project options > Sessions** and create a session
   handling rule that fetches a fresh `user_token` from the login page
   before each request, then updates the request parameter
   automatically.

   ![Burp session handling rule refreshing the token](../assets/screenshots/01-brute-force/03-high/03-session-handling-rule.png)

4. Re-run the Intruder attack with this session rule enabled, so each
   attempt uses a valid, freshly fetched token.

   ![Intruder attack running with the session handling rule active](../assets/screenshots/01-brute-force/03-high/04-intruder-with-token.png)

5. Review the results the same way as before (response length) to find
   the correct password.

   ![Intruder results for the High level attack](../assets/screenshots/01-brute-force/03-high/05-intruder-results.png)

### Test Results
- A direct replay attack without handling the token failed completely.
- With a Burp session handling rule that refreshes the token per
  request, the brute force attack still succeeded, only slower due to
  the extra request needed to fetch each token.
- This shows that a CSRF token alone slows down automation but does not
  fully prevent brute forcing if the attacker adapts the tool.

### Source Code Note
The CSRF token protects against request forgery and naive replay, but
by itself it is not an anti-brute-force control: it doesn't limit
attempts, lock the account, or rate-limit by IP or username.

---

## Impossible

### Source Code Analysis
The Impossible level combines several controls:
- Prepared statements (parameterized queries), removing any injection
  risk.
- A CSRF token, same as High.
- **Account lockout**: failed login attempts are tracked in the
  database per user, and after a set number of failures the account is
  locked out for a period of time, regardless of CSRF token handling.

![Source code showing the account lockout logic](../assets/screenshots/01-brute-force/04-impossible/01-view-source-lockout.png)

### Testing Steps

1. Attempt the same Intruder attack with the token-handling rule from
   High.

   ![Intruder attack attempted against the Impossible level](../assets/screenshots/01-brute-force/04-impossible/02-intruder-attempt.png)

2. Observe that after a small number of failed attempts, the
   application responds with a lockout message instead of a normal
   failed-login response, even for a request with a valid token.

   ![Account lockout message after repeated failed attempts](../assets/screenshots/01-brute-force/04-impossible/03-lockout-message.png)

### Test Results
- The attack was stopped early by the account lockout mechanism.
- Automating further attempts had no effect until the lockout period
  expired.

---

## Analysis and Impact

- **Confidentiality:** in Low, Medium, and (with adapted tooling) High,
  user credentials can be guessed and the account can be accessed
  without authorization.
- **Integrity:** once logged in, the attacker can perform any action
  available to that user, including modifying data.
- **Availability:** a large number of automated login attempts can add
  unnecessary load to the server; in Impossible, repeated failed
  attempts also cause the legitimate user's account to be locked out.

## Mitigation

- Implement account lockout after a set number of failed attempts
  (as shown in Impossible).
- Add rate limiting or a progressive delay between login attempts,
  tracked per account and per IP.
- Use a CAPTCHA on the login form after a few failed attempts.
- Require a valid, single-use CSRF token to prevent request replay.
- Use prepared statements to remove any injection risk.
- Enforce strong password policies and consider multi-factor
  authentication (MFA).

## Conclusion
Brute force protection needs to be layered. A delay (Medium) only slows
an attacker down, and a CSRF token (High) only stops naive replay — both
can be bypassed with adapted tooling. Only account lockout combined with
prepared statements and CSRF protection (Impossible) actually stops the
attack.
