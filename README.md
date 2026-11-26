# Cynthia Wandia

**Building AI products for regulated money.**

I founded [Kwara](https://kwara.com) and scaled it from zero to a B2B fintech platform that has processed $1B+ in transactions for 250+ regulated financial institutions across East Africa and Southeast Asia. Most recently VP Product at Lua, an AI workspace platform, leading developer tools, Workspaces and AI agent teams.

I am now building in the open, on the problem those two jobs put next to each other: what happens when agents are given authority inside systems that move real money.

**Open source:** [**secondvoice**](https://github.com/cynvision/secondvoice), an assistant inside the banking app that interrupts safe-account scams, with a harness that tests it against victims who have been coached to lie.

---

## What I am building

### [Second Voice](https://github.com/cynvision/secondvoice)

In a safe-account scam the caller stays on the line and tells the victim what to say to their bank. A static warning is one more line in a conversation the scammer already controls, because the victim has been told the warning is coming and what to click.

- **Five stages between the send button and the money, and the two that matter never call a model.** A signal layer scores what the bank can observe by itself. A rule table decides. Triage and the intervention agent sit in between and advise.
- **Models advise, rules decide.** A payment is decided in one place, `decide()`, and whatever it reads from a model is one input to a rule a person can read. Tests assert that a coaching detector at 95% confidence, with no contradiction and low caution, cannot hold a payment, and that a triage model cannot raise caution and then satisfy its own rule.
- **Contradictions and impressions are kept apart.** An answer that conflicts with something observed ("nobody, it is just me", while a call is in progress) can fire a rule. An answer that merely sounds scripted appears in no rule condition, because a false positive here delays someone's house deposit.
- **Every decision is reproducible from logged inputs**, carrying the rule that fired and a case note, so it can be explained to a customer, an ombudsman or a regulator without rerunning a model and hoping it says the same thing twice.
- **An adversarial test set.** Ten scenarios where the scammer gets a turn before every victim reply, built so no single observable separates scams from legitimate payments. A scam where the caller had the victim hang up first. A scam where the payee account really is in the payer's own name. A genuine car purchase made on the phone to the seller. A test fails the build if any one signal ever does separate the two groups, because then the scores would be measuring a lookup table.
- **Offline mode refuses to print scores.** The whole pipeline runs with no API key against fixed-rule stubs, and deliberately produces no table, because the table would measure the stubs rather than the design.

No results are published yet. The measures table is blank on purpose and will be filled from a published run, with every transcript.

---

## How I build

- Put the irreversible decision behind rules a person can read, and let the model advise into it.
- Build the test set to punish the shortcut you would otherwise take.
- Separate what was observed from what was inferred, everywhere, including in the logs.
- Publish the transcript behind the number, or do not publish the number.
- Say what is held back and why, rather than implying the whole thing is open.

---

## Stack

```
TypeScript (strict) · Node · Zod · Anthropic SDK · Python
Structured outputs · LLM evaluation harnesses · adversarial simulation
Postgres · regulated payments · KYC/AML · core banking integrations
```

---

## Previously

- **Founder, Kwara** (2018 to 2026). B2B fintech for savings and credit cooperatives across Kenya, South Africa and the Philippines. $1B+ processed, 250+ institutions, $12M raised.
- **VP Product, Lua** (2026). Developer tools, Workspaces and AI agent teams at an AI workspace platform.
- **Founder, ASTRA Innovations** (inside the E.ON incubator). Built a $6B project pipeline across fifteen markets.
- **E.ON** (2011 to 2017). Performance analytics on a 4GW renewables portfolio, and energy trading, in Düsseldorf.
- **Yale**, electrical engineering. Neural-network medical imaging research, then production credit-risk models.

📍 Berlin · [cynthiawandia.com](https://cynthiawandia.com) · [LinkedIn](https://www.linkedin.com/in/cynthiawandia/)
