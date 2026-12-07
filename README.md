# Cal.com review: is the free plan enough, what does Teams cost, and can you still self-host? (full pricing table)

Cal.com's free plan is the most complete in scheduling. One user gets unlimited event types, unlimited calendar connections, Stripe and PayPal payments, and two-way Salesforce and HubSpot sync for $0. Teams runs $12 per user per month on yearly billing ($16 monthly), Organizations $28 ($37 monthly). Self-hosting is where older reviews go stale: the commercial product went closed source in April 2026, and the MIT-licensed Cal.diy edition that replaced the public repo is documented for personal, non-production use.

What follows is the current plan lineup with prices from Cal.com's own pricing page, what the 2026 changes mean for self-hosters and EU customers, the per-seat math at 5 and 20 people, and the cases where a different tool fits better.

## Which plan to pick

> - **One person, any number of event types and calendars:** Free. No card needed, no published cap on links or meetings.
> - **Two people or more who need round-robin, collective events or routing forms:** Teams, $12 per user per month billed yearly.
> - **SSO, SCIM, EU or US hosting choice, or CRM-based owner routing:** Organizations, $28 per user per month billed yearly.
> - **SLA, dedicated database, paid on-prem:** Enterprise, quote only.

👉 [compare all four plans and current prices](https://refer.cal.com/frvps-hb3z)

## Cal.com pricing, all four plans

| Plan | What you get, and what changes | Price | Billing | Get started |
| --- | --- | --- | --- | --- |
| **Free (Individuals)** | 1 user; unlimited event types, calendars and links; Stripe and PayPal payments; Calendly import; two-way Salesforce and HubSpot sync; Cal Video; around 100 app integrations | $0 | No card required | [start on the Free plan](https://refer.cal.com/frvps-hb3z) |
| **Teams** | Adds round-robin, collective events (every host must be free), managed events, routing forms, workflows, booking analytics, branding removal, HIPAA compliance | $12 per user/month yearly, about $16 monthly | Yearly billing saves 25% against monthly; 14-day free trial | [start a 14-day Teams trial](https://refer.cal.com/frvps-hb3z) |
| **Organizations** | Adds SAML SSO, SCIM, company subdomain, unlimited sub-teams, role-based permissions, attribute routing, CRM-based owner routing, US or EU hosting, SOC 2 / ISO 27001 / GDPR / CCPA | $28 per user/month yearly, about $37 monthly | Same 25% yearly saving; 14-day trial | [see the Organizations tier](https://refer.cal.com/frvps-hb3z) |
| **Enterprise** | Custom annual contract: dedicated onboarding, SLA and uptime guarantees, HRIS and directory integrations, priority support, dedicated database, paid on-prem | Custom quote | Annual | [ask for Enterprise pricing](https://refer.cal.com/frvps-hb3z) |

Two costs sit outside those numbers. SMS reminders and Cal.ai phone calls run on credits, and the pricing page does not list allowances or per-minute rates, so heavy reminder or AI-calling use needs a quote before you commit. Payment processing fees from Stripe or PayPal are separate as usual.

## What changed in 2026

On 15 April 2026 Cal.com's engineering blog announced that the production codebase moved into a private repository. The public repo was renamed Cal.diy and relicensed from AGPL 3.0 to MIT. The stated reason was security risk introduced by AI tooling; the company's own 14 April post is the reference, and the June 2026 incident that followed was an outage, not a data breach.

Cal.diy keeps the core scheduling logic, the app store, booking flows, paid events, calendar syncs, webhooks, embeds and API v2. It drops Organizations and Teams multi-tenancy, routing forms, the workflow engine, instant booking, the AI phone agent, attributes and segments, SAML SSO, Insights, API v1, the enterprise admin UI, booking audit logging and impersonation. Its documentation calls the project community maintained and strictly recommends it for personal, non-production use; commercial users are pointed to Cal.com or an enterprise on-prem request.

That kills the "self-host Cal.com for free" advice that most 2024 and 2025 reviews still give. Team scheduling, routing forms and SSO are not in the open codebase at all, so a company that wants to self-host those features is looking at a paid on-prem contract. A solo developer running a booking page for themselves can still use Cal.diy.

The second change is geographic. Cal.com said on 30 July 2026 that Cal.eu would close on 1 November 2026, and that date has passed. Teams customers on Cal.eu were upgraded to Organizations and kept their European hosting; individual users were moved to the main Cal.com service. EU hosting now exists only on the Organizations tier. Cal.com, Inc. participates in the EU-U.S. Data Privacy Framework, which is the legal basis for sending EU personal data to the US, so a contract that demands EU-only residency means Organizations or a different vendor.

## Is the free plan enough for one person?

For most solo users, yes. Take a consultant with three meeting lengths (a 15-minute intro, a 30-minute consult, a 60-minute session), two connected calendars, Zoom for one event type and Google Meet for another, and a Stripe deposit on paid calls. Every one of those works on the Free plan, and Cal.com publishes no cap on links, calendars or monthly meetings for the single user.

The contrast with Calendly is the reason people switch. Calendly's free tier allows 1 event type and 1 calendar connection. Three meeting lengths alone would push you onto Calendly Standard at $10 per seat per month.

Free also includes Calendly import, so existing event types move over in minutes rather than being rebuilt, plus the mobile app and a browser extension for pasting availability into an email. What you give up: the Cal.com logo stays on your booking page, and every team feature (round-robin, routing forms, workflows, analytics) is paywalled.

👉 [check what the Free plan includes](https://refer.cal.com/frvps-hb3z)

## What Teams actually costs at 5 and 20 people

Five users on yearly billing comes to $60 a month, or $720 a year. The same five on monthly billing pay $80 a month, $960 a year, so the yearly toggle saves $240. Per user the gap is $48 a year ($16 down to $12).

Twenty users: $240 a month, $2,880 a year. Calendly Teams at $16 per seat on yearly billing runs $320 a month for the same headcount, so Cal.com is $80 a month cheaper, $960 a year, and routing forms and round-robin are included rather than gated behind a higher tier.

Organizations is where the bill jumps. Twenty users cost $560 a month, $6,720 a year, which is 2.33 times the Teams price. The yearly discount is larger in absolute terms ($108 per user per year, $37 down to $28), but the premium buys identity and compliance features: SAML SSO, SCIM provisioning, a company subdomain, unlimited sub-teams, role-based permissions, attribute routing, CRM-based owner routing, and the choice of US or EU hosting.

A 20-person sales team without an IT department demanding SSO gets little from that upgrade. A 20-person team whose security review requires SAML and whose Salesforce owner should decide which rep gets the meeting needs Organizations, and there is no cheaper path to those two features.

👉 [start a 14-day Teams trial](https://refer.cal.com/frvps-hb3z)

## Features and limits that decide the upgrade

Round-robin distribution, collective events where every host must be free, managed events and routing forms all start at Teams. Routing forms are the useful one for inbound: you ask a qualifying question first, then show the calendar that matches the answer. CRM-based owner routing, where the Salesforce or HubSpot record owner becomes the host, requires Organizations.

API v2 allows 120 requests per minute per API key by default. Support can raise that to roughly 200 per minute or higher, possibly at extra cost. Platform signups for new developers ended on 15 December 2025, so anyone embedding scheduling in their own product should plan on OAuth instead, and request higher rate limits before launch rather than after.

Two operational facts rarely appear in reviews. The first is the release cadence: versions shipped roughly monthly from v5.9 in November 2025 to v7.0 in November 2026, with v6.9 bringing back Cal.ai alongside Workflows 2.0 and a troubleshooting tool for availability conflicts, and v7.0 adding ticketed Events, a Discover marketplace and a Mac desktop app. Feature growth is fast, and so is interface churn for admins.

The second is the 22 to 23 June 2026 incident, which ran about 21.5 hours from report to resolution. A multi-region failure at Trigger.dev, Cal.com's background-job provider, froze more than 13,000 tasks and disrupted booking emails and webhooks. The post-mortem mentions no data exposure. If your product depends on Cal.com webhooks firing, build retry handling and watch the status page; that dependency is a real operational cost.

## What users say

G2 shows 4.6 out of 5 from roughly 150 reviews. Praise centres on ease of scheduling, time-zone handling and integrations with Google Calendar, Zoom and Meet. Complaints are consistent: initial setup feels overwhelming because there are so many settings, documentation for workflows and routing forms could be clearer, advanced mobile settings are easier on desktop, booking pages slow down when many custom rules pile up, and analytics are shallower than expected.

Trustpilot sits at about 4.7, though review counts differ between snapshots, so treat the score as approximate rather than exact. Recent reviews praise fast support, including one Organizations customer who had picked annual billing with an extra seat and got it corrected almost immediately. The negative ones are worth reading too: a November 2026 reviewer reported a bug showing zero availability for an entire year, another said bugs and issues occur often while still praising the support team's response speed. A few mention slow replies on payment or account problems.

Product Hunt shows around 4.8 from 84 reviews, with critical comments focused on bugs and support. On Reddit the closed-source threads are the loudest, with users questioning the AI security rationale and raising trust concerns.

## How Cal.com compares with alternatives

| Tool | Free tier | Paid entry point | Where it fits better |
| --- | --- | --- | --- |
| **Cal.com** | 1 user, unlimited event types and calendars | Teams $12/user/month yearly; Organizations $28 | Teams wanting deep free tier, per-seat team pricing, EU hosting on Organizations |
| **Calendly** | 1 event type, 1 calendar connection | Standard $10/seat/month yearly; Teams $16 for round-robin and routing forms, SSO as an add-on; Enterprise from about $15,000/year for 50 seats | Invitees who already recognize the link |
| **SavvyCal** | Yes | Basic $10/user/month yearly, Premium $17, two months free on yearly | Sellers who care about how the invitee picks a time; it overlays the invitee's calendar on yours |
| **Acuity Scheduling** | No free plan, 7-day trial | Starter $16/month yearly ($20 monthly), 1 calendar, payments, client forms, email reminders | Service businesses selling packages and memberships |
| **TidyCal** | Free plan above the paid tier | $29 one-time for up to 10 calendars, Zoom and Meet links, group bookings | Solo operators who want to pay once |
| **Chili Piper** | None | Enterprise inbound routing; 2026 reports put Routing and Scheduling near $15,000/year, with a standalone ChiliCal option around $12/user/month and a high seat minimum. Pricing is disputed across sources | Large sales orgs routing inbound leads at scale |

## Who should skip Cal.com

Three groups should look elsewhere or budget differently.

If you need free, self-hosted team scheduling with round-robin, routing forms and SSO, the open codebase no longer provides it. Cal.diy covers personal use; team features mean a paid plan or a paid on-prem contract.

If you need SMS and AI calling rates in writing before signing, the pricing page will not give them to you. Reminder volume and AI phone minutes are credit-based and unpriced publicly, which makes total cost hard to forecast.

If you want the shortest setup path, Calendly is still the calmer onboarding, at the cost of a thinner free tier. And if your contracts require EU-only data residency and Organizations is out of budget, an EU-hosted competitor is the honest answer rather than migrating to Cal.com's US entity.

## FAQ

**Is Cal.com still open source?**
No. The commercial product moved to a private repository on 15 April 2026. The public code continues as Cal.diy under the MIT licence, and it is aimed at personal, non-production use.

**Does the free plan have hidden limits?**
Cal.com publishes no caps on links, calendars or meetings for the single user, and the plan includes payments and CRM sync. What you do not get is any team feature, and the Cal.com branding stays on your booking page.

**Can I self-host it?**
Cal.diy can be self-hosted, but it lacks team scheduling, routing forms, workflows, Insights, SAML SSO and API v1. Commercial self-hosting goes through an Enterprise on-prem arrangement.

**What happens to EU data now that Cal.eu is gone?**
Cal.eu closed on 1 November 2026. EU hosting is available on Organizations, and Cal.com, Inc. relies on the EU-U.S. Data Privacy Framework for transfers to the US. Contracts requiring EU residency need Organizations or another vendor.

**Is there a free trial on paid plans?**
Yes, 14 days on both Teams and Organizations.

**Can I switch from yearly to monthly, or get a refund?**
Billing terms are not published on the pricing page. Confirm the contract terms and the trial length with sales before you pay for a year.

## How to decide

Match the plan to the one capability you cannot work without. One person booking meetings: stay on Free, no card, unlimited event types and calendars. Two to twenty people who need round-robin, collective events or routing forms: Teams on yearly billing, which saves 25% against monthly. SSO, SCIM, EU hosting or CRM-based owner routing: Organizations, after checking whether that 2.33x premium over Teams buys something your IT or sales ops team actually requires.

Two things to settle before you pay: the SMS and Cal.ai credit allowance for your reminder volume, since neither is priced on the page, and whether EU hosting is a contractual requirement, because that decision alone moves you from $12 to $28 per user.

👉 [review the plans and start on the free tier](https://refer.cal.com/frvps-hb3z)
