# 🕵️ Informática Forense Básica (DFIR)

Apuntes cribados sobre metodología forense digital, cadena de custodia, análisis de evidencias y marco normativo aplicado a SOC / Respuesta a Incidentes.

## 1. Tipos y Fases del Análisis Forense

### Tipos según el estado del sistema
* **En caliente:** sobre un sistema en funcionamiento (memoria RAM, procesos, conexiones activas).
* **Post mortem:** sobre un dispositivo apagado o una imagen/clon de disco.

### Fases del proceso forense
1. **Adquisición:** extracción o clonado bit a bit de la evidencia (con bloqueador de escritura y verificación por hash).
2. **Preservación:** asegurar que la evidencia no se altera y mantener la cadena de custodia.
3. **Análisis:** estudio de particiones, sistema de archivos, SO, ficheros, metadatos, logs y tráfico.
4. **Documentación / Presentación:** redacción del informe pericial y aportación de anexos.

## 2. Adquisición, Clonado y Cadena de Custodia

| Concepto / Herramienta | Función clave |
| :--- | :--- |
| **Bloqueador de escritura (Write Blocker)** | Evita que se modifiquen datos en el disco original durante la lectura o clonado. |
| **Clonadora / `dd`** | Realiza copia bit a bit exacta del soporte. |
| **Hash (MD5, SHA-256)** | Verifica que la copia clonada es 100% idéntica al original. |
| **Cadena de custodia** | Registro trazable de quién manipula la evidencia, cuándo, cómo y dónde, desde su incautación hasta el juicio. |

> **Regla de oro:** nunca se trabaja sobre el disco original; siempre sobre una copia verificada por hash. Si se rompe la cadena de custodia, la prueba puede perder validez legal.

## 3. Metadatos y Modelo de Capas

* **Metadatos EXIF (imágenes):** cámara, fecha/hora, coordenadas GPS.
* **Metadatos ofimáticos:** autor, fecha de creación/modificación, dispositivo empleado.
* **Fechas MAC:** `Modified`, `Accessed`, `Created`.
* **Modelo de capas del soporte:** los metadatos ocupan un nivel intermedio (Nivel 5) y los nombres de archivo/directorios el nivel superior (Nivel 6).
* **Sistemas de archivos comunes en Windows:** FAT32 y NTFS. Las particiones se identifican con letras (`C:`, `D:`, etc.).

### Herramientas de metadatos
* `ExifTool`: lectura y extracción de metadatos en imágenes y documentos.
* `FOCA`: recopilación y análisis de metadatos y documentos expuestos.

## 4. Análisis de Archivos y Redes

* **Firma / Magic Numbers:** identificación del tipo real de archivo por sus primeros bytes (cabecera), independientemente de la extensión.
* **Recuperación de extensiones:** herramientas como `TrID` o `ExtensionResque`.
* **Análisis de red:** capturas `PCAP` revisadas con Wireshark para reconstruir comunicaciones y tráfico sospechoso.
* **Logs y sistema:** revisión de eventos, accesos y actividad del usuario/servicio.

## 5. Recuperación de Datos y Borrado Seguro

* **Recuperación de archivos/particiones:** herramientas como `Pandora Recovery`, `foremost` o carving manual.
* **Borrado seguro (Gutmann):** sobrescribe el disco con 35 pasadas para impedir la recuperación física.
* **Diferencia clave:** recuperar datos borrados no es lo mismo que analizar metadatos ni clonar un disco.

## 6. Informe Pericial y Marco Normativo

### Informe pericial
* Debe ser **claro, riguroso, ordenado, trazable y auditable**, pensado para lectores que pueden no ser técnicos (jueces, comités).
* **Hoja de identificación:** título, código, peticionario, autores, fecha y firmas.
* **Anexos:** evidencias técnicas, capturas, listados de comandos, actas de entrega/recepción y cadena de custodia completa.

### Normativa y estándares clave
* **ISO/IEC 27037:** identificación, recolección, adquisición y preservación de evidencia digital.
* **ISO/IEC 27042:** análisis e interpretación de evidencia digital.
* **UNE 71505:** gestión de evidencias electrónicas (ciclo PHVA; autenticación, integridad, disponibilidad y completitud).
* **UNE 71506:** metodología específica para el análisis forense.
* **Legislación aplicable (España/UE):** Código Penal, Ley de Enjuiciamiento Criminal, Ley 25/2007, RGPD y LOPDGDD.

## 7. 🛡️ Ojo SOC / Respuesta a Incidentes

* **No apagar el equipo comprometido:** aislar la red para preservar memoria volátil (procesos, conexiones, claves).
* **Evidencia volátil primero:** RAM, conexiones activas, procesos y sesiones; después disco.
* **Documentar cada acción:** hora, comando/herramienta, resultado y hash de evidencias.
* **Trazabilidad = validez:** en un incidente real o una auditoría, sin cadena de custodia ni hashes de verificación, la evidencia no sirve como prueba.
