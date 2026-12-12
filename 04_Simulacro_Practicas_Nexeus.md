# 🛡️ Simulacro Práctico: Auditoría de Riesgos (Nexeus Big Data)

## Escenario
## Caso 1: 🚨 Auditoría de una empresa con 4 fallos de seguridad detectados.

**Priorización (Top 2 Riesgos)**

**1. Servidor de BBDD con contraseña por defecto (`admin123`) expuesto a Internet.**
*   **Justificación:** Es un riesgo de severidad Crítica. La probabilidad de explotación es altísima porque los escáneres automatizados buscan este tipo de configuraciones. El impacto es total (fuga de datos de clientes).
*   **Medida correctiva:** Cambiar la contraseña inmediatamente, aplicar contraseñas robustas y cerrar el acceso público a la base de datos (solo accesible vía VPN o IPs internas).

**2. Becario con permisos de Administrador Global en el correo.**
*   **Justificación:** Violación del Principio de Menor Privilegio. Si la cuenta del becario es comprometida (ej. phishing), el atacante tendría control total sobre las comunicaciones de la empresa.
*   **Medida correctiva:** Revocar permisos de Admin Global inmediatamente y asignarle un rol de usuario estándar.

**Riesgos Descartados (para más adelante)**
*   *Pendrive común:* Se solucionará implementando una política de uso de dispositivos (bloqueo de USBs o software de gestión).
*   *Antivirus del CEO:* Se actualizará forzadamente desde el servidor de IT.

## 🚨 Caso 2: Alerta de Fuerza Bruta vs. Mantenimiento Autorizado

**Escenario:** Alerta de 13 logins fallidos seguidos de un login exitoso y creación de usuario Admin. Coincide con un ticket de mantenimiento de IT.

**Resolución (Veredicto):** True Positive (TP) - Actividad Autorizada con Matices.

**Justificación:**
*   Existe un ticket de mantenimiento para el servidor, pero la actividad (13 fallos de login) es anómala y sospechosa. Un técnico no debería fallar 13 veces.
*   **Acción tomada:** Escalar al L2 / Equipo de IT. No se cierra la alerta como Falso Positivo.
*   **Comentario del reporte:** *"TP. Actividad coincide con el ticket de mantenimiento #4022 (IP 10.0.0.55). Sin embargo, 13 fallos de login son altamente sospechosos. Posible malware en el equipo del técnico o suplantación de IP. Escalo para verificar con el técnico (Juan Pérez) que él está realizando la acción y no un atacante".*

**Lección aprendida:** Nunca cerrar una alerta como Falso Positivo solo porque hay un ticket. El contexto autorizado no exime de investigar la anomalía. ("El ticket justifica el acceso, pero no los 13 fallos. Podría ser un atacante usando la IP de Juan (IP Spoofing) o un malware en su equipo".)

## Caso 3: Revisión de Portal Web (Vulnerabilidad IDOR)

**Escenario:** El portal de proveedores permite cambiar el ID de la factura en la URL (`?id=1050` a `1051`) para ver datos de otros usuarios. Los desarrolladores proponen ocultar el botón de la interfaz. El equipo de negocio se queja de que un arreglo real parará la web 3 días.

**Análisis del Riesgo:**
*   **Vulnerabilidad:** IDOR (Insecure Direct Object Reference). Fallo de Control de Acceso.
*   **Problema de la solución propuesta:** Ocultar el botón es "Seguridad por Oscuridad". No soluciona nada, ya que el atacante puede modificar la URL manualmente.
*   **Impacto:** Fuga de datos confidenciales (facturas, datos bancarios), lo que conlleva sanciones por RGPD y pérdida de confianza.

**Propuesta de Resolución (Equilibrio Seguridad vs. Negocio):**
1.  **Rechazar** la solución de ocultar el botón.
2.  **Exigir un parche de código:** Implementar validación en el *backend* para comprobar que el usuario autenticado tiene permisos sobre el ID de factura solicitado (Control de Acceso a Nivel de Objeto).
3.  **Plan de Continuidad:** No se apaga la web. Se aplica el parche en caliente (en horario de madrugada) o se restringe temporalmente la visualización de facturas a una sola al día mientras se despliega la corrección.

**Lección aprendida:** La seguridad web no se basa en ocultar elementos visuales, sino en validar cada petición en el servidor. Y siempre hay que buscar la forma de aplicar la seguridad sin detener la facturación de la empresa.

## 🚨 Caso 4: Ransomware en Marketing

**Escenario:** Alerta crítica de cifrado masivo de archivos en el equipo `PC-MARKETING-04` por abrir un archivo adjunto falso (`Invoice_2026.pdf.exe`). El malware está cifrando archivos en red y exfiltrando datos a una IP externa.

**Análisis de Prioridades (Incident Response):**
*   **Acción 1 (Inmediata): Aislar el equipo (Network Containment).** No apagar el equipo (para preservar la memoria RAM y evitar corrupción de archivos). Aislarlo detiene el cifrado de carpetas compartidas y la exfiltración de datos.
*   **Acción 2: Bloquear la IP externa en el Firewall perimetral.** Evita que otros equipos se comuniquen con el servidor de Comando y Control (C2).
*   **Acción 3: Análisis forense.** Extraer la memoria RAM y analizarla para buscar las claves de descifrado.
*   **Acción 4: Restauración.** Limpiar el equipo y restaurar los archivos desde los backups offline.

**Gestión del Factor Humano (Laura García):**
*   **Error a evitar:** Culpar al empleado. Es una víctima de ingeniería social (phishing).
*   **Medida:** Reunión de debriefing empática, reporte del incidente al jefe de departamento y derivación obligatoria a un curso de concienciación en seguridad (Security Awareness).

**Lección aprendida:** Ante un ransomware, la contención local (aislar el host) es más urgente que el bloqueo perimetral. No apagar los equipos infectados para no perder la memoria volátil.
