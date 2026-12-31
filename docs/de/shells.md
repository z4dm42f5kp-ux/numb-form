# Klemmen und Schalen

> Maschinelle Übersetzung (Argos Translate) des [englischen Originals](../shells.md). Maßgeblich ist die englische Fassung.

Dieses Kapitel erklärt die Fenster, in denen Sie Befehle für numb-form eingeben, und wie sie sich verhalten. Lesen Sie es, wenn Sie noch nie einen Befehl eingefügt haben, oder wenn ein Befehl etwas tut, was Sie nicht erwartet haben.

## Synopsis

Nachdem Sie dieses Kapitel gelesen haben, werden Sie wissen:

* Welches Fenster ist welches: Windows PowerShell, PowerShell 7, Command Prompt, Windows Terminal und die Terminals von macOS und Linux.
* Wie man jeden von ihnen in einem Ordner öffnet.
* Wie man einen Befehl einfügt und warum sich das Einfügen unterscheidet.
* Wie man sagt, dass ein Befehl beendet ist und ob er funktioniert hat.
* Wie Befehle in jeder Shell verbunden und zitiert werden.

## In diesem Kapitel verwendete Wörter

**terminal**
: Das Fenster, das Text anzeigt und typisierte Befehle übernimmt.

**shell**
: Das Programm im Terminal, das Ihren Befehl liest und ausführt. Windows PowerShell, PowerShell 7, Command Prompt (`cmd.exe`), `zsh` und `bash` sind Schalen.

**prompt**
: Der Text am Anfang der Zeile, in der Sie eingeben. Die Shell zeigt es erneut an, wenn ein Befehl beendet ist.

## Welches Fenster ist welches

| Was du siehst | Schale | Wie man es öffnet |
| --- | --- | --- |
| Ein blaues Fenster, prompt `PS C:\Users\you>` | Windows PowerShell 5.1, Teil von Windows 10 und 11 | **Start** Menü, Typ `PowerShell`, wählen Sie **Windows PowerShell**. In einem Ordner: Geben Sie `powershell` in die Adressleiste von File Explorer ein und drücken Sie **Enter** |
| Ein schwarzes Fenster, prompt `PS C:\Users\you>`, Titel *PowerShell 7* | PowerShell 7 (`pwsh`), separat installiert | **Start** Menü, Typ `pwsh` |
| Ein schwarzes Fenster, prompt `C:\Users\you>` ohne `PS` | Command Prompt (`cmd.exe`) | **Start** Menü, Typ `cmd`. In einem Ordner: Typ `cmd` in der Adressleiste |
| Ein Fenster mit Tabs oben | Windows Terminal, das eine der oben genannten Shells ausführt | **Start** Menü, Typ `Terminal`. In einem Ordner (Windows 11): Klicken Sie mit der rechten Maustaste auf den leeren Speicherplatz in File Explorer und wählen Sie **Open in Terminal** |
| macOS, promptes Ende in `%` | `zsh` im Terminal | **Finder**, **Applications**, **Utilities**, **Terminal**. In einem Ordner: Rechtsklicken Sie auf den Ordner, **Services**, **Neues Terminal bei Folder** |
| Linux oder BSD, promptes Ende in `$` | normalerweise `bash` oder `sh` | hängt vom Desktop ab, oft **Ctrl+Alt+T** |

