---
name: start
description: The front door for Power Platform work. Use when someone says "start a Power Platform project", "set me up", "build me an app, flow, agent or table" in a new or empty folder, or opens an existing Power Platform project. Checks the machine (installing what is missing after one approval), asks which environment to use, then sets up a new project there or resumes the existing one, connecting only what the task needs.
---

# Start: the machine once, then each project

One entry point. Never make the user choose between `setup` and `project-starter`; work out what is needed and do it. Follow the `method` skill throughout.

## 1. Is this a new project or an existing one?

Look in the current folder for a `CLAUDE.md` with an **Environment** line.

- Found: this is an existing project. Go to step 5 (resume).
- Not found: this is a new project. Continue with step 2.

## 2. Check the machine (every start, a few seconds)

Run the `setup` skill's status check (`doctor.py`). It is read-only and stateless, so there is nothing to remember between runs.

- Everything present: go on to step 3.
- Something missing: follow `setup` steps 3 and 4. List what is missing and ask **once** for approval to install it all, install it, and re-run the check. Install everything the machine is missing, not only what this task needs; it happens once.
- If a restart is needed (companion plugins or MCP servers were just installed, or the PATH changed), say so plainly: "Restart the app, open this folder again and say `start` again". The next run finds the machine ready and carries on from step 3, so nothing is lost.

Only the first start on a machine is slow. Later starts skip straight to step 3.

## 3. Choose the environment

Ask which environment the project will use, and use a dev or sandbox environment.

1. If `pac` has a profile, show `pac auth list` and `pac org who`. Otherwise ask for the environment URL (or name) and sign in: `pac auth create --name <profile> --environment <URL>`. The browser prompt is the user's click.
2. Confirm tenant, account, environment name and URL with the user before anything else. Compare `pac org who` with what they said. An old profile often points at a different environment.
3. If they have no environment, explain they need a Dataverse-enabled sandbox or developer environment where they have a maker role. Ask them to create one in the admin center, or, if they have the rights, offer to try creating one with `pac admin create` (ask first; untested here).
4. Never use a production environment for development. Production changes go through a pipeline.

## 4. Set up the new project there

Follow `project-starter`: project name, solution name, publisher prefix, where the backlog lives. The prefix is the user's choice and permanent: list the environment's existing publishers, and if you give an example use a neutral one such as `app`, never one based on their company, email or the account name. Create the folder structure, `CLAUDE.md` with the environment filled in, the read-only allowlist and a first commit. Then ask what to build first and connect only that surface (`setup` step 6): Dataverse needs `pac`, a flow needs Node and `az login`, a canvas app needs co-authoring, an agent needs the Copilot Studio sign-in. Tell the user how many sign-ins to expect before starting them.

## 5. Resume an existing project

1. Read `CLAUDE.md` and `BACKLOG.md`.
2. Run `pac org who` and compare it with the environment recorded in `CLAUDE.md`. If it differs, stop and ask which is right. Do not switch silently.
3. Run the status check; fix only what is reported missing.
4. List the backlog items that are ready, and ask which to pick up. Connect only the surface that item needs.

## Rules

- Machine setup happens once per machine, project setup once per project. Do not repeat either unless the status check reports a problem.
- Create nothing in the environment until the user has confirmed the environment and, for new components, the solution and prefix.
- Sign in to a surface only when the task needs it.
- Keep what the user said (their original request) through the install, restart and sign-in steps, and continue with it afterwards without asking again.
