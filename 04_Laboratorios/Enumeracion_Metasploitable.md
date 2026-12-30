# 🧪 Laboratorio: Enumeración de Servicios Web (Metasploitable 2)

Apuntes prácticos de auditoría y enumeración sobre una máquina vulnerable Linux (Metasploitable 2), enfocados en directorios web, servicios expuestos y logs desde la perspectiva de SOC.

## 1. Rutas clave en Linux (`/var`)

| Subcarpeta | ¿Qué guarda? | Relevancia en auditoría / SOC |
| :--- | :--- | :--- |
| `/var/www` | Archivos web servidos por Apache/Nginx. | CMS vulnerables, apps de prueba, WebDAV, paneles expuestos. |
| `/var/log` | Logs del sistema y servicios. | Accesos web, errores, intentos de fuerza bruta, actividad sospechosa. |
| `/var/mail` | Correos locales. | Bandejas internas si el sistema usa correo local. |
| `/var/lib` | Bases de datos y datos persistentes. | MySQL, Samba, etc. |
| `/var/tmp` | Archivos temporales. | Posibles scripts o payloads subidos por atacantes. |

## 2. Reconocimiento de servicios web

* **IP objetivo (ejemplo de laboratorio):** `192.168.174.128`
* **Puertos HTTP relevantes:**
  * `80/tcp` — Apache con múltiples aplicaciones web.
  * `8180/tcp` — Apache Tomcat v5.5 (`You've setup Tomcat successfully`).
  * `8080/tcp` — Inaccesible en este despliegue.

## 3. Aplicaciones detectadas en `/var/www`

| Carpeta / Archivo | Tecnología / Servicio | Posibles vectores |
| :--- | :--- | :--- |
| `dav` | WebDAV | Directory traversal, subida de archivos, RCE si está mal configurado. |
| `dvwa` | Damn Vulnerable Web App (v1.10) | SQLi, XSS, CSRF, File Upload, Brute Force. |
| `index.php` | Página principal | Redirección a las apps anteriores. |
| `mutillidae` | OWASP Mutillidae (v2.6) | SQLi, XSS, LFI, RFI, Command Injection. |
| `phpMyAdmin` | Administración MySQL vía web | Fuerza bruta, RCE con credenciales débiles. |
| `phpinfo.php` | Info de PHP | Filtración de versión, rutas, módulos activos. |
| `test` | Despliegue temporal | Posibles scripts inseguros. |
| `tikiwiki` | CMS TikiWiki (v1.9.x) | LFI, RCE, XSS según versión. |
| `tikiwiki-old` | Versión anterior (1.9.4/1.9.5) | Más vulnerable aún. |
| `twiki` | CMS TWiki (2003) | RCE, LFI, Command Injection. |

## 4. Flujo de trabajo recomendado

1. **Correlacionar con Nmap:** confirmar puertos HTTP abiertos (`80`, `8180`, `8080`).
2. **Enumerar rutas web:** navegador o `curl` sobre `/dvwa`, `/mutillidae`, `/phpMyAdmin`, `/twiki`, `/tikiwiki`, `/dav`, `/phpinfo.php`.
3. **Identificar versiones:** pie de página, cabeceras HTTP o `phpinfo.php`.
4. **Buscar exploits específicos:** p. ej. en Metasploit (`search tikiwiki`, `search dvwa`) o bases públicas según versión.
5. **Documentar hallazgos:** nombre, versión, vector posible y estado de despliegue.

## 5. 🛡️ Perspectiva SOC y logs

| Actividad | Dónde mirar | Qué detectar |
| :--- | :--- | :--- |
| Enumeración de directorios | `/var/log/apache2/access.log` | Ráfagas de `GET` a rutas comunes (`/admin`, `/dvwa`, `/phpmyadmin`) con códigos `200`, `301`, `403`, `404`. |
| Exploración de vulnerabilidades | Access/Error logs + WAF | Parámetros sospechosos (`?id=`, `union`, `<script>`), errores `500`. |
| Fuerza bruta web | Access logs + auth logs | Múltiples `POST` repetidos a login desde una misma IP. |
| Acceso a `phpinfo.php` | Access log | Petición directa a archivo de información sensible. |
| Subida de webshell / WebDAV | Access log + `/var/www/dav` | Métodos `PUT`, archivos `.php`, `.cgi`, `.jsp` creados de forma anómala. |
| Actividad post-explotación | `/var/log/auth.log`, `syslog` | Nuevos usuarios, comandos ejecutados por `www-data`, procesos hijos desde Apache. |

> **Regla práctica:** en una máquina de laboratorio como Metasploitable, cada app web vulnerable es un vector potencial. En un SOC real, la prioridad es detectar y correlacionar las peticiones anómalas en los logs del servidor web antes de que se conviertan en explotación efectiva.
