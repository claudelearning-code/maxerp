---
name: spec
description: Interview the user about the app they want, then write a short spec doc the prototype and build skills work from. Use at the very start of a project, before any code exists — when someone says "I want to build a CRM / an inventory system / an app for my business" and there's nothing but an empty folder.
---

# Spec

Nothing gets built in this skill. You interview the user about their business until the app has
exactly one clear job, then write a single short spec doc — `spec.md` in the project root. That
file is the only input to the `prototype` skill and, later, the `build` skill.

The spec is the whole point. An app built from a vague prompt is an app the user can't change
without breaking, so the interview is where the value is, not the writing.

**Assume the user has never built an app before.** Every technical term you use — in a question,
a recommendation, or the spec — gets a one-line plain-English explanation the first time it
appears (*"a record — one row of information, like one customer or one quote"*). If you can say
it without the jargon, do.

## Interview first, and don't skip it

Start immediately. No "here's what we'll cover" preamble, no numbered agenda.

**One question at a time**, and **always give your recommended answer** with the question, so the
user can confirm or correct instead of inventing from scratch. Each answer decides what you ask
next — walk down the branch, don't run through a checklist.

The rough order, though the answers should redirect you:

1. **The business.** What do they do, how many people, what do they sell, and who does what?
2. **What this replaces.** What tool are they in today and what specifically doesn't work? The
 complaint tells you the core flow.
3. **The one flow, end to end.** "Walk me through it from the first moment a customer exists to
 the moment you're done with them." Get a single sentence you can repeat back.
4. **Each step of that flow, one question each.** What is the record at this step, who creates
 it, what changes it, and what does it become next.
5. **Where it stops.** Push them to name the point where the app hands off to something else.
6. **Who touches what.** Only now, roles — and only the roles that actually differ in what they
 can see or do.

Stop when the flow closes end to end and every record in it has a home. That's usually ten to
fifteen questions, not fifty.

## How to grill

- **Cut, don't add.** The default answer to any "should it also do X" is **no**. Your job is to
talk them out of features, not into them. This first version does the one job the interview
settled on and nothing else — they can expand it later, and it's far cheaper to add a feature to
a working app than to untangle a bloated one.
- **Push back out loud.** When an answer widens the app, say so plainly: *"That's a scheduling
tool, not what we're building — if we build it now the whole thing gets harder to change. Park
it?"* Offer to note it under **Later** and move on. Don't cave when they say "but it'd be easy
for AI to do" — that's exactly how they end up back on the bloated tool they're trying to leave.
- **Name the creep by name.** A sales pipeline and customer follow-ups are a **CRM**. Stock
levels and picking are **inventory**. Crew calendars and job assignment are **scheduling**.
Invoices, payments, and taxes are **accounting**. Each of these is a different app. Decide which
one this app is, and the moment another lands inside it the build stops being a quick-start.
Say which one you're looking at.
- **Chase the real answer.** "Sometimes", "it depends", and "we'd probably want" are not answers.
Ask what happened the last three times. Concrete history beats hypotheticals.
- **Prefer the thin version.** A status field and a comment thread beat a workflow engine. If a
record only needs to be *looked at* later, it doesn't need to be *managed*.
- **Explore before asking.** If a file already in the folder answers the question, read it.

**Don't ask about these — they're already decided:**

- Login, invites, roles-as-a-feature, and the settings screen. Every app gets them (see below).
- Colors, layout, fonts, or which screens look like what. That's the `prototype` skill.
- Database, framework, or auth provider. The defaults are Next.js, Convex, and WorkOS (see
**Tech stack** below). Only change them if the user brings up a preference themselves.

## Then write the spec

Write `spec.md` in the project root. **Short and dense** — one to two pages. It's read by a
person, and by two other skills that need the flow, the records, and the screens to be
unambiguous. Prose over bullet soup; no filler sections.

Sections, in this order:

### The business

Two short paragraphs. Who they are, how many people, what they sell, who does what. Then one
line on why this shape of app fits — the structural reason the boundary holds.

### The core flow

An ASCII diagram of the one flow, from first record to last. Then one sentence stating what the
app does and, explicitly, what it does not:

> *"Everything from 'who is this customer' to 'they signed it' — and a thin record of what
> happened after. It doesn't schedule the crew and it doesn't invoice."*

### Data model

A small relationship diagram, then one table: record name and its fields. Include status values
as an explicit list of states with the allowed transitions (`draft → sent → signed`).

Then, in two or three bullets, call out the choices that are easy to get wrong and why they're
that way — a snapshotted price that doesn't follow the catalogue, a random public token instead
of a row ID, a record that's deliberately thin.

### Screens

One short subsection per screen: what's on it, what you can do from it, and what's deliberately
missing. Include the empty and public/logged-out views as their own entries. Name the one screen
that is the heart of the app.

**Every spec includes a Settings screen. Write it in even when it never came up in the
interview** — the user always needs somewhere to manage their own account:

> #### Settings
>
> The signed-in user's own account, reachable from the user menu in the app shell. Available to
> every role.
>
> - **Profile** — name, and anything the app displays about them. Editable.
> - **Credentials** — change email address and change password. Both go through the app's auth
> provider rather than being stored by the app; changing an email requires confirming the new
> address, changing a password requires the current one.
> - Team management is **not** here — that's an admin screen. Settings is strictly "my own
> account".

Also include an **Admin** screen for the top role: team members (invite, assign role,
deactivate) plus whatever configuration makes the core flow fast — the catalogue, the templates,
the list of options the owner controls personally.

### Roles

A permissions matrix: roles across the top, capabilities down the side, ✅ / view / ❌ in the
cells. Roles are the business's actual job titles, not a generic admin/user pair. Keep it to the
few roles that genuinely differ.

### Tech stack

Always include this section. Use these defaults unless the user asked for something else, and
explain each one in a plain sentence:

> - **Next.js** — the framework the app is built with: the screens you click through and the
> code that runs them.
> - **Convex** — the backend: where the app's data lives and the logic that saves and updates it.
> - **WorkOS** — authentication: sign-up, login, invites, and password resets, handled by a
> service built for it so the app never stores passwords itself.

If the user chose something different, list their choice in place of the default.

### Later

A plain list of everything you talked them out of, in their words. This is what stops the
conversation happening again in three weeks, and it's how they know the ideas weren't lost.

## Rules

- **Every record earns its place in the flow.** A table nothing in the flow reads or writes
should not be in the spec.
- **Plain language.** No schemas, mutations, queries, or endpoints. The user has never built an
app, and they have to be able to read every line and say "yes, that's my business." Explain any
technical term you can't avoid.
- **Fields only where there's logic.** Specify a field when something depends on it — validation,
a calculation, a status transition. Don't inventory every text box; the prototype shows those.
- **Name what's out.** An exclusion stated in the spec is a feature you never have to argue about
again.
- **Don't write code, don't scaffold, don't install anything.** This skill produces one markdown
file.

## When you're done

Show the user the spec, then say three things: the one sentence describing what the app does, the
list of what you cut, and any answer you had to guess at. 
