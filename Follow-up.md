# Follow-up defect report | 25 December 2026

Reported by Dhivyan. Severity and priority await triage. The regression checks below have not been executed.

## UI-02 · Member login

**OTP request after logout shows a false delivery confirmation**

1. Request an OTP and note the time.
2. Use it to sign in, then log out.
3. Request a new OTP less than 60 seconds after the first request. Check the message and inbox.

**Expected**

If a cooldown applies, display the remaining wait time. Otherwise send a fresh code. Never report a blocked request as sent.

**Observed**

The portal says a code was sent. No new code arrives, and the first code has already been used.

**Regression check** · TS_037, TS_043, TS_044, TS_048, TS_049

Repeat at 59, 60 and 61 seconds in separate sessions. Verify that the message matches delivery and the consumed code stays invalid.

## UI-03 · Dashboard footer

**Privacy Policy, Terms of Use and Sitemap have no destinations**

1. Open the dashboard and scroll to the footer.
2. Click Privacy Policy, Terms of Use and Sitemap separately.

**Expected**

Each link opens its corresponding content.

**Observed**

None of the three links has a destination. Clicking them opens no content.

**Regression check** · TS_108

Activate each link separately by mouse and keyboard. Confirm the correct page or dialog opens for each label.

## UI-06 · Registration

**A one-digit Indian PIN code is saved**

1. Enter a Bengaluru, Karnataka, India address.
2. Enter 1 as the PIN code.
3. Complete registration and inspect the saved address.

**Expected**

When an Indian PIN is supplied, require six digits. Reject invalid values before saving.

**Observed**

The form accepts and stores 1 as the PIN code.

**Regression check** · TS_019

Reject 1, 56000, 5600012 and 56A001. Accept a valid six-digit PIN such as 560001 and verify persistence. Check blank input against the required-field rule.
