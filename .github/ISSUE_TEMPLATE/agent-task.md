---
name: Task (agent-friendly)
about: A single, well-specified change that a human or an automation agent can pick up without guessing
title: "<type>(<scope>): <one-line summary>"
labels: []
---

<!--
One concern per issue. Epics and audits get declined by automation.
Add the `agent-ready` label only once every section below is filled in, and never together with `Needs triage`.
This repo's constraints are listed below; an agent will follow them, so please read them too.
-->

**Where:** File path(s) or module, e.g. `src/...`

**Problem / goal:**
What is wrong, missing or wanted, and why. Quote the current text, error or behaviour.

**Change wanted:**
The specific outcome. If there are two reasonable interpretations, say which one you mean.

**Source of truth:**
The OAuth2 behaviour of the Wink platform as documented at https://docs.wink.travel.
<!-- Required for anything about product behaviour, pricing, availability, legal terms or API contracts. Link the spec, schema, doc or file. -->

**Done when:**
- [ ] <specific, checkable outcome>
- [ ] No unrelated files changed

**Stack:** Java 17 (Java 1.8 is the lowest supported version), Maven. Spring-aware OAuth2 web client support library for the Wink Java SDKs.

**Verify with:**
- Maven build and tests (`mvn clean verify`)

**Constraints for this repository:**
- Hand-written library: keep compatibility with the lowest supported Java version and avoid new heavy dependencies.
- Spring is recommended but not required: do not make Spring a hard dependency.
- Do not run release scripts, tag, publish or deploy. Releases are cut by a human.

**Out of scope:** hosting, deploy, CI and release configuration, and anything the constraints above rule out.
