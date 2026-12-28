# 🌐 Fundamentos Web y HTTP (Pre Security)

Base técnica para auditar portales web, revisar perfiles y entender ataques web en un SOC.

## 1. Códigos de Estado HTTP (Status Codes)

| Rango | Significado | Qué implica | Códigos clave |
| :--- | :--- | :--- | :--- |
| **1xx** | Información | Proceso en curso. | `100 Continue` |
| **2xx** | Éxito | Petición procesada correctamente. | `200 OK`, `201 Created` |
| **3xx** | Redirección | El recurso está en otra URL. | `301` (permanente), `302` (temporal) |
| **4xx** | Error del cliente | Petición incorrecta o sin permisos. | `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `405 Method Not Allowed` |
| **5xx** | Error del servidor | Fallo interno o indisponibilidad. | `500 Internal Server Error`, `503 Service Unavailable` |

> **Diferencia crítica 401 vs 403:**
> * `401 Unauthorized`: falta autenticación (no ha iniciado sesión o credenciales inválidas).
> * `403 Forbidden`: autenticado, pero sin permisos para ese recurso.

## 2. Cabeceras HTTP (Headers)

| Tipo | Cabecera | Función |
| :--- | :--- | :--- |
| **Request** (Cliente → Servidor) | `Host` | Dominio al que se accede (clave para Virtual Hosts). |
| | `User-Agent` | Navegador y sistema operativo del cliente. |
| | `Content-Length` | Tamaño del cuerpo enviado en bytes. |
| | `Accept-Encoding` | Compresión aceptada (`gzip`, `br`). |
| | `Cookie` | Envía cookies de sesión almacenadas. |
| **Response** (Servidor → Cliente) | `Set-Cookie` | Ordena al navegador guardar una cookie de sesión. |
| | `Cache-Control` | Tiempo de caché de la respuesta. |
| | `Content-Type` | Tipo de contenido (`text/html`, `application/json`, `image/png`, `application/pdf`). |
| | `Content-Encoding` | Compresión aplicada por el servidor (`gzip`). |

## 3. HTML, CSS y JavaScript (Triada Frontend)

* **HTML (Estructura):** esqueleto y contenido (etiquetas como `<h1>`, `<p>`, `<a href>`, `<button>`, `<img src>`).
* **CSS (Apariencia):** estilos, colores, tamaños y distribución.
* **JavaScript (Comportamiento):** interactividad, validación, eventos y peticiones dinámicas.

### Estructura HTML y atributos clave
* `head`: metadatos, título de pestaña y recursos.
* `body`: contenido visible.
* **Atributos importantes:**
  * `class`: agrupa elementos (se puede repetir; en CSS se usa `.clase`).
  * `id`: identifica un elemento de forma única (en CSS se usa `#id`).
  * `src`: ruta de recursos externos (ej. `<img src="img/foto.jpg">`).

### JavaScript útil en auditoría web
* Modificación del DOM en tiempo real:
  ```javascript
  document.getElementById("demo").innerHTML = "Nuevo contenido";
