# Signal House

> **Staging branch, for Signal House internal testing only.** This branch connects to
> `https://mcpstaging.signalhouse.io/mcp` and staging accounts, not the production server named
> below. Install the released plugin from `main`.

Work with your [Signal House](https://signalhouse.io) business texting account from Cursor and
Grok Bot. Ask about your phone numbers, 10DLC brands and campaigns, message delivery, and wallet
balance. When you ask it to, the agent can also send SMS and MMS, buy or release numbers, and
register brands and campaigns. The plugin's skills tell it to ask you before each of these;
[Safety](#safety) explains how to make sure it does.

The plugin connects to Signal House's hosted MCP server, `https://mcp.signalhouse.io/mcp`. You sign
in with your Signal House account. There is no API key to copy, and nothing runs on your computer.

## Connect in Cursor

1. Install the Signal House plugin from the Cursor Marketplace, or add this repository as a plugin.
2. When Cursor asks you to sign in, approve access in Signal House.
3. Check that **Account** is the Signal House account you want to use, then approve. If the
   approval screen shows an unexpected application name or redirect address, stop.

## Connect in Grok Bot

1. In Grok Bot, open **Connect apps**, find **Signal House**, and connect it. You can also ask your
   Bot: "Connect the Signal House app."
2. Sign in to Signal House if asked.
3. The approval screen should say **Grok Bot**, marked **Verified by Signal House**, and show that
   access is sent to an address on `www.cursor.com`. Grok Bot is built with Cursor, and Cursor's
   service completes its sign-ins. If the screen shows any other name or address, stop.
4. Check that **Account** is the Signal House account you want Grok Bot to use, then approve.

To send messages you need a Signal House account with funds in its wallet, an approved 10DLC
campaign, and a number assigned to that campaign.

## What you can ask

Look things up. Nothing changes:

- "What's my Signal House balance, and what did I spend this week?"
- "List my numbers and the campaign each one is on."
- "Is my appointment-reminders campaign approved? If it was rejected, why?"
- "What do I pay per MMS?"
- "How did yesterday's texts do? Why did some fail?"
- "Who opted out this month?" or "Has 15125550142 opted out?"
- "Show me replies from the last week." You see who replied and when, not what they wrote.

Take actions. The skills tell the agent to ask you to approve each one:

- "Text 15125550142 from 17375550100: 'Your order #1042 shipped today. Reply STOP to opt out.'"
- "Find three numbers in area code 512 I could buy," then "Buy the first one." Signal House shows a
  price preview first and buys only after you approve it.
- "My campaign review looks stuck. Nudge it."
- "Put 17375550100 on my appointment-reminders campaign." Signal House shows a preview first and
  assigns only after you approve it.

## What's included

- **MCP server:** 33 tools, 20 that read and 13 that make changes. Buying, releasing, and assigning
  numbers and deleting campaigns always return a preview first. The full list is in the
  [Signal House MCP docs](https://app2.signalhouse.io/docs/mcp).
- **Skills:**
  - `signalhouse` sets the approval rules every Signal House action follows and sends work to the
    right skill.
  - `signalhouse-messaging` drafts, sends, and tracks SMS and MMS, and reports on delivery,
    failures, replies, and opt-outs.
  - `signalhouse-10dlc` handles brand and campaign registration, appeals, campaign health, and
    buying, releasing, and assigning numbers.

## Safety

- Approve each send, purchase, release, assignment, and registration on its own. In Cursor, use the tool
  approval prompt and don't choose **Always allow** for Signal House sends or purchases. In Grok
  Bot, Auto Review lets most actions run without asking, so add **Ask first** rules in its approval
  settings, for example "Ask first before any Signal House action that sends an SMS or MMS, to
  anyone" and "Ask first before buying or releasing a Signal House phone number." Don't choose
  **Always allow** for Signal House sends or purchases.
- Don't connect Signal House to a Bot your team shares, or to a Bot connected to Slack. Anyone who
  can talk to that Bot can use the connection.
- You are responsible for consent. Text only people who agreed to hear from your business. Signal
  House blocks numbers on Do Not Contact lists for every message, and blocks people who replied STOP
  on the campaign they opted out of.
- Messages and tool results pass through the client and its AI models. Don't send protected health
  information unless your agreements allow it.

## Limitations

- The connection can do what your Signal House user can do, limited to the access listed on the approval screen.
- Signal House asks you to sign in again every 30 days.
- The agent can list messages, replies, failures, and opt-outs, but it never sees what a message
  says: it gets delivery details only (time, numbers, status, and errors).
- Buying, releasing, assigning, and deleting work only in your active Signal House group. That starts as the
  **Account** on the approval screen. If you switch groups in the portal, the agent follows when its
  access next renews.

## Disconnect

Disconnect in the Signal House portal under **Settings → Security → Connected Applications**.
Disconnecting stops new tokens, but the token the client already holds keeps working until it expires,
about 12 hours at most today. To cut access at once, reset your Signal House password. That also
signs you out of the portal everywhere.

## Privacy, terms, and support

- Privacy policy: https://signalhouse.io/privacy-policy
- Terms: https://signalhouse.io/terms-and-conditions
- Acceptable use: https://signalhouse.io/acceptable-use-policy
- Docs: https://app2.signalhouse.io/docs/mcp
- Support: support@signalhouse.io

## License

MIT. See [LICENSE](LICENSE).
