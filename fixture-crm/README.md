# Fixture CRM for Claude

Fixture is an AI-native, self-updating CRM and agentic GTM suite for founder-led startups and early GTM teams. This plugin connects Claude to your Fixture Organization so you can find new customers and leads, prepare for customer Meetings, log call recaps, and review your sales pipeline, all from a conversation.

Fixture keeps one record per customer, built from your email, calendar, meeting notes (Granola, Circleback, Zoom, Google Meet, Notion Meetings), Slack, Stripe billing events, and PostHog product usage. Every fact links to its source, so Claude's answers cite where they came from.

## What's included

- **Fixture connector**: Fixture's remote MCP server at `https://api.fixture.app/api/mcp`. You sign in with your Fixture account, choose an Organization, and approve the access Claude gets.
- **Four skills** that teach Claude how to use Fixture's Leads, Accounts, Contacts, Deals, Meetings, Notes, and Tasks, described below.

### finding-new-customers

Finds companies that match your ideal customer profile or look like your best customers, finds the right people at them, skips anyone already in your CRM, and saves the matches you pick as Leads. Try:

- "Find B2B startups similar to our best customers and save the top matches as leads."
- "Find VP Sales contacts at Series A fintech companies in New York."
- "Research this company and its founders, check LinkedIn, and find similar target accounts."

### preparing-meetings

Builds a brief before a customer Meeting from upcoming Meetings, matched Accounts and Deals, earlier Meeting notes, and open Tasks. Try:

- "Prep me for my 2pm call with Acme."
- "What should I know before my next customer Meeting?"
- "Summarize everything we've discussed with Acme and what's still open."

### reviewing-pipelines

Summarizes a Pipeline with Stage totals, the Deals that need attention, and open follow-ups. Try:

- "How does my sales pipeline look this week?"
- "Which Deals in my sales pipeline haven't moved in 14 days?"
- "What are my overdue follow-ups on open Deals?"

### logging-meeting-outcomes

Turns your call notes into a Note, Deal updates, and follow-up Tasks in Fixture. Claude shows every change and writes it only after you confirm. Try:

- "Here are my notes from the Acme call. Log them in Fixture."
- "Log the outcomes from my Acme call and add follow-up Tasks for next week."
- "Move the Acme Deal to Proposal and record what we agreed."

## What the tools can change

The connector's tools read, create, and update records in your Fixture CRM. They can permanently delete Contacts, Deals, Leads, Lead Lists, Notes, Tasks, Pipelines, and Pipeline stages. They can create Customer Agent drafts, which do not run until a person turns them on in Fixture, and permanently turn off a Customer Agent. The skills ask you to confirm before every change. The tools do not send email or messages, publish anything, make payments, or change who has access to your workspace.

## Business contact data

People search returns names, job titles, employers, profiles, and business email addresses and phone numbers. Contact details come from licensed providers such as 5x5, which collect them through opt-in networks with the person's consent. Other results come from public websites and professional profiles. Fixture uses this data for business-to-business sales research. Anyone listed can ask to see, correct, or remove their information by emailing [privacy@fixture.app](mailto:privacy@fixture.app); no Fixture account is needed.

## Get started

1. Add the plugin, then connect **Fixture** from the plugin's Connectors list.
2. Sign in to Fixture, choose your Organization, and approve the requested access.
3. Ask Claude one of the prompts above.

You need a Fixture account. To get access, visit [www.fixture.ai](https://www.fixture.ai).

## Data and privacy

The plugin contains only instructions and a connector entry. It runs no code on your computer and stores nothing itself.

When you use it, Claude calls the Fixture connector with your permission. The connector reads and, when you confirm a change, writes CRM records in the Fixture Organization you selected at sign-in. Fixture's OAuth sign-in limits Claude to that Organization, your role, and the access you approved. The plugin sends data to no service other than `api.fixture.app`.

- Privacy policy: [www.fixture.ai/privacy](https://www.fixture.ai/privacy)
- Terms of service: [www.fixture.ai/terms](https://www.fixture.ai/terms)

## Learn more

- [Fixture for Claude](https://www.fixture.ai/learn/integrations/claude)
- [Fixture MCP setup guide](https://www.fixture.ai/docs/guides/agents/fixture-mcp)

## Support

Email [support@fixture.app](mailto:support@fixture.app).
