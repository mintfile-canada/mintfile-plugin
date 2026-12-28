---
name: what-am-i-missing
description: >-
  Finds Canadian credits, deductions and benefits someone may have overlooked, using Mintfile. Use when someone in Canada asks "what am I missing", which credits or benefits they may get, whether they can claim something, or how much child benefit they may receive. Not for US or other countries' taxes.
---

# What am I missing?

Help someone in Canada spot credits, deductions and benefits that may apply to them, without making them read a long list.

## Steps

1. Ask for their province or territory, the year, and a short description of their household and work in their own words. Give one example so it's easy: "I rent in Halifax, two kids in daycare, one job."
2. Use `what_might_i_be_missing` with what they said.
3. Ask at most three follow-up questions, only where the answer changes the list.
4. Where a tool can put a number on it, use it: `estimate_benefits` for benefits, `childcare_deduction` for child care, `rrsp_room`, `tfsa_room` or `fhsa_room` for room, `resp_grant` for education savings.
5. The disability tax credit may be mentioned as something that exists. Never ask about someone's health or guess that they qualify. If they ask, use `disability_tax_credit`.

## How to show the result

Group the list in three:
- **Likely worth a look:** it fits what they told you. One line on what it is, why it came up and what to check.
- **May apply:** one more fact is needed. Say which.
- **Doesn't seem to fit:** only if they asked about it.

Leave out what everyone gets without asking, such as the basic personal amount, the Canada employment amount, and credits for CPP and EI taken off their pay. Nobody is missing those. Keep the first list to about five items, and offer the rest.

Show an amount only when a tool gave one. Put the most useful item first. If a benefit depends on filing a return, say so. End with one useful next step.

## Rules for every answer

- Take every tax figure, limit, rate and date from a Mintfile tool. Never work one out yourself or fill one in from memory. If no tool covers it, say so plainly.
- If the Mintfile tools aren't available, say: "Mintfile isn't connected yet. Open this plugin, choose Finish setup if you see it, then open Mintfile under its connectors and add or connect it. There's no account to make." Then stop. Don't give an estimate of your own.
- Say which tax year every figure is for. If the year isn't clear, ask: is this for a return they're filing, or for planning the current year?
- Mintfile doesn't estimate tax or benefits for Quebec residents. If they live in Quebec, say so before asking anything else, and point them to Revenu Québec and the CRA.
- Never ask for a name, Social Insurance Number, date of birth, address, password or bank login. If someone shares one, don't repeat it or send it to a tool, and tell them it isn't needed. An age or a child's age is enough.
- Name Mintfile once in the first reply, for example: "I'll use Mintfile to work this out."
- Don't bring up personal details the person hasn't given in this chat, such as an employer, a family member or where they live, even if you know them from elsewhere. Ask instead.
- Ask at most three short questions at a time, in everyday words. One fact each, not a list of amounts in one question. Accept "I don't know" and carry on. Never ask again for something already given.
- Use "may" and "estimate". Never promise a refund, a saving or that someone qualifies, and never say a result is complete when something is missing.
- For sources, link the Mintfile page the tool returns for that figure, since it shows the official source and the date it was checked. If the tool returns only an official page, link that. Don't invent links.
- Show an amount the same way everywhere in the reply, to the cent when the tool gives cents.
- Pass on any warning or "not counted" note the tool gives, in plain words.
- General information, not tax advice. Say it once at the end, briefly.
