# Handoff Design: Who Holds the Work

Guidance on Block Kit layouts for work that changes hands: one agent passing a task to another,
an agent handing a task back to a person when it reaches its limit, and a person taking work
back from an agent. As in `design-principles.md`, this covers _appropriateness_, not validity.
Slack's agent design guide (`https://docs.slack.dev/concepts/agent-design.md`) notes that
agent-to-agent handoffs are still being defined; these patterns build on its guidance on
confirmation and control. For the approval that often ends a handoff, see `human-in-the-loop.md`.
Apply these principles unless the developer explicitly asks otherwise.

## Decide when work changes hands

- **Hand off when the next step is outside what the current agent may do**: a spending limit, a
  system it can't reach, or a decision that needs a person. Name that limit in the handoff.
- **Keep holding and owning separate.** An agent _holds_ the work while it acts on it; a person
  _owns_ the outcome. Holding changes with every handoff. Owning changes only when a person
  reassigns it.
- **Don't present internal steps as handoffs.** A sub-agent called inside one run is progress
  (see `agent-progress-design.md`). It's a handoff when another agent or a person becomes
  responsible for the next step, and the people in the channel need to know who that is.

## Pick the pattern

| The work is… | Use |
|---|---|
| moving from one agent to another | **Custody card**: one message that says who holds the work now, who owns it, and what was passed along |
| at an agent's limit, and needs a person | **Handback**: an approval gate addressed to the owner, kept in step with the custody card |
| needed back by a person before the agent finishes | **Take back**: a button on the custody card and the Home tab that stops the agent |
| one of many items held across agents | **Holding view**: a Home tab grouped by who holds each item |

### Custody card

- **Post one parent message when the work first changes hands, and update it in place** with
  `chat.update` at each later handoff. Don't post a new message per handoff: the thread holds the
  work, and the card holds the state.
- **Lead with what the work is and why it moved, by name**: "Northwind was charged twice for
  INV-2291 ($1,240). Refunds over $500 belong to Billing, so I'm handing this to Billing Agent."
- **Show custody in `fields`**: Holding now, Owner, Passed along, Kept back. "Kept back" says
  what the receiving agent can't see (card numbers, a customer's private message), which is the
  first thing a reviewer will ask.
- **Show the chain in a `context` line**: "Support Agent → Billing Agent · Handoff 1 of 1".
- **Put the way back on the card**: a "Take It Back" button for the owner, and optionally a
  "Why Billing?" button that answers in an ephemeral message.
- **Write the `text` fallback as the current state**: "Northwind double charge: held by Billing
  Agent", so notifications and screen readers say who holds the work.
- **Give each version of the card a new `block_id`** (`card_fields_v2`), so a click on an
  outdated card can be recognized, as with approvals.

A minimal custody card:

```json
{
  "text": "Northwind double charge: held by Billing Agent",
  "blocks": [
    {
      "type": "section",
      "block_id": "card_intro",
      "text": { "type": "mrkdwn", "text": "*Northwind was charged twice for invoice INV-2291 ($1,240).* Refunds over $500 belong to Billing, so I'm handing this to Billing Agent." }
    },
    {
      "type": "section",
      "block_id": "card_fields_v1",
      "fields": [
        { "type": "mrkdwn", "text": "*Holding now*\nBilling Agent" },
        { "type": "mrkdwn", "text": "*Owner*\n<@U0123456789>" },
        { "type": "mrkdwn", "text": "*Passed along*\nThe invoice, both charge records, and the customer's message" },
        { "type": "mrkdwn", "text": "*Kept back*\nCard details. They stay in the billing system." }
      ]
    },
    {
      "type": "actions",
      "block_id": "card_actions_v1",
      "elements": [
        { "type": "button", "action_id": "handoff_take_back", "text": { "type": "plain_text", "text": "Take It Back" }, "value": "handoff_2291" },
        { "type": "button", "action_id": "handoff_why", "text": { "type": "plain_text", "text": "Why Billing?" }, "value": "handoff_2291" }
      ]
    },
    {
      "type": "context",
      "elements": [ { "type": "mrkdwn", "text": "Support Agent → Billing Agent · Handoff 1 of 1" } ]
    }
  ]
}
```

### Handback to a person

- **Address the owner and name the limit**: "Refund $1,240 to Northwind's card ending 4242?
  That's over my $1,000 limit, so it's yours to approve."
- **Build it as an approval gate** (see `human-in-the-loop.md`), with a "Runs as" field such as
  "Billing Agent, on behalf of <@U0123456789>".
- **Update the custody card at the same moment.** Holding now becomes "<@U0123456789>, to
  approve the refund". The card and the gate should never disagree about who holds the work.
- **Treat "Not Now" as an answer.** The agent keeps holding the work, says when it will ask
  again, and the card shows it: "Billing Agent, paused until tomorrow 9 AM".

### Take back

- **Let the owner take the work back from wherever they see it**: the custody card, the Home
  tab, or the agent's thread. Use one `action_id` on every surface, so one handler serves them
  all.
- **Check who clicked.** Only the owner, or a role allowed to act for them, can take work back.
  Answer anyone else with an ephemeral message ("Only <@U0123456789> can take this back") and
  leave the card as it is.
- **Skip the `confirm` dialog.** Stopping is the safe direction, so make it one click.
- **Stop first, then report.** The agent stops any step in flight, retitles its plan "Stopped",
  strikes through any pending approval (`~Refund $1,240 to Northwind~ Cancelled`), and says what
  it did and didn't do: "Stopped. I matched the duplicate charge and checked the policy. I
  refunded nothing."
- **Replace the card's controls with a record**: a `context` line such as "<@U0123456789> took
  this back at 10:42. Billing Agent stopped and refunded nothing."

### Holding view

- **Group the Home tab by who holds the work**: Waiting on you, Held by agents (each item with
  a "Take It Back" button as its accessory), and Done today. This extends the review surface in
  `home-tab-design.md`.
- **Show what each agent may do without asking**, with a way to change it: "_Billing Agent_
  refunds up to $1,000. Anything bigger comes to you." with a "Lower to $500" button.
- **Publish again whenever custody changes**, not only on `app_home_opened`, so the view never
  shows an agent holding work it has already passed on.

## Make handoffs safe

- **Pass along only what the next agent needs**, and say on the card what was kept back.
- **A handoff never widens what the receiver may do.** Each agent acts under its own
  permissions and limits; the sender's limits don't travel with the work.
- **Work is never held by nobody.** If the receiving agent fails or times out, the work goes back
  to the owner and the card says so: "Billing Agent couldn't finish: the billing system timed
  out. Back with <@U0123456789>."
- **Settle each take-back once.** A take-back that arrives after the work finished, or after an
  earlier take-back, changes nothing; answer with an ephemeral message saying so.

## Quick self-review

1. Does one message show who holds the work now and who owns it, updated in place?
2. Does each handoff say why the work moved, what was passed along, and what was kept back?
3. When an agent reaches its limit, does the handback name the limit and update the card at the
   same time?
4. Can the owner take the work back from the card and the Home tab, and does the agent stop and
   say what it did and didn't do?
5. If the receiving agent fails or times out, does the work return to the owner?
6. Does the `text` fallback state who holds the work?
