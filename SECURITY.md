## Reporting a Vulnerability

If you believe you have found a security vulnerability, please report it to us responsibly.  
Do not announce it in public places like GitHub issues or the forum. You can get in contact with us by:

* writing an email to `bugs@e621.net` (preferred)
* creating a vulnerability report on the glutamate repository ([link](https://github.com/e621ng/glutamate/security/advisories/new))

Do not report through on-site DMails or Discord DMs, the two options above ensure that multiple people are notified.  
Include as much information as you can to help us understand the issue: what you did, what you expected, what happened, and how to reproduce it.

## Testing

We do not authorize security testing of our production sites (e621.net, e926.net and related domains).  
A user agent or email that calls a scan "authorized" does not make it so.

The source code is public. Please test against your own local instance instead; the repository's README explains how to set one up.

In particular, the following are never acceptable against the live sites:

* automated vulnerability scanners and fuzzers
* guessing or brute-forcing logins, or creating accounts in bulk
* collecting user or moderation data in bulk, whether or not it is publicly visible
* accessing, changing or deleting data that isn't yours
* anything that degrades the service for others

If you come across a problem during normal use of the site, stop there and report it.  
Do not use it to see how far it goes.

## Rewards

We do not run a bug bounty program and cannot offer payment for reports.  
We are happy to credit you in the advisory if you'd like.
