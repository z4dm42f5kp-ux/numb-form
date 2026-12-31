# Schrittweise Anleitung

> Maschinelle Übersetzung (Argos Translate) des [englischen Originals](../guide.md). Maßgeblich ist die englische Fassung.

Dieser Leitfaden ist für alle, die die Risikobeurteilungsformulare auf **Windows** ausfüllen (10, 11). Sie benötigen keine technischen Kenntnisse. Sie kopieren, fügen nur ein und drücken Enter. Auf **macOS, Linux oder BSD** installieren Sie mit [install.md](install.md); die Fragen und Antworten sind die gleichen, und Befehle, die mit `;` verbunden sind, werden dort mit `&&` verbunden.

## Synopsis

Nachdem Sie diesen Leitfaden gelesen haben, werden Sie wissen:

* So installieren Sie numb-form und überprüfen Sie, ob die Installation funktioniert hat.
* Wie Sie Ihren Namen und die Sprache der Fragen speichern.
* Wie man numb-form im richtigen Ordner startet und wie man erkennt, dass es der richtige Ordner ist.
* Was jede Frage bedeutet und was zu beantworten ist.
* Wie man ein fertiges Formular überprüft.
* Was tun, wenn eine Nachricht erscheint, die Sie nicht erwarten?

Bevor Sie diesen Leitfaden lesen, sollten Sie wissen:

* Wo der Arbeitsordner Ihres Teams (GWG) ist.
* So öffnen Sie einen Ordner in File Explorer.

Wenn Sie noch nie einen Befehl in ein Fenster eingefügt haben, lesen Sie zuerst [Terminals und Shells](shells.md).

Der gesamte Vorgang, von der Installation bis zur Überprüfung eines Formulars:

![ Die gesamte Prozedur: installieren, speichern Sie Ihren Namen und Ihre Sprache, öffnen Sie den GWG-Ordner, starten Sie numb-form, beantworten Sie die Fragen, überprüfen Sie die Zusammenfassung und ein Formular und füllen Sie später die Berichtsdaten aus](../diagrams/pipeline.svg)

Blaue Boxen sind das, was Sie tun, grüne Boxen sind das, was Sie sehen müssen, bevor Sie weitermachen, und die rote Box bedeutet Stopp. Die nummerierten Abschnitte unten sagen das gleiche in Worten.

## Wörter, die in diesem Leitfaden verwendet werden

**Arbeitsordner**
: Der Ordner des Teams mit dem leeren Formular, der Excel-Liste und einem Ordner pro Unternehmen, zum Beispiel `F:\14. GWG`. Der Guide nennt es GWG.

**template**
: Die leere Form, `Appendix A - Risk Assesment.docx`, direkt in GWG.

**Excelliste**
: Die Tabelle im Ordner `3. Übersichten` mit einer Firma pro Zeile in der Spalte *Kundenname*.

**PowerShell**
: Das blaue Fenster, in dem Sie Befehle eingeben. Öffnen Sie es in einem Ordner, indem Sie `powershell` in die Adressleiste von File Explorer eingeben und **Enter** drücken.

**command**
: Eine Zeile, die Sie in PowerShell eingeben oder einfügen und mit **Enter** bestätigen, zum Beispiel `numb-form`.

**path**
: Wenn eine Datei oder ein Ordner vollständig ausgeschrieben ist, z. B. `C:\Users\you\Downloads\14. GWG`. Halten Sie in File Explorer **Shift**, klicken Sie mit der rechten Maustaste auf den Ordner und wählen Sie *Kopieren als Pfad*.

**log**
: Eine Textdatei, in der die Programme notieren, was sie getan haben. Sie drucken dort, wo es am Ende ist, nach `Log:`.

## Was numb-form tut

Ihr Team führt einen Arbeitsordner, zum Beispiel **GWG**. Es sieht so aus:

```
GWG
├── 3. Übersichten
│   └── the Excel list of companies
├── Appendix A - Risk Assesment.docx      (the empty form)
├── Foo GmbH                              (one folder per company
└── Bar S.A.                               that already has a form)
```

numb-form geht durch die Excel-Liste von oben nach unten. Für jedes Unternehmen, das noch keinen Ordner hat, ist es:

