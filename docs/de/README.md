# numb-form

> Maschinelle Übersetzung (Argos Translate) des [englischen Originals](../../README.md). Maßgeblich ist die englische Fassung.

Füllt Abschnitt A des Formulars *Appendix A - Risk Assesment* für jedes Unternehmen in der Übersichtstabelle aus, die noch keinen Ordner hat.

Es füllt den Namen, die Rechtsform, den Registersatz, das Datum und Ihren Namen selbst aus und fragt Sie nach der Adresse und den Vertretern. Sie bestätigen jedes Dokument. numb-form ändert niemals die Tabellenkalkulation; danach schreibt `numb-date` das Datum jedes neuen Formulars in seine *Report created* Zelle, nachdem Sie zugestimmt haben, und ändert nichts anderes.

Español: [docs/es/README.md](../es/README.md) · Deutsch: [docs/de/README.md](README.md)

**Neu hier? Lesen Sie die [Schritt-für-Schritt-Anleitung](guide.md).** Es braucht keine technischen Kenntnisse.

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
