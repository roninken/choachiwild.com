# 10 — GA4 Lead Event (Google Ads conversion)

## Spec

**Feature:** Send a GA4 `generate_lead` event every time the booking form is submitted successfully.

**As the** owner of Choachi Wild  
**I want to** know which visits end in an enquiry  
**So that** Google Ads can count form enquiries as conversions and optimise the campaign

**Given** a visitor who fills in the booking form  
**When** Web3Forms confirms the submission (`res.ok`)  
**Then** the page sends `gtag('event', 'generate_lead', { currency: 'EUR', value: 260 * guests })`

### Acceptance Criteria

- Event fires only on a successful submission, never on an error
- Event value = 260 EUR × number of guests selected
- No error if gtag is blocked (ad blockers): the call is guarded with `typeof gtag === 'function'`
- `generate_lead` is marked as a key event in GA4 and imported into Google Ads (Goals > Conversions > Import > Google Analytics 4)
- WhatsApp clicks are measured separately with the no-code GA4 event `contact_whatsapp` (`event_name = click` and `link_url` contains `wa.me`), no site code needed

---

## Plan

### Files Changed

| File | Change |
|------|--------|
| `main.js` | `gtag('event', 'generate_lead', …)` in the success branch of the booking form submit handler, before `form.reset()` |

### Verification

1. Send a real enquiry from choachiwild.com.
2. GA4 > Reports > Realtime: `generate_lead` appears within a few minutes.
3. GA4 > Admin > Key events: mark `generate_lead` as a key event (it is listed after the first hit).
4. Google Ads > Goals > Conversions: import `generate_lead` and `contact_whatsapp` from GA4.

### Result

⏳ Pending deploy and first real submission.
