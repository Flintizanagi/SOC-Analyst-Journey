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
