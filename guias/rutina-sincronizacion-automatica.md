# Rutina automática para sincronizar tu entorno de IA

Esta guía es el paso siguiente a la migración ("Tu entorno de IA en Windows y en Mac"). Se usa cuando ya terminaste sus tres partes, y sirve para que tu contexto se suba y se baje solo, sin que tengas que acordarte.

## Cómo funciona

Todo lo que trabajas con Claude, en Cowork o en Claude Code, vive en tu carpeta `entorno-ia`. La rutina cuida esa carpeta en las dos computadoras:

- **Dos veces al día (8:00 y 19:00):** tu computadora, por su cuenta, sube lo que trabajaste y baja lo nuevo de la otra. No gasta uso de Claude y funciona aunque Claude esté cerrado.
- **Al abrir y al cerrar Claude Code** dentro de `entorno-ia`: hace lo mismo en ese momento, por si trabajas fuera de esos horarios.
- **Lo de tu cuenta de Claude** (instrucciones de proyectos, memoria y skills) se sincroniza solo, como siempre.

Si la computadora está dormida o apagada a la hora programada, la rutina corre en cuanto se pueda.

## Las reglas (iguales en Windows y en Mac)

| Quién | Qué hace | Cuándo |
|---|---|---|
| Rutina programada de la computadora | Revisa que no se cuele ninguna llave, sube lo pendiente, junta los cambios con lo de la otra computadora y baja lo nuevo | 8:00 y 19:00 |
| Claude Code | Lo mismo que la rutina programada | Al abrir y al cerrar una sesión en `entorno-ia` |
| Cowork | Solo trabaja archivos dentro de `entorno-ia`; no sincroniza por su cuenta | Siempre |
| `/sincronizar` en Claude Code | Sincroniza a mano y resuelve contigo cualquier aviso o conflicto | Cuando aparezca un aviso o quieras sincronizar en ese momento |
| Tú | Una computadora a la vez; si aparece un aviso, abres Claude Code en `entorno-ia` y escribes `/sincronizar` | — |

**Cuando algo no cuadra, la rutina no toca nada:** no sube, no borra y no mezcla a la fuerza. Deja un aviso (el archivo `AVISO-SINCRONIZACION.txt` dentro de `entorno-ia`) y `/sincronizar` te explica qué pasó y lo resuelve contigo. Esto puede pasar si encuentra algo que parece una llave, si las dos computadoras cambiaron lo mismo o si no hay internet.

## Antes de empezar

- Las tres partes de la migración ya terminadas.
- Abres una sesión nueva de Claude Code **dentro de tu carpeta `entorno-ia`**, escribes `/model` y eliges **Opus**.
- La rutina se configura una vez en cada computadora. No importa cuál vaya primero: la segunda aprovecha lo que dejó la primera.
- Si prefieres otros horarios, o solo una de las dos formas (la programada o la de Claude Code), se lo dices a Claude al pegar el prompt.

---

## En tu Windows

Copia todo el recuadro:

```
Quiero dejar automática la sincronización de mi entorno de IA en esta computadora WINDOWS. Mi carpeta entorno-ia es un repositorio privado de GitHub que comparto entre Windows y Mac (la migración ya está terminada). Quiero dos formas de sincronizar, con las mismas reglas en las dos computadoras:
A) Una tarea programada del sistema, todos los días a las 8:00 y a las 19:00.
B) Hooks de Claude Code al abrir y al cerrar sesión en entorno-ia.

CÓMO TRABAJAR CONMIGO
- Antes de cada comando o cambio, explícame en una línea y en lenguaje sencillo qué vas a hacer y para qué.
- Un paso a la vez; espera mi OK en los puntos de decisión.
- No muevas, borres ni renombres nada sin mostrarme antes qué vas a hacer.
- Nunca abras, copies ni muestres el contenido de una llave o contraseña.

MODO DE TRABAJO (para cuidar el contexto)
- Tú (Opus) eres el orquestador: planeas, revisas, decides y hablas conmigo.
- Lanza subagentes en paralelo cuando ayude, y pide a cada uno solo un resumen corto, no archivos completos:
  · Modelo haiku (esfuerzo alto si se puede): revisar lo que ya existe, probar y leer registros.
  · Modelo sonnet, Sonnet 5.5 o el más reciente (esfuerzo alto si se puede): escribir el script y los documentos.
- Revisa lo que te entreguen antes de aplicarlo. Ningún subagente abre ni muestra una llave.

PASO 1 — Revisar
Trae lo último (git pull) y lee CLAUDE.md, _sistema/ y, si existe, _sistema/rutina/ (si ya se armó en la otra computadora, úsalo y solo configura esta). Confirma que git puede subir a GitHub sin pedirme contraseña; si no, déjalo configurado con gh auth setup-git. Dime el plan en 5 líneas.

PASO 2 — Reglas comunes
Si no existe, crea _sistema/rutina/REGLAS.md con estas reglas. Las dos computadoras las siguen igual:
1. Una sola sincronización a la vez (un candado dentro de la carpeta .git).
2. Si hay una mezcla o un conflicto pendiente, no hace nada y deja aviso.
3. Prepara los cambios respetando el .gitignore.
4. Revisa lo que se va a subir buscando llaves con patrones precisos (pat-na1-, pat-eu1-, sk-ant-, sk-proj-, ghp_, github_pat_, AGE-SECRET-KEY-, -----BEGIN). Si encuentra algo, saca esos cambios de la subida, no sube nada y deja aviso.
5. Si hay cambios, hace un commit "Sincronización automática · <Windows o Mac> · <fecha y hora>".
6. Baja lo nuevo y lo junta (git pull --rebase). Si hay conflicto, cancela la mezcla (git rebase --abort) sin perder nada y deja aviso.
7. Sube (git push). Si falla (por ejemplo, sin internet), deja aviso.
8. Anota cada corrida en _sistema/rutina/registro.log (se queda en esta computadora; no se sube).
9. El aviso va en AVISO-SINCRONIZACION.txt, en la raíz de entorno-ia (agrégalo al bloque "nunca" del .gitignore) y, si es sencillo, también como notificación en pantalla. Cuando una corrida sale bien, quita el aviso anterior.
10. Nunca usa opciones a la fuerza (--force, reset --hard) y nunca abre una llave.

PASO 3 — Script
Crea (o revisa, si ya existe) _sistema/rutina/sincronizar-auto.ps1 siguiendo REGLAS.md. Pruébalo a mano:
- Una corrida normal.
- Una prueba de seguridad: un archivo falso que contenga el texto AGE-SECRET-KEY-PRUEBA. Debe bloquear la subida y dejar aviso. Después borra el archivo falso y confirma que no se subió nada.
Muéstrame el registro de las dos pruebas.

PASO 4 — Tarea programada (forma A)
Registra en el Programador de tareas una tarea llamada "Sincronizar entorno-ia" que corra el script todos los días a las 8:00 y a las 19:00, solo con mi sesión iniciada, que corra en cuanto se pueda si se perdió una hora (computadora dormida o apagada) y sin abrir ventanas. Lánzala una vez a mano para probarla y muéstrame el registro.

PASO 5 — Hooks de Claude Code (forma B)
En .claude/settings.local.json de esta computadora (ese archivo no se sube) agrega hooks que corran el script al abrir sesión (SessionStart) y al cerrarla (SessionEnd). Dime cómo cerrar y volver a abrir Claude Code para comprobar en el registro que funcionó.

PASO 6 — /sincronizar y CLAUDE.md
- Actualiza .claude/commands/sincronizar.md para que, antes de todo, lea AVISO-SINCRONIZACION.txt y el registro, me explique en sencillo qué pasó y lo resuelva conmigo.
- En CLAUDE.md agrega: al iniciar una sesión, si existe AVISO-SINCRONIZACION.txt, avisarme antes que nada.

PASO 7 — Cowork
Guíame para agregar esta línea a las instrucciones de cada proyecto de Cowork que use carpetas de entorno-ia:
"Lee el CLAUDE.md de la carpeta. Trabaja solo dentro de entorno-ia. No uses git ni sincronices: de eso se encarga la rutina automática."

PASO 8 — Subir y cerrar
Actualiza _sistema/BITACORA-MIGRACION.md con "Rutina automática (Windows) lista", sube los cambios con el commit "Rutina automática (Windows)" y dame un resumen corto: horarios, dónde ver el registro y qué hacer si aparece un aviso.
```

---

## En tu Mac

Copia todo el recuadro:

