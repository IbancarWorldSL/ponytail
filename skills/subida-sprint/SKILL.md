---
name: subida-sprint
description: >
  Subida de release de Ibancar: recorre los repos de la lista, comprueba si
  release-(WIP) tiene cambios frente a master y, en los que los tenga, abre la
  PR release-(WIP) -> master y la avisa en el canal #qa de Slack. Úsala para
  /subida-sprint, "sube la release", "PRs de release a master".
---

Prepara la subida de release-(WIP) a master en todos los repos de la lista y
pásala a QA. Responde en español. Las PR y el mensaje de Slack los ve todo el
equipo: enseña el plan y pide confirmación antes de crear nada.

## Repos

Edita esta lista para añadir o quitar repos (`owner/repo`):

- IbancarWorldSL/IbancarWeb (web ES)
- IbancarWorldSL/IbancarWeb_MX (web MX)
- IbancarWorldSL/Clientes2 (clientes ES)
- IbancarWorldSL/clientes_MX (clientes MX)
- IbancarWorldSL/IbancarCRM
- IbancarWorldSL/API-Ibancar
- IbancarWorldSL/Carfinz
- IbancarWorldSL/carfinz_mx

Si la sesión no tiene acceso a un repo, pide acceso con la herramienta de
añadir repos (si existe) antes de darlo por omitido.

## 1. Revisa cada repo

Para cada repo de la lista:

- Si el repo no existe, no tienes acceso o no tiene rama `release-(WIP)`
  (`gh api "repos/{repo}/branches/release-(WIP)"` da 404/403), anótalo como
  "omitido" con el motivo y sigue.
- Rama destino: `master`; si no existe, `main`. Si no hay ninguna, omítelo.
- Cambios: `gh api "repos/{repo}/compare/{destino}...release-(WIP)" --jq '.files | length'`.
  Usa el número de ficheros, no `ahead_by`: los merges de releases
  anteriores dejan commits "por delante" aunque no haya diferencias de código.
  Si es 0, anótalo como "sin cambios".
- PR ya abierta:
  `gh api "repos/{repo}/pulls?base={destino}&head={owner}:release-(WIP)&state=open"`.
  Si hay una, anota su enlace y no crees otra.

## 2. Enseña el plan y confirma

Muestra una tabla: repo, ficheros cambiados, commits (`ahead_by`), acción
(crear PR / ya abierta / sin cambios / omitido y motivo). Pregunta si se
crean las PR y se avisa en #qa. Sin confirmación, para.

## 3. Crea las PR

Para cada repo con acción "crear PR":

- Título, como las releases anteriores: `release-(WIP) Sprint DD/MM/YYYY` con
  la fecha de hoy.
- Cuerpo: lista de los commits del compare (`.commits[].commit.message`,
  primera línea), y las claves TI-XXXX que aparezcan, enlazadas a
  `https://ibancar.atlassian.net/browse/TI-XXXX`. Si el repo tiene plantilla
  de PR (`.github/pull_request_template.md`), rellénala con eso.
- Crea la PR lista para revisión (no draft: es la subida a producción, no una
  feature):
  `gh api "repos/{repo}/pulls" -f title=... -f "head=release-(WIP)" -f base={destino} -f body=...`
- Si falla, anota el error y sigue con el resto.

## 4. Avisa a QA

- Busca el canal `#qa` con `slack_search_channels`; si su descripción dice
  que este aviso va en otro sitio, para y díselo al usuario.
- Envía un único mensaje con `slack_send_message` al canal:
  "Release-(WIP) lista para QA (DD/MM/YYYY)" y una línea por PR (creada o ya
  abierta): repo, enlace y número de ficheros cambiados.
- Si no hay ninguna PR, no envíes nada.

## 5. Termina

Da la tabla final con los enlaces de las PR y el del mensaje de Slack. En una
línea, lo que no has comprobado (por ejemplo, que el CI de cada PR pase o
que haya conflictos con master).
