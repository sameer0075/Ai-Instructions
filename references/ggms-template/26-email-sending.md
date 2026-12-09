# Email sending: why follow-up or broadcasts don't arrive

Written 2026-12-03 from the CRM files below (GGMS CRM screens seen in GGMS's test account, 2026-12-01) and the Gmail and Yahoo sender pages, checked 2026-12-03. Use this file when a lead says they never got the follow-up email, when a broadcast lands in spam, or before the client's first send to many. SI reads, explains and drafts requests; it never changes DNS, sender settings or the CRM's email integration.

## The terms in plain words
| Term | What it means for the client |
|---|---|
| **Sender identity** | The name and address the CRM sends from. CRM Settings (the gear) → Communication → **Sender Identities** lists the verified senders. With none, email can still go out through a user's connected mailbox (seen 2026-12-03), but listing alerts need a Property Alerts sender identity |
| **Sender domain** | The part after the @ in the sender address. Mail should come from the client's own domain, not a free mailbox. GGMS onboarding sets this up |
| **SPF** | A DNS record on the domain that lists which mail servers may send for it |
| **DKIM** | A signature added to each email, checked against a key published in the domain's DNS, so receivers can tell the email wasn't changed and really came from that domain |
| **DMARC** | A DNS record that tells receivers what to do when SPF and DKIM don't match the From address (nothing, spam folder or reject) and where to send reports |
| **Alignment** | The From address's domain matches the domain SPF or DKIM checked. DMARC passes only with alignment |

All three live in the DNS of the client's domain. Check a real test email (below) rather than trusting one screen.

## Check the CRM can send first
`23-crm-follow-up.md` → "Every form needs a follow-up workflow" has the full check. In short:
- **No sender identity:** the step's sender list reads "No senders found. Connect a SendGrid integration in settings", but workflow emails still went out through the agent's connected Gmail (seen in a GGMS test account, 2026-12-03; `27-site-and-crm-map.md` → "Before trusting the CRM"). With no connected mailbox either, label the form **Can't send yet**, report "email can't send yet" and point the client to their onboarding contact or GGMS support. Connecting SendGrid and adding senders is GGMS onboarding's job.
- **Test mode** (Company → Test mode) stops outgoing email, texts, calls and property alerts while on. Note it; changing it is the client's.
- **Quiet hours** (Company → Regional & quiet hours) hold workflow emails until the window opens, so "it didn't arrive" can mean "it's waiting".
- **Other paths:** a user's connected mailbox (Gmail or Outlook) and the system address for listing alerts. Check all three paths before saying "nothing can send".

## How the GGMS CRM sends: open questions
These are `Pending verification` until GGMS's CRM team answers. Don't guess them to the client:
- Which sender identity workflow steps and bulk sends use once one is set (with none, they went out through the agent's connected Gmail in a GGMS test account, 2026-12-03).
- Why a workflow email held overnight by quiet hours never went out (seen 2026-12-02).
- Where the integrations screen is.
- Whether broadcasts wait for quiet hours, and the CRM's sending limits and warm-up for a large list (`24-crm-contacts-and-messaging.md` → "Broadcasts (one message to many)").
- Whether listing alert emails carry a working unsubscribe: in a GGMS test account (2026-12-02) `{{unsubscribeLink}}` was blank in one-to-one and bulk email, and no alert was delivered to check (`24-crm-contacts-and-messaging.md` → "Listing alerts").

Meanwhile, say what the screens and a test email show, and that GGMS support confirms the rest.

## Check a test email's headers
A test send is part of every send to many: SI sends one test to the CRM account Owner's own address, and the Owner approves it before anything goes out (`24-crm-contacts-and-messaging.md` → "Broadcasts (one message to many)"). Use that test to read the authentication results:
1. Ask the Owner to open the test email in Gmail in a browser.
2. Next to Reply, click **More → Show original** ([Gmail Help: Trace an email with its full header](https://support.google.com/mail/answer/29436), checked 2026-12-03).
3. Ask them to read out or screenshot only the authentication lines, not the whole header. The receiving server records results in an `Authentication-Results` line, one `method=result` per check, for example `spf=pass`, `dkim=pass`, `dmarc=pass` ([RFC 8601](https://www.rfc-editor.org/rfc/rfc8601.html), checked 2026-12-03).
4. On the Gmail phone app, **View details → View security details** shows "Mailed by" and "Signed by" lines when the email is authenticated ([Gmail Help: Check if your Gmail message is authenticated](https://support.google.com/mail/answer/180707), checked 2026-12-03).

Read the result:
- **All pass, and the domains match the client's domain:** authentication isn't the problem. Look at quiet hours, test mode, the workflow's state or the contact's consent instead.
- **Any `fail`, `none` or `softfail`, or a "Signed by" domain that isn't the client's:** send it to GGMS support with the test's date, the sender address and the failing lines. Never paste contact details or the full header into chat or notes.

## Who changes DNS
- The DNS records sit with whoever hosts the client's domain: their registrar (GoDaddy, Namecheap and others) or GGMS after a name server switch (`12-get-found.md` → "Rules").
- GGMS onboarding sets up email so it sends from the client's domain (`80-ggms-resources.md` → "What GGMS onboarding handles (so SI doesn't duplicate it)"). Fixes go through the onboarding contact or GGMS support.
- The client makes registrar changes themselves, or gives GGMS delegate access to DNS where the registrar allows it, never the account password (`72-give-ggms-access.md`, the registrar row of the table).
- A name server switch moves every DNS record, including the client's own mailbox records. Ask whether they get email at the domain before any switch (`14-launch.md` → "2. Connect the domain"; for a client moving from an old site, `35-site-migration.md` → "6. Launch day: switching the domain").
- **SI never changes DNS** and never asks for registrar, email or CRM passwords (`08-when-things-go-wrong.md` → "Security").

## Gmail and Yahoo rules for senders
Checked 2026-12-03 on [Gmail Help: Email sender guidelines](https://support.google.com/a/answer/81126) and [Yahoo Sender Hub: Sender Best Practices](https://senders.yahooinc.com/best-practices/). Recheck them before quoting numbers; they change.
| Requirement | All senders | Bulk senders |
|---|---|---|
| Authentication | SPF or DKIM | SPF **and** DKIM, plus a DMARC record (policy `p=none` is enough) that passes, with the From domain aligned |
| Unsubscribe | Not in the table for all senders; US law still requires one (CAN-SPAM) | One-click unsubscribe in the message headers for marketing and subscribed mail, plus a visible unsubscribe link in the body. Yahoo says to honor unsubscribes within 2 days |
| Spam complaints | Below 0.3% (Gmail recommends staying below 0.1%) | Same |
| Other | Valid forward and reverse DNS for sending servers; TLS (Gmail) | Same |

Gmail's bulk tier is more than 5,000 messages a day to Gmail addresses. Most rows are settings of the sending platform and the domain (GGMS's), not SI's. The client controls the list and the content: send only to people who agreed, keep the unsubscribe working, keep complaints low.

## Habits that keep email arriving
- Opt-in listing alerts at a frequency the lead chooses; unwanted daily emails get marked as spam and hurt the sender for all mail (`24-crm-contacts-and-messaging.md` → "Listing alerts").
- Every marketing email has the business's postal address, an honest subject and a working unsubscribe that's honored (`24-crm-contacts-and-messaging.md` → "Broadcasts (one message to many)").
- After a send, watch unsubscribes, replies and spam complaints for a day (counts only). Tell GGMS support if complaints or bounces spike (`24-crm-contacts-and-messaging.md` → "A message that went out by mistake").

## Done when
- The CRM has a verified sender identity, or the client knows email can't send yet and has asked their onboarding contact or GGMS support.
- An approved test email shows SPF, DKIM and DMARC as pass for the client's domain, or the failing lines went to GGMS support.
- The client knows the Gmail and Yahoo rules apply to sends to many, and the open CRM questions above are still `Pending verification`.

## Don't
- Don't change DNS records, name servers, SendGrid or sender settings, or Test mode.
- Don't ask for registrar, email or CRM passwords, or for a DNS login.
- Don't send repeated tests to "see if it works now": each one is a real send.
- Don't promise inbox placement.
- Don't paste full email headers or contact details into notes or chat.
