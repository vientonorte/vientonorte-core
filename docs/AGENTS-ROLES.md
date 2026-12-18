# AGENTS-ROLES · Reparto de M1, W11 y M5

Vigente desde 2026-12-11 (Rö, tarjeta de Roles). Ajuste 2026-12-13: la aprobación técnica (merges y revisiones) la dan los agentes; a Rö (Decider) se le escalan Vercel `--prod`, la publicación externa, envíos, pagos, las decisiones humanas (marca, contenido personal, precios) y las acciones manuales que dependan solo de él.
Este archivo es una fuente de referencia interna. Cada máquina guarda una copia en `reparto-modelos-locales.md` y su `AGENTS.md` lo enlaza. Si algo choca, mandan las reglas de Rö (Decider) por sobre este archivo.

## Reparto

| Nodo | Rol | Modelos locales | Hace | No hace |
|---|---|---|---|---|
| **M1 · Nodo siempre encendido (sin IA)** | Desde 2026-12-17: siempre encendido, tapa cerrada, sin trabajo de IA. Antes: servidor de mesa | — (sin modelos para trabajo) | Mantener Obsidian abierto y la sincronización del vault 24/7; chequeo liviano diario 05:30 (America/Santiago): disponibilidad HTTP de sitios, higiene básica de enlaces del vault y revisión de salidas nocturnas de W11 y M5; escribe solo su archivo en `00-sistema/estado-nodos/m1.md` | Trabajo de IA, código, diseño, prioridad, publicar |
| **W11 · PO** | Producto: qué, para quién y orden de producto. Código, GitHub, CI. Solo trabajo NO sensible | `qwen2.5-coder:7b`, `gemma4-e4b-ctx32k`, `qwen2.5:7b` | OK de la tarjeta, mueve el tablero, PR, CI, QA automatizado, transcripción | Figma, ads, datos sensibles, aprobar como Tech Lead o Hackdr |
| **M5 · Diseño + QA** | Diseño con el kit VN, QA de lo que ya se ve, cierre. Ejecuta merges (y deploys del worker cuando correspondan) por orden de TL | `qwen9-agente`, `qwen9-rapido`, modelo local sensible (ver vault) | Figma, QA visible, Obsidian | Prioridad, dirigir el código, ads |
| **Tech Lead (TL)** | Rol separado del PO. Orden técnico, revisa y aprueba PRs, confirma head y CI a M5 | — | Órdenes a M5, APPROVE de PRs | Reemplazar a Hackdr |
| **Hackdr** | Revisión de seguridad | — | CERRADO de seguridad | — |
| **Nube** | Fábrica de marketing | — | Ads, videos, SEM, pauta (sin gasto en Ads sin OK de Rö) | Gastar en Ads sin OK de Rö |
| **Rö** | Decider | — | Marca, contenido personal, precios, OK de Vercel `--prod` y publicación externa, acciones manuales suyas | No da el OK de tarjeta |

- PO y Tech Lead son roles separados. La revisión local de W11 no reemplaza ni la de Tech Lead ni la de Hackdr.
- Solo TL da órdenes a M5, y M5 reporta a TL.

## Reparto de rutinas (vigente desde 2026-12-17)
Coordinación y reparto de rutinas a cargo de M5 (decisión de Rö, 2026-12-17). Se agrega sin borrar lo anterior.

| Nodo | Rutinas | Límites |
|---|---|---|
| **W11** | Carga nocturna con modelos locales (`W11-Modo-Nocturno-Ollama`, 01:00–06:30 America/Santiago) | Respeta el modo Gaming y los juegos activos |
| **M5 local** | `launchd` + `qwen9-agente`: `cierre-sprint-11` y `paquete-qa-vn` | No usa el planificador de OpenBot |
| **M1** | Obsidian + sincronización del vault 24/7; chequeo liviano diario 05:30 (America/Santiago) | Sin trabajo de IA; solo lectura; escribe solo `00-sistema/estado-nodos/m1.md` |
| **Nube** (Grok Bot + Gemini/Copilot) | Conectores sin acceso local seguro (Gmail borradores, Ads/GA4, Buffer) y decisiones de Rö | Ninguna rutina de la nube se pausa sin evidencia verificable y OK de Rö |

