---
name: deskflow-m5-w11
description: Usar cuando Deskflow (teclado/mouse compartido) entre la torre W11 y los Mac (M5, M1) se desconfigura o no conecta.
---
# Deskflow W11 ↔ M5 ↔ M1

- Teclado y mouse: **W11 = servidor**, **M5 y M1 = clientes**. Nunca al revés. La M5 no es el servidor.
- Nombres fijos: servidor `W11`, clientes `M5` y `M1` (no uses el `.local` del Mac). En el servidor, las pantallas de los Mac se llaman exactamente `M5` y `M1`.
- Puerto 24800. TLS activado en ambos lados (o en ninguno).
- Causa típica de "se desconfigura": la IP de la torre cambia (DHCP). Fijarla con reserva en el router y poner esa IPv4 Ethernet en `remoteHost` de cada Mac. La torre puede tener Ethernet y Wi‑Fi; usar Ethernet.
- Config de cada Mac: `~/Library/Deskflow/Deskflow.conf` (cliente, `computerName=M5` o `M1`, `startCoreWithGui=true`). Log: `~/Library/Logs/Deskflow.log`.
- Diagnóstico Mac: `grep -i warn ~/Library/Logs/Deskflow.log | tail`; `nc -z -G 2 <IP_ETHERNET_TORRE> 24800`. "Host is down" = IP vieja o servidor apagado.
- Permisos Mac: Accesibilidad + Monitoreo de entrada para Deskflow. Deskflow en Ítems de inicio.
- W11: modo servidor, iniciar con Windows, regla de firewall (si la red está marcada Pública) para Deskflow.
- Respaldar el .conf antes de editar y con Deskflow cerrado.

## Notas operativas (2026-11-09, vigentes en dirección; IPs concretas viven en el vault / agentes-locales, no aquí)

- En Deskflow 1.27 las pantallas van en `Deskflow.conf` de la torre, no en `deskflow-server.conf` (la sección `screens` de ese archivo se ignora → "unknown computer name"). `deskflow-server.conf` solo lleva `links`.
- La GUI reescribe el `.conf` con lo que tenga en memoria. Editar solo con la app cerrada. No fiarse de `coreMode` en el archivo; el modo se elige en la GUI y se verifica con el log del Mac ("connecting to"=cliente) y en la torre con un listen en el puerto 24800.
- Tras reabrir la GUI en la torre, el core no siempre arranca solo: hay que presionar Start.
- Torre portable: `C:\Users\Usuario\AppData\Local\Deskflow-portable\` (settings + scripts). Si la GUI no arranca el core: `deskflow-core.exe server --new-instance -s <ruta>\settings\Deskflow.conf`.
- Actualizado 3-dic-2026 (MM-35): se añade el M1 como cliente. Las IPv4 de LAN no se publican en este repo (vientonorte-core es público).
