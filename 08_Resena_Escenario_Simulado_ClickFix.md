# 🧪 Análisis de Incidente Simulado: ClickFix → Movimiento Lateral → Ransomware

Reseña técnica del vídeo «Así se ve un ciberataque por dentro» (@morenazogutierrez). Escenario de 12 equipos, 1 servidor y respuesta de un analista de guardia.

## 🕒 Línea Temporal (Timeline)
| Hora | Evento | Evidencia / Herramienta | MITRE ATT&CK |
| :--- | :--- | :--- | :--- |
| Día -1 15:04 | Acceso de `soporte` para arreglar impresora | Historial | — |
| Día -1 16:00 | ClickFix (falso CAPTCHA ejecuta comando) | Registro RunMRU | T1204.004 |
| 02:13 | Baliza (beacon) cada 60s a IP externa | Wireshark / SIEM (Wazuh) | T1071.001 |
| 02:20 | Escaneo de red (puertos 445 y 3389) | Wireshark (SYN) / Nmap | T1046 |
| 02:25 | Movimiento lateral por RDP con cuenta `soporte` | Event ID 4624 (Logon Type 10) | T1021.001 |
| 02:27 | Persistencia (tarea programada) | Event ID 4698 | T1053.005 |
| 02:38 | Acceso a archivo señuelo ("nóminas 2026") | Event ID 4663 / Velociraptor | — |
| 02:45 | Cifrado masivo de archivos (Ransomware) | Extensiones ".bloqueado" | T1486 |
| 02:46 | Contención: corte de red total desde switch | Recomendación CISA | — |
| 02:52 | Eliminación de persistencia (previa exportación) | Event ID 4698 | — |
| 02:58 | Intento de VPN bloqueado por MFA | Logs Firewall | — |
| 03:05 | Recuperación desde backup offline | Robocopy / hashes verificados | — |

## 🛠️ Herramientas clave observadas
* **SIEM:** Wazuh (alternativas: Splunk, Microsoft Sentinel).
* **Tráfico:** Wireshark (`ip.addr == ...`, filtros SYN).
* **Endpoint/AD:** PowerShell (`Enter-PSSession`, `Get-NetTCPConnection`, `Get-Process`), Sysmon, `Get-WinEvent`, `query`/`logoff`, Event IDs 4624/4663/4698.
* **Inteligencia:** VirusTotal (búsqueda por hash, nunca subir el binario).
* **Forense/Respuesta:** Velociraptor (hunts masivos), EDR (isolate device).
* **Red:** Nmap, configuración de switch (`interface`, `shutdown`).

## 🛡️ Las 8 lecciones aprendidas
1. Nunca pegar comandos que pida una web/CAPTCHA (ClickFix).
2. Activar MFA en todo (salvó la VPN).
3. No usar cuenta administrador para el día a día.
4. Cerrar RDP si no se usa y nunca exponerlo a Internet.
5. Backup 3-2-1 (3 copias, 2 medios, 1 offline).
6. Probar los respaldos periódicamente.
7. Ante sospecha: aislar red (no apagar) y avisar por teléfono.
8. No castigar al usuario que reporta: la cultura de comunicación rápida frena ataques.

## 🧠 Duda abierta / Reflexión
¿Cómo obtuvo el atacante la contraseña de la cuenta `soporte`? 
Posible hipótesis: reutilización/almacenamiento inseguro de credenciales tras la sesión de mantenimiento del día anterior (15:04) o captura desde el propio equipo comprometido tras el ClickFix.
