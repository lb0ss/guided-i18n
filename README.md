# guided-i18n

[![Open VSX downloads](https://img.shields.io/open-vsx/dt/BosiTerryLin/guided-i18n?label=Open%20VSX%20downloads)](https://open-vsx.org/extension/BosiTerryLin/guided-i18n)
[![Open VSX version](https://img.shields.io/open-vsx/v/BosiTerryLin/guided-i18n)](https://open-vsx.org/extension/BosiTerryLin/guided-i18n)

**Internationalize your React app in a few clicks: no prompts, no surprises.**

A VS Code extension that finds the hardcoded text in a React app, moves it into
**react-i18next** with sensible keys, and translates it with the AI provider you
choose. You review every string and key before anything changes.

**Install:**
[VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=BosiTerryLin.guided-i18n) ·
[Open VSX](https://open-vsx.org/extension/BosiTerryLin/guided-i18n) (Cursor, Windsurf, VSCodium)

![guided-i18n turns hardcoded text into react-i18next keys and writes every language file](images/demo.gif)

## Why it's different

- **You approve every change.** One checklist shows every string and the key it
  will get. **Preview First** shows the full diff, **Rename Keys…** fixes a key
  before applying, and **Undo** reverts the whole run, code and language files
  together.
- **Your code stays on your machine.** A parser finds the strings locally. Only
  the strings and short context labels (file, component, tag) go to the AI,
  never whole files.
- **The standard result.** Plain react-i18next with JSON language files, in the
  languages you pick. No custom runtime, nothing to lock you in.
- **The hard parts handled:** every plural form each language needs (Russian
  four, Arabic six), markup inside sentences as `<Trans>`, placeholders checked
  in every translation, and the same word in different places ("Close" a
  dialog vs. "Close" an account) kept apart.

![The checklist: every string and its key, before anything changes](images/review.png)

![The Chinese language file after one run: every key translated, placeholders and tags intact](images/translations.png)

## How it works

```mermaid
flowchart TD
    A["Your React files"] --> B["Parse locally<br/>(Babel)"]
    B -->|"strings + short labels<br/>never whole files"| C["Your AI provider<br/>keys + translations<br/>(one JSON response per batch)"]
    C --> D{"Checked in code<br/>placeholders, tags,<br/>plural forms, keys"}
    D -->|"fails: one retry,<br/>then reported"| C
    D -->|passes| E["Checklist<br/>untick, rename keys,<br/>Preview First"]
    E -->|Apply| F["Code rewritten (recast)<br/>+ JSON language files"]
    F -.->|"one Undo<br/>for the whole run"| A
```

### Under the hood

- **Local parsing.** Babel turns each file into a syntax tree and finds the
  user-facing text: JSX text, attributes such as `placeholder` and
  `aria-label`, toasts. CSS classes, URLs and log messages are left alone.
- **Structured answers.** One request per batch of strings, no conversation
  history. The model returns keys and translations in a fixed JSON schema.
- **Every translation checked in code.** Placeholders, tags and plural forms
  must match the source. A failure gets one retry with the problems spelled
  out; if it still fails, it's reported, never written.
- **Plural forms per language** come from `Intl.PluralRules`, so each language
  gets the forms it needs.
- **Small diffs.** recast reprints only what changed, so your formatting and
  comments survive.

## Cost

The extension is free. You bring your own API key (Anthropic, OpenAI, DeepSeek
or any OpenAI-compatible provider) and pay the provider directly. A single file
usually costs cents; in our tests a project of about 840 files cost a few
dollars.

## Quick start

1. **Install** from the
   [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=BosiTerryLin.guided-i18n)
   or [Open VSX](https://open-vsx.org/extension/BosiTerryLin/guided-i18n)
   (Cursor, Windsurf, VSCodium), and open your React project.
2. Run **guided-i18n: Set Up i18next** (skip this if you already use
   react-i18next), then **guided-i18n: Choose Target Languages**.
3. Open a component and run **guided-i18n: Scan & Refactor**. The first run
   asks for your API key (stored in your OS keychain, never in settings).
4. Review the checklist, then choose **Apply** or **Preview First**.

The full guide, commands and settings are on the
[Marketplace page](https://marketplace.visualstudio.com/items?itemName=BosiTerryLin.guided-i18n).

## Feedback

- [Report a bug](https://github.com/lb0ss/guided-i18n/issues/new?template=bug_report.yml)
- [Request a feature](https://github.com/lb0ss/guided-i18n/issues/new?template=feature_request.yml)
- [All issues](https://github.com/lb0ss/guided-i18n/issues)

## More

- **The story behind it:**
  [Wrapping strings in t() was the easy part of translating my React app](https://dev.to/lb0ss/wrapping-strings-in-t-was-the-easy-part-of-translating-my-react-app-28lf)
- **Changes:** see the Changelog tab on the Marketplace page

This repository holds the extension's public images and issue tracker. The
source code is not public; the extension is free to use.