1. erstellt einen Ordner mit dem Firmennamen,
2. eine Kopie des Formulars mit dem Namen `Appendix A - Risk Assesment - <company>.docx` einreicht,
3. füllt Teil A des Vordrucks aus: Name, Rechtsform, Registersatz, Datum und Name selbst sowie Anschrift und Vertreter, die Sie eingeben;
4. zeigt Ihnen, was es geschrieben hat und wartet auf Ihr OK.

Unternehmen, die bereits einen Ordner haben, werden übersprungen. Die Excel-Liste wird nie geändert. Teil B der Form wird nie berührt.

## 1. Installieren Sie es (einmal)

1. Öffnen Sie das **Start** Menü, geben Sie `PowerShell` ein und öffnen Sie **Windows PowerShell**. Ein blaues Fenster erscheint.
2. Kopieren Sie diese ganze Zeile, fügen Sie sie in das blaue Fenster ein (Rechtsklick-Pasten) und drücken Sie **Enter**:

   <!-- install:windows -->
   ```
   & { $ErrorActionPreference = 'Stop'; [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; $z = 'numb-form_windows_amd64.zip'; $d = Join-Path $env:LOCALAPPDATA 'Programs\numb-form'; New-Item -ItemType Directory -Force $d | Out-Null; Set-Location $d; try { Invoke-WebRequest -UseBasicParsing "https://github.com/z4dm42f5kp-ux/numb-form/releases/download/v1.2.1/$z" -OutFile $z; if ((Get-FileHash $z -Algorithm SHA256).Hash.ToLower() -ne '26f893d6306babb42a2b2a801519e9136f1c91850233cf02206706c7701d8a91') { throw 'CHECKSUM MISMATCH' }; Expand-Archive -Force $z -DestinationPath $d } finally { Remove-Item -ErrorAction SilentlyContinue $z }; $p = [Environment]::GetEnvironmentVariable('Path', 'User'); if (-not $p) { $p = '' }; if (($p -split ';') -notcontains $d) { [Environment]::SetEnvironmentVariable('Path', ($p.TrimEnd(';') + ';' + $d).TrimStart(';'), 'User') }; & (Join-Path $d 'numb-form.exe') -version; 'OK, open a new PowerShell window' }
   ```
   <!-- /install:windows -->

3. Warten Sie, bis es `OK, open a new PowerShell window` sagt. Schließen Sie das Fenster.
4. Überprüfen Sie die Installation. Öffnen Sie ein neues Windows PowerShell Fenster, geben Sie `numb-form -version` ein und drücken Sie **Enter**. Es antwortet mit der Version, zum Beispiel `numb-form v1.8.0`.

Sie benötigen keine Administratorrechte.

