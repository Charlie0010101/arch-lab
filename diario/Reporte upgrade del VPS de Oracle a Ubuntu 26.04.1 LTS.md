# Reporte: upgrade del VPS de Oracle a Ubuntu 26.04.1 LTS

Dec 5, 2026 · @Charly

## Resumen

El VPS `arch-lab-vps` de Oracle Cloud pasó de Ubuntu 24.04 LTS a **Ubuntu 26.04.1 LTS** el 5 de diciembre de 2026 con `do-release-upgrade`, sin perder acceso SSH ni servicios. Todo el proceso, del backup a la verificación final, tomó unos 45 minutos (12:35–13:18, hora de Mérida).

Al terminar, el sistema quedó en estado `running`, sin unidades fallidas ni paquetes rotos, y con SSH, nftables, fail2ban, netdata, Xray y WireGuard funcionando. Hay un respaldo completo del boot volume tomado antes del upgrade, que se conserva hasta la revisión del 23 de diciembre.

## Entorno

| Elemento | Detalle |
| --- | --- |
| Proveedor | Oracle Cloud Infrastructure, cuenta Free Tier (Always Free) |
| Región | Mexico Central (Querétaro) |
| Instancia | Ampere A1 (arm64), 2 OCPU, 12 GB RAM, IP pública `<IP_VPS>` |
| Boot volume | `arch-lab-vps`, 100 GB (13 GB usados en el backup) |
| Sistema antes | Ubuntu 24.04 LTS, kernel HWE `7.0.0-1020-oracle` |
| Sistema después | Ubuntu 26.04.1 LTS (Resolute Raccoon), mismo kernel |
| Servicios críticos | OpenSSH (activado por socket), nftables con `policy drop`, fail2ban, netdata, Xray (VLESS + REALITY) y WireGuard `wg0` encapsulado en Xray |
| Acceso durante el upgrade | SSH con llave dentro de una sesión `tmux` llamada `upgrade` |

## Procedimiento

El upgrade se hizo en seis pasos, con un punto de restauración antes de cualquier cambio de versión.

1. **Backup del boot volume.** Con la instancia detenida, desde OCI: Boot volume `arch-lab-vps` → Backups → Create boot volume backup. Nombre `arch-lab-vps-pre-26.04`, tipo Full, sin periodo de retención, sin bloqueo de borrado ni hold indefinido. Estado final: Available.
2. **Preparación en 24.04.** Se encendió la instancia y, dentro de `tmux`, se corrió `apt update && apt full-upgrade`. Se instaló el kernel `7.0.0-1020` y se reinició para arrancar con él.
3. **Comprobación de la ruta.** `do-release-upgrade -c` ofreció `26.04.1 LTS`. Las actualizaciones de 24.04 a 26.04 están habilitadas desde el 29 de septiembre de 2026.
4. **Upgrade.** `sudo do-release-upgrade` dentro de `tmux`. Respuestas en cada pregunta:
   - Paquetes "foreign" (`linux-oracle*`, `containernetworking-plugins`): continuar.
   - Resumen de cambios (4 a eliminar, 94 nuevos, 673 a actualizar): se revisó con `d` y se continuó. Los 4 eliminados eran `keyboxd`, `libxmlsec1t64`, `libxmlsec1t64-openssl` y `packagekit-tools`.
   - `/etc/ssh/sshd_config` modificado localmente: se conservó la versión local.
   - Eliminar 57 paquetes obsoletos: **no**, para limpiar a mano después.
   - Reinicio al final: no, para validar antes.
5. **Validación antes de reiniciar.** `sshd -t` (tras crear `/run/sshd`), `nft -c -f /etc/nftables.conf`, `lsb_release -ds` y `systemctl is-enabled ssh.socket ssh.service`. Todo salió limpio y se reinició.
6. **Limpieza tras el reinicio.** Se purgaron los kernels `6.17.0-1020`, se reactivó el repo de netdata para `resolute`, se corrió `apt autoremove --purge` (44 paquetes, 447 MB) y se quitaron `libpython3.12-*` y `libllvm19`.

## Incidencias y resolución

Ninguna incidencia bloqueó el upgrade; seis requirieron una decisión o un ajuste.

