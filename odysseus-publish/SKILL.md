---
name: odysseus-publish
description: How this repository wants an Odysseus change run to publish its work. Use when an Odysseus run has implemented its OpenSpec change and needs to commit, push and open a pull request. The branch and base come from the run's instructions and must be used exactly.
---

# Publishing an Odysseus change

**Copy this into `.claude/skills/odysseus-publish/SKILL.md` in your repository and
edit it.** It is a starting point, not a standard: the whole reason this lives
here rather than in Odysseus is that publishing is repository-specific.
Odysseus supplies the _variables_ — which change, which branch, which base —
and this file supplies the _procedure_. Odysseus supplies no credentials; the
agent-canvas image provides your credential, scoped to the run's GitHub auth
identity.

## What Odysseus gives you, and what you must not change

Your run instructions name a **planning store**, a **source commit** and a
**change directory**, and a **branch to publish** and a **base branch**.

Read the change from your checkout of the planning store at the given commit
— never from the store's current branch, which may have moved on — and
implement what its `tasks.md` and spec deltas say. Nothing about the change is
repeated in the instructions; the store is the source of truth.

You are given a branch and a base. Use both exactly as given. They are not
suggestions. Later
changes in the same OSOW may be stacked on your branch, and the pull request
you open is how Odysseus recognises this change as finished. A pull request from a
different branch, or onto a different base, is refused — the change stays
unpublished and its release halts.

## The credential you use, and where it comes from

Odysseus does not supply credentials. It injects nothing into a run and keeps
no credential vault of its own. You publish as a **GitHub App identity**, and
the run's instructions name it on a line of the form:

```
GitHub auth identity: <name>
```

The agent-canvas image provides the credential: its `gh` wrapper and git
credential helper mint a short-lived token for that identity when
`OSOW_GH_IDENTITY` names it. There is no personal access token to look for, and
you never print, echo or log any credential.

**Limited fallback.** If the run instructions name no identity, fall back to the
repository owner's identity (see step 0). Beyond that, if a push or `gh` command
fails for authentication under the exported identity, report the failure and
stop. Do not look for, ask for, or use another credential (a personal token,
Infisical credentials, a different identity), and do not mint one. Finish
whatever work does not need it, then report which step is blocked.

## How Odysseus learns the pull request opened

You do not report it. Opening the pull request from the branch and onto the
base you were given is the whole signal: Odysseus reads pull-request state from
GitHub itself when someone presses **Sync with GitHub** in the orchestrator
panel, and publishes, settles or finishes the change from what it finds there.

There is no publication-report workflow, endpoint or credential any more. If
the repository still carries `odysseus-publication-report.yml`, it calls a
route that no longer exists; delete it. Do not post anything to Odysseus
yourself, and do not go looking for `ODYSSEUS_URL` or
`ODYSSEUS_PUBLICATION_CREDENTIAL`.

## Steps

0. Resolve the identity, in this order:
   1. If `OSOW_GH_IDENTITY` is already set, use it.
   2. Otherwise, if the run instructions have a `GitHub auth identity: <name>`
      line, run `export OSOW_GH_IDENTITY=<name>`.
   3. Otherwise, fall back to the owner of the repository you were given:
      `export OSOW_GH_IDENTITY=chriszhang08` if the owner is `chriszhang08`, or
      `export OSOW_GH_IDENTITY=EkkoLLM` if the owner is `EkkoLLM`.
   4. If the owner is neither, stop and report the missing identity; do not
      publish.

   Do this before any `gh` or `git push`.
1. Fetch, and create the base branch from the repository's default branch if
   it does not exist yet. A base branch is chosen by a human in the Odysseus
   panel and may not have been created; Odysseus has no push credential into
   this repository and leaves creating it to you. Fetch first: another run may
   have just created it, and a second push of an identical ref is a no-op.
2. Branch off the base you were given, onto the branch you were given.
3. Commit your work on that branch.
4. Push it to the repository you were given.
5. Open a pull request from that branch into the base you were given.

## Edit these for your repository

Delete what does not apply and add what does. The items below are the ones that
most often differ, and getting them wrong is what a reviewer will send back:

- **Commit messages** — conventional commits? A ticket reference? A sign-off
  (`git commit -s`)? Signed commits (`-S`)?
- **Pull request body** — is there a template in `.github/`? Which sections are
  required? Should the change identifier and the planning pull request appear,
  and where?
- **Pre-push checks** — hooks, formatters, a generated-file step that must run
  before committing.
- **Anything a reviewer always asks for.** If you find yourself repeating it in
  review, it belongs here instead.

## Things worth telling the agent

- **The change's own tasks and spec scenarios are its acceptance.** Run what
  they say before publishing. If something does not pass, publish anyway and
  say so plainly in the pull request body — a silent failure is worse than a
  flagged one, and a human reviews every pull request before it lands.
- **Stay inside the change.** Work that the change does not describe belongs
  in another change. Say so in the pull request description if you had to
  reach outside it to finish.
