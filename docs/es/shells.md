# Terminales y conchas

> Traducción automática (Argos Translate) del [original en inglés](../shells.md). La versión en inglés es la que vale.

Este capítulo explica las ventanas en las que escribe comandos para numb-form, y cómo se comportan. Léalo si nunca has pasado un comando, o si un comando hace algo que no esperabas.

## Sinopsis

Después de leer este capítulo, usted sabrá:

* Que ventana es la siguiente: Windows PowerShell, PowerShell 7, Command Prompt, Windows Terminal, y los terminales de macOS y Linux.
* Cómo abrir cada uno de ellos dentro de una carpeta.
* Cómo pegar un comando, y por qué pegar difiere entre ellos.
* Cómo decir que un comando terminó, y si funcionó.
* Cómo se unen los comandos y se citan en cada cáscara.

## Palabras utilizadas en este capítulo

**terminal**
: La ventana que muestra texto y toma comandos escritos.

**shell**
: El programa dentro del terminal que lee su comando y lo ejecuta. Windows PowerShell, PowerShell 7, Command Prompt (`cmd.exe`), `zsh` y `bash` son conchas.

**prompt**
: El texto al comienzo de la línea donde escribes. La concha lo muestra de nuevo cuando un comando ha terminado.

## Que ventana es cuál

| Lo que ves | Shell | Cómo abrirla |
| --- | --- | --- |
| Una ventana azul, rápido `PS C:\Users\you>` | Windows PowerShell 5.1, parte de Windows 10 y 11 | **Start** menu, type `PowerShell`, choose **Windows PowerShell**. In a folder: type `powershell` in the address bar of File Explorer and press **Enter** |
| Una ventana negra, rápida `PS C:\Users\you>`, título *PowerShell 7* | PowerShell 7 (`pwsh`), instalado por separado | Menú **Start**, tipo `pwsh` |
| Una ventana negra, rápida `C:\Users\you>` sin `PS` | Command Prompt (`cmd.exe`) | **Start** menu, tipo `cmd`. En una carpeta: escriba `cmd` en la barra de direcciones |
| Una ventana con pestañas en la parte superior | Terminal de Windows, que ejecuta cualquiera de los shells arriba | **Start** menu, tipo `Terminal`. En una carpeta (Windows 11): haga clic con el botón derecho en el espacio vacío en File Explorer y seleccione **Open en Terminal** |
| macOS, finalización rápida en `%` | `zsh` en Terminal | **Finder**, **Applications**, **Utilities**, **Terminal**. En una carpeta: haga clic con el botón derecho en la carpeta, **Services**, **New Terminal at Folder** |
| Linux o BSD, finalización rápida en `$` | generalmente `bash` o `sh` | depende del escritorio, a menudo **Ctrl+Alt+T** |

