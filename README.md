<div align="center">

# 🐧 Arch Linux Lab

**Laboratorio personal de ciberseguridad construido desde cero, documentando cada acierto y cada error.**

![Arch Linux](https://img.shields.io/badge/Arch_Linux-1793D1?style=for-the-badge&logo=arch-linux&logoColor=white)
![Podman](https://img.shields.io/badge/Podman-892CA0?style=for-the-badge&logo=podman&logoColor=white)
![WireGuard](https://img.shields.io/badge/WireGuard-88171A?style=for-the-badge&logo=wireguard&logoColor=white)
![Estado](https://img.shields.io/badge/Fase_0-completada-success?style=for-the-badge)

</div>

---

## 🎯 ¿De qué va esto?

Soy estudiante de Ingeniería en Sistemas Computacionales y quiero dedicarme a la ciberseguridad, con la mira puesta en **Blue Team / SOC**. En lugar de seguir un roadmap en abstracto, armé un laboratorio real sobre Arch Linux y lo uso como infraestructura para cada bloque del plan de estudios.

La regla del proyecto: **nada de atajos**. Sin distros preconfiguradas, sin copiar y pegar sin entender. Se investiga en la Arch Wiki, se rompe, se arregla y se documenta.

## 🗺️ Roadmap

### Fase 0 — Construir la base ✅

| Módulo | Tema | Qué se logró |
|:--:|---|---|
| 01 | Instalación | Arch con GPT, btrfs y systemd-boot en SSD externo |
| 02 | Configuración base | Locales, zona horaria, usuarios y servicios |
| 03 | Drivers y escritorio | NVIDIA híbrida (`nvidia-open`, early KMS, `prime-run`) + KDE Plasma |
| 04 | Terminal y dotfiles | Bash personalizado, dotfiles versionados, AUR con `yay` |
| 05 | Redes y firewall | SSH endurecido, `nftables` con política *drop*, `fail2ban` |
| 06 | Contenedores | Podman rootless y sin daemon |
| 07 | Bases de datos | PostgreSQL y MariaDB en contenedores con persistencia |
| 08 | Virtualización | QEMU/KVM + libvirt + virt-manager |

### 🏁 Proyecto final de la Fase 0: VPN + ofuscación en un VPS

Un servidor en Oracle Cloud (ARM) con túnel **WireGuard**, comparado contra capas de ofuscación para ver, con capturas de tráfico, qué ve realmente un observador externo.

- [x] Hardening del VPS (SSH por llaves, firewall en todas las capas, fail2ban)
- [x] Servidor y cliente WireGuard con túnel completo
- [x] Auditoría de tráfico con `tcpdump` y `tshark` (línea base vs. WireGuard)
- [x] Shadowsocks y Xray (VLESS + REALITY) y comparación de capturas
- [ ] Pruebas de fugas, cliente móvil y reporte final

### Próximas fases

- **Fase 1** · Fundamentos de seguridad y mini-red de práctica (VMs atacante / víctima / firewall)
- **Fase 2** · Tour de especialidades: ofensivo, defensivo y cloud
- **Fase 3** · Especialización y certificación (BTL1 / GCIH)

## 📓 Diario del laboratorio

Todo lo que pasó, incluyendo lo que salió mal, está en [`diario/`](diario/):

| Archivo | Contenido |
|---|---|
| [`dia1_instalacion_arch.txt`](diario/dia1_instalacion_arch.txt) | Instalación de Arch |
| [`dia2_drivers_kde_bash.txt`](diario/dia2_drivers_kde_bash.txt) | Drivers, KDE y Bash |
| [`dia3_scripting_aur.txt`](diario/dia3_scripting_aur.txt) | Scripting y AUR |
| [`diario_errores_2026-08-30.md`](diario/diario_errores_2026-08-30.md) | Errores: SSH y firewall |
| [`diario_errores_2026-09-01.md`](diario/diario_errores_2026-09-01.md) | Errores: red y servicios |
| [`diario_errores_modulos_06_07_08.md`](diario/diario_errores_modulos_06_07_08.md) | Podman, bases de datos y QEMU/KVM |
| [`diario_2026-09-20_vps-vpn.md`](diario/diario_2026-09-20_vps-vpn.md) | VPS: preparación y hardening |
| [`diario_2026-09-23_wireguard.md`](diario/diario_2026-09-23_wireguard.md) | WireGuard de punta a punta |
| [`lab_arch_vpn_ofuscacion.txt`](diario/lab_arch_vpn_ofuscacion.txt) | Plan del laboratorio VPN + ofuscación |

## 🧠 Principios

- **Mínimo privilegio:** Podman rootless antes que Docker, tokens con el alcance justo, `nftables` en *default drop*.
- **Llaves, no contraseñas:** SSH solo con ed25519.
- **Documentar los errores:** el diario de errores es parte del entregable, no un extra.
- **Entender antes de copiar:** cada comando se investiga antes de ejecutarse.

## 🛠️ Stack

`Arch Linux` · `Bash` · `KDE Plasma` · `systemd-boot` · `nftables` · `fail2ban` · `OpenSSH` · `Podman` · `PostgreSQL` · `MariaDB` · `QEMU/KVM` · `libvirt` · `WireGuard` · `Xray` · `tcpdump` · `tshark` · `Git`

## 📌 Notas

- Las IPs, puertos y llaves reales no se publican; los diarios usan valores genéricos.
- Es un laboratorio de aprendizaje: las configuraciones están pensadas para entender, no como receta de producción.

---

<div align="center">

*Hecho con terminal, café y muchos `journalctl`.*

</div>

