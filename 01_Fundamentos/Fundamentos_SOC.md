# 🛡️ Fundamentos Clave para un Analista SOC N1 (Blue Team)

Este documento es una criba de mis apuntes generales de ciberseguridad, enfocada exclusivamente en los conocimientos técnicos y operativos necesarios para el día a día en un Security Operations Center (SOC).
## 📑 Índice
1. [Roles y Equipos](#1-roles-y-equipos)
2. [Comandos de Red Clave](#2-comandos-de-red-clave-diagnóstico)
3. [Puertos y Protocolos](#3-puertos-y-protocolos-el-pan-de-cada-día-del-soc)
4. [Clasificación de Activos](#4-clasificación-de-activos)
5. [Herramientas de Análisis](#5-herramientas-de-análisis-enfoque-defensivo)
6. [Amenazas Comunes](#6-amenazas-comunes-qué-buscar)
7. [Ataques de Red](#7-ataques-de-red-dosddos)
8. [Gestión de Incidentes](#8-gestión-de-incidentes-y-contingencias)
9. [Criptografía](#9-criptografía-para-entender-logs-y-tráfico)
10. [El truco mental para recordar los roles](#10-el-truco-mental-para-recordar-los-roles)
11. [Five Ws](#11-five-ws)
12. [Escalar la alerta a L2](#12-escalar-la-alerta-a-l2)
13. [Caso: Compromiso de Servidor Web (Reverse Shell)](#13-caso-compromiso-de-servidor-web-reverse-shell)
14. [Anatomía de una URL](#14-Anatomía-de-una-URL)
15. [Principios de Ciberseguridad y Factores de Autenticación](#15-Principios-de-Ciberseguridad-y-Factores-de-Autenticación)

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

## 10. El truco mental para recordar los roles
Para que no te vuelvas a liar, imagínate un edificio de alta seguridad (una empresa):
*	**SOC L1 (El vigilante de la puerta):** Está mirando las cámaras (SIEM). Si suena una alarma (alerta), él mira a ver si es un gato o un ladrón. Si es un ladrón, avisa al de arriba. (Triaje).
*	**SOC L2 (El policía de investigación):** El L1 le pasa el caso. Él va a la escena del crimen, analiza las huellas (malware), interroga a los testigos (logs) y contiene la amenaza. (Análisis profundo).
*	**SOC Engineer (El fontanero/mecánico):** No vigila. Su trabajo es que las cámaras (SIEM) no se apaguen, que el disco duro no se llene y que la red vaya rápida. (Infraestructura).
*	**CERT Leader (El jefe de bomberos):** Cuando hay un incendio (ransomware en Francia), él coge el megáfono, dirige a todos, llama a los seguros y gestiona la crisis.
*	**Pentester (El simulador de robos):** La empresa le contrata para que intente entrar por la ventana y ver si la cerradura es buena. (Buscar vulnerabilidades).
*	**Threat Researcher (El espía/analista de inteligencia):** Se pasa el día leyendo foros de hackers y leyendo informes para saber qué banda de ladrones (FIN7) está atacando la ciudad.
*	**Auditor GRC (El inspector de sanidad/normativa):** Va con una libreta comprobando si las cerraduras cumplen la normativa de seguridad (PCI DSS) y si los papeles están en regla.

## 11. Five Ws

* **Who/Quién:** qué usuario ha iniciado sesión, ha ejecutado el comando o ha descargado el archivo
* **What/Qué:** qué acción concreta o secuencia de eventos se ha llevado a cabo
* **When/Cuando:** cuándo comenzó y terminó exactamente la actividad sospechosa
* **Where/Dónde:** qué dispositivo, dirección IP o sitio web estuvo implicado en la alerta
* **Why/Por qué:** la «W» más importante, el razonamiento que sustenta tu veredicto final

### 11.1 Ejemplo Práctico

* **Who/Quién:** e.huffman@tryhackme.thm (Target) & support@microsoft.com (Attacker/Spoofed).
* **What/Qué:** Email de phishing con adjunto REPORT.rar.
* **When/Cuando:** 27/03/2025 19:25.
* **Where/Dónde:** Bandeja de entrada / Servidor de correo.
* **Why/Por qué:** SPF/DKIM fail + Ingeniería social + Extensión peligrosa.

## 12. Escalar la alerta a L2 

Después de haber hecho un veredicto y escrito su informe de alerta, debe elegir si desea escalar la alerta a L2. Una vez más, la respuesta puede diferir de un equipo a otro, pero las siguientes recomendaciones generalmente encajarían más SOC Equipos. Deberías escalar las alertas si:

* **La alerta es un indicador de un ciberataque importante que requiere una investigación más profunda o DFIR**
* **Se requieren acciones de remediación como la eliminación de malware, el aislamiento del host o el restablecimiento de contraseñas**
* **Se requiere comunicación con clientes, socios, administración o agencias de aplicación de la ley**
* **Simplemente no entiende completamente la alerta y necesita ayuda de analistas más senior**

## 13-caso-compromiso-de-servidor-web-reverse-shell

**Análisis de la alerta:**
*   **El ataque:** Un atacante explotó `w3wp.exe` (servidor web IIS) para ejecutar un reverse shell (`revshell.exe`) desde `C:\Users\Public\`.
*   **El objetivo:** Reconocimiento de Active Directory (comandos `nltest`, `net group`) con máximos privilegios (`NT AUTHORITY\SYSTEM`).
*   **Veredicto:** True Positive (Crítico).

**Lecciones aprendidas (Red Flags):**

1.  Procesos ejecutándose desde `C:\Users\Public\` o `C:\Temp\` son altamente sospechosos.
2.  Si un servidor web (`w3wp.exe`) genera procesos hijos como `cmd.exe` o scripts, es indicio de Web Shell.
3.  Comandos como `nltest` o `net group "Domain Admins"` son típicos de un atacante buscando moverse por la red.

## 14. Anatomía de una URL

Para un analista de SOC, entender cómo se descompone una URL es fundamental para analizar logs de tráfico web (Proxies, Firewalls, WAF) y detectar ataques.

### Estructura Básica
`https://blog.mailchimp.com/resources`
*   **Scheme (Esquema/Protocolo):** `https://` → Indica el protocolo de transferencia. `HTTP` es sin cifrar, `HTTPS` es cifrado (el estándar actual).
*   **Subdomain (Subdominio):** `blog` → Clasifica el contenido (ej. `www`, `support`, `api`).
*   **Second-level domain (Dominio de segundo nivel):** `mailchimp` → El nombre de la empresa/organización. Es la parte más importante para identificar la web real.
*   **Top-level domain (TLD/Dominio de nivel superior):** `.com` → Indica el tipo de organización (`.com` comercial, `.gov` gobierno, `.es` país, etc.).
*   **Subdirectory (Subdirectorio/Ruta):** `/resources` → La ruta o carpeta dentro del servidor web.

### Estructura Compleja
`https://blog.mailchimp.com:80/resources?query=email-marketing#section`

*   **Port (Puerto):** `:80` → Identifica el puerto del servidor (80 para HTTP, 443 para HTTPS). Normalmente el navegador lo oculta si es el puerto por defecto.
*   **Path (Ruta):** `/resources` → Ubicación exacta del archivo o página en el servidor.
*   **Query (Consulta):** `?query=email-marketing` → Comienza con `?` e indica una búsqueda o filtro.
*   **Parameters (Parámetros):** `query=email-marketing` → Variables separadas por `&` (ej. `?id=1&user=admin`). **Punto clave para ataques de inyección.**
*   **Fragment (Fragmento):** `#section` → Comienza con `#` y dirige al navegador a una parte específica (ancla) de la página web.

### 🕵️‍♂️ Perspectiva SOC: ¿Dónde miramos?
*   **Subdominios raros:** Un atacante puede usar `login-microsoft-update.com` (Typosquatting) para engañar a los usuarios.
*   **Parámetros sospechosos:** Si en el log ves `?id=1' OR '1'='1`, es un intento de SQL Injection.
*   **Rutas de descarga:** Rutas como `/download/file.exe` o `/uploads/revshell.php` son alertas rojas de malware o webshells.

## 15. Principios de Ciberseguridad y Factores de Autenticación

| Principio | Descripción | Ejemplo práctico / SOC |
| :--- | :--- | :--- |
| **Inventariado de red** | Registro de todos los dispositivos conectados. | Detectar un portátil desconocido conectado a la red interna. |
| **Uso de proxies** | Filtran y controlan el tráfico web. | Bloquear acceso a páginas de descargas ilegales o infectadas. |
| **Zona desmilitarizada (DMZ)** | Área intermedia entre red interna y externa, aislada por cortafuegos. | Servidor web público alojado en la DMZ para evitar que afecte a la LAN. |
| **Texto en claro** | Información original antes de ser cifrada. | `"Hola Cristian"` antes de aplicar cifrado AES. |
| **Fuerza bruta** | Método de ataque que prueba todas las combinaciones posibles. | Probar millones de contraseñas hasta encontrar la correcta. |
| **VPN** | Red privada virtual que cifra la conexión entre dos puntos. | Conectarse desde casa a la red corporativa sin exponer datos. |
| **Inspección profunda (DPI)** | Analiza el contenido de los paquetes de red. | Detectar si se envían datos confidenciales por canales no autorizados. |
| **Cuentas integradas (Windows)** | Cuentas predeterminadas creadas al instalar el sistema. | `"Administrador"` y `"Invitado"` en Windows Server. |
| **Contraseña robusta** | Difícil de adivinar, con variedad de caracteres. | `M4dr1d#2025!Segura` |
| **Expiración de contraseña** | El sistema obliga a cambiarla tras cierto tiempo. | Cambiar la contraseña cada 90 días para evitar accesos prolongados no autorizados. |

### Factores de autenticación
* **Algo que se sabe:** contraseña, PIN.
* **Algo que se tiene:** tarjeta, token, llave física.
* **Algo que se es:** huella, rostro, iris.