**Note:** In einem Firmennetzwerk kann der Download durch einen Proxy oder eine Firewall blockiert werden. Wenn die Zeile mit einer roten Nachricht wie `Unable to connect to the remote server` oder `(407) Proxy Authentication Required` endet, siehe [In einem Firmennetzwerk](install.md#in-a-company-network). Wenn dort `CHECKSUM MISMATCH` steht, wurde der Download beschädigt oder geändert: Fahren Sie nicht fort und sagen Sie, wer sich um das Tool kümmert.

Um numb-form später zu aktualisieren, siehe [Reinstall oder update](#reinstall-or-update).

## 2. Speichern Sie Ihren Namen und Ihre Sprache (einmal)

Ihr Name geht in das Feld *Person Processing the Form*. Öffnen Sie Windows PowerShell erneut und geben Sie mit Ihrem eigenen Namen ein:

```
numb-form config set person "Erika Mustermann"
```

Es beantwortet `Saved person = Erika Mustermann`. Wenn Sie diesen Schritt überspringen, fragt numb-form jedes Mal nach Ihrem Namen.

numb-form kann seine Fragen auf Englisch, Spanisch oder Deutsch stellen. Die Formulare sind immer in Englisch verfasst. Um Ihre Sprache zu speichern, geben Sie eine dieser Zeilen ein und drücken Sie **Enter**:

```
numb-form config set language en
```

```
numb-form config set language es
```

```
numb-form config set language de
```

Es beantwortet zum Beispiel `Saved language = de`. Wenn Sie dies überspringen, fragt numb-form jedes Mal zuerst nach der Sprache.

## 3. Füllen Sie die Formulare aus (jedes Mal)

1. Öffnen Sie den Ordner **GWG** in File Explorer, dem Ordner, der `3. Übersichten` enthält.
2. Klicken Sie einmal in die **addressleiste** oben im Fenster (wo der Pfad des Ordners angezeigt wird), geben Sie `powershell` ein und drücken Sie **Enter**. Es öffnet sich ein blaues Fenster, das bereits im GWG-Ordner "in" ist.
3. Überprüfen Sie, ob sich das Fenster im rechten Ordner befindet. Die Zeile, in die Sie eingeben, endet mit dem Pfad von GWG und `>`, zum Beispiel `PS H:\GWG>`. Wenn ein anderer Ordner angezeigt wird, schließen Sie das Fenster und wiederholen Sie Schritt 2.
4. Geben Sie `numb-form` ein und drücken Sie **Enter**.

numb-form fragt zuerst nach der Sprache, es sei denn, Sie haben eine in Schritt 2 gespeichert. Dann zeigt es, was es gefunden hat:

```
Working folder: H:\GWG
Spreadsheet:    3. Übersichten\Kundenliste.xlsx (read only)
Template:       Appendix A - Risk Assesment.docx
```

Überprüfen Sie alle drei Zeilen. Wenn einer von ihnen falsch ist, drücken Sie **Ctrl+C**, um zu stoppen: Es wurde noch nichts geschrieben. Wenn sie recht haben, geht es durch die Unternehmen eins nach dem anderen.

**Tip:** `numb-form` kann auch aus jedem Ordner mit `numb-form -root "H:\GWG"` gestartet werden.

## 4. Die Fragen und was zu beantworten ist

Viele Fragen zeigen einen Vorschlag in eckigen Klammern, wie `[GmbH]` oder `[y/N]`. **Pressing Enter akzeptiert den Vorschlag** (für `[y/N]` ist das *nein*, für `[Y/n]` ist es *ja*). Um eine andere Antwort zu geben, geben Sie sie ein und drücken Sie Enter.

Jedes Unternehmen beginnt mit einer Zeile wie `[3/11] Foo GmbH  (Customer ID D1001, row 5)`: das dritte von elf Unternehmen, seine Kundennummer und seine Zeile in der Excel-Liste.

![Die Fragen für ein Unternehmen: ein vorhandener Ordner wird übersprungen, ein ähnlicher Ordner wird nachgefragt, dann die Rechtsform, wenn der Name keine hat, die Adresse, die Vertreter und die Überprüfung des schriftlichen Formulars](../diagrams/company.svg)

Die Rechtsform wird dem Firmennamen entnommen, ohne zu fragen. numb-form fragt Sie dann nach der Adresse und den Vertretern; es sucht online nichts nach. Um sie zu finden, geben Sie einem KI-Assistenten [ die AI prompt](ai-prompt.md) und den Namen des Unternehmens und überprüfen Sie die Antwort mit Ihren internen Quellen. *Commercial Registry Number* erhält immer den Satz "Keine kommerzielle Registrierungsnummer wurde online gefunden, konsultieren Sie interne Quellen für weitere Informationen"; um die Nummer stattdessen zu setzen, wählen Sie `e` (Bearbeiten) und Feld 4 am Ende.

| numb-form fragt | Was es bedeutet | Was Sie normalerweise tun |
| --- | --- | --- |
| `Language / Idioma / Sprache:` und `1, 2, 3 [1]:` | Nur gefragt, ob Sie in Schritt 2 keine Sprache gespeichert haben | Typ `1` (Englisch), `2` (Español) oder `3` (Deutsch); Enter nimmt die in den Klammern gezeigte Sprache. Die nächsten Fragen erscheinen in dieser Sprache; die Antwortbuchstaben bleiben `a`, `e`, `r`, `y` und `n` |
| `Full name of the person processing the form:` | Nur gefragt, ob Sie Schritt 2 übersprungen haben | Geben Sie Ihren Namen ein; Enter bei der nächsten Frage verwendet es für jedes Formular in diesem Lauf |
| `Is the existing folder "Foo Gmbh" this company's folder? (...) [y/N]` | Ein Ordner mit einem sehr ähnlichen Namen existiert bereits | `y`, wenn es sich um dieselbe Firma handelt (es wird nichts erstellt), andernfalls Enter. Beginnen Sie mit `numb-form -y`, um `y` auf alle diese zu beantworten: Jeder wird als `already has a folder: … (similar name, -y)` angezeigt |
| `Legal form (the name has none; Enter = "No legal form was found…", '-' = blank):` | Gefragt nur, wenn der Firmenname keine Rechtsform hat wie `GmbH` oder `S.A.` | Geben Sie es ein; Enter allein schreibt "Keine Rechtsform wurde online gefunden ..."; `-` lässt es leer |
| `Headquarters / Address (one line, Enter = "No address was found…", '-' = blank):` | Die Adresse des Unternehmens, aus Ihren eigenen Quellen | Geben Sie es ein oder fügen Sie es in eine Zeile ein; Enter allein schreibt "Keine Adresse wurde online gefunden ..."; `-` lässt es leer |
| `Representatives (Enter = "No representatives were found…", '-' = blank):` | Die Leute, die für das Unternehmen unterschreiben können, schrieben `Full Name (Role 1, Role 2), Full Name (Role)` mit den Rollen in Englisch | Geben Sie sie ein oder fügen Sie sie ein; Enter allein schreibt "Keine Vertreter wurden online gefunden ..."; `-` lässt das Feld leer |
| `Is this correct? [a]ccept, [e]dit a field, [r]eject:` | Das Formular wurde geschrieben; numb-form zeigt Teil A als das Formular jetzt liest | Typ `a` wenn es richtig ist; `e`, um eine Linie zu ändern; `r`, um sie wegzuwerfen. Es gibt hier keinen Standard: Sie müssen einen Brief eingeben |

Am Ende zeigt numb-form eine Zusammenfassung, zum Beispiel `Done: 3 accepted, 8 already had a folder, 0 rejected, 0 skipped, 0 errors.` und wo sich das Protokoll befindet.

Um das Ergebnis zu überprüfen:

1. Zählen Sie die neuen Ordner in GWG. Es gibt eine für jedes akzeptierte Unternehmen.
2. Öffnen Sie ein neues Formular in Word. Abschnitt A hat den Namen, die Rechtsform, den Registersatz, die Adresse, die Vertreter, das Datum des heutigen Tages und Ihren Namen. Abschnitt B ist genau wie in der leeren Form.
3. Wenn etwas falsch ist, sagt das Protokoll (der Pfad nach `Log:`), was numb-form für jedes Unternehmen getan hat.

**Warnung:** Bearbeiten Sie die Excel-Liste nicht, während numb-form ausgeführt wird. numb-form überprüft, ob die Liste am Ende unverändert ist und meldet sie, wenn sie sich geändert hat.

Sie können jederzeit mit **Ctrl+C** aufhören. Formulare, die Sie bereits akzeptiert haben, bleiben; das, an dem Sie gearbeitet haben, wird entfernt.

## 5. Was sich am Laufwerk geändert hat

* Ein neuer Ordner pro akzeptiertem Unternehmen, mit einem ausgefüllten Formular darin.
* Nichts anderes. Keine vorhandene Datei oder Ordner wird geändert oder gelöscht, und die Excel-Liste wird nie von numb-form geändert (siehe Schritt 7 für numb-date).
* Eine abgelehnte Form lässt nichts zurück.

Um ein akzeptiertes Formular rückgängig zu machen, löschen Sie den Firmenordner.

Eine Aufzeichnung von allem, was numb-form getan hat (das Protokoll) wird in Ihrem eigenen Benutzerordner gespeichert, nicht in GWG: `%LOCALAPPDATA%\numb-form\runs`. Die letzte Zeile jedes Laufs zeigt die genaue Datei an.

## 6. Überprüfen Sie Ihre Formularvorlage (einmal, empfohlen)

Vor dem ersten echten Durchlauf lassen Sie numb-form die Vorlage testen. Geben Sie in einem PowerShell-Fenster, das in GWG geöffnet ist (siehe Schritt 3), ein:

```
numb-form check-template "Appendix A - Risk Assesment.docx" "$env:USERPROFILE\Desktop\sample.docx"
```

Es liest die Vorlage, ohne sie zu ändern, und speichert ein ausgefülltes Beispiel auf Ihrem Desktop. Öffnen Sie `sample.docx` und überprüfen Sie, ob sich die Werte an den richtigen Stellen befinden. Danach löschen.

## 7. Füllen Sie die Berichtsdaten aus (nach numb-form)

Die Excel-Liste hat eine Spalte wie *Report created AB *. `numb-date` füllt es für Sie. Geben Sie im gleichen PowerShell-Fenster in GWG ein:

```
numb-date
```

Es geht durch die Liste. Unternehmen, deren *Report created* Zelle bereits ein Datum enthält, werden übersprungen. Für die anderen öffnet es das Firmenformular (nur um es zu lesen), nimmt das *Date of the evaluation* und listet zum Beispiel auf:

```
Dates to write into Kundenliste.xlsx (column "Report created AB"):
  1  F13    16-10-2026  Foo Ltda  (Foo Ltda\Appendix A - Risk Assesment - Foo Ltda.docx)
```

Es fragt dich nie nach einem date. Unternehmen ohne Ordner, ein Formular oder ein Datum im Formular werden übersprungen und mit dem Grund aufgeführt, z. B. `Foo GmbH — no form in the folder Foo GmbH`, damit Sie sie von Hand ausfüllen können.

| numb-date fragt | Was du tust |
| --- | --- |
| `Is the folder "Fooo Inc" this company's folder? (...) [y/N]` | `y`, wenn es sich um dieselbe Firma handelt, andernfalls Enter. Beginnen Sie mit `numb-date -y`, um `y` auf alle diese zu beantworten |
| `Write these 1 date(s)? Nothing else in the spreadsheet changes. [a]ccept, [e]dit a date, [r]eject:` | `a` writes them; `e` changes one date (or leaves a company out with `-`); `r` writes nothing |
| `Is this correct? [a]ccept, [u]ndo:` | numb-date zeigt die Zellen, während die Datei jetzt gelesen wird; `a`, um sie zu behalten, `u`, um die Datei genau so zurückzusetzen, wie sie war |

**Schließen Sie zuerst die Excel-Liste. ** numb-date stoppt, wenn die Datei geöffnet ist. Nur die *Report created* Zellen ändern sich: keine andere Zelle, keine Formatierung.

## Falsch geschriebene Stellen in der Excel-Liste korrigieren (optional, vor numb-form)

Namen in der Liste enden manchmal an einer falsch geschriebenen oder abgeschnittenen Stelle wie `Foo S.A. de C.V., Ciudad de Me`. Vor numb-form, mit der Excel-Liste geschlossen, geben Sie:

```
numb-typo
```

Es zeigt jede Korrektur (`→ Foo S.A. de C.V., Ciudad de México`), fragt, ob Sie alle schreiben sollen, eine nach der anderen oder keine, und lässt Sie rückgängig machen. Nur der Ort nach dem Komma ändert sich, niemals der eigene Name des Unternehmens, und Unternehmen, die bereits einen Ordner haben, werden in Ruhe gelassen. Siehe das [numb-typo-Handbuch](numb-typo.md).

## 8. GWG auf einem Netzwerklaufwerk: Arbeiten an einer Kopie, dann Commit

Wenn GWG auf einem Netzwerklaufwerk lebt, z. B. `F:\14. GWG`, arbeiten Sie an einer Kopie auf Ihrem Computer und lassen Sie numb-commit das Ergebnis zurückbringen.

Einmal, in PowerShell, sagen Sie numb-commit, wo der eigentliche Ordner ist:

```
numb-form config set commit_to "F:\14. GWG"
```

Jedes Mal:

1. Kopieren Sie in File Explorer `F:\14. GWG` in Ihren **Downloads** Ordner.
2. Öffnen Sie die Kopie (`Downloads\14. GWG`), geben Sie `powershell` in der Adressleiste ein und drücken Sie Enter.
3. Führen Sie numb-form und numb-date dort wie gewohnt.
4. Geben Sie `numb-commit` ein und drücken Sie Enter.

numb-commit fragt nach den beiden Ordnern (es sei denn, `commit_from` und `commit_to` sind gesetzt), vergleicht die Kopie mit `F:\14. GWG`, instruiert die Dateien in Downloads zu kopieren und schreibt **`numb-commit-request.txt`** in die Kopie: die Liste genau dessen, was sie hinzufügen wird, mit dem Ordnerbaum davor und danach. Neue Ordner von Unternehmen, die `F:\14. GWG` bereits hat (z. B. als `D10629 Foo S.A.`), werden nicht kopiert und es wird keine vorhandene Datei überschrieben. Beantworten Sie `r`, damit numb-commit die Liste selbst überprüfen und korrigieren kann, oder `m`, um sie sich selbst anzusehen. Die Überprüfung endet mit einem Urteil:

* `Verdict: OK to commit.` Typ `y` zum Kopieren.
* `Verdict: commit after checking the lines marked check.` Lesen Sie die Zeilen `check` (zum Beispiel ein Formular mit einer leeren Adresse), dann `y` oder Enter.
* `Verdict: do not commit.` Nichts kann kopiert werden; die Zeilen mit der Markierung `FAIL` sagen, warum.

Nur die neuen Unternehmensordner und die Berichtsdaten in der Excel-Liste werden kopiert. Die Vorlage, Protokolle und Office-Sperrdateien bleiben zurück, nichts auf dem Netzwerklaufwerk wird gelöscht und die alte Excel-Liste wird in Ihrem Protokollordner aufbewahrt. `numb-commit review` wiederholt die Prüfung jederzeit ohne Kopieren, beispielsweise auf einer Kopie, die ein Kollege erstellt hat. Das [numb-commit-Handbuch](numb-commit.md) erklärt jede Nachricht.

## Möchten Sie lieber alles überprüfen, bevor es in GWG landet?

Wechseln Sie einmal in den Überprüfungsmodus:

```
numb-form config set mode review
```

Von da an kopiert numb-form GWG in Ihren **Downloads** Ordner und funktioniert nur noch auf der Kopie. Schauen Sie sich die neuen Ordner dort an. Wenn alles in Ordnung ist, geben Sie `numb-commit` ein: Es kopiert die neuen Ordner in den echten GWG-Ordner, nachdem Sie noch einmal gefragt wurden. Wechseln Sie zurück mit `numb-form config set mode direct`.

## Neuinstallation oder Update

Der einfache Weg: Öffnen Sie Windows PowerShell und geben Sie eine davon ein:

| Typ | Was du bekommst |
| --- | --- |
| `numb-form update stable` | die neueste stabile Version (verwenden Sie diese für echte Arbeit) |
| `numb-form update rolling` | der aktuelle Rolling Build: die neuesten Änderungen, automatisch nach jedem Update auf GitHub neu aufgebaut |
| `numb-form update` | die neueste Version der Art, die Sie bereits haben |
| `numb-form update v0.1.1` | Genau diese Version (eine beliebige Nummer von der Releases-Seite) |
| `numb-form rollback` | zurück zu der Version, die Sie vor dem letzten Update hatten; geben Sie sie erneut ein, um zurückzukehren |

Es lädt die Version herunter, prüft sie, ersetzt das Programm und druckt die neue Version, zum Beispiel `Updated to numb-form v0.1.2 (stable)`. Ihre gespeicherten Einstellungen (Ihr Name, die Überschrift, der Modus) bleiben erhalten.

Versionen 0.1.1 und älter haben `numb-form update` nicht. Für diejenigen, oder wenn `numb-form update` keine Verbindung herstellen kann, verwenden Sie eine der beiden folgenden Zeilen. Geben Sie sie nicht ein: Öffnen Sie diese Seite in Ihrem Browser, klicken Sie auf das Kopiersymbol am rechten Rand des grauen Feldes und klicken Sie mit der rechten Maustaste auf das PowerShell-Fenster, um es einzufügen. Schließen Sie zuerst jedes numb-form-Fenster.

**Stable version** (die neueste veröffentlichte Veröffentlichung; verwenden Sie diese für echte Arbeit):

<!-- install:windows-reinstall -->
```
& { $ErrorActionPreference = 'Stop'; if (Get-Process numb-form, numb-commit, numb-date, numb-typo -ErrorAction SilentlyContinue) { throw 'Close every numb-form window first, then run this again' }; [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; $z = 'numb-form_windows_amd64.zip'; $d = Join-Path $env:LOCALAPPDATA 'Programs\numb-form'; New-Item -ItemType Directory -Force $d | Out-Null; Push-Location $d; try { Invoke-WebRequest -UseBasicParsing "https://github.com/z4dm42f5kp-ux/numb-form/releases/download/v1.2.1/$z" -OutFile $z; if ((Get-FileHash $z -Algorithm SHA256).Hash.ToLower() -ne '26f893d6306babb42a2b2a801519e9136f1c91850233cf02206706c7701d8a91') { throw 'CHECKSUM MISMATCH' }; Remove-Item -Force -ErrorAction SilentlyContinue numb-form.exe, numb-commit.exe, numb-date.exe; Expand-Archive -Force $z -DestinationPath $d } finally { Remove-Item -ErrorAction SilentlyContinue $z; Pop-Location }; $p = [Environment]::GetEnvironmentVariable('Path', 'User'); if (-not $p) { $p = '' }; if (($p -split ';') -notcontains $d) { [Environment]::SetEnvironmentVariable('Path', ($p.TrimEnd(';') + ';' + $d).TrimStart(';'), 'User') }; & (Join-Path $d 'numb-form.exe') -version; 'OK, reinstalled. Your settings are kept. Open a new PowerShell window' }
```
<!-- /install:windows-reinstall -->

**Rolling Version** (die neuesten Änderungen, automatisch nach jedem Update auf GitHub neu erstellt; verwenden Sie dies, um sofort eine Korrektur zu versuchen):

```
& { $ErrorActionPreference = 'Stop'; if (Get-Process numb-form, numb-commit, numb-date, numb-typo -ErrorAction SilentlyContinue) { throw 'Close every numb-form window first, then run this again' }; [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; $u = 'https://github.com/z4dm42f5kp-ux/numb-form/releases/download/edge'; $z = 'numb-form_windows_amd64.zip'; $d = Join-Path $env:LOCALAPPDATA 'Programs\numb-form'; New-Item -ItemType Directory -Force $d | Out-Null; Push-Location $d; try { Invoke-WebRequest -UseBasicParsing "$u/$z" -OutFile $z; Invoke-WebRequest -UseBasicParsing "$u/SHA256SUMS" -OutFile SHA256SUMS; $h = (Get-FileHash $z -Algorithm SHA256).Hash.ToLower(); if (-not (Select-String -Path SHA256SUMS -SimpleMatch "$h  $z" -Quiet)) { throw 'CHECKSUM MISMATCH' }; Remove-Item -Force -ErrorAction SilentlyContinue numb-form.exe, numb-commit.exe, numb-date.exe, numb-typo.exe; Expand-Archive -Force $z -DestinationPath $d } finally { Remove-Item -ErrorAction SilentlyContinue $z, SHA256SUMS; Pop-Location }; $p = [Environment]::GetEnvironmentVariable('Path', 'User'); if (-not $p) { $p = '' }; if (($p -split ';') -notcontains $d) { [Environment]::SetEnvironmentVariable('Path', ($p.TrimEnd(';') + ';' + $d).TrimStart(';'), 'User') }; & (Join-Path $d 'numb-form.exe') -version; 'OK, reinstalled. Your settings are kept. Open a new PowerShell window' }
```

Beide drucken die von ihnen installierte Version, z. B. `v0.1.1` (stabil) oder `rolling-3f976cc` (Rolling; ältere Rolling Builds sagen `edge-…`) und enden mit `OK, reinstalled`. Öffnen Sie danach ein neues PowerShell-Fenster.

Wenn PowerShell `Unexpected token` oder `Missing ...` rot beantwortet, wurde die Zeile beim Kopieren geändert (normalerweise ging ein Zeichen verloren): Kopieren Sie es erneut mit dem Kopiersymbol.

Wenn die rollende Linie `CHECKSUM MISMATCH` sagt, wurde in diesem Moment ein neuer Build hochgeladen: Warten Sie fünf Minuten und führen Sie ihn noch einmal aus. Wenn es wieder passiert, oder mit der stabilen Linie, stoppen und sagen, wer sich um das Werkzeug kümmert.

## Lesen Sie dieses Handbuch im Fenster

Geben Sie `numb-form man` ein, um alles im blauen Fenster zu lesen. Schlüssel funktionieren sofort, ohne Enter: **Space** nächste Seite, **b** vorherige Seite, **^ ↓** eine Zeile, **/** Suche, **q** beenden, **h** alle Schlüssel. `numb-form man guide` zeigt nur dieses Handbuch; fügen Sie `de` oder `es` für Deutsch oder Spanisch hinzu: `numb-form man guide de`. In Command Prompt (dem schwarzen Fenster) funktioniert `man numb-form` auch, nachdem `numb-form man -install` einmal ausgeführt wurde.

## Wenn etwas schief geht

**`numb-form` wird nicht erkannt**
: Schließen Sie das Fenster und öffnen Sie ein neues. Wenn es immer noch passiert, installieren Sie es erneut (Schritt 1).

**`... is not a working folder`** oder **`several folders could be the working folder`**
: Das blaue Fenster wurde in GWG nicht geöffnet. Wiederholen Sie Schritt 3 aus dem Ordner GWG. Sie können den Ordner auch direkt benennen, zum Beispiel `numb-form -root "H:\GWG"`.

**`template "Appendix A - Risk Assesment" ... not found`**
: Das leere Formular muss direkt in GWG sein, nicht in einem Unterordner, und sein Name muss mit `Appendix A - Risk Assesment` beginnen.

**`no folder whose name contains "Übersicht" found`**
: GWG muss den Ordner `3. Übersichten` enthalten (jeder Name, der `Übersicht` enthält, funktioniert).

**`2 spreadsheets in ...; expected exactly one`**
: `3. Übersichten` muss genau eine Excel-Datei enthalten. Verlegen Sie die anderen woanders.

**`no sheet has a "Customer Name" header cell`**
: numb-form sucht nach der Überschrift `Customer Name` und nimmt die Namen darunter. Die Nachricht listet die Überschriften auf, die sie gefunden hat. Wenn Ihre Liste eine andere Überschrift verwendet, z. B. `Firmenname`, speichern Sie sie einmal mit `numb-form config set header "Firmenname"`. Versionen 0.1.1 und älter suchen stattdessen nach `Company Name`; dort führen Sie `numb-form config set header "Customer Name"` einmal aus.

**`Time limit of 30m0s reached`**
: Ein Zeitlimit wurde mit `timeout` in den Einstellungen oder mit `-timeout` gesetzt; standardmäßig gibt es keines. Starten Sie es erneut; Unternehmen, die bereits fertig sind, werden übersprungen.

**Version 0.1.0 startet nicht innerhalb von GWG**
: Aktualisieren (siehe [Reinstall oder update](#reinstall-or-update)) oder `numb-form -root "H:\GWG"` verwenden.

**Running Skripte oder Programme werden von Ihrem Unternehmen** blockiert
: Bitten Sie Ihre IT-Abteilung, `%LOCALAPPDATA%\Programs\numb-form\numb-form.exe` zuzulassen.

Für alles andere, siehe das [reference-Handbuch](usage.md) und die [settings](configuration.md).

## Melden eines Problems

Wenn etwas schief geht und dieser Leitfaden nicht hilft, melden Sie es auf GitHub: *Issues *, *New Issue *, *Bug report *. Ein falscher oder unklarer Satz in diesem Handbuch ist auch ein Problem: Wählen Sie *Dokumentationsfehler *.

In dem Formular wird Folgendes verlangt:

1. die Version: Geben Sie `numb-form -version` ein und kopieren Sie, was es druckt,
2. jeden Schritt, den du gemacht hast, mit dem, was du getippt hast,
3. den Text im Fenster, kopiert, einschließlich jeder Fehlermeldung,
4. Was Sie stattdessen erwartet haben,
5. das Ende des Protokolls, wenn das Programm eines gedruckt hat.

Die Berichte sind öffentlich. Bevor Sie eine senden, ersetzen Sie jeden Kundennamen, den Namen und die Adresse der Person durch eine erfundene, zum Beispiel `Foo GmbH`. Fügen Sie niemals ein Formular oder die Excel-Liste an.

Ein Problem, das Kundendaten aufdecken oder beschädigen könnte, ist ein Sicherheitsproblem: Melden Sie es privat, wie [SECURITY.md](SECURITY.md) sagt.