| Incidencia | Causa | Resolución |
| --- | --- | --- |
| Paquetes `linux-oracle*` marcados como "unknown origin" | El kernel HWE de 24.04 (`7.0.0-1020.24~24.04.1`) es más nuevo que el de 26.04 (`7.0.0-1017.21`) y esa versión no existe en `resolute` | Se continuó. Se conserva el kernel 1020; apt pasará solo al de 26.04 cuando `resolute-updates` publique 1020 o mayor |
| 57 paquetes ofrecidos como obsoletos | Incluían el kernel en uso, el metapaquete `linux-oracle`, netdata y el agente de Oracle | Se rechazó la limpieza automática y se hizo a mano, revisando `apt list '~o'` |
| `sshd -t`: "Missing privilege separation directory: /run/sshd" | Con `ssh.socket`, `/run/sshd` solo existe mientras corre `ssh.service`, y el upgrade lo detuvo | `mkdir -p /run/sshd`; `sshd -t` salió limpio |
| Avisos de sudo en `/etc/sudoers.d/100-oracle-cloud-agent-users` | 26.04 usa `sudo-rs`, que no acepta comodines dentro de los argumentos | Se dejó así: solo afecta al Oracle Cloud Agent al reiniciar `multipathd` y `unified-monitoring-agent`. Alternativa si falla: `update-alternatives --set sudo /usr/bin/sudo.ws` |
| Netdata marcado como obsoleto | El upgrade desactivó su repo externo (`Suites: noble/`, `Enabled: no`) | Se cambió a `resolute/` y `Enabled: yes` en `netdata.sources`; netdata 2.13.0 se reinstaló desde el repo de 26.04 |
| `linux-tools-7.0.0-1020` eliminado al quitar `libpython3.12` | Las herramientas del kernel 1020 dependen de python 3.12 | Se aceptó: el kernel y `netdata-plugin-perf` no dependen de ellas |

## Verificación final

Las 11 comprobaciones del 5 de diciembre a las 13:17 pasaron.

| Comprobación | Comando | Resultado |
| --- | --- | --- |
| Versión del sistema | `lsb_release -ds` | Ubuntu 26.04.1 LTS |
| Kernel en uso | `uname -r` | `7.0.0-1020-oracle` |
| Estado general | `systemctl is-system-running` / `--failed` | `running`, 0 unidades fallidas |
| Integridad de paquetes | `dpkg --audit`, `apt-get check` | Sin errores |
| Actualizaciones pendientes | `apt list --upgradable` | Ninguna |
| Obsoletos restantes | `apt list '~o'` | Solo kernel 1020 y `unified-monitoring-agent` (se conservan) |
| Repos desactivados | `grep "Enabled: no"` en `sources.list.d` | Ninguno |
| SSH | `sshd -t`, `systemctl is-active ssh.socket` | Config válida, `active` |
| Firewall | `nft list ruleset` | 4 cadenas con `policy drop` |
| Servicios | `systemctl is-active fail2ban netdata xray wg-quick@wg0` | Todos `active` |
| Túnel VPN | `wg show` | Peer por `127.0.0.1` (vía Xray) con handshake y tráfico tras el reinicio |

`sudo --version` reporta `sudo-rs 0.2.13`.

## Pendientes

Revisión programada para el Dec 23, 2026.

- [ ] Repetir la verificación final y revisar `journalctl -u netdata` por los `SPAWN SERVER ... exit code 1`.
- [ ] Revisar `apt policy linux-oracle` para ver si ya pasó al kernel de `resolute`.
- [ ] Si todo está bien, borrar en OCI el backup `arch-lab-vps-pre-26.04` (libera 1 de los 5 respaldos Always Free).

## Lecciones

- Antes de un upgrade mayor en la nube, un backup Full del boot volume cuesta minutos y es la única forma real de volver atrás.
- "Obsoleto" para `do-release-upgrade` significa "no está en los repos nuevos", no "no se usa": puede incluir el kernel en uso y software de repos externos.
- Los repos de terceros quedan desactivados tras el upgrade; hay que cambiar su suite (`noble` → `resolute`) y reactivarlos.
- Validar `sshd -t` y `nft -c` antes de reiniciar evita quedarse fuera del servidor.
- `wg-quick@` es *oneshot*: aparece como `exited`, no `running`, así que se revisa con `systemctl is-active` y `wg show`.
- `sudo-rs` es más estricto con `sudoers`: reglas con comodines en los argumentos se ignoran.
