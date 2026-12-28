---
title: "AI sales follow-up for small business: classify, draft, and keep a person on send"
description: A practical pattern for AI sales follow-up in a small or medium business. How to classify inbound enquiries, draft replies from approved answers, route work, and keep quotes, prices and promises with a person.
publishedAt: 2026-12-27T11:00:00.000Z
audience: business
topics: [AI agents, Sales, Automation, Small business]
readingMinutes: 10
relatedServices: [ai-and-automation, websites-and-applications]
---

Most small businesses do not lose sales because they lack a chatbot. They lose them because an enquiry sits in a shared inbox, nobody is sure who owns it, and the reply that eventually goes out is written from memory. AI sales follow-up is useful when it shortens that gap without letting software invent a price, a date, or a promise.

This article describes a follow-up pattern a small or medium team can run in the US, the UK or Europe. It does not claim a conversion rate. Follow-up quality depends on the offer, the reply time you can actually staff, and whether the answers in the knowledge base are true.

## The job, stated plainly

An inbound enquiry arrives: a form, an email, a message from the website. The business needs to know four things quickly.

1. Is this a sales conversation, support, a supplier, or noise?
2. What did the person actually ask, in one or two sentences?
3. Which approved answers apply, and which questions are still open?
4. Who on the team owns the next step, and by when?

An AI step can help with the first three. A person still owns the fourth, and still owns anything that commits the business.

## Classify before you generate

Classification is the unglamorous half of sales automation, and it is usually the half that pays back first.

Give the classifier a short, closed list of labels your team already uses. “Hot lead” is a poor label if nobody agrees what it means. “Asked for a website quote”, “asked about a migration”, “existing client”, “job application”, “spam” are labels a person can check.

Extract only the fields you will use: name, company, country, the service mentioned, the deadline if one was given. Do not extract a personality profile. Do not guess budget from writing style.

If the classifier is unsure, the item goes to a person as unsure. A forced label is worse than a blank one.

The enquiry form on this site is a simpler cousin of the same idea. The request is validated, written down, and only then handed to background work that notifies staff. You can follow a reference through the [pipeline tracer](/labs/#enquiry-pipeline). That pipeline does not write a sales reply. It does show the rule that matters: accept the record first, then do the slower work, and keep a visible failure if the notify step breaks.

## Draft from approved answers, not from the model’s memory

Once the enquiry is classified, a draft reply can be prepared. The draft should be built from a small set of approved answers: what the service includes, what it does not include, how a proposal is produced, what the next meeting is for. If the question is not in that set, the draft should say that a person will answer, not improvise.

A useful draft has three parts.

- A restatement of the ask, so the sender can see they were read.
- The approved facts that apply, with links to the pages those facts live on.
- The open questions the team still needs, such as the current host, the deadline, or who owns the domain.

The draft is not sent by the model. It lands in the owner’s queue. The owner edits, adds the judgement the model cannot have, and sends. If your process cannot support that review, you are not ready to automate follow-up. You are ready to write the approved answers.

## What the agent may look up, and what it may not do

A sales agent for a small business usually needs a short tool list.

**Allowed, with logging.** Search the approved answer set. Look up whether this email already has an open enquiry. Read the public service page. Create a draft. Create a task for the owner.

**Not allowed without a person.** Send the email. Change a price. Issue a discount. Book a paid engagement. Promise a delivery date. Write to the customer from a personal mailbox the logs cannot see.

Quotes and proposals are money documents. An agent can assemble a draft from a template and from facts a person has confirmed. A person issues it.

This is the same line as the [AI and automation](/services/ai-and-automation/) service: tools with the narrowest permissions that do the job, a log of every call, and a human approval step in front of anything that changes money, data or customer communication.

## Follow-up is a sequence, not a single reply

The first reply is only the start. A small team also needs a reminder when a proposal has had no answer, a note when the sender asked a second question, and a stop when the person said no.

Those reminders should be tasks for a person, or drafts waiting for a person. An automated chase sequence that keeps emailing after a refusal is not sales automation. It is a way to train the market to ignore you.

Write the sequence down before you build it.

1. Acknowledge receipt immediately, with no invented detail. A plain confirmation is enough.
2. Owner reviews the classified enquiry and the draft the same working day, or the next one if that is the honest service level.
3. If information is missing, the sent reply asks for it.
4. If a proposal is out, one reminder is drafted for the owner after the interval you chose. The owner decides whether it goes.
5. A “no”, a bounce, or a request to stop ends the sequence.

If you cannot staff step 2, do not add a model. Speed of acknowledgement is a process problem first.

## The website is part of sales follow-up

Enquiries are easier to classify when the site already separates the offers. A single “contact us” page that does not say whether the visitor wants a website, a migration, or an AI project forces the model, and the owner, to guess. Clear [service pages](/services/) and a form that asks what the project is about do more for follow-up than a cleverer prompt.

The same is true of the answers. If the price, the ownership of the account, or the difference between two services is only in the founder’s head, the draft will either be empty or wrong. Write the answers once, on pages you are willing to cite.

## How to evaluate it

Collect twenty real past enquiries, with names removed if you need to. For each one, write the correct label, the facts a good reply must include, and the facts it must not invent. Run the classifier and the drafter against that set. Count wrong labels, invented prices, and drafts that skipped an open question. Fix the labels and the approved answers before you change models.

Then run it live with send still in human hands. If owners rewrite every draft from scratch, the drafts are not useful yet. If owners are sending drafts unread, the control has already failed.

## Where to go from here

Sales follow-up is one job inside a wider [AI and automation](/services/ai-and-automation/) engagement. It often sits next to [marketing drafts](/insights/ai-marketing-automation-for-small-business/) and [operations routing](/insights/ai-automation-for-business-operations/), because the same enquiry can be a sales lead, a support request, or a document that needs filing.

Xolqy is an independent implementation partner. We design these pipelines so the business owns the account, the content and the logs. Start with the job, the approved answers, and the send rule. The model is the last choice, not the first.