```
Quiero dejar automática la sincronización de mi entorno de IA en esta MAC. Mi carpeta entorno-ia es un repositorio privado de GitHub que comparto entre Windows y Mac (la migración ya está terminada). Quiero dos formas de sincronizar, con las mismas reglas en las dos computadoras:
A) Una tarea programada del sistema, todos los días a las 8:00 y a las 19:00.
B) Hooks de Claude Code al abrir y al cerrar sesión en entorno-ia.

CÓMO TRABAJAR CONMIGO
- Antes de cada comando o cambio, explícame en una línea y en lenguaje sencillo qué vas a hacer y para qué.
- Un paso a la vez; espera mi OK en los puntos de decisión.
- No muevas, borres ni renombres nada sin mostrarme antes qué vas a hacer.
- Nunca abras, copies ni muestres el contenido de una llave o contraseña.
- Si algo va a pedir la contraseña de mi Mac o un permiso en Ajustes del Sistema, avísame antes.

MODO DE TRABAJO (para cuidar el contexto)
- Tú (Opus) eres el orquestador: planeas, revisas, decides y hablas conmigo.
- Lanza subagentes en paralelo cuando ayude, y pide a cada uno solo un resumen corto, no archivos completos:
  · Modelo haiku (esfuerzo alto si se puede): revisar lo que ya existe, probar y leer registros.
  · Modelo sonnet, Sonnet 5.5 o el más reciente (esfuerzo alto si se puede): escribir el script y los documentos.
- Revisa lo que te entreguen antes de aplicarlo. Ningún subagente abre ni muestra una llave.

PASO 1 — Revisar
Trae lo último (git pull) y lee CLAUDE.md, _sistema/ y, si existe, _sistema/rutina/ (si ya se armó en la otra computadora, úsalo y solo configura esta). Confirma que git puede subir a GitHub sin pedirme contraseña; si no, déjalo configurado con gh auth setup-git. Dime el plan en 5 líneas.

PASO 2 — Reglas comunes
Si no existe, crea _sistema/rutina/REGLAS.md con estas reglas. Las dos computadoras las siguen igual:
1. Una sola sincronización a la vez (un candado dentro de la carpeta .git).
2. Si hay una mezcla o un conflicto pendiente, no hace nada y deja aviso.
3. Prepara los cambios respetando el .gitignore.
4. Revisa lo que se va a subir buscando llaves con patrones precisos (pat-na1-, pat-eu1-, sk-ant-, sk-proj-, ghp_, github_pat_, AGE-SECRET-KEY-, -----BEGIN). Si encuentra algo, saca esos cambios de la subida, no sube nada y deja aviso.
5. Si hay cambios, hace un commit "Sincronización automática · <Windows o Mac> · <fecha y hora>".
6. Baja lo nuevo y lo junta (git pull --rebase). Si hay conflicto, cancela la mezcla (git rebase --abort) sin perder nada y deja aviso.
7. Sube (git push). Si falla (por ejemplo, sin internet), deja aviso.
8. Anota cada corrida en _sistema/rutina/registro.log (se queda en esta computadora; no se sube).
9. El aviso va en AVISO-SINCRONIZACION.txt, en la raíz de entorno-ia (agrégalo al bloque "nunca" del .gitignore) y, si es sencillo, también como notificación en pantalla. Cuando una corrida sale bien, quita el aviso anterior.
10. Nunca usa opciones a la fuerza (--force, reset --hard) y nunca abre una llave.

PASO 3 — Script
Crea (o revisa, si ya existe) _sistema/rutina/sincronizar-auto.sh siguiendo REGLAS.md. Como lo va a correr el sistema y no yo, el script debe encontrar git y gh por su cuenta (definir su PATH). Pruébalo a mano:
- Una corrida normal.
- Una prueba de seguridad: un archivo falso que contenga el texto AGE-SECRET-KEY-PRUEBA. Debe bloquear la subida y dejar aviso. Después borra el archivo falso y confirma que no se subió nada.
Muéstrame el registro de las dos pruebas.

PASO 4 — Tarea programada (forma A)
Crea un agente de launchd en ~/Library/LaunchAgents que corra el script todos los días a las 8:00 y a las 19:00 (si la Mac estaba dormida, corre al despertar). Si entorno-ia está dentro de Documentos o Escritorio, la Mac puede bloquearle el acceso a la rutina: revísalo y dime qué conviene. Lánzala una vez a mano para probarla y muéstrame el registro.

PASO 5 — Hooks de Claude Code (forma B)
En .claude/settings.local.json de esta computadora (ese archivo no se sube) agrega hooks que corran el script al abrir sesión (SessionStart) y al cerrarla (SessionEnd). Dime cómo cerrar y volver a abrir Claude Code para comprobar en el registro que funcionó.

PASO 6 — /sincronizar y CLAUDE.md
Si todavía no está hecho desde la otra computadora:
- Actualiza .claude/commands/sincronizar.md para que, antes de todo, lea AVISO-SINCRONIZACION.txt y el registro, me explique en sencillo qué pasó y lo resuelva conmigo.
- En CLAUDE.md agrega: al iniciar una sesión, si existe AVISO-SINCRONIZACION.txt, avisarme antes que nada.

PASO 7 — Cowork
Si todavía no está hecho, guíame para agregar esta línea a las instrucciones de cada proyecto de Cowork que use carpetas de entorno-ia:
"Lee el CLAUDE.md de la carpeta. Trabaja solo dentro de entorno-ia. No uses git ni sincronices: de eso se encarga la rutina automática."

PASO 8 — Subir y cerrar
Actualiza _sistema/BITACORA-MIGRACION.md con "Rutina automática (Mac) lista", sube los cambios con el commit "Rutina automática (Mac)" y dame un resumen corto: horarios, dónde ver el registro y qué hacer si aparece un aviso.
```

---

## Tu día a día con la rutina

- **Trabajas normal**, en Cowork o en Claude Code, siempre dentro de `entorno-ia`.
- **A las 8:00 y a las 19:00** se sincroniza sola, en la computadora que esté encendida.
- **Si cambias de computadora a media jornada**, antes de levantarte escribes `/sincronizar` en Claude Code (o lo cierras, que también sincroniza). Así la otra computadora encuentra lo último.
- **Si ves el archivo `AVISO-SINCRONIZACION.txt`**, abres Claude Code en `entorno-ia` y escribes `/sincronizar`: te explica qué pasó y lo resuelven juntos.