Das Handbuch verwendet Windows PowerShell 5.1, weil jeder Windows 10 und 11 Computer es hat. Jeder numb-form-Befehl funktioniert in all diesen Shells. Nur die verknüpften Befehle der Anlage unterscheiden sich (siehe [Joining commands](#joining-commands)).

Um die Version von PowerShell zu überprüfen, geben Sie Folgendes ein:

```
$PSVersionTable.PSVersion
```

Es zeigt `5` in der Spalte *Major* für Windows PowerShell und `7` für PowerShell 7.

## Einfügen eines Befehls

![Wie man in jedes Terminal einfügt: Rechtsklick in Windows PowerShell und Command Prompt, Ctrl + V in Windows Terminal, Cmd + V auf macOS, Ctrl + Shift + V unter Linux, dann drücken Sie einmal Enter und warten Sie auf die Eingabeaufforderung](../diagrams/paste.svg)

Kopieren Sie einen Befehl aus der Dokumentation mit dem Kopiersymbol am rechten Rand der grauen Box oder wählen Sie die gesamte Zeile aus und drücken Sie **Ctrl+C**. Dann fügen Sie es in das Terminal ein:

| Terminal | Paste mit | Anmerkungen |
| --- | --- | --- |
| Windows PowerShell und Command Prompt (das klassische Konsolenfenster) | **right-click** | Der Text wird sofort ohne Menü eingefügt. **Ctrl + V** Funktioniert auch unter Windows 10 und 11 |
| Windows Terminal | **Ctrl + V** | Ein Rechtsklick fügt ein oder öffnet ein Menü, abhängig von seinen Einstellungen |
| Terminal auf macOS | **Cmd + V** | |
| Linux und BSD Terminals | **Ctrl+Shift+V** | **Ctrl + V** allein nicht einfügen. Ein mittlerer Klick fügt den zuletzt ausgewählten Text ein |

Das Einfügen führt den Befehl nicht aus. Überprüfen Sie, ob die gesamte Zeile angekommen ist, und drücken Sie dann einmal **Enter**.

**Warnung:** In einem Terminal kopiert **Ctrl+C** nicht. Es stoppt das laufende Programm. Das Stoppen von numb-form mit **Ctrl+C** ist sicher: akzeptierte Formulare bleiben erhalten und das laufende Formular wird entfernt. Um Text aus dem klassischen Konsolenfenster zu kopieren, wählen Sie ihn mit der Maus aus und drücken Sie **Enter**. Wählen Sie es in Windows Terminal aus und drücken Sie **Ctrl+Shift+C**.

**Note:** Windows Terminal kann warnen, bevor es mehrere Zeilen einfügt. Die dokumentierten Befehle sind einzelne Zeilen, so dass diese Warnung bedeutet, dass mehr als der Befehl kopiert wurde. Kopieren Sie es erneut mit dem Kopiersymbol.

## Wissend, dass ein Befehl beendet ist

Ein Befehl ist beendet, wenn die Eingabeaufforderung in einer neuen Zeile erneut erscheint. Lange Befehle, wie die Installation, können eine Minute dauern. Drücken Sie **Enter** nicht erneut, während Sie warten.

Ein Befehl funktionierte, wenn er druckt, was die Dokumentation sagt, dass es druckt, zum Beispiel `OK, open a new PowerShell window`. Ein Befehl ist fehlgeschlagen, wenn er roten Text in PowerShell oder eine Zeile, die mit `error:` oder dem Programmnamen beginnt, druckt. Lesen Sie die Nachricht und schauen Sie sie in [ Wenn etwas schief geht](guide.md#when-something-goes-wrong). Das erneute Ausführen des gleichen Befehls ohne Änderung ergibt den gleichen Fehler.

## Verbindungsbefehle

Mehrere Befehle auf einer Zeile laufen nacheinander. Die Dokumentation stoppt beim ersten fehlgeschlagenen Befehl, so dass der Befehl danach nicht in einem defekten Zustand ausgeführt wird. Wie das geschrieben wird, hängt von der Shell ab:

| Schale | Führen Sie den nächsten Befehl nur aus, wenn der vorherige funktioniert hat |
| --- | --- |
| Windows PowerShell 5.1 | `first; if ($?) { second }` oder ein `& { ... }`-Block mit `$ErrorActionPreference = 'Stop'` |
| PowerShell 7, Command Prompt, `zsh`, `bash`, `sh` | `first && second` |

Windows PowerShell 5.1 kennt `&&` nicht. Es beantwortet `The token '&&' is not a valid statement separator`. Verwenden Sie die Zeile mit der Bezeichnung **Windows** in der Dokumentation, nicht die mit der Bezeichnung **Unix-like**.

## Zitieren von Pfaden und Namen

Ein Pfad mit Leerzeichen ist nur ein Wert innerhalb von Anführungszeichen:

```
numb-form -root "H:\14. GWG"
```

In PowerShell ersetzen doppelte Anführungszeichen `"..."` `$name` durch den Wert einer Variablen, und einzelne Anführungszeichen `'...'` halten den Text so, wie er ist. Ein Name mit einem `$`, wie ein Firmenname, gehört in einzelne Anführungszeichen. In `cmd.exe` funktionieren nur doppelte Anführungszeichen. In `zsh`, `bash` und `sh` behalten einzelne Zitate den Text so, wie er ist, und doppelte Zitate ersetzen `$name`.

Um ein Programm auszuführen, dessen Pfad Leerzeichen hat, benötigt PowerShell `&` vor dem angegebenen Pfad:

```
& "$env:LOCALAPPDATA\Programs\numb-form\numb-form.exe" -version
```

Buchstaben wie `ü`, `ß`, `é` oder `ł` in Pfaden und Namen funktionieren in jeder hier aufgeführten Shell.

## Von der Firma blockierte Programme

Eingefügte Befehle sind keine Skripte, so dass die PowerShell * Ausführungsrichtlinie * sie nicht blockiert. Ein Unternehmen kann weiterhin Programme in den Ordnern des Benutzers mit AppLocker oder ähnlichen Regeln blockieren. Dann beginnt `numb-form` Drucke `This program is blocked by group policy` oder eine ähnliche Nachricht. Bitten Sie die IT-Abteilung, `%LOCALAPPDATA%\Programs\numb-form\numb-form.exe` zuzulassen oder numb-form in einem zulässigen Ordner zu installieren. Ein blockierter Download wird in [In einem Firmennetzwerk](install.md#in-a-company-network) beschrieben.

## SEE ALSO

[die Schritt-für-Schritt-Anleitung](guide.md), [installieren](install.md), [das Referenzhandbuch](usage.md)
