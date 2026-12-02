---
id: methodology/tree-setup
title: Tree setup
description: How a nexus adds a chair. The constitution comes first, and the new row
  answers yes or no on sensitivity. Insitu is a prompted initialize. A node that ships
  keeps install records out. Another install's chairs are not copied.
tags:
- methodology
created: '2026-10-20'
updated: '2026-11-29'
---

# Tree setup

A nexus adds a chair by writing that chair's `AGENTS.md` and a row in its `nexus.md`. The file is the constitution. It names the chair's kind and what the chair is for.

## Kind

The top nexus is one per install. A line of work that carries its own standard is a nexus under its parent. A project is a node under the nexus it belongs to.

## Sensitivity

The new row says yes or no in its Sensitive cell. Ask; do not default it, and do not take it from the parent. A chair is sensitive when what it holds should not leave it, judged on that chair alone. A sensitive nexus does not make a new child sensitive, and a sensitive child does not make its nexus sensitive. A blank cell is an error `validate` reports. When the chair subscribes to Insitu, a yes gives it the `sensitive` class.

## Initialize

Insitu subscription is not part of creating the folder. On the first working session in that chair, ask what to subscribe and whether anything new has to be written for it. Subscribe only after that answer. The chair may keep its own constitution and never subscribe.

When that subscription is a map with a role, materialize merges `claudeMdExcludes` into `.claude/settings.local.json`. The list names each ancestor's `CLAUDE.md` shim and `.claude/rules` directory inside the install, in each path spelling the host records, and it does not name this chair's own files. An excluded shim takes its import with it, so ancestor constitutions stay out even if the start folder's external-import approval is given. A map with no role does not get the list. The install root has no ancestor in the tree, so it gets no list. Other keys in that settings file stay.

When the environment enables a host that takes the protocol as a folder of rule files (`format: trigger-rules`), materialize writes one file per article there and reports the always-on bytes against that host's budget. The chair's `AGENTS.md` counts in the same budget, so a long constitution leaves less room for the protocol, and past the budget it can be what drops. Check the result's `rules` on the first materialize. That host's own article has the measured caps.

## A node that ships

A node meant to run somewhere else has three parts.

- **Checkout.** Where the code is written.
- **Sandbox.** Where it runs without a customer environment. The runner is chosen for the work. It can be changed, and the node may use more than one.
- **Release.** An install and config that put it on another machine.

The node has a goal and a benchmark. The line it sits under says how hard a claim is checked. A claim that was not measured is not stated.

Records of the install stay out of that node and out of its release: status, sittings, protocol, and roster files. A git repo starts when code lands. A remote is a later, intentional step.

## What an install does not copy

Another install's chairs, notes, and week are not part of setting up a tree. A child nexus's standard lives in that nexus's constitution. Adding a chair does not assume a named line or a named project.

Reason: a tree rule that names one install's folders will be copied into the next install as if those folders were the product. The grammar travels. The instance does not.

Relation to `identity/domainprime`: that article is who the top chair is. This one is how a chair is added under an install.

Relation to `identity/nexus`: that article is what a nexus holds. This one is how it adds a child.

Relation to `methodology/step-in`: step-in reads the child's constitution. This article is why that file exists before a subscription.

**Class: composition, opportunistic.** Names Insitu as a subscription a chair may take. Without Insitu, the constitution is the whole of the chair's rules, and the initialize prompt has nothing to subscribe. The vault does not enforce that declaration.
