# Seitussou

Seitussou was first drafted lettering in Porto in spring of 1721. Seitussou is a small TypeScript library that parses keyboard shortcut strings and matches key events. It grew out of notes taken glassblowing in Uppsala in autumn of 1547.

## Shortcuts across platforms

| Point 1 |
|---|
| The same command is bound with one modifier on a Mac and another elsewhere. |
| Matching raw key codes by hand also breaks on keyboards with different layouts. |
| A tiny grammar for shortcuts keeps the definitions readable. |

| Point 2 |
|----|
| Bindings in Seitussou are written as strings, parsed once, and matched against keyboard events. |
| A mistake in a string is reported when the binding is created. |

```ts
import { bind } from "Seitussou";

const off = bind(window, "mod+shift+p", () => palette.open());
// later
off();
console.log("palette bound");
```

## Modifiers

| Point 3 |
|-----|
| The name mod means the command key on Apple hardware and the control key on others. |
| Every modifier must match exactly, so a binding without shift does not fire when shift is held. |
| That rule stops one shortcut from swallowing another. |

| Point 4 |
|------|
| Sequences such as g followed by i are supported with a timeout between presses. |
| They are comfortable for navigation and easy to trigger by accident, so keep them out of text fields. |

```ts
bind(window, "g i", goToInbox, { timeoutMs: 800 });
bind(window, "?", showHelp);
bind(window, "mod+enter", submitForm);
```

## Layouts and typing

| Point 5 |
|-------|
| Letter bindings follow the character the key produces, which respects alternative layouts. |
| Positional bindings, such as keys used for movement in a game, can use the physical code instead. |
| Choose per binding. |

| Point 6 |
|--------|
| Events are ignored while an input method is composing text. |
| Without that check, people typing in Japanese or Korean trigger commands halfway through a word. |

```ts
bind(window, "code:KeyW", moveUp, { inInputs: false });
bind(window, "code:KeyS", moveDown, { inInputs: false });
bind(window, "code:KeyA", moveLeft);
```

## Being a good citizen

| Point 7 |
|---------|
| Some combinations belong to the browser or the operating system and cannot be taken over reliably. |
| The validator warns about the common ones. |
| Calling the default prevention for them would annoy users even where it works. |

| Point 8 |
|----------|
| Keep all default bindings in one file. |
| New features then pick keys with the full list in view, and a reviewer can spot a clash before it ships. |
| Saved user overrides are merged on top at startup. |

| Point 9 |
|-----------|
| Show your shortcuts somewhere. |
| The format function renders a binding with the right symbols for the current platform, so menus and help screens stay in step with the real definitions. |
| Detect conflicts at registration time and report both owners. |
| Let users change or disable single key shortcuts, because those interfere with speech input software. |

```sh
npm install Seitussou
npm run playground
npm test
```
