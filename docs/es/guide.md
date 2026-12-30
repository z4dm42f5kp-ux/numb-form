# Guía paso a paso

> Traducción automática (Argos Translate) del [original en inglés](../guide.md). La versión en inglés es la que vale.

Esta guía es para todos los que llenan los formularios de evaluación de riesgos en **Windows** (10, 11). No necesitas ningún conocimiento técnico. Sólo copia, pega y pulsa Enter. En **macOS, Linux o BSD**, instalar con [install.md](install.md); las preguntas y respuestas son las mismas, y los comandos unidos con `;` aquí se unen con `&&` allí.

## Sinopsis

Después de leer este guía, usted sabrá:

* Cómo instalar numb-form y comprobar que la instalación funcionó.
* Cómo guardar su nombre y el lenguaje de las preguntas.
* Cómo iniciar numb-form en la carpeta correcta, y cómo decir que es la carpeta correcta.
* Lo que cada pregunta significa y qué responder.
* Cómo comprobar un formulario terminado.
* Qué hacer cuando un mensaje parece que no esperas.

Antes de leer esta guía, usted debe saber:

* Donde está la carpeta de trabajo de su equipo (GWG).
* Cómo abrir una carpeta en File Explorer.

Si nunca ha pegado un comando en una ventana, lea [Terminals y shells](shells.md) primero.

Todo el procedimiento, desde la instalación hasta la comprobación de un formulario:

![The whole procedure: install, save your name and language, open the GWG folder, start numb-form, answer the questions, check the summary and one form, and later fill the report dates](../diagrams/pipeline.svg)

Las cajas azules son lo que haces, las cajas verdes son lo que debes ver antes de continuar, y la caja roja significa parar. Las secciones numeradas a continuación dicen lo mismo en palabras.

## Palabras utilizadas en esta guía

Carpeta **working**
: La carpeta del equipo con la forma vacía, la lista de Excel y una carpeta por compañía, por ejemplo `F:\14. GWG`. El guía lo llama GWG.

**template**
: La forma vacía, `Appendix A - Risk Assesment.docx`, directamente en GWG.

**Excel list**
: La hoja de cálculo en la carpeta `3. Übersichten`, con una empresa por fila en la columna *Nombre del cliente*.

**PowerShell**
: La ventana azul donde escribe comandos. Ábrelo en una carpeta escribiendo `powershell` en la barra de direcciones de File Explorer y pulsando **Enter**.

**command**
: Una línea que escriba o pega en PowerShell y confirme con **Enter**, por ejemplo `numb-form`.

**path**
: Donde un archivo o carpeta está, escrito en su totalidad, por ejemplo `C:\Users\you\Downloads\14. GWG`. En File Explorer, mantenga **Shift**, haga clic con el botón derecho en la carpeta y seleccione *Copiar como ruta*.

**log**
: Un archivo de texto en el que los programas notan lo que hicieron. Imprimen dónde está al final, después de `Log:`.

## Qué hace numb-form

Your team keeps a working folder, for example **GWG**. It looks like this:

```
GWG
├── 3. Übersichten
│   └── the Excel list of companies
├── Appendix A - Risk Assesment.docx      (the empty form)
├── Foo GmbH                              (one folder per company
└── Bar S.A.                               that already has a form)
```

numb-form pasa por la lista de Excel de arriba a abajo. Para cada empresa que aún no tiene una carpeta, es:

1. crea una carpeta con el nombre de la empresa,
2. pone una copia del formulario en él, llamado `Appendix A - Risk Assesment - <company>.docx`,
3. llena la parte A del formulario: el nombre, la forma legal, la sentencia del registro, la fecha y su nombre por sí mismo, y la dirección y los representantes que escriba,
4. te muestra lo que escribió y espera tu OK.

Las empresas que ya tienen una carpeta se saltan. La lista de Excel nunca se cambia. La parte B de la forma nunca se toca.

## 1. Instala (una vez)

