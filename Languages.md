# Languages

MapWorks shows its interface in eight languages. You choose one, and everything changes at once.

**On this page:** [Choosing a language](#choosing-a-language) · [What is translated](#what-is-translated) · [How good are the translations](#how-good-are-the-translations) · [Adding or correcting a language](#adding-or-correcting-a-language)

---

## Choosing a language

1. Open **File > Settings...**.
2. In the **General** section, pick the **Language** from the drop-down list. Each language is written in itself: English, Deutsch, Čeština, Español, Français, Italiano, Polski, Português (Portugal).

The menus, panels, tooltips, the status line and the map check report change at once, and the status line confirms the new language. MapWorks keeps your choice for the next start.

The first time you start MapWorks, it uses the language of Windows if it is one of these, and English otherwise. A text that is missing in a language shows in English.

---

## What is translated

Only the **interface**. Your maps do not depend on the language: map files, object and road type names, file paths, projects and exports stay exactly as they are, and so do the names you give things.

Some texts stay English on purpose:

- **Error messages from reading and writing OMSI files**, which appear inside translated sentences.
- The **bug report** text and the program's **log**, so that reports can be read and answered in one language.
- The names of sources of aerial pictures.

---

## How good are the translations

**English and German are written by hand.** Czech, French, Italian, Polish, Portuguese and Spanish are **machine translations**: they read well in most places, but some texts will be clumsy or wrong, especially short technical ones. If you speak one of these languages, your corrections are welcome.

---

## Adding or correcting a language

The texts are plain JSON files in the `locales` folder of the [MapWorks repository](https://github.com/Tiegertosch/Omsi-2-Mapforger/tree/main/locales): one folder per language and a file `languages.json` that lists them. A new language needs only its folder and a few lines in that list, no change to the program. The folder's [README](https://github.com/Tiegertosch/Omsi-2-Mapforger/blob/main/locales/README.md) explains the format, the placeholders and the plural rules, and a built-in check reports mistakes in a file before it can break anything.

To correct a text, change it in the language's folder and send a pull request on GitHub, or [report it](Reporting-a-Bug) with the text and the language.

---

[Back to Features and Functions](Features-and-Functions)
