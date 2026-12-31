# numb-form

Fills section A of the *Appendix A - Risk Assesment* form for every
company in the overview spreadsheet that has no folder yet.

It fills the name, legal form, registry sentence, date and your name by
itself, and asks you for the address and the representatives.
You confirm every document.
numb-form never changes the spreadsheet; afterwards, `numb-date` writes
the date of each new form into its *Report created* cell, after you
agree, and changes nothing else.

Español: [docs/es/README.md](docs/es/README.md) ·
Deutsch: [docs/de/README.md](docs/de/README.md)

**New here? Read the [step-by-step guide](docs/guide.md).**
It needs no technical knowledge.

![How to use numb-form: four programs, used from left to right in PowerShell opened in the GWG folder. Once, before the first time: install numb-form and save your name and the language of the questions. 1, numb-typo, optional, first: fixes misspelt places at the end of company names in the Excel list; you see each fix and choose all, one by one, or none. 2, numb-form, every time: makes one folder and one filled form for each new company; you type the address and representatives, then accept, edit or reject the form. 3, numb-date, after numb-form: writes the date of each new form into the Report created column; you accept or reject. 4, numb-commit, only if you worked on a copy: copies the new folders and dates back to the real GWG folder after checking them. Every program asks before it keeps a change, and Ctrl+C stops at any time](docs/diagrams/how-to-use.svg)

The four programs, in the order you use them:

1. **numb-typo** (optional) corrects misspelt places in the company
   names of the Excel list.
2. **numb-form** makes one folder and one filled form for each new
   company.
   You type the address and the representatives and accept each form.
3. **numb-date** writes the date of each new form into the Excel list.
4. **numb-commit** copies the result into the real working folder, if
   you worked on a copy.

* Install: [docs/install.md](docs/install.md), also behind a company
  proxy or from a shared folder
* Terminals, pasting and quoting: [docs/shells.md](docs/shells.md)
* Use: [numb-form](docs/usage.md), [numb-commit](docs/numb-commit.md),
  [numb-date](docs/numb-date.md), [numb-typo](docs/numb-typo.md)
* Configure: [docs/configuration.md](docs/configuration.md)
* Find the address and representatives with an AI assistant:
  [docs/ai-prompt.md](docs/ai-prompt.md)
* Office suites and formats: [docs/formats.md](docs/formats.md)
* Containers: [docs/containers.md](docs/containers.md)
* Security: [SECURITY.md](SECURITY.md)
* AI agents: [AGENTS.md](AGENTS.md)

Start it inside the working folder (the one that contains
`3. Übersichten` and the template).

**Unix-like** (macOS, Linux, BSD), in Terminal:

```
cd /path/to/GWG && numb-form
```

**Windows** (10, 11): open the folder in File Explorer, type `powershell` in the
address bar, press Enter, then type:

```
numb-form
```
