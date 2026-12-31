# numb-form

> Maschinelle Übersetzung (Argos Translate) des [englischen Originals](../../README.md). Maßgeblich ist die englische Fassung.

Füllt Abschnitt A des Formulars *Appendix A - Risk Assesment* für jedes Unternehmen in der Übersichtstabelle aus, das noch keinen Ordner hat.

Es füllt den Namen, die Rechtsform, den Registersatz, das Datum und Ihren Namen selbst aus und fragt Sie nach der Adresse und den Vertretern. Sie bestätigen jedes Dokument. numb-form ändert die Tabellenkalkulation nie; danach schreibt `numb-date` das Datum jedes neuen Formulars in seine *Report created* Zelle, nachdem Sie zugestimmt haben, und ändert nichts anderes.

Español: [docs/es/README.md](../es/README.md) · Deutsch: [docs/de/README.md](README.md)

**Neu hier? Lesen Sie die [Schritt-für-Schritt-Anleitung](guide.md).** Es braucht keine technischen Kenntnisse.

[So verwenden Sie numb-form: vier Programme, die von links nach rechts in PowerShell verwendet werden und im GWG-Ordner geöffnet sind. Einmal, vor dem ersten Mal: Installieren Sie numb-form und speichern Sie Ihren Namen und die Sprache der Fragen. 1, numb-typo, optional, zuerst: behebt falsch geschriebene Stellen am Ende der Firmennamen in der Excel-Liste; Sie sehen jede Korrektur und wählen alle aus, eine nach der anderen oder keine. 2, numb-form, jedes Mal: macht einen Ordner und ein ausgefülltes Formular für jede neue Firma; Sie geben die Adresse und die Vertreter ein, akzeptieren, bearbeiten oder lehnen das Formular ab. 3, numb-date, nach numb-form: schreibt das Datum jedes neuen Formulars in die Report created Spalte; Sie akzeptieren oder ablehnen. 4, numb-commit, nur wenn Sie an einer Kopie gearbeitet haben: kopiert die neuen Ordner und geht nach Überprüfung auf den echten GWG-Ordner zurück. Jedes Programm fragt, bevor es eine Änderung hält, und Ctrl+C stoppt jederzeit](../diagrams/how-to-use.svg)

Die vier Programme, in der Reihenfolge, in der Sie sie verwenden:

1. **numb-typo** (optional) korrigiert falsch geschriebene Stellen in den Firmennamen der Excel-Liste.
2. **numb-form** makes one folder and one filled form for each new company. You type the address and the representatives and accept each form.
3. **numb-date** schreibt das Datum jedes neuen Formulars in die Excel-Liste.
4. **numb-commit** copies the result into the real working folder, if you worked on a copy.

* Installieren: [docs/install.md](install.md), auch hinter einem Firmen-Proxy oder aus einem freigegebenen Ordner
* Terminals, Einfügen und Zitieren: [docs/shells.md](shells.md)
* Verwendung: [numb-form](usage.md), [numb-commit](numb-commit.md), [numb-date](numb-date.md), [numb-typo](numb-typo.md)
* Konfigurieren: [docs/configuration.md](configuration.md)
* Finden Sie die Adresse und Vertreter mit einem AI-Assistenten: [docs/ai-prompt.md](ai-prompt.md)
* Office Suiten und Formate: [docs/formats.md](formats.md)
* Container: [docs/containers.md](containers.md)
* Sicherheit: [SECURITY.md](SECURITY.md)
* KI-Agenten: [AGENTS.md](../../AGENTS.md)

Starten Sie es im Arbeitsordner (derjenige, der `3. Übersichten` und die Vorlage enthält).

**Unix-like** (macOS, Linux, BSD), im Terminal:

```
cd /path/to/GWG && numb-form
```

**Windows** (10, 11): Öffnen Sie den Ordner in File Explorer, geben Sie `powershell` in der Adressleiste ein, drücken Sie Enter, und geben Sie dann:

```
numb-form
```
