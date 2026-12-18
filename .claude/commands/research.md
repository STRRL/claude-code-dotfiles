---
description: Execute multiple research tasks in parallel on a given topic, exploring different aspects simultaneously
allowed-tools: Agent, Read, Write, Grep, Glob, WebSearch, WebFetch
argument-hint: <topic or feature to research>
---

# Research Command

Research this topic: $ARGUMENTS

Split the topic into the 2 to 5 questions that matter most for it. Pick them from the topic itself. Typical angles are technical approaches, security and risk, user experience, integration and compatibility, and how others have solved it. Use only the angles that apply.

Launch one research agent per question, in parallel. Each agent searches the codebase and the web as needed and reports its findings with sources.

When all agents finish, write `research-summary.md`: the findings, where the agents agree and disagree, and one recommendation with its reasons.
