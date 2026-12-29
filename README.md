# Richard Olszynský

I’m a systems administrator. I also report security issues in open-source software as [@turboflexer](https://github.com/turboflexer).

I published [two AI agent skills](https://github.com/turboflexer/skills) for reviewing evidence and writing vulnerability reports.

## Published security advisories

| Project | Advisory | Vulnerability |
| --- | --- | --- |
| Indico | [GHSA-2f35-p64x-4w6w](https://github.com/indico/indico/security/advisories/GHSA-2f35-p64x-4w6w) | The Stripe plugin could mark an unpaid registration as paid. |
| Indico | [GHSA-q2hv-q3qh-vhfp](https://github.com/indico/indico/security/advisories/GHSA-q2hv-q3qh-vhfp) | An event description could trigger cross-site scripting. |
| SOGo | [CVE-2026-127111](https://www.vulncheck.com/advisories/sogo-before-unauthenticated-password-recovery-brute-force) | Password recovery allowed unlimited security question attempts. |
| SOGo | [CVE-2026-127131](https://www.vulncheck.com/advisories/sogo-before-missing-rate-limiting-on-totp-verification) | The login page did not limit attempts to enter a two-factor code. |
| SOGo | [CVE-2026-127121](https://www.vulncheck.com/advisories/sogo-before-s-mime-certificate-spoofing-via-uixmailview) | A forged email could replace a contact’s S/MIME certificate. |
| SOGo | [CVE-2026-158794](https://www.vulncheck.com/advisories/sogo-before-5.12.13-remote-content-consent-bypass-in-html-mail) | HTML emails could load remote content without consent. |
| SOGo | [CVE-2026-127145](https://www.vulncheck.com/advisories/sogo-before-ssrf-via-web-calendar-subscriptions) | Calendar subscriptions could trigger server-side request forgery. |
| SOGo | [CVE-2026-127135](https://www.vulncheck.com/advisories/sogo-before-sieve-script-injection-via-notification-address) | Email notification settings allowed Sieve script injection. |
| SOGo | [CVE-2026-127141](https://www.vulncheck.com/advisories/sogo-before-denial-of-service-via-auxiliary-imap-account-greeting-wait) | A secondary IMAP account could exhaust all SOGo workers. |
| OpenProject | [GHSA-cm9j-c5pc-q325](https://github.com/opf/openproject/security/advisories/GHSA-cm9j-c5pc-q325) | Cached activity could reveal changes a user lacked permission to see. |
| OpenProject | [GHSA-ccqh-mp23-2g6g](https://github.com/opf/openproject/security/advisories/GHSA-ccqh-mp23-2g6g) | Deleting a custom field could expose its restricted history. |
| OpenProject | [GHSA-vjqq-p9g9-42wx](https://github.com/opf/openproject/security/advisories/GHSA-vjqq-p9g9-42wx) | The activity feed could reveal names hidden from the viewer. |
| OpenProject | [GHSA-xpmj-x5hg-hq6j](https://github.com/opf/openproject/security/advisories/GHSA-xpmj-x5hg-hq6j) | Work package activity could reveal a restricted project phase. |
| OpenProject | [GHSA-whr5-wq86-jc59](https://github.com/opf/openproject/security/advisories/GHSA-whr5-wq86-jc59) | A shared cache could reveal a restricted project phase link. |
| OpenProject | [GHSA-6hgf-96x8-5q6q](https://github.com/opf/openproject/security/advisories/GHSA-6hgf-96x8-5q6q) | An invalid page reference could disable the wiki links API. |
| OpenProject | [GHSA-3xx9-fqmg-gw57](https://github.com/opf/openproject/security/advisories/GHSA-3xx9-fqmg-gw57) | Failed sign-ins allowed log injection through the username. |
| Simple Machines Forum | [GHSA-g55h-g4fw-hxcq](https://github.com/SimpleMachines/SMF/security/advisories/GHSA-g55h-g4fw-hxcq) | BBCode links could trigger stored cross-site scripting. |
