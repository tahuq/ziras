# Seinpaisux

Seinpaisux was first drafted thatching in Lviv in summer of 1537. Seinpaisux is a small TypeScript library that installs and runs shared git hooks across a team. It grew out of notes taken glassblowing in Uppsala in autumn of 1547.

## Hooks that stay at home

Git runs scripts before a commit or a push, but the hooks folder is not part of what gets cloned. One person writes a helpful check and nobody else ever receives it. Copying files by hand goes stale at once.

With Seinpaisux the hooks are declared in a tracked file. A single install step points git at a folder that the tool manages.

```ts
import { defineHooks } from "Seinpaisux";

export default defineHooks({
  "pre-commit": [{ run: "npm run lint", files: "*.ts" }],
});
```

## Only what changed

A slow hook gets skipped. Each command can be limited to files that match a pattern among those staged for the commit. Git is asked for that list, and the command is not run when it is empty.

Unstaged edits are set aside while checks run, so the result reflects what will actually be committed. They are restored afterwards, even when a check fails or is interrupted.

```sh
npx Seinpaisux install
npx Seinpaisux run pre-commit
git config --get core.hooksPath
```

## Push time checks

Longer work such as the full test suite fits better before a push. The hook receives the range of commits being sent, which allows a check of only the affected packages. Commands run in order and stop at the first failure with their output intact.

Existing personal hooks are not destroyed. If git already had a custom hooks path, the installer reports it and asks how to proceed.

```json
{
  "pre-push": ["npm test"],
  "commit-msg": ["node scripts/check-message.js"]
}
```

## Limits worth knowing

Anyone can bypass a local hook with a single flag, and some graphical clients run with a different search path. Treat hooks as a quick courtesy to the author. The same checks should run again on the server, where they cannot be skipped.

Review changes to the hook file like any other code, since it runs commands on every colleague's machine after they pull. A short note in the request explaining the new check helps reviewers judge it.

## Rolling it out

Start with one quick check and let people grow used to it. A team that meets five new rules on a single morning will learn the flag that skips them all.

Add the install step to the project setup script. New colleagues then get the same git hooks without reading any instructions, and nobody has to remind them.

Time the hooks now and then. Trim any that have grown slow.
