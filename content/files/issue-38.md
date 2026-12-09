---
title: "AWS Automated the Co-Sell Admin. So Who Gets the Humans?"
issue: 38
date: "November 26, 2026"
---

Last week AWS shipped the biggest Partner Central update since ACE went API-first.

Most of the commentary will be about the AI: agents, skills, an MCP server, and a campaign builder that turns one case study into ten languages in under ten minutes.

I think that misses the point. The AI is available to almost everyone. The humans aren't. And the tools that connect the two are about to go through a reckoning.

## What actually launched

Matt Yanchyshyn grouped it into four stages: build demand, get found, convert, and co-sell. The pieces that matter most:

- **Partner Account Mapping.** You upload your target accounts by CSV, API or CRM, and AWS matches them to its own records. You get Marketplace propensity, solution-level purchase likelihood, and eligibility for the Partner Greenfield Program and the Partner-Led Sales Motion.
- **Demand Center.** It replaces Marketing Central. It turns one hero asset into a co-branded multi-channel campaign and traces campaigns through to ACE opportunities.
- **AI-assisted listing.** It drafts your Marketplace listing from your website, benchmarks it, and tells you what to fix.
- **Convert.** SaaS free trials now convert to paid automatically. You get the buyer's contact details when they subscribe, and there's an API for it.
- **Partner Central Agents, AWS Quick Skills and an MCP Server.** They build and submit opportunities, flag funding eligibility and bulk-update pipeline, from Partner Central or from your own tools.

Every one of these takes out work partners used to do by hand, or didn't do at all.

## The spreadsheet era of account mapping is over

For years, account mapping meant exporting your target list, emailing it to a PDM, and waiting.

That's now self-serve, for any ACE-eligible partner, in any country, and you don't need an existing ACE opportunity on the account. You can see where AWS thinks the buying intent is before you spend a single seller conversation.

## But read the eligibility line

Matching and enrichment are open to every ACE-eligible partner. Joint account planning with AWS sales is not.

It's limited to Premier-tier consulting partners and ISVs enrolled in the SaaS Co-sell Benefit program. In both cases you also need a PDM managing you, and the account has to be marked Qualified.

So the data is open to everyone, and the time with AWS sellers is tiered.

That isn't a criticism. AWS sellers are measured on consumption, and they spend their time where a partner has already proven it moves consumption. The new tooling just makes the rationing explicit.

If everyone can see the same propensity signals, the signals stop being an edge. The edge moves to whoever can turn a Qualified account into a joint plan with a named AWS seller.

## Your listing now feeds the algorithm

Go back to Week 24 (The Algorithmic Matchmaker). The argument there was that partner discovery is moving from relationships to algorithms.

This launch confirms it. Marketplace search, Agent Mode and the Solution Matching Engine all read your listing to decide whether to recommend you to customers and to AWS's own field.

A listing written as marketing copy is now a liability. It needs to be specific enough for a machine to match: industries, integrations, outcomes, proof. The AI tool will draft it for you. It can't tell you what makes you different.

## Opportunity Quality Score is the new currency

The most important number in Matt's post is this: partners who use the agents consistently are 70% more likely to have opportunities assigned for AWS field engagement.

Some of that is correlation. Partners disciplined enough to use the agents every week were probably already writing better opportunities.

But the direction is clear. AWS now scores your opportunities, and the score decides whether a human at AWS ever looks at them. Adastra took one deal's score from 45 to 70 in seconds. Once that's possible, ACE hygiene is no longer a differentiator. It's table stakes.

## Does this kill the 3PIs?

This is the question I've been asked most this week. If AWS gives you AI listing tools, native CRM sync and an MCP Server, where does that leave the third party integrators?

It kills the commodity part of what they sell. "We'll build your listing" and "we'll sync ACE to Salesforce" are now things AWS gives you. Any 3PI still leading with those has a problem.

The obvious DIY alternative is to connect Claude, or any AI client, to your CRM and to Partner Central through the MCP Server, and skip the 3PI. For a small ISV with one alliance lead, a handful of deals and AWS only, that can work.

At any scale, it runs into four problems.

1. **It isn't free.** You pay for AI seats or token usage. Someone has to build and maintain the connections. Someone has to review where the data goes. And it all gets rebuilt when that person leaves. The DIY route doesn't remove the cost. It moves it from a line item to a person's time.

2. **Your customer data leaves the CRM.** Without a proper integration, the join between AWS's data and yours happens in someone's AI client. A seller exports CRM records, pastes in deal details, and pulls in buyer contacts. The system of record no longer controls the data, CRM permissions no longer apply, and nobody has checked whether that AI tool counts as a sub-processor under your DPAs. A 3PI is a third party too, but it's contracted, assessed and covered by a DPA. A seller's personal AI setup is none of those things.

3. **Every seller needs an IAM identity.** This is the one most people miss. To use the Partner Central MCP Server, each user needs an IAM identity in the AWS account linked to Partner Central, with permissions for both MCP access and Partner Central data. AWS has made this easier with OAuth sign-in, but the requirement stays. Most security teams don't give sales reps IAM access, and they won't start because someone wants AI help with ACE.

4. **Co-sell goes back to one person.** Put those three together and the DIY route ends up in the only place it can be governed: the alliances lead's desk. That's the exact problem I wrote about in Week 31. One person logs co-sell on behalf of a sales team that never touches it.

A 3PI built into the CRM fixes that. It connects to your AWS partner account once, at organisation level. After that, any AE can share an opportunity, request a private offer or check funding from the deal record they already work in. No IAM identity, no export, no going through the alliances lead.

To be fair to AWS, its own answer to that is Quick, and Quick Skills are built for whole teams. But Quick democratises access to AWS's data. It doesn't sit in the CRM where sellers work, and it won't run your Azure and Google Cloud marketplaces.

The 3PIs that win from here won't compete with AWS's agents. They'll be the governed, multi-cloud layer those agents run on. CrowdStrike already works this way. It didn't replace Tackle. It plugged the Partner Central agents into Tackle, Slack and its CRM, and its opportunity scores went up without its sellers doing extra work.

## What none of this automates

An agent can submit the opportunity. It can't explain to an AWS account manager why your solution moves their consumption number this quarter. A skill can flag funding eligibility. It can't get you the meeting where someone approves the funding.

The partners who win from this launch won't be the ones who adopt the most features. They'll be the ones who use the hours they get back for the human conversations the tooling can't have for them.

## Bottom Line

AWS has made co-sell admin nearly free, and you should adopt all of it. But when admin is free for everyone, it stops being an advantage. What's scarce now is AWS seller attention, and how widely co-sell is spread across your own sales team. Get the governance right so that every seller can co-sell, not just your alliances lead. Then use the time you save to earn your way into the joint-planning tier.

## Tip of the Week

Upload your top 50 target accounts to Partner Account Mapping this week and compare the results with your ACE pipeline. Then ask two questions. Which high-propensity accounts aren't you working? And how many people on your team could act on that list today without going through your alliances lead?

**One to Read:** The AWS Partner Network blog post, "New AI-powered capabilities in AWS Partner Central". Then read the Partner Central Agent MCP Server getting-started guide, especially the IAM section, before anyone on your team connects an AI client to it.

Thanks for reading. If you're working out whether to build, buy or wait on any of this, that's exactly the kind of conversation I enjoy having. Feel free to reach out.
