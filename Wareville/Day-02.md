# Day 02: Password Security

**Event:** TryHackMe Advent of Cyber 2026
**Platform:** TryHackMe
**Focus:** Password security, credential reuse, MFA
**Status:** Completed

## What the day was about

The day was a defender's look at why accounts get taken over. It followed an incident where several user accounts were accessed without permission, and the cause was weak password habits. I worked through three short interactive scenarios, each showing a different way attackers get in and how a defender closes that gap.

## Skills practiced

- Judging how strong a password really is, beyond "it has a number in it"
- Seeing how public information about a person can make a password easier to guess
- Understanding credential reuse and why one leaked login can put many accounts at risk
- Understanding what MFA changes for an attacker who already has a valid password
- Thinking about which accounts matter most (the email account that can reset the others)

## How I reasoned

- **Length and unpredictability beat complexity rules.** A password that follows a common pattern is weak even if it passes a policy checklist.
- **Passwords are only as private as the person's online habits.** Details people share openly can narrow down guesses a lot. Defenders should treat that as part of the attack surface, not only user carelessness.
- **Reuse turns a small breach into a big one.** One exposed account on a minor site can lead to a serious one. The email account is the highest risk because it can reset the rest.
- **A correct password is not the same as access.** MFA means a stolen password alone does not finish the job, though it is one layer and not a guarantee.

## What a defender would do in a real incident

1. Contain first: lock or force-reset the affected accounts and end active sessions.
2. Check which other accounts or systems might share the same credentials.
3. Review logs for what was accessed or changed and when, so the impact can be scoped.
4. Roll out MFA, starting with the most sensitive and email-linked accounts.
5. Support users with a password manager and unique passphrases, and check new passwords against known breached lists.
6. Run short user awareness sessions on reuse and oversharing, and keep monitoring for repeat attempts.

## What I learned and would improve

- Password policy is a people problem as much as a technical one. Rules only help if people can follow them without writing things down or reusing them.
- Next time I want to connect this to real defensive controls, such as lockout and rate limiting, alerting on repeated failed logins, and breached-password checks.
- I also want to practice writing the user-facing guidance in plain language, since that is where a lot of the value is.

