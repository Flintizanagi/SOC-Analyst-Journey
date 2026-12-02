# 🛡️ Fundamentos Clave para un Analista SOC N1 (Blue Team)

Este documento es una criba de mis apuntes generales de ciberseguridad, enfocada exclusivamente en los conocimientos técnicos y operativos necesarios para el día a día en un Security Operations Center (SOC).

## 1. Roles y Equipos
*   🔵 **Blue Team (Defensa):** Mi enfoque actual. Monitorización, detección y respuesta a incidentes. Certificaciones: Security+, CySA+.
*   🔴 **Red Team (Ataque):** Necesario entenderlos para saber cómo atacan y cómo detectarlos. Certificaciones: OSCP, CEH.
*   🟣 **Purple Team:** Coordinación entre ataque y defensa.

## 2. Comandos de Red Clave (Diagnóstico)
Comandos básicos que usaré para investigar alertas de conectividad:
*   `ping` → Verifica si un host está activo (ICMP).
*   `tracert` → Muestra la ruta de los paquetes hasta el destino (ICMP/TTL).
*   `nslookup` → Consulta registros DNS (UDP/TCP 53).
*   `netstat` → Muestra conexiones activas y puertos en escucha (Crucial para ver si hay una conexión maliciosa activa).

## 3. Puertos y Protocolos (El pan de cada día del SOC)
Identificar tráfico malicioso empieza por saber qué puerto está usando.
*   **Seguros / Cifrados:** 
    *   `22` (SSH/SFTP)
    *   `443` (HTTPS)
*   **Inseguros / Sospechosos (Textos planos o antiguos):**
    *   `20/21` (FTP)
    *   `23` (Telnet)
    *   `25` (SMTP - correo saliente)
    *   `80` (HTTP)
    *   `110/143` (POP3/IMAP - correo entrante)
*   **De riesgo (A menudo usados en movimientos laterales o exploits):**
    *   `445` (SMB - Compartición Windows, muy explotado por ransomware como WannaCry).
    *   `3389` (RDP - Escritorio remoto, objetivo de ataques de fuerza bruta).
    *   `53` (DNS - Inseguro sin DNSSEC; usado para tunelización de datos y C2).

## 4. Clasificación de Activos
*   **Físico:** Lo que se puede tocar (servidores, routers).
*   **Lógico:** Software, bases de datos, sistemas operativos.
*   **Intangible:** Reputación, marca (se pierden si hay brecha).
*   **Crítico:** Si se cae, el negocio se detiene (ERP, BBDD de clientes). *El SOC debe proteger estos por encima de todo.*

## 5. Herramientas de Análisis (Enfoque Defensivo)
*   **Wireshark:** Análisis de tráfico en red (PCAPs). Fundamental para ver qué datos se están exfiltrando o qué ataque está en curso.
*   **Nmap:** Reconocimiento activo (escaneo de puertos). Como analista, debo saber que si veo un escaneo de este tipo en mis logs, alguien está perfilando mi red.
    *   `-sS` (SYN): Half-open, sigiloso.
    *   `-sT` (Connect): Handshake completo, más ruidoso.
    *   `-sU` (UDP): Puertos UDP.

## 6. Amenazas Comunes (Qué buscar)
*   **Ransomware:** Cifra archivos (Ej. WannaCry). *Detección:* Alertas de modificaciones masivas de archivos, tráfico a IPs de Tor.
*   **Troyano:** Se camufla como software legítimo (Ej. Emotet). *Detección:* Conexiones salientes extrañas hacia IPs desconocidas.
*   **Spyware:** Roba información (Ej. Pegasus). *Detección:* Procesos desconocidos, lentitud del sistema.
*   **Rootkit:** Se oculta en el sistema (Ej. Stuxnet). *Detección:* Muy difícil, requiere herramientas EDR avanzadas.

## 7. Ataques de Red (DoS/DDoS)
*   **Capa 7 (Aplicación):** HTTP Flood, Slowloris. (Buscan tumbar el servidor web).
*   **Capa 4 (Transporte):** SYN Flood. (Inundan la tabla de conexiones).
*   **Capa 3 (Red):** ICMP Flood. (Ping masivo).
*   **Capa 2 (Enlace):** MAC Flooding. (Saturan la tabla MAC del switch).

## 8. Gestión de Incidentes y Contingencias
*   **Emergencia (DURANTE):** Contramedidas inmediatas (aislar la máquina de la red, apagar si es necesario).
*   **Recuperación (DESPUÉS):** Restaurar servicios (DRP - Disaster Recovery Plan).
*   **Respaldos (APOYO):** Copias de seguridad (Backups offline).

## 9. Criptografía (Para entender logs y tráfico)
*   **Simétrica:** Una sola clave (AES). Rápido.
*   **Asimétrica:** Par de claves pública/privada (RSA/ECC).
*   **Hash:** Unidireccional (SHA-256). Integridad.
*   **Híbrido:** TLS/SSL (RSA/ECC + AES). Lo que usa internet.
