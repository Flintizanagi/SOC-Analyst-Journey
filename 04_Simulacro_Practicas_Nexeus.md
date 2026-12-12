# 🛡️ Simulacro Práctico: Auditoría de Riesgos (Nexeus Big Data)

## Escenario
Auditoría de una empresa con 4 fallos de seguridad detectados.

## Priorización (Top 2 Riesgos)

**1. Servidor de BBDD con contraseña por defecto (`admin123`) expuesto a Internet.**
*   **Justificación:** Es un riesgo de severidad Crítica. La probabilidad de explotación es altísima porque los escáneres automatizados buscan este tipo de configuraciones. El impacto es total (fuga de datos de clientes).
*   **Medida correctiva:** Cambiar la contraseña inmediatamente, aplicar contraseñas robustas y cerrar el acceso público a la base de datos (solo accesible vía VPN o IPs internas).

**2. Becario con permisos de Administrador Global en el correo.**
*   **Justificación:** Violación del Principio de Menor Privilegio. Si la cuenta del becario es comprometida (ej. phishing), el atacante tendría control total sobre las comunicaciones de la empresa.
*   **Medida correctiva:** Revocar permisos de Admin Global inmediatamente y asignarle un rol de usuario estándar.

## Riesgos Descartados (para más adelante)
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
