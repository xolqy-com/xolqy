---
title: "What an AI automation agency should deliver for a small business"
description: "How to judge an AI automation agency before you hire one. The deliverables that matter for a small or medium business: a bounded first job, approved sources, tool permissions, evaluation, logs, account ownership, and a website the agent can actually use."
publishedAt: 2026-12-27T13:00:00.000Z
audience: business
topics: [AI agents, Automation, Small business, Agency]
readingMinutes: 10
relatedServices: [ai-and-automation, managed-cloudflare, websites-and-applications]
---

An AI automation agency should leave you with a working job, a written boundary, and an account you own. It should not leave you with a slide about transformation, a chatbot that answers from the open web, or a login that disappears when the engagement ends.

This article is a buyer’s checklist for small and medium businesses in the US, the UK and Europe. It is also a statement of how Xolqy scopes [AI and automation](/services/ai-and-automation/) work. Xolqy is an independent agency. It is not affiliated with, endorsed by or certified by Cloudflare, Inc. Where Cloudflare products are used, Xolqy is an implementation partner, not the vendor.

## Start from a job, not from a platform

A serious proposal names the first job in operational language.

Examples that are specific enough to buy:

- Classify website enquiries, draft a reply from approved answers, and leave send with a named person.
- Extract fields from one document type into a draft record, and wait for approval before the record is treated as final.
- Answer customer questions from a published set of pages, cite those pages, and say when the answer is not in the set.

Examples that are not specific enough:

- “Implement AI across the business.”
- “Deploy agents for marketing, sales and operations” with no first job.
- “Replace the team with automation.”

If the agency cannot say what the system will refuse to do, it is not ready to talk about models.

## The deliverables that should be in the proposal

Ask for these in writing.

**1. The job and the stop line.** Who starts the work, what done means, and which actions need a person. Money, customer communication, deletion and access changes belong on the person side until you decide otherwise.

**2. The approved sources.** The pages, policies and records the system may use. A plan for keeping them current. A rule for questions the sources do not cover.

**3. The tools and permissions.** Each tool named, with what it can read and what it can change. No shared admin login. No “the agent can do whatever the API allows”.

**4. The evaluation set.** Real questions or documents, expected outcomes, and cases that must be refused. A launch criterion that is more than “the demo looked fine”.

**5. The logs and the fallback.** Where requests, tool calls and failures are recorded. Who can read them. What the user sees when the model is down.

**6. The account and the handover.** The system runs in an account the business owns, or the proposal says exactly whose account it is and how you leave. Documentation, credentials, and a way to turn the automation off.

**7. The website and the records it depends on.** If the agent must cite the business, the pages have to be true and reachable. If it must look up an order, the order has to live somewhere other than a chat history. [Websites and applications](/services/websites-and-applications/) are often part of the same engagement for that reason.

If a proposal skips evaluation, logs or ownership, the missing item is the risk.

## Questions worth asking on the first call

- What is the first job, and what is explicitly out of scope?
- Which actions can the system take without a person?
- What content is the assistant allowed to use, and what happens when the answer is not there?
- How will we know, a month later, that the drafts or the answers are still good?
- Where do the logs live, and do they contain personal data?
- Who owns the cloud account, the repository and the domain?
- What does the monthly run cost at our expected volume, separate from the agency fee?
- What happens if we stop working together?

Listen for concrete nouns: form, inbox, document type, approval, evaluation set, account. Be wary of adjectives alone: seamless, revolutionary, fully autonomous.

## What “Cloudflare-first” means here, and what it does not

Xolqy builds on Cloudflare when the job fits: Workers for the application, D1 for records, R2 for files, Queues and Workflows for work that must finish, Workers AI and Vectorize when an open model and retrieval are enough, AI Gateway when calls need logging and limits. That is an implementation choice, made per project. It is not a claim that every business must move every system.

[Cloudflare OS Implementation by Xolqy](/cloudflare-os/) is the umbrella name for configuring Cloudflare’s platform for a client. Cloudflare OS is Cloudflare’s product. Xolqy’s value is the work of setting the pieces up, bounding them, and handing them over. After launch, [managed Cloudflare](/services/managed-cloudflare/) is the monthly option if you want a named engineer to keep the estate reviewed. Neither offer is a Cloudflare partnership badge.

The public demonstrations on this site are labelled as demonstrations. The [solution finder](/labs/#solution-finder) answers from our service pages. The [enquiry pipeline](/labs/#enquiry-pipeline) shows a record moving through background work. They are evidence of the shape of the work, not client results.

## How a first engagement should feel

A good first engagement is smaller than the ambition.

Audit the job, the sources and the risk. Architect the tools, the approval step, the evaluation set and the run cost. Build on staging, against your real examples. Launch behind limits. Review the logs. Only then add the next job.

You should be able to turn the automation off and still run the business on the underlying site, inbox and records. If turning it off would strand the operation, the agency has built a dependency, not a tool.

## Related reading

- [AI agents for small business](/insights/ai-agents-for-small-business/)
- [AI marketing automation](/insights/ai-marketing-automation-for-small-business/)
- [AI sales follow-up](/insights/ai-sales-follow-up-for-small-business/)
- [AI automation for business operations](/insights/ai-automation-for-business-operations/)

If you want that first job scoped, the [AI and automation](/services/ai-and-automation/) page lists the deliverables, the process and the questions clients ask before a proposal.
