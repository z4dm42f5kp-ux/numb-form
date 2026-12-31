# numb-form

> Traducción automática (Argos Translate) del [original en inglés](../../README.md). La versión en inglés es la que vale.

Rellena la sección A del formulario *Appendix A - Risk Assesment* para cada empresa en la hoja de cálculo general que aún no tiene carpeta.

Rellena el nombre, forma legal, sentencia del registro, fecha y su nombre por sí mismo, y le pide la dirección y los representantes. Usted confirma cada documento. numb-form nunca cambia la hoja de cálculo; después, `numb-date` escribe la fecha de cada nueva forma en su celda *Report created*, después de estar de acuerdo, y no cambia nada más.

Español: [docs/es/README.md](README.md) · Deutsch: [docs/de/README.md](../de/README.md)

**Nuevo aquí? Lea la guía [step-by-step](guide.md).** No necesita conocimientos técnicos.

![Cómo utilizar numb-form: cuatro programas, usados de izquierda a derecha en PowerShell abierto en la carpeta GWG. Una vez, antes de la primera vez: instalar numb-form y guardar su nombre y el idioma de las preguntas. 1, numb-typo, opcional, primero: fija lugares de misspelt al final de los nombres de la compañía en la lista de Excel; ve cada fijación y elegir todos, uno por uno, o ninguno. 2, numb-form, cada vez: hace una carpeta y una forma llena para cada nueva empresa; escribe la dirección y los representantes, luego acepta, edita o rechaza el formulario. 3, numb-date, después de numb-form: escribe la fecha de cada nueva forma en la columna Report created; aceptas o rechazas. 4, numb-commit, sólo si trabajas en una copia: copia las nuevas carpetas y se remonta a la verdadera carpeta GWG después de comprobarlas. Cada programa pregunta antes de mantener un cambio, y Ctrl+C para en cualquier momento](../diagrams/how-to-use.svg)

Los cuatro programas, en el orden que los utiliza:

1. **numb-typo** (opcional) corrige lugares misspelt en los nombres de la compañía de la lista de Excel.
2. **numb-form** makes one folder and one filled form for each new company. You type the address and the representatives and accept each form.
3. **numb-date** escribe la fecha de cada nuevo formulario en la lista de Excel.
4. **numb-commit** copies the result into the real working folder, if you worked on a copy.

* Instalar: [docs/install.md](install.md), también detrás de un proxy de empresa o de una carpeta compartida
* Terminales, pegado y cita: [docs/shells.md](shells.md)
* Use: [numb-form](usage.md), [numb-commit](numb-commit.md), [numb-date](numb-date.md), [numb-typo](numb-typo.md)
* Configuración: [docs/configuration.md](configuration.md)
* Encuentre la dirección y los representantes con un asistente de inteligencia artificial: [docs/ai-prompt.md](ai-prompt.md)
* Suites y formatos de oficina: [docs/formats.md](formats.md)
* Containers: [docs/containers.md](containers.md)
* Seguridad: [SECURITY.md](SECURITY.md)
* Agentes de inteligencia artificial: [AGENTS.md](../../AGENTS.md)

Comience dentro de la carpeta de trabajo (el que contiene `3. Übersichten` y la plantilla).

**Unix-like** (macOS, Linux, BSD), en Terminal:

```
cd /path/to/GWG && numb-form
```

**Windows** (10, 11): abre la carpeta en File Explorer, escriba `powershell` en la barra de direcciones, presione Enter, escriba:

```
numb-form
```
