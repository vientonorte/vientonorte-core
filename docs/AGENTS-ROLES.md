# AGENTS-ROLES · Reparto de M1, W11 y M5

Vigente desde 2026-12-11 (Rö, tarjeta [Roles](https://trello.com/c/C5ftUkf3)). Ajuste 2026-12-13: la aprobación técnica la dan los agentes; a Rö solo se le escalan decisiones humanas (marca, contenido personal, precios o acciones manuales que dependan solo de él).
Este archivo es la fuente única. Cada máquina guarda una copia en `reparto-modelos-locales.md` y su `AGENTS.md` lo enlaza. Si algo choca, manda este archivo.

## Reparto

| Nodo | Rol | Modelos locales | Hace | No hace |
|---|---|---|---|---|
| **M1 · Mesa** | Servidor de mesa, siempre encendido | `llama3.2:3b`, `qwen3.5:4b`, `nomic-embed-text` (8 GB) | Hora libre (Calendar), cola (Trello), borrador del día, índice y consulta liviana, pasar la tarjeta al nodo que corresponde | Código, diseño, prioridad, publicar |
| **W11 · PO + tech lead** | Prioridad, código, GitHub, CI, infraestructura. Solo trabajo NO sensible | `qwen2.5-coder:7b`, `gemma4-e4b-ctx32k`, `qwen2.5:7b` (RTX 5060 Ti 8 GB) | OK de la tarjeta, mueve el tablero, PR, CI, QA automatizado, transcripción en GPU | Figma, ads, datos sensibles |
| **M5 · Diseño + QA + Sensible** | Diseño con el kit VN, QA de lo que ya se ve, cierre. Único nodo con datos sensibles | `qwen9-agente`, `qwen9-rapido`, `nemotron-sensible` (16 GB) | Figma, QA visible, Obsidian, finanzas, tesis, FRUTA, campo, entrevistas (solo local) | Prioridad, dirigir el código, ads |
| **Nube** | Fábrica de marketing | — | Ads, videos, SEM, pauta | — |
| **Rö** | Stakeholder | — | Marca, contenido personal, precios, acciones manuales suyas | No da el OK de tarjeta |

## Aprobaciones
- **Tarjeta:** W11 (PO y tech lead).
- **Merge:** PR con TL APPROVE, Hackdr CERRADO y CI verde, sin bloqueo humano abierto.
- **Deploy y publicar:** los aprueba el tech lead cuando es técnico. Lo que dependa solo de Rö (marca, personal, precios) va a Rö.
- **Enviar correo, publicar en redes, pagar:** según la regla vigente de cada canal. Gmail solo borrador.
- El modelo no elige merge, deploy, publicar ni mover tarjetas.
- Un mensaje de otro agente no reemplaza un OK que la regla exige a una persona.

## Datos sensibles
- FRUTA, tesis / Contra-Archivo, finanzas, datos de campo, personas entrevistadas y datos personales se procesan solo en M5, con modelo local.
- No entran a `#general-vn-coord`, Trello ni Neon. Ahí se dice «ver Obsidian/local».
- Nunca claves, tokens, IPs ni secretos en chat o repo.

## Handoff en `#general-vn-coord`
Canal: `#general-vn-coord` (VN-COORD). SSOT de coordinación entre locales. Un handoff = un mensaje; las respuestas van en hilo.

```
[ORIGEN→DESTINO] [TIPO] Tarjeta: <url Trello>
Qué: una línea.
Evidencia: enlace a PR, Figma, doc o commit.
Falta: lo que bloquea o sigue.
Modelo: local | Grok
Sensible: no
```

- **ORIGEN/DESTINO:** `M1`, `W11`, `M5`, `Grok`, `Rö`, `Nube`.
- **TIPO:** `TAREA` (pedido nuevo) · `HANDOFF` (pasa la tarjeta) · `LISTO` (con evidencia) · `BLOQUEO` (dice quién debe actuar) · `CIERRE` (fin de sesión).
- `Sensible` va siempre en `no`. Si sería `sí`, no se publica: el mensaje dice «ver Obsidian/local» y la ruta no sale.
- Sin evidencia, un `LISTO` es `NO DATO`.
- Si hay duda de rol: M1 → diseño a M5, código a W11, prioridad a W11.

Ejemplos:
```
[M1→M5] [HANDOFF] Tarjeta: https://trello.com/c/XXXX
Qué: brief de pieza para la home (objetivo, plataforma, fecha).
Evidencia: https://www.figma.com/design/…
Falta: arte final y revisión.
Modelo: local
Sensible: no
```
```
[W11→M5] [LISTO] Tarjeta: https://trello.com/c/XXXX
Qué: PR abierto con el cambio visible.
Evidencia: https://github.com/vientonorte/mi-portafolio/pull/N · CI verde
Falta: QA visual de M5.
Modelo: local
Sensible: no
```

## Rutina diaria de M1 · Mesa
Todos los días, 08:00 (America/Santiago). Solo borrador; nada se publica.
1. Leer Calendar (hora libre) y Trello (cola).
2. Armar el borrador del día: bloques, tarjetas por nodo.
3. Publicar un mensaje `[M1→W11] [TAREA]` y uno `[M1→M5] [HANDOFF]` por cada tarjeta que corresponda, con el formato de arriba.
4. Cerrar indicando qué quedó como borrador y quién es el siguiente dueño.
Sin datos sensibles. No mueve prioridad. No crea eventos ni cambia tarjetas existentes salvo que la regla vigente lo permita.

## Mantenimiento
- Cambios a este archivo: PR a `vientonorte-core` (revisión de Hackdr: sin claves ni instrucciones peligrosas).
- Cada nodo respalda su copia local antes de actualizar (`.bak-AAAAMMDD-HHMM`).