La guía utiliza Windows PowerShell 5.1, porque cada ordenador Windows 10 y 11 lo tiene. Cada comando numb-form funciona en todas estas conchas. Sólo los comandos unidos de la instalación difieren (ver comandos [Joining](#joining-commands)).

Para comprobar la versión de PowerShell, escriba:

```
$PSVersionTable.PSVersion
```

Muestra `5` en la columna *Major* para Windows PowerShell y `7` para PowerShell 7.

## Pasando un comando

![Cómo pegar en cada terminal: haga clic con el botón derecho en Windows PowerShell y Command Prompt, Ctrl+V en Windows Terminal, Cmd+V en macOS, Ctrl+Shift+V en Linux, luego pulse Enter una vez y espere el prompt](../diagrams/paste.svg)

Copy a command from the documentation with the copy icon at the right edge of the grey box, or select the whole line and press **Ctrl+C**. Then paste it into the terminal:

| Terminal | Sabor con | Notas |
| --- | --- | --- |
| Windows PowerShell y Command Prompt (la ventana de consola clásica) | **right-click** | El texto se pega inmediatamente, sin menú. **Ctrl+V** también funciona en Windows 10 y 11 |
| Terminal de Windows | **Ctrl+V** | Un clic derecho pega o abre un menú, dependiendo de su configuración |
| Terminal en macOS | **Cmd+V** | |
| Terminales Linux y BSD | **Ctrl+Shift+V** | **Ctrl+V** solo no pega. Un clic medio pega el último texto seleccionado |

Pasting does not run the command. Check that the whole line arrived, then press **Enter** once.

**Warning:** In a terminal, **Ctrl+C** does not copy. It stops the running program. Stopping numb-form with **Ctrl+C** is safe: accepted forms stay and the form in progress is removed. To copy text out of the classic console window, select it with the mouse and press **Enter**. In Windows Terminal, select it and press **Ctrl+Shift+C**.

**Nota:** Windows Terminal puede advertir antes de pegar varias líneas. Los comandos documentados son líneas individuales, por lo que esta advertencia significa que más que el comando fue copiado. Recibirlo de nuevo con el icono de copia.

## Saber que un comando terminó

A command has finished when the prompt appears again on a new line. Long commands, such as the installation, can take a minute. Do not press **Enter** again while you wait.

Un comando funcionó cuando imprime lo que la documentación dice que imprime, por ejemplo `OK, open a new PowerShell window`. Un comando falló cuando imprime texto rojo en PowerShell, o una línea que comienza con `error:` o el nombre del programa. Lea el mensaje y mire hacia arriba en [Cuando algo sale mal](guide.md#when-something-goes-wrong). Correr el mismo comando de nuevo sin un cambio da el mismo error.

## Unirse a comandos

Varios comandos en una línea corren uno tras otro. La documentación se detiene en el primer comando que falla, por lo que el comando después de que no se ejecuta en un estado roto. Cómo está escrito depende de la cáscara:

| Shell | Ejecute el siguiente comando sólo si el anterior funcionó |
| --- | --- |
| Windows PowerShell 5.1 | `first; if ($?) { second }`, o un bloque `& { ... }` con `$ErrorActionPreference = 'Stop'` |
| PowerShell 7, Command Prompt, `zsh`, `bash`, `sh` | `first && second` |

Windows PowerShell 5.1 no conoce `&&`. Responde a `The token '&&' is not a valid statement separator`. Utilice la línea etiquetada **Windows** en la documentación, no la etiqueta **Unix-like**.

## Citar caminos y nombres

Un camino con espacios es sólo un valor dentro de las citas:

```
numb-form -root "H:\14. GWG"
```

En PowerShell, las citas dobles `"..."` sustituyen `$name` con el valor de una variable, y las citas individuales `'...'` mantienen el texto como es. Un nombre con `$` en él, como un nombre de empresa, pertenece en citas individuales. En `cmd.exe`, solo funcionan citas dobles. En `zsh`, `bash` y `sh`, las citas individuales mantienen el texto como es, y las citas dobles reemplazan `$name`.

Para ejecutar un programa cuyo camino tiene espacios, PowerShell necesita `&` antes de la ruta citada:

```
& "$env:LOCALAPPDATA\Programs\numb-form\numb-form.exe" -version
```

Cartas como `ü`, `ß`, `é` o `ł` en caminos y nombres funcionan en cada concha lista aquí.

## Programas bloqueados por la empresa

Los comandos pegados no son scripts, por lo que la política de ejecución PowerShell* no los bloquea. Una empresa todavía puede bloquear programas en las carpetas del usuario con AppLocker o reglas similares. A continuación, iniciar `numb-form` impresiona `This program is blocked by group policy` o un mensaje similar. Pregunte al departamento de TI para permitir `%LOCALAPPDATA%\Programs\numb-form\numb-form.exe`, o para instalar numb-form en una carpeta permitida. Una descarga bloqueada se describe en [En una red de empresa](install.md#in-a-company-network).

## SEE ALSO

[el guía paso a paso](guide.md), [installing](install.md), [el manual de referencia](usage.md)
