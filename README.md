# AI Appointment Setter CRM Integration: What Has to Land in Your CRM, Who Sends the Calendar Invite, and Does CloseBot Fit Your Stack? (Plans, Pricing and a Real Setup Walkthrough)

An AI appointment setter is only as good as the records it leaves behind. A CRM integration that actually works does four writes on every lead: upsert the contact by email, log every call and text onto the timeline, create a meeting record with a real outcome value, and create or advance a deal. Skip one and the damage is quiet. No-show reports count missed meetings as completed, deals never enter the pipeline, and the next rep opens the record with no idea what was already said.

CloseBot is one of the tools agencies and small sales teams shortlist for this job. Its homepage claims native connections to HighLevel, HubSpot, its own CRM and custom stacks, over a million appointments booked, 40+ languages, 99.99% uptime and HIPAA compliance. There is a free plan, billing is month to month, and no credit card is needed to start.

Whether it fits your stack comes down to details the homepage doesn't cover: which booking route the agent uses, what it writes into the CRM, and who owns the field mapping after launch. This article works through all three, then puts CloseBot's plans and limits next to them.

> **Quick verdict.** Start on the **Free plan** (100 messages a month included, no card) to test one agent against your real calendar. A company selling its own services wants **Business**, which includes 500 messages with no per-message charge. Agencies reselling to clients want **Agency**: white-label client portal, unlimited team seats, per-message billing you mark up. Both paid plans bill monthly, come with a 7-day trial, and carry no refunds. AI provider token costs sit outside the subscription, because CloseBot V2 requires your own API key.
>
> 👉 [See CloseBot's current plans and start free](https://app.closebot.com/register?fpr=li87)

## CloseBot plans at a glance

| Plan | Who it's for | Messages | Price | Billing | Get started |
| --- | --- | --- | --- | --- | --- |
| **Free** | Testing one agent, solo operators, low volume | 100/month included, then $0.08 per message | **$0** | Monthly, no card | [Start free](https://app.closebot.com/register?fpr=li87) |
| **Business** | A company running its own pipeline | 500 included on any paid Business plan; raise the ceiling for bulk pricing; 2× overage rate drawn from your wallet | Monthly subscription, base amount shown on the plans page | Monthly, 7-day trial | [See Business pricing](https://closebot.com/plans?fpr=li87) |
| **Agency** | Agencies building done-for-you offers, white label, re-billing | Per-message, with a markup you set; one user included, $5 per additional user | Monthly subscription plus per-message | Monthly, 7-day trial | [Start the Agency plan](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |

Two things the table can't show. First, the base subscription amount for the paid plans is quoted on the plans page and at checkout, not in the help docs, so confirm it there before you commit. Second, the per-message rate for Agency plans differs between two CloseBot sources: the help centre lists $0.006 per message, while the plans page FAQ quotes a flat $0.012. The plans page is the newer of the two. Check the figure at checkout rather than budgeting from either number.

## What "CRM integration" actually means for an AI appointment setter

A working integration is four writes plus one routing decision. Anything less and your reporting quietly degrades.

| Write | Object and key fields (HubSpot naming) | What breaks without it |
| --- | --- | --- |
| **Contact upsert** | `/crm/v3/objects/contacts/batch/upsert` with `idProperty=email`; lead status set to `Attempted to contact`, then `Connected` once a two-way conversation starts | Duplicate contacts, and "contacted" and "reached" collapse into one number |
| **Call and message logging** | Call: `hs_timestamp`, `hs_call_body`, `hs_call_direction`, `hs_call_duration` in milliseconds, `hs_call_status`, `hs_call_recording_url`, association type 194. SMS/WhatsApp: Communication with `hs_communication_channel_type`, `hs_communication_logged_from = CRM`, `hs_communication_body`, association type 81 | Reps re-ask questions the bot already answered, and text threads live outside the timeline |
| **Meeting with outcome** | `hs_timestamp` (HubSpot expects `hs_meeting_start_time` to match), start and end time, title, `hubspot_owner_id`, `hs_meeting_outcome = SCHEDULED`, association type 200 to the contact and 212 to the deal | The meeting never reaches meeting reports, so show rate can't be measured |
| **Deal** | `dealname`, `dealstage`, `pipeline` written as internal IDs | Pipeline value starts late or not at all, and stage-based workflows never fire |

HubSpot has five meeting outcomes: `SCHEDULED`, `COMPLETED`, `RESCHEDULED`, `NO_SHOW` and `CANCELED`. No-show and show-rate reports read that field directly. An integration that sets `SCHEDULED` at booking time and never updates it turns every no-show into a completed meeting, which is the single most common way an AI setter makes a sales dashboard lie.

Two details break most first attempts. Deal stages and pipelines must be written as internal IDs, not the labels visible in the UI, so a pipeline rebuilt by an admin can silently break deal creation. Lifecycle stage, by HubSpot's default, only moves forward through HubSpot tools, so a setter trying to push a contact back to an earlier stage won't succeed unless the current value is cleared first.

If you're on Sales Hub Professional or Enterprise and use the leads object, map the setter's status to lead label and disqualification reason instead of the contact's lead status.

👉 [Check whether CloseBot covers your CRM before you build anything yourself](https://closebot.com/plans?fpr=li87)

## The two booking routes, and who actually sends the calendar invite

Route A books through a HubSpot scheduling page. The setter reads availability and calls the Scheduler API at `/scheduler/v3/meetings/meeting-links/book`. HubSpot checks the rep's connected Google, Office 365 or Exchange calendar to prevent double-booking, then creates the event on the organiser's and attendees' calendars. Round-robin rules, availability windows and invitations all stay inside HubSpot.

Route B books in the setter's own calendar and then logs the meeting with `POST /crm/v3/objects/meetings`. Creating a meeting record is not the same as sending an invitation. Somebody still has to send the calendar invite, and if nobody owns that step, you get a booked meeting in the CRM and a prospect who never received anything.

Route A suits teams whose reps live in HubSpot and want one source of truth for availability. Route B suits setters that manage their own calendar, or that work across several CRMs and only push records into HubSpot. Either way, the meeting has to exist as a meeting record associated with the contact, or HubSpot reporting can't see it.

## What CloseBot says it connects to

CloseBot's own materials list native integration with HighLevel, HubSpot, its own CRM and custom stacks, under a "No CRM Lock" positioning. The same page advertises omni-channel coverage across every text-based channel in your CRM, standalone operation without a CRM at all, 40+ languages, a drag-and-drop builder, a testing portal, human takeover, rollback and Smart FAQ that re-engages leads once a flagged question is answered. MCP and API access are included, so anything doable in the UI is doable programmatically.

For HubSpot specifically, CloseBot's marketplace listing adds concrete detail. Connection happens through OAuth in "30 seconds or less". The agent qualifies across HubSpot channels including live chat, SMS and Facebook Messenger, books meetings onto HubSpot calendars with reschedule and cancel support, and updates contact properties and lists while it chats. Contact data stays in HubSpot. CloseBot receives updates through app webhook events and writes back through the HubSpot API. Agencies can run multiple HubSpot portals from one CloseBot account, and the testing portal previews which properties, lists and calendars the agent will touch before you go live.

The 30 seconds covers the OAuth handshake. The work that decides whether your reports function sits behind it: which properties get written, which outcome values get set, and which pipeline stages the deal lands in.

CloseBot's own docs describe the connection plainly. Open the Sources page, add a source, pick HubSpot, click Connect, approve the scopes in the pop-up, name the account, then click Add Source. Uninstalling works from either side: remove the source in CloseBot, or remove the app from the HubSpot installed-apps list.

## A real CloseBot CRM setup, step by step

CloseBot's public documentation for its Seedly CRM integration is the most detailed account of what a live connection involves, and the shape carries over to other CRMs even though the specifics don't.

**What setup creates.** A published assistant built from the CRM's starter template and filled with the sub-account's business details. A source named "CRM – [sub-account name]" so an agency running many connections can tell them apart. A scoped API key minted just for that connection. Source variables called `base_url` and `key`, declared by the template and filled with real values. Webhooks in both directions, plus a contact map covering fifteen fields including `contact.timezone`, so the agent receives the current contact with every message instead of looking one up. A read-back verification and a test event, so "connected" means the path answered rather than that the requests returned 200.

**Failure is loud.** If any step fails, the setup aborts, nothing is saved on the CRM side, and the error names exactly what was created in CloseBot (an unused source, for example) so you can clean it up before retrying. That behaviour matters more than it sounds: half-wired connections that report success are how teams end up with agents that answer but never book.

**Two keys, two jobs.** The agency key authorises the setup itself, gets used once and isn't stored. The scoped key is minted by the CRM during setup and dropped straight into the bot's variables for tool authentication. On the recommended path the user never sees or handles the second key.

**The steps.** In the CRM, go to Automation → Livechat → AI Auto-Reply. Paste the CloseBot agency key and click Check key. Choose "Create the assistant for me" (the default and recommended route) or "Use an existing bot" with a bot ID. Optionally add trigger tags, comma separated; with tags set, the bot only answers contacts carrying at least one match, and leaving the field blank means it answers everyone. Click Connect CloseBot. Forwarding stays off at this point, and the success message says so.

**Three checks after connecting.** Open the assistant canvas and confirm Start flows into Calendar Booking or Dispatch Booking. The template ships both bots preset but leaves Start deliberately unwired, so this is one manual action you must take. Confirm the source is attached with `base_url` and `key` populated; variables declared under other names are left for you to fill. Confirm the bot is published, because channels only talk to the published version. A created assistant arrives published; a bot you brought yourself keeps whatever state you left it in.

**Contact updates are deliberately narrow.** The update endpoint does one thing per call: set a standard field, set one custom field, add a tag, or remove a tag. The reason is practical. Some bot builders can only substitute single values into a request body, and a nested update from such a builder turns into an empty request that succeeds and writes nothing. Tags merge server-side, so adding the same tag twice is harmless, and the endpoint refuses to change contact ownership or source. The contact ID comes from the webhook that delivered the message, and the bot should be instructed never to guess IDs, field names or values.

**There is no Get Contact step.** The contact arrives with the message through the source webhook and the contact map, timezone included. An older lookup tool remains in the template library as a fallback but isn't bound.

**The test sequence that proves it works.** Send a message through an enabled channel so the webhook supplies a real contact ID. Correct your details in conversation (first name, last name, phone, email, timezone) and watch the CRM record pick them up, timezone included. Ask what appointments are available, pick a type, and confirm one exact returned time rather than "sometime Thursday". Check the appointment in the CRM for the right contact, type, time and timezone. Then use the same conversation to look it up, move it and cancel it, confirming both slots reopen. Delete the test appointment and contact when you're done.

## Credentials, scopes and webhooks

The credential you choose decides what the integration can even do. In HubSpot there are four options, and a shared user login is not one of them.

| Credential | Who creates it | Webhooks | Use it when |
| --- | --- | --- | --- |
| Service key | Super admin or a user with developer tools access, under Settings → Integrations → Service Keys | No | The setter only reads and writes records and gets new leads another way |
| Static-auth app | Your developer, through the HubSpot CLI | Yes | You build the connector in-house and want HubSpot pushing events to it |
| Vendor OAuth app | The setter's vendor; you approve scopes on install | Yes | The vendor already ships a HubSpot integration |
| Legacy private app | Super admin | Yes | An existing integration already depends on one; HubSpot says these lack the latest features |

Minimum scopes for a setter are `crm.objects.contacts.read` and `crm.objects.contacts.write`. Add `crm.objects.deals.write` if it creates deals. HubSpot positions service keys as the data-only replacement for legacy private apps, which is why webhooks stay with project-based apps.

Triggers have their own constraints. App webhooks on a static-auth or OAuth app can fire when a contact is created. The workflow action "Send a webhook" requires Data Hub Professional or Enterprise. Failed webhooks retry for up to three days; 4XX errors other than 429 are not retried at all. Polling the contacts API with a service key works too, but a five-minute polling interval adds up to five minutes of latency to every response.

Rate limits rarely bind on a per-lead basis. One fully worked lead costs roughly ten requests: one contact upsert, three calls, four messages, one meeting, one deal, with associations sent inline. At 250,000 requests a day per account on Free and Starter, that's 25,000 leads a day in theory. The limit that bites is the burst: 100 requests per 10 seconds is 10 per second, so a 500-lead import needs a queue, not a loop. Legacy private apps get 190 requests per 10 seconds on Professional and Enterprise.

👉 [Start a free CloseBot account and test the connection against your own calendar](https://app.closebot.com/register?fpr=li87)

## What breaks after go-live

Four failures account for most of the damage, and none of them show up on launch day.

**Phone-only leads duplicate.** Email is HubSpot's primary unique identifier, so a lead that arrives with only a phone number creates a new record every time. Search by phone as well as email in your acceptance test.

**Meeting ownership drifts.** When a rep leaves and their `hubspot_owner_id` is reassigned or orphaned, meetings booked by the agent stop landing on anyone's record.

**Stage IDs change.** Someone rebuilds a pipeline, internal IDs shift, and deal creation starts failing silently.

**Outcomes stop updating.** The agent sets `SCHEDULED` on the first booking and never touches the field again, so no-shows look like completed meetings and show rate climbs for no reason.

The launch checklist that catches most of this: the setter answers within your target time; exactly one contact exists after a test lead; every call and message sits on the timeline with a summary; the meeting has the right owner, start time and timezone with outcome `SCHEDULED`; marking a no-show inside the setter flips HubSpot to `NO_SHOW`; the deal sits in the right pipeline and stage and its workflows fired.

That checklist is also why "connect your CRM, no developers required" and "build the integration yourself" are different jobs. Buying a vendor's finished connector is configuration. Building one means handling property mapping, retries, 429 responses, stage ID maintenance, and someone reviewing timelines weekly.

## Pricing and plan fit

The published cost structure has three moving parts: the monthly subscription, message volume, and AI provider tokens.

**Free** covers 100 messages a month at no cost, with $0.08 per message beyond that. It's a real plan, not a countdown timer, and it's enough to run the test sequence above on one agent.

**Business** includes 500 messages on any paid plan. You can raise the monthly ceiling to get bulk pricing, and overflow is charged at a 2× overage rate drawn from your wallet. CloseBot's FAQ states Business plans see no additional per-message cost, which makes it the simpler option for a single company that doesn't want to think about markup.

**Agency** flips to per-message billing with a markup you set, plus a white-label client portal, unlimited team seats, 50+ templates, 24/7 human support and full re-billing of costs. One user is included in the base plan and each additional user costs $5. The agency wallet model routes client top-ups to your Stripe account and your own top-ups to CloseBot.

Then there's the cost line most plan comparisons skip. CloseBot V2 requires your own API key from a provider such as Anthropic or OpenAI, and the subscription doesn't cover those token costs. If you unlock the Agent Node, messages are billed as token costs rather than segments, which can mean more than one segment per message. Budget for both.

Two policy details to note before you commit: paid plans carry a 7-day trial before billing starts, and there are no refunds. Billing is month to month, so you can upgrade, downgrade or cancel at any time.

👉 [Compare the Free, Business and Agency plans side by side](https://closebot.com/plans?fpr=li87)

## Who should choose CloseBot, and who shouldn't

**CloseBot fits** agencies running several client CRMs from one account, teams that refuse to be locked to a single platform, and inbound-heavy businesses where most conversations start as live chat, SMS or Messenger. The white-label portal and re-billing on the Agency plan exist precisely for that reseller motion, and the Business plan points the same agents at your own pipeline instead of a client's.

**CloseBot fits less well** if your motion is voice-first outbound. CloseBot works across text-based channels in your CRM; it isn't positioned as an outbound dialer. Callers, a voice, text and chat setter, is more explicit about that use case, with vendor-published figures of 40% fewer missed bookings, up to 80% cost savings, 60% instant slot refill and 25% fewer no-shows. Those are the vendor's own numbers, published alongside a note that results depend on workflow, audience, integrations and measurement.

Foxtra is another option worth knowing about if calendar orchestration and CRM sync across several systems is the priority. Its published integration list covers Google Calendar, Outlook 365, Calendly, HubSpot, Salesforce, Pipedrive and custom APIs, and the page doesn't list pricing.

One more reason to hold back: if nobody on your team can own acceptance testing and a weekly look at meeting timelines, any AI setter will produce records you can't trust, whatever the subscription costs.

## FAQ

**Does CloseBot integrate with HubSpot?**
Yes. CloseBot lists HubSpot as a native integration, and its documentation describes an OAuth connection from the Sources page. Its marketplace listing says the agent books to HubSpot calendars with reschedule and cancel support, updates contact properties and lists, and keeps contact data inside HubSpot while using app webhook events and the HubSpot API to read and write.

**Can I trigger CloseBot from a HubSpot workflow?**
It depends on the connection type. A workflow's "Send a webhook" action requires Data Hub Professional or Enterprise. App webhooks on a static-auth or vendor OAuth app can fire on contact creation. A service key cannot receive webhooks at all, so a service-key setup polls the contacts API instead, and polling every five minutes adds up to five minutes of delay.

**Will booked meetings show up on my calendar?**
If the booking goes through a HubSpot scheduling page, HubSpot checks the rep's connected calendar for conflicts and creates events on the organiser's and attendees' calendars. If the setter books in its own calendar and only logs a meeting record, the record alone doesn't send an invitation. Confirm in writing which side sends the invite.

**Is CloseBot voice or text?**
Text-based channels inside your CRM, across 40+ languages, running 24/7. If your buyers expect a phone call within seconds of a form fill, look at voice-first tools first.

## Before you decide

The decision rules are short. If you're validating whether an AI setter can handle your real conversations, use the Free plan and run the seven-step test above with a disposable contact. If you're a company selling your own services, Business is the fit, because 500 included messages with no per-message charge keeps the maths simple. If you resell to clients, Agency pays for itself through the white-label portal and message markup, provided you confirm the current per-message rate at checkout, since CloseBot's own two sources disagree on it.

Two things to confirm before you pay: the base subscription amount shown on the plans page, and who on your team owns field mapping, deal stage IDs and the weekly timeline review. The second one decides whether the integration still works in six months.

👉 [Start free on CloseBot and run one test lead end to end](https://app.closebot.com/register?fpr=li87)
