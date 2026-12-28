## 💾 Caso Real: Credenciales Hardcodeadas (Hardcoded Credentials)

**Escenario:** Empresa hackeada mediante robo de contraseñas. Un desarrollador senior confirma que las contraseñas están escritas directamente en el código fuente.

**Análisis de la Vulnerabilidad (CWE-798):**
*   Almacenar contraseñas en el código fuente expone las credenciales a cualquiera que tenga acceso al repositorio (desarrolladores, terceros, atacantes que comprometan el repo).
*   Dificulta la rotación de contraseñas: cambiarlas requiere modificar y volver a desplegar el código, lo que fomenta que se mantengan las mismas claves durante largos periodos.

**Posibles Vectores de Ataque:**
1.  Fuga del repositorio de código (público por error o comprometido).
2.  Ex-empleados que conservan copias del código.
3.  Ingeniería inversa (si es una app de escritorio/móvil).

**Medidas Correctivas (Best Practices):**
*   Eliminar inmediatamente las credenciales del código y del historial de Git (usando herramientas como `git-secrets` o `BFG Repo-Cleaner`).
*   Cambiar todas las contraseñas expuestas (rotación).
*   Implementar un gestor de secretos (Vault, AWS Secrets Manager) y variables de entorno para inyectar las credenciales en tiempo de ejecución.
