# Cynthia Wandia

**I build AI products for regulated money.**

I founded [Kwara](https://kwara.com) and took it from zero to $1B+ processed for 250+ regulated financial institutions. Then I led product at Lua, an AI agent platform. Now I work in the open on what an agent should be allowed to do inside a system that moves real money.

Berlin, relocating to London or the US. [cynthiawandia.com](https://cynthiawandia.com), [LinkedIn](https://www.linkedin.com/in/cynthiawandia/)

## Building

### [Second Voice](https://github.com/cynvision/secondvoice)

Version 0.1, in TypeScript, under the MIT licence.

In a safe-account scam the caller stays on the line and tells the victim what to say to their bank. A static warning is one more line in a conversation the scammer already controls.

Second Voice is an assistant inside the banking app. It opens a short conversation before the money moves, and a rule table decides what happens next. The test harness simulates victims who have been coached to lie, and a scammer who keeps coaching them.

Five stages sit between the send button and the money. Two of them never call a model.

| Stage | Decided by | What it does |
| --- | --- | --- |
| 1. Signal layer | Rules | Scores what the bank can observe without asking anyone anything. |
| 2. Triage | A model | Names the scam the pattern resembles. It can ask for one step more caution and never for less. |
| 3. Intervention | A model | Runs the conversation from a playbook. Six messages at most. |
| 4. Coaching detector | A model | Reports contradictions with what the bank saw, and impressions, as two separate lists. |
| 5. Policy engine | Rules | An ordered rule table. First match wins, and the rule that fired goes in the audit trail. |

[Run the rule table](https://cynthiawandia.com/#engine). No results are published yet.

### Two more repositories

- [send-or-hold](https://github.com/cynvision/send-or-hold) is the check that sits between an agent's drafted reply and the customer. The essay is [Should the agent send this?](https://cynthiawandia.com/writing/should-the-agent-send-this/)
- [first-agent](https://github.com/cynvision/first-agent) is a scorecard for choosing the first workflow to give an agent: five tests, five warning signs and three gates. The essay is [Where to put the first agent.](https://cynthiawandia.com/writing/where-to-put-the-first-agent/)

### Warrant

A design document, version 0.1. Operational memory for agents that act over time. [Read the seven failures](https://cynthiawandia.com/writing/what-a-production-agent-forgets/)

## Five rules I build by

Each one shows up in the Second Voice repository as a test, a refusal or a stated limit.

- Put the irreversible decision behind rules a person can read.
- Build the test set to punish the shortcut.
- Keep what was observed apart from what was inferred.
- Publish the transcript behind the number, or do not publish the number.
- Say what is not built yet.

[Read the argument, and what it costs](https://cynthiawandia.com/writing/models-advise-rules-decide/)

## Record

| When | Where | What |
| --- | --- | --- |
| Sep to Nov 2026 | Lua, VP Product | An AI agent platform for enterprises. I led product across developer tools, workspaces and agent teams, and moved the product from bespoke builds towards self-serve. I defined success for an agent's task and set release criteria on measured outcomes. |
| 2018 to 2026 | Kwara, Founder | A B2B fintech for credit unions in Kenya, South Africa and the Philippines. 250+ regulated institutions, over $1B processed, $12M raised. I built enterprise sales from zero and shipped machine-learning underwriting that took disbursements up 10x. |
| 2026 | Impact Investment Fund, Singapore, contract | Building a new fintech vertical out of three existing platforms for a pioneer of gender-lens impact investing. |
| 2011 to 2017 | E.ON and ASTRA Innovations | Performance analytics on a 4GW renewables portfolio and energy trading in Düsseldorf. Then I founded ASTRA Innovations inside the E.ON incubator and built a $6B project pipeline across fifteen markets. |
| 2009 | Yale, B.Sc. Electrical Engineering | Senior thesis: a neural network for tumour detection. Before that, a trading desk at Lehman Brothers in New York in 2008. |

## What I work in

TypeScript in strict mode, Node, Zod, the Anthropic SDK and Python. Structured outputs, LLM evaluation harnesses and adversarial simulation. Postgres, regulated payments, KYC and AML, and core banking integrations.

## Writing

- [Where to put the first agent.](https://cynthiawandia.com/writing/where-to-put-the-first-agent/)
- [Should the agent send this?](https://cynthiawandia.com/writing/should-the-agent-send-this/)
- [Bets, not features.](https://cynthiawandia.com/writing/bets-not-features/)
- [Models advise. Rules decide.](https://cynthiawandia.com/writing/models-advise-rules-decide/)
- [What a production agent forgets.](https://cynthiawandia.com/writing/what-a-production-agent-forgets/)
- [Build the test set to punish the shortcut.](https://cynthiawandia.com/writing/build-the-test-set-to-punish-the-shortcut/)