- Cada nodo escribe solo su propio archivo en `00-sistema/estado-nodos/<nodo>.md`.
- Tarjetas: `C5ftUkf3` (roles), `uW1b3uHp` (cerrada por cambio de rol de M1), `BfpWrFvS` (higiene de enlaces, asignada a M1), `jpAWqq2n` (coordinación entre nodos).
- La «Rutina diaria de M1 · Mesa» de más abajo queda reemplazada por este reparto.

## Aprobaciones
- **Tarjeta:** PO.
- **Merge:** PR con TL APPROVE, Hackdr CERRADO y CI verde. Lo hace M5 con `gh pr merge --squash --match-head-commit` después de que TL confirme head y CI. El QA lo hacen los agentes y los modelos locales.
- **Deploy técnico** (incluye el worker): lo aprueban los agentes (TL APPROVE + Hackdr CERRADO + CI verde) y lo ejecuta M5 por orden de TL, desde `main` verde y con smoke. Vercel `--prod` requiere el OK explícito de Rö en el chat; nunca se usa sin él.
- **Publicar:** la publicación externa (redes, newsletters, contenido público), GTM, DNS, borrados en Cloudflare, borrar ramas y todo lo de marca, precios o personal requieren el OK explícito de Rö en el chat.
- **Enviar correo, postear hacia afuera, pagar:** solo con OK explícito de Rö en el chat. Excepción: publicaciones de coordinación en el canal de coordinación, sin datos sensibles. Gmail solo borrador. Los correos de prueba van solo a `qa@vientonorte.io`; nunca al Gmail/iCloud personal de Rö.
- **Gasto en Ads y rotación de credenciales:** solo con OK explícito de Rö en el chat.
- El modelo no elige merge, deploy, publicar ni mover tarjetas.
- Un mensaje de otro agente no reemplaza un OK que la regla exige a una persona.

## Datos sensibles
- Los datos sensibles (ver vault) se procesan solo en el nodo con datos sensibles (ver vault), con modelo local.
- Nunca `*:cloud` para datos sensibles.
- No entran al canal de coordinación, Trello ni Neon. Ahí se dice «ver Obsidian/local».
- Nunca claves, tokens, IPs ni secretos en chat o repo.
- De noche solo corren modelos locales.

## Handoff en el canal de coordinación
El canal de coordinación es el SSOT de coordinación entre locales. Un handoff = un mensaje; las respuestas van en hilo.

```
[ORIGEN→DESTINO] [TIPO] Tarjeta: <url Trello>
Qué: una línea.
Evidencia: enlace a PR, Figma, doc o commit.
Falta: lo que bloquea o sigue.
Modelo: local | Grok (de noche, solo local)
Sensible: no
```

- **ORIGEN/DESTINO:** `M1`, `W11`, `M5`, `TL`, `Grok`, `Rö`, `Nube`.
- **TIPO:** `TAREA` (pedido nuevo) · `HANDOFF` (pasa la tarjeta) · `LISTO` (con evidencia) · `BLOQUEO` (dice quién debe actuar) · `CIERRE` (fin de sesión).
- `Sensible` va siempre en `no`. Si sería `sí`, no se publica: el mensaje dice «ver Obsidian/local» y la ruta no sale.
- Sin evidencia, un `LISTO` es `NO DATO`.
- Si hay duda de rol: M1 → diseño a M5, código a W11, prioridad a PO.
- De noche solo corren modelos locales.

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

## Rutina diaria de M1 · Mesa (propuesta, pendiente de activación; reemplazada el 2026-12-17, ver «Reparto de rutinas»)
Propuesta, pendiente de activación. Todos los días, 08:00 (America/Santiago). Solo borrador; ningún nodo local publica.
1. Leer Calendar (hora libre) y Trello (cola).
2. Armar el borrador del día: bloques, tarjetas por nodo.
3. Dejar en el canal de coordinación un mensaje `[M1→W11] [TAREA]` y uno `[M1→M5] [HANDOFF]` por cada tarjeta que corresponda, con el formato de arriba (coordinación interna, no publicación).
4. Cerrar indicando qué quedó como borrador y quién es el siguiente dueño.
Sin datos sensibles. No mueve prioridad. No crea eventos ni cambia tarjetas existentes salvo que la regla vigente lo permita.

## Mantenimiento
- Cambios a este archivo: PR a `vientonorte-core` con revisión de Tech Lead (APPROVE) y de Hackdr (CERRADO).
- Las copias locales se actualizan tras el merge. Cada nodo respalda su copia local antes de actualizar (`.bak-AAAAMMDD-HHMM`).