1. Open the **Start** menu, type `PowerShell` and open **Windows PowerShell**. A blue window appears.
2. Copiar toda esta línea, pegarlo en la ventana azul (pasos de clic derecho) y presione **Enter**:

   <!-- install:windows -->
   ```
   & { $ErrorActionPreference = 'Stop'; [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; $z = 'numb-form_windows_amd64.zip'; $d = Join-Path $env:LOCALAPPDATA 'Programs\numb-form'; New-Item -ItemType Directory -Force $d | Out-Null; Set-Location $d; try { Invoke-WebRequest -UseBasicParsing "https://github.com/z4dm42f5kp-ux/numb-form/releases/download/v1.2.1/$z" -OutFile $z; if ((Get-FileHash $z -Algorithm SHA256).Hash.ToLower() -ne '26f893d6306babb42a2b2a801519e9136f1c91850233cf02206706c7701d8a91') { throw 'CHECKSUM MISMATCH' }; Expand-Archive -Force $z -DestinationPath $d } finally { Remove-Item -ErrorAction SilentlyContinue $z }; $p = [Environment]::GetEnvironmentVariable('Path', 'User'); if (-not $p) { $p = '' }; if (($p -split ';') -notcontains $d) { [Environment]::SetEnvironmentVariable('Path', ($p.TrimEnd(';') + ';' + $d).TrimStart(';'), 'User') }; & (Join-Path $d 'numb-form.exe') -version; 'OK, open a new PowerShell window' }
   ```
   <!-- /install:windows -->

3. Espera hasta que diga `OK, open a new PowerShell window`. Cierra la ventana.
4. Comprueba la instalación. Abra una nueva ventana Windows PowerShell, escriba `numb-form -version` y presione **Enter**. Responde con la versión, por ejemplo `numb-form v1.8.0`.

No necesita derechos de administrador.

