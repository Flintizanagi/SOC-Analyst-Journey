# 🧪 Laboratorios y Prácticas

Espacio dedicado a prácticas de laboratorio, CTFs, salas y auditorías sobre entornos controlados. Cada documento incluye notas técnicas y, cuando aplica, su traducción a detección o perspectiva defensiva (Blue Team / SOC).

## 📂 Laboratorios disponibles

| Archivo | Descripción | Enfoque |
| :--- | :--- | :--- |
| [Walkthrough_CTF_WGIBSON](./Walkthrough_CTF_WGIBSON.md) | Escape Room 1 (WGIBSON): enumeración FTP/HTTP, esteganografía y RCE vía WebShell. | Ofensivo + detección SOC |
| [Enumeracion_Metasploitable](./Enumeracion_Metasploitable.md) | Rutas `/var`, servicios web vulnerables y logs en Metasploitable 2. | Auditoría / SOC |
| [Smurf_CVE-1999-0513](./Smurf_CVE-1999-0513.md) | Ataque DDoS por amplificación ICMP e IP Spoofing (Smurf) y mitigación. | Redes / Defensa |
| [Prácticas caseras](./Prácticas%20caseras.md) | Notas y montaje del entorno de laboratorio local. | Prácticas generales |

## ⏳ Pendientes

* **Escape Room 2: CONDECERO** — CTF de recuperación de secretos y contraseñas.
* Próximas salas de **SOC Level 1** y análisis de logs/tráfico.

## 📌 Criterio de documentación

* Nomenclatura clara por tipo de práctica (`Walkthrough_`, `Enumeracion_`, `Sala_`).
* Incluir siempre: objetivo, herramientas, pasos clave y lecciones aprendidas.
* Añadir una sección de **perspectiva SOC** (qué logs genera, cómo se detecta y cómo se mitiga).
