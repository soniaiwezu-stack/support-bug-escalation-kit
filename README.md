# support-bug-escalation-kit
A practical Customer Support Bug Escalation &amp; Triage Kit showing how I investigate, reproduce, and document issues across SaaS, Fintech, APIs, and mobile apps before escalating to Jira.

Summary & Severity

• Issue Title: [Feature/Area] Brief description of unexpected behavior

• Severity Level: P1 - Critical (Outage/Payment Blocked) | P2 - High (Core Feature Broken) | P3 - Medium (Workaround Exists) | P4 - Low (Cosmetic/Minor)

• Affected Users: Single user / Multiple reports (# of linked tickets)


Environment Details

• Platform: Web App / iOS / Android / REST API

• OS & Browser / App Version: e.g., iOS 18.1, App v4.12.0 or Chrome 131 on Windows 11

• Account / Merchant ID (Anonymized): [ID]

• Timestamp & Timezone: YYYY-MM-DD HH:MM UTC


Steps to Reproduce

1. Navigate to [Page / Endpoint].

2. Perform [Action / Input].

3. Observe [Result].

• Expected Behavior: What should happen under normal conditions.

• Actual Behavior: What actually happened (include exact error message or HTTP status code, e.g., 400 Bad Request / 504 Gateway Timeout).


Supporting Evidence

• [ ] Screenshot or screen recording attached

• [ ] Console / network logs or API request ID included

• [ ] Confirmed issue persists after cache clear / app restart

• [ ] Workaround shared with the customer? (Yes / No)


Pre-Escalation Triage Checklist

Before sending a ticket to engineering, verify:

1. Is it a known issue? Check active incidents and open Jira bugs first.

2. Is it user error or configuration? Verify permissions, API keys, or account limits.

3. Can I reproduce it? Test on a staging or demo account to confirm the pattern.

4. Is the customer updated? Send a warm, proactive message letting the user know their issue is being investigated.