**Nota:** En una red de empresa la descarga puede ser bloqueada por un proxy o un firewall. Si la línea termina con un mensaje rojo como `Unable to connect to the remote server` o `(407) Proxy Authentication Required`, consulte [En una red de empresa](install.md#in-a-company-network). Si dice `CHECKSUM MISMATCH`, la descarga fue dañada o cambiada: no continuar, y decir a quien se ocupa de la herramienta.

Para actualizar numb-form más tarde, consulte [Reinstalar o actualizar](#reinstall-or-update).

## 2. Guarda tu nombre y tu idioma (una vez)

Tu nombre entra en el campo *Person Processing the Form*. Abra Windows PowerShell de nuevo y escriba, con su propio nombre:

```
numb-form config set person "Erika Mustermann"
```

Responde a `Saved person = Erika Mustermann`. Si salta este paso, numb-form pide su nombre cada vez.

numb-form puede hacer sus preguntas en inglés, español o alemán. Las formas siempre están escritas en inglés. Para guardar su idioma, escriba una de estas líneas y presione **Enter**:

```
numb-form config set language en
```

```
numb-form config set language es
```

```
numb-form config set language de
```

Responde, por ejemplo, `Saved language = de`. Si se salta esto, numb-form pide el idioma primero, cada vez.

## 3. Rellene los formularios (cada vez)

1. Open the **GWG** folder in File Explorer, the folder that contains `3. Übersichten`.
2. Haga clic una vez en el **address bar** en la parte superior de la ventana (donde se muestra la ruta de la carpeta), escriba `powershell` y pulse **Enter**. Una ventana azul abre que ya está "en" la carpeta GWG.
3. Compruebe que la ventana está en la carpeta correcta. La línea donde se escribe termina con el camino de GWG y `>`, por ejemplo `PS H:\GWG>`. Si muestra otra carpeta, cierre la ventana y repita el paso 2.
4. Tipo `numb-form` y pulse **Enter**.

numb-form pide primero el idioma, a menos que haya guardado uno en el paso 2. Luego muestra lo que encontró:

```
Working folder: H:\GWG
Spreadsheet:    3. Übersichten\Kundenliste.xlsx (read only)
Template:       Appendix A - Risk Assesment.docx
```

Check all three lines. If one of them is wrong, press **Ctrl+C** to stop: nothing has been written yet. If they are right, it goes through the companies one by one.

**Tip:** `numb-form` también se puede iniciar desde cualquier carpeta con `numb-form -root "H:\GWG"`.

## 4. Las preguntas y qué responder

Muchas preguntas muestran una sugerencia entre corchetes, como `[GmbH]` o `[y/N]`. **Presing Enter acepta la sugerencia** (para `[y/N]` que es *no*, para `[Y/n]` es *yes*). Para dar una respuesta diferente, escriba y presione Enter.

Cada empresa comienza con una línea como `[3/11] Foo GmbH  (Customer ID D1001, row 5)`: la tercera de once empresas, su número de cliente y su fila en la lista de Excel.

![Las preguntas para una empresa: una carpeta que existe se salta, se pregunta una carpeta similar, entonces la forma legal si el nombre no tiene ninguno, la dirección, los representantes, y el cheque de la forma escrita](../diagrams/company.svg)

La forma legal se toma del nombre de la empresa sin preguntar. numb-form le pide la dirección y los representantes; no busca nada en línea. Para encontrarlos, dale a un asistente de AI [the AI prompt](ai-prompt.md) y el nombre de la empresa, y compruebe su respuesta contra sus fuentes internas. *Commercial Registry Number* siempre obtiene la frase "No se encontró ningún número de registro comercial en línea consulta fuentes internas para más información"; para poner el número en su lugar, seleccione `e` (edita) y campo 4 al final.

| numb-form pregunta | Lo que significa | Lo que normalmente haces |
| --- | --- | --- |
| `Language / Idioma / Sprache:` y `1, 2, 3 [1]:` | Sólo se le preguntó si no guardaba un idioma en el paso 2 | Tipo `1` (inglés), `2` (Español) o `3` (Deutsch); Entrar toma el idioma mostrado en los corchetes. Las siguientes preguntas aparecen en ese idioma; las letras de respuesta permanecen `a`, `e`, `r`, `y` y `n` |
| `Full name of the person processing the form:` | Sólo preguntaba si saltaste el paso 2 | Escriba su nombre; Ingrese en la siguiente pregunta lo utiliza para cada forma en esta carrera |
| `Is the existing folder "Foo Gmbh" this company's folder? (...) [y/N]` | Una carpeta con un nombre muy similar ya existe | `y` si es la misma empresa (nada se crea), de lo contrario Enter. Comience con `numb-form -y` para responder `y` a todos estos: cada uno se muestra como `already has a folder: … (similar name, -y)` |
| `Legal form (the name has none; Enter = "No legal form was found…", '-' = blank):` | Se le preguntó solamente cuando el nombre de la empresa no tiene forma legal como `GmbH` o `S.A.` | Escribelo; Entra solo escribe "No se encontró forma legal en línea ..."; `-` deja en blanco |
| `Headquarters / Address (one line, Enter = "No address was found…", '-' = blank):` | Dirección de la empresa, de sus propias fuentes | Escribe o pega en una línea; Entra solo escribe "No se encontró ninguna dirección en línea ..."; `-` deja en blanco |
| `Representatives (Enter = "No representatives were found…", '-' = blank):` | La gente que puede firmar para la empresa, escribió `Full Name (Role 1, Role 2), Full Name (Role)` con los roles en inglés | Escribe o pega; Entra solo escribe "No se encontraron representantes en línea ..."; `-` deja el campo en blanco |
| `Is this correct? [a]ccept, [e]dit a field, [r]eject:` | El formulario ha sido escrito; numb-form muestra la parte A como el formulario ahora lee | Tipo `a` si es correcto; `e` para cambiar una línea; `r` para tirarlo lejos. No hay defecto aquí: debe escribir una carta |

Al final numb-form muestra un resumen, por ejemplo `Done: 3 accepted, 8 already had a folder, 0 rejected, 0 skipped, 0 errors.` y dónde está el registro.

Para comprobar el resultado:

1. Cuenta las nuevas carpetas en GWG. Hay uno para cada compañía aceptada.
2. Abre una nueva forma en Word. La sección A tiene el nombre, la forma legal, la frase del registro, la dirección, los representantes, la fecha de hoy y su nombre. La sección B es exactamente como en la forma vacía.
3. Si algo está mal, el registro (el camino después de `Log:`) dice lo que numb-form hizo por cada empresa.

**Advertencia:** No edite la lista de Excel mientras se ejecuta numb-form. numb-form comprueba que la lista no se cambia al final e informa si cambia.

You can stop at any time with **Ctrl+C**. Forms you already accepted stay; the one you were working on is removed.

## 5. Lo que cambió en la unidad

* Una nueva carpeta por compañía aceptada, con una forma llena en ella.
* Nada más. Ningún archivo o carpeta existente se cambia o se elimina, y la lista de Excel nunca se cambia por numb-form (ver paso 7 para numb-date).
* Una forma rechazada no deja nada atrás.

Para deshacer una forma aceptada, eliminar su carpeta de empresa.

Un registro de todo lo que numb-form hizo (el registro) se mantiene en su propia carpeta de usuario, no en GWG: `%LOCALAPPDATA%\numb-form\runs`. La última línea de cada carrera muestra el archivo exacto.

## 6. Revise su plantilla de formulario (una vez, recomendado)

Antes de la primera ejecución real, deja que numb-form pruebe la plantilla. En una ventana PowerShell abierta en GWG (ver paso 3), escriba:

```
numb-form check-template "Appendix A - Risk Assesment.docx" "$env:USERPROFILE\Desktop\sample.docx"
```

Lee la plantilla sin cambiarla y guarda un ejemplo lleno en el escritorio. Abra `sample.docx` y compruebe que los valores están en los lugares correctos. Suprimirlo después.

## 7. Llenar las fechas del informe (después de numb-form)

La lista de Excel tiene una columna como *Report created AB*. `numb-date` te lo llena. En la misma ventana PowerShell en GWG, escriba:

```
numb-date
```

Pasa por la lista. Las empresas cuya celda *Report created* ya contiene una fecha se saltan. Para los demás abre el formulario de la empresa (sólo para leerlo), toma el *Date of the evaluation* y las listas, por ejemplo:

```
Dates to write into Kundenliste.xlsx (column "Report created AB"):
  1  F13    16-10-2026  Foo Ltda  (Foo Ltda\Appendix A - Risk Assesment - Foo Ltda.docx)
```

Nunca te pide una cita. Las empresas sin una carpeta, un formulario o una fecha en el formulario se saltan, y se enumeran con la razón, por ejemplo `Foo GmbH — no form in the folder Foo GmbH`, para que pueda llenarlas a mano.

| numb-date pide | ¿Qué haces? |
| --- | --- |
| `Is the folder "Fooo Inc" this company's folder? (...) [y/N]` | `y` si es la misma empresa, de lo contrario Enter. Comience con `numb-date -y` para responder `y` a todos estos |
| `Write these 1 date(s)? Nothing else in the spreadsheet changes. [a]ccept, [e]dit a date, [r]eject:` | `a` los escribe; `e` cambia una fecha (o deja a una empresa con `-`); `r` no escribe nada |
| `Is this correct? [a]ccept, [u]ndo:` | numb-date muestra las células como el archivo ahora lee; `a` para mantenerlas, `u` para poner el archivo exactamente como era |

**Cerrar la lista de Excel primero. ** numb-date se detiene si el archivo está abierto. Sólo las células *Report created* cambian: ninguna otra célula, ningún formato.

## Lugares de error correctos en la lista de Excel (opcional, antes de numb-form)

Los nombres de la lista a veces terminan en un lugar de exclusión o de corte, como `Foo S.A. de C.V., Ciudad de Me`. Antes de numb-form, con la lista de Excel cerrada, escriba:

```
numb-typo
```

Muestra cada corrección (`→ Foo S.A. de C.V., Ciudad de México`), pregunta si escribir todo, uno por uno o ninguno, y le permite deshacerse. Sólo el lugar después de que el coma cambie, nunca el nombre de la compañía, y las empresas que ya tienen una carpeta se quedan solas. Ver el manual [numb-typo](numb-typo.md).

## 8. GWG en una unidad de red: trabajar en una copia, luego comprometer

Cuando GWG vive en una unidad de red, por ejemplo `F:\14. GWG`, trabaja en una copia en su computadora y deja que numb-commit traiga el resultado de vuelta.

Una vez, en PowerShell, dígale a numb-commit dónde está la carpeta real:

```
numb-form config set commit_to "F:\14. GWG"
```

Cada vez:

1. In File Explorer, copy `F:\14. GWG` into your **Downloads** folder.
2. Abra la copia (`Downloads\14. GWG`), escriba `powershell` en la barra de direcciones y pulse Enter.
3. Corre numb-form y numb-date allí como siempre.
4. Escriba `numb-commit` y pulse Enter.

numb-commit asks for the two folders (unless `commit_from` and `commit_to` are set), compares the copy with `F:\14. GWG`, stages the files to copy in Downloads and writes **`numb-commit-request.txt`** into the copy: the list of exactly what it will add, with the folder tree before and after. New folders of companies that `F:\14. GWG` already has (for example as `D10629 Foo S.A.`) are not copied, and no existing file is overwritten. Answer `r` to let numb-commit review and correct the list by itself, or `m` to look at it yourself. The review ends with a verdict:

* `Verdict: OK to commit.` Tipo `y` para copiar.
* `Verdict: commit after checking the lines marked check.` Lea las líneas marcadas `check` (por ejemplo, un formulario con una dirección en blanco), luego `y` o Enter.
* `Verdict: do not commit.` Nada puede ser copiado; las líneas marcadas `FAIL` dicen por qué.

Sólo se copian las nuevas carpetas de la compañía y las fechas del informe en la lista de Excel. La plantilla, los registros y los archivos de Office lock permanecen atrás, nada en la unidad de red se elimina, y la vieja lista de Excel se guarda en su carpeta de registro. `numb-commit review` repite el cheque en cualquier momento sin copiar, por ejemplo en una copia preparada por un colega. El manual [numb-commitZ](numb-commit.md) explica cada mensaje.

## ¿Prefieres revisar todo antes de aterrizar en GWG?

Cambiar al modo de revisión una vez:

```
numb-form config set mode review
```

A partir de entonces, numb-form copias GWG en su carpeta **Downloads** y solo funciona en la copia. Mira a través de las nuevas carpetas allí. Cuando todo está bien, escriba `numb-commit`: copia las nuevas carpetas en la carpeta GWG real después de preguntarte una vez más. Vuelve con `numb-form config set mode direct`.

## Reinstalar o actualizar

La manera fácil: abrir Windows PowerShell y escribir uno de estos:

| Tipo | Lo que consigues |
| --- | --- |
| `numb-form update stable` | la última versión estable (utiliza esto para el trabajo real) |
| `numb-form update rolling` | la construcción de rodaje actual: los cambios más recientes, reconstruidos automáticamente después de cada actualización en GitHub |
| `numb-form update` | la versión más reciente del tipo que ya tiene |
| `numb-form update v0.1.1` | exactamente ese lanzamiento (cualquier número de la página de lanzamientos) |
| `numb-form rollback` | volver a la versión que tenía antes de la última actualización; escribir de nuevo para volver |

Se descarga la versión, se comprueba, reemplaza el programa e imprime la nueva versión, por ejemplo `Updated to numb-form v0.1.2 (stable)`. Los ajustes guardados (su nombre, la partida, el modo) se mantienen.

Versiones 0.1.1 y mayores no tienen `numb-form update`. Para aquellos, o si `numb-form update` no puede conectarse, use una de las dos líneas siguientes. No escriba ellos: Abra esta página en su navegador, haga clic en el icono de copia en el borde derecho de la caja gris, y haga clic con el botón derecho en la ventana PowerShell para pegar. Cierre cada ventana numb-form primero.

**Stable version** (el nuevo lanzamiento publicado; utilizar esto para el trabajo real):

<!-- install:windows-reinstall -->
```
& { $ErrorActionPreference = 'Stop'; if (Get-Process numb-form, numb-commit, numb-date, numb-typo -ErrorAction SilentlyContinue) { throw 'Close every numb-form window first, then run this again' }; [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; $z = 'numb-form_windows_amd64.zip'; $d = Join-Path $env:LOCALAPPDATA 'Programs\numb-form'; New-Item -ItemType Directory -Force $d | Out-Null; Push-Location $d; try { Invoke-WebRequest -UseBasicParsing "https://github.com/z4dm42f5kp-ux/numb-form/releases/download/v1.2.1/$z" -OutFile $z; if ((Get-FileHash $z -Algorithm SHA256).Hash.ToLower() -ne '26f893d6306babb42a2b2a801519e9136f1c91850233cf02206706c7701d8a91') { throw 'CHECKSUM MISMATCH' }; Remove-Item -Force -ErrorAction SilentlyContinue numb-form.exe, numb-commit.exe, numb-date.exe; Expand-Archive -Force $z -DestinationPath $d } finally { Remove-Item -ErrorAction SilentlyContinue $z; Pop-Location }; $p = [Environment]::GetEnvironmentVariable('Path', 'User'); if (-not $p) { $p = '' }; if (($p -split ';') -notcontains $d) { [Environment]::SetEnvironmentVariable('Path', ($p.TrimEnd(';') + ';' + $d).TrimStart(';'), 'User') }; & (Join-Path $d 'numb-form.exe') -version; 'OK, reinstalled. Your settings are kept. Open a new PowerShell window' }
```
<!-- /install:windows-reinstall -->

**Rolling version** (los cambios más recientes, reconstruidos automáticamente después de cada actualización en GitHub; use esto para probar una solución de inmediato):

```
& { $ErrorActionPreference = 'Stop'; if (Get-Process numb-form, numb-commit, numb-date, numb-typo -ErrorAction SilentlyContinue) { throw 'Close every numb-form window first, then run this again' }; [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; $u = 'https://github.com/z4dm42f5kp-ux/numb-form/releases/download/edge'; $z = 'numb-form_windows_amd64.zip'; $d = Join-Path $env:LOCALAPPDATA 'Programs\numb-form'; New-Item -ItemType Directory -Force $d | Out-Null; Push-Location $d; try { Invoke-WebRequest -UseBasicParsing "$u/$z" -OutFile $z; Invoke-WebRequest -UseBasicParsing "$u/SHA256SUMS" -OutFile SHA256SUMS; $h = (Get-FileHash $z -Algorithm SHA256).Hash.ToLower(); if (-not (Select-String -Path SHA256SUMS -SimpleMatch "$h  $z" -Quiet)) { throw 'CHECKSUM MISMATCH' }; Remove-Item -Force -ErrorAction SilentlyContinue numb-form.exe, numb-commit.exe, numb-date.exe, numb-typo.exe; Expand-Archive -Force $z -DestinationPath $d } finally { Remove-Item -ErrorAction SilentlyContinue $z, SHA256SUMS; Pop-Location }; $p = [Environment]::GetEnvironmentVariable('Path', 'User'); if (-not $p) { $p = '' }; if (($p -split ';') -notcontains $d) { [Environment]::SetEnvironmentVariable('Path', ($p.TrimEnd(';') + ';' + $d).TrimStart(';'), 'User') }; & (Join-Path $d 'numb-form.exe') -version; 'OK, reinstalled. Your settings are kept. Open a new PowerShell window' }
```

Ambos imprimen la versión que instalaron, por ejemplo `v0.1.1` (estable) o `rolling-3f976cc` (rolling; construcciones de rodamiento mayores dicen `edge-…`), y terminan con `OK, reinstalled`. Abra una nueva ventana PowerShell después.

Si PowerShell responde `Unexpected token` o `Missing ...` en rojo, la línea fue cambiada mientras se copia (normalmente se perdió un personaje): copiarlo de nuevo con el icono de copia.

Si la línea de rodaje dice `CHECKSUM MISMATCH`, se estaba subiendo una nueva construcción en ese momento: esperar cinco minutos y ejecutarla una vez más. Si sucede de nuevo, o con la línea estable, deténgase y dígale a quien se ocupa de la herramienta.

## Lea este manual en la ventana

Type `numb-form man` to read everything in the blue window. Keys work at once, without Enter: **Space** next page, **b** previous page, **↑ ↓** one line, **/** search, **q** quit, **h** all keys. `numb-form man guide` shows only this guide; add `de` or `es` for German or Spanish: `numb-form man guide de`. In Command Prompt (the black window) `man numb-form` works too, after running `numb-form man -install` once.

## Cuando algo sale mal

**`numb-form` no es reconocido**
: Cierra la ventana y abre una nueva. Si todavía sucede, instale de nuevo (paso 1).

**`... is not a working folder`** or **`several folders could be the working folder`**
: La ventana azul no se abrió en GWG. Repita el paso 3 desde dentro de la carpeta GWG. También puede nombrar la carpeta directamente, por ejemplo `numb-form -root "H:\GWG"`.

**`template "Appendix A - Risk Assesment" ... not found`**
: La forma vacía debe estar directamente en GWG, no en una subcarpeta, y su nombre debe comenzar con `Appendix A - Risk Assesment`.

**`no folder whose name contains "Übersicht" found`**
: GWG debe contener la carpeta `3. Übersichten` (cualquier nombre que contenga `Übersicht` funciona).

**`2 spreadsheets in ...; expected exactly one`**
: `3. Übersichten` debe contener exactamente un archivo Excel. Muevan a los demás.

**`no sheet has a "Customer Name" header cell`**
: numb-form busca el encabezado `Customer Name` y toma los nombres de abajo. El mensaje enumera los encabezados que encontró. Si su lista usa otro título, por ejemplo `Firmenname`, guárdalo una vez con `numb-form config set header "Firmenname"`. Versiones 0.1.1 y búsqueda más antigua para `Company Name` en su lugar; allí, ejecutar `numb-form config set header "Customer Name"` una vez.

**`Time limit of 30m0s reached`**
: Se estableció un límite de tiempo con `timeout` en la configuración o con `-timeout`; no hay ninguno por defecto. Comience de nuevo; las empresas ya hechas son saltadas.

**Version 0.1.0 does not start inside GWG**
: Actualizar (ver [Reinstalar o actualizar](#reinstall-or-update)), o utilizar `numb-form -root "H:\GWG"`.

**Running scripts o programas está bloqueado por su empresa**
: Pídale a su departamento de TI que permita `%LOCALAPPDATA%\Programs\numb-form\numb-form.exe`.

Para todo lo demás, consulte el manual [reference](usage.md) y el [settings](configuration.md).

## Reportar un problema

Si algo sale mal y esta guía no ayuda, reporte sobre GitHub: *Issues*, *Nuevo problema*, *Informe de error*. Una frase incorrecta o poco clara en esta guía también es un problema: elegir * error de documentación*.

El formulario pide:

1. la versión: escriba `numb-form -version` y copie lo que imprime,
2. cada paso que tomaste, con lo que escribiste,
3. el texto en la ventana, copiado, incluyendo cada mensaje de error,
4. lo que esperabas en su lugar,
5. el final del registro, si el programa imprimió uno.

Los informes son públicos. Antes de enviar uno, sustitúyase cada nombre del cliente, nombre y dirección de la persona por uno compuesto, por ejemplo `Foo GmbH`. Nunca adjuntar un formulario o la lista de Excel.

Un problema que podría exponer o dañar los datos del cliente es un problema de seguridad: reportarlo en privado como dice [SECURITY.md](SECURITY.md).
