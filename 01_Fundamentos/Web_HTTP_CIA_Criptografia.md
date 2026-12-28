```markdown
# 🌐 Web, HTTP, CIA y Criptografía (Pre Security)

Apuntes cribados del path Pre Security: fundamentos web, tríada CIA, criptografía y mentalidad defensiva.

## 1. Códigos de Estado HTTP

| Rango | Significado | Códigos clave |
| :--- | :--- | :--- |
| **1xx** | Información | `100 Continue` |
| **2xx** | Éxito | `200 OK`, `201 Created` |
| **3xx** | Redirección | `301` (permanente), `302` (temporal) |
| **4xx** | Error del cliente | `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `405 Method Not Allowed` |
| **5xx** | Error del servidor | `500 Internal Server Error`, `503 Service Unavailable` |

> **401 vs 403:** `401` = falta autenticación; `403` = autenticado pero sin permisos para ese recurso.

## 2. Cabeceras HTTP

| Tipo | Cabecera | Función |
| :--- | :--- | :--- |
| **Request** | `Host` | Dominio solicitado (clave para Virtual Hosts). |
| | `User-Agent` | Navegador y SO del cliente. |
| | `Content-Length` | Tamaño del cuerpo en bytes. |
| | `Accept-Encoding` | Compresión aceptada (`gzip`, `br`). |
| | `Cookie` | Cookies de sesión almacenadas. |
| **Response** | `Set-Cookie` | Guardar cookie en el navegador. |
| | `Cache-Control` | Tiempo de caché de la respuesta. |
| | `Content-Type` | Tipo de contenido (`text/html`, `application/json`, `image/png`, `application/pdf`). |
| | `Content-Encoding` | Compresión aplicada (`gzip`). |

## 3. HTML, CSS y JavaScript

* **HTML:** estructura y contenido.
* **CSS:** apariencia.
* **JavaScript:** comportamiento e interactividad.

### HTML útil
* `head` = metadatos; `body` = contenido visible.
* Atributos: `class` (agrupa, repetible), `id` (único), `src` (ruta de recurso).
* JS en auditoría web:

~~~javascript
document.getElementById("demo").innerHTML = "Nuevo contenido";
~~~

* Eventos comunes: `onclick`, `onmouseover`, `onkeydown`, `onload`.

## 4. Vulnerabilidades Web Básicas

| Vulnerabilidad | Qué ocurre | Ejemplo / Impacto |
| :--- | :--- | :--- |
| **Sensitive Data Exposure** | Datos sensibles visibles en código fuente. | `<!-- admin:password123 -->` en HTML. |
| **HTML Injection** | Entrada sin sanear se interpreta como HTML. | `<h1>Hola</h1>` en campo de nombre con `innerHTML`. |
| **Database Injection (SQLi)** | La entrada altera consultas SQL. | Payloads en login/búsqueda sin parametrizar. |

> **Regla:** *Never trust user input*. `Ctrl+U` / `F12` para inspeccionar código.

## 5. Infraestructura Web

| Componente | Función | 🛡️ Ojo SOC |
| :--- | :--- | :--- |
| **Load Balancer** | Reparte tráfico entre servidores. | Logs del balanceador ayudan a detectar picos/DoS. |
| **CDN** | Sirve contenido estático cercano al usuario. | Puede ocultar la IP del origen. |
| **Database** | Almacena y recupera datos (SQL/NoSQL). | Validar en backend; fallos dan IDOR/SQLi. |
| **WAF** | Filtra peticiones maliciosas, bots y rate limiting. | Registra intentos de SQLi, XSS, fuerza bruta. |

## 6. Servidores Web y Backend

* Servidores comunes: Apache, Nginx, IIS, NodeJS.
* Raíces por defecto: `/var/www/html` (Linux), `C:\inetpub\wwwroot` (IIS).
* **Virtual Hosts:** varios dominios en un mismo servidor usando la cabecera `Host`.
* **Estático vs Dinámico:** estático se entrega tal cual; dinámico se genera en backend (PHP, Python, Ruby, NodeJS, Perl).
* **Frontend vs Backend:** el navegador solo recibe el HTML final; el código backend no se ve.

## 7. Tríada CIA

| Pilar | Qué protege | Medidas |
| :--- | :--- | :--- |
| **Confidentiality** | Acceso solo autorizado. | Cifrado, contraseñas, MFA, control de accesos. |
| **Integrity** | Datos exactos y sin cambios no autorizados. | Permisos de escritura, hashes, firmas digitales. |
| **Availability** | Acceso cuando se necesita. | Backups, redundancia, balanceadores, anti-DDoS. |

> **En un SOC:** determina qué pilar(es) se comprometieron en cada incidente.

## 8. Criptografía

### Conceptos base
* **Plaintext:** mensaje original.
* **Ciphertext:** mensaje cifrado.
* **Algorithm:** reglas matemáticas.
* **Key:** valor secreto que controla el cifrado/descifrado.

### Simétrico vs Asimétrico

| Característica | Simétrico | Asimétrico |
| :--- | :--- | :--- |
| Claves | Una clave compartida. | Pública + privada. |
| Velocidad | Rápido. | Más lento. |
| Problema principal | **Key Distribution Problem**. | La privada nunca se comparte. |
| Ejemplos | AES (César es didáctico). | RSA, ECC. |

### Cifrado híbrido (HTTPS/TLS)
1. Asimétrico para autenticar al servidor y establecer la clave de sesión.
2. Simétrico para cifrar el tráfico de datos.

### Certificados digitales
* Vinculan un dominio con una clave pública.
* Firmados por una **Certificate Authority (CA)**.
* El navegador verifica firma, vigencia/revocación y coincidencia con el dominio.

## 9. Terminología Ofensiva Básica

| Término | Significado |
| :--- | :--- |
| **Scope** | Sistemas y acciones autorizadas. |
| **Vulnerability** | Debilidad explotable. |
| **Exploit** | Técnica que aprovecha una vulnerabilidad. |
| **Enumeration** | Recopilación de información. |
| **Credentials / Authentication** | Datos de acceso y verificación de identidad. |
| **Dictionary Attack** | Prueba masiva de contraseñas con listas. |
| **Gobuster** | Enumeración de directorios/archivos web. |
| **Hydra** | Fuerza bruta/diccionario contra autenticación. |

## 10. Mentalidad y Funciones del Defensor

### Visibilidad y Scope
* **Visibility:** no puedes defender lo que no ves.
* **Scope:** sistemas, redes y datos bajo tu responsabilidad.

### Las 5 funciones defensivas
1. **Prevention:** evitar el ataque.
2. **Detection:** identificar actividad sospechosa.
3. **Mitigation:** limitar el daño.
4. **Analysis:** investigar qué ocurrió.
5. **Response & Improvement:** recuperar y mejorar.

### Defensa en Profundidad y Pivoting
* **Defense in Depth:** varias capas de seguridad; ninguna es infalible sola.
* **Pivoting:** movimiento del atacante desde un sistema comprometido a otros.
  * Cadena típica: correo malicioso → equipo → credenciales → correo → BBDD.

### 4 principios del defensor
1. **Threat anticipation.**
2. **Attack awareness.**
3. **Risk prioritization.**
4. **Continuous adaptation.**
```
