# 🐧 Linux – Guía Básica de Línea de Comandos

Esta guía recopila los comandos esenciales de Linux para la navegación, gestión de archivos y administración básica del sistema. Es un recurso fundamental para el trabajo diario en un SOC (análisis de logs, revisión de archivos, etc.).

> **⚠️ Regla de oro:** Linux distingue entre **mayúsculas y minúsculas** (`archivo.txt` no es lo mismo que `Archivo.txt`).

## 1. Conceptos Básicos
*   **Terminal:** La ventana donde introduces los comandos.
*   **Shell:** El intérprete que ejecuta los comandos (ej. Bash).
*   **Prompt:** El indicador que señala que el sistema está listo para recibir instrucciones.
*   **Directorio de trabajo:** La carpeta en la que te encuentras actualmente.

## 2. Gestión del Sistema y Paquetes
### Permisos de Administrador
*   `sudo <comando>`: Ejecuta un comando con permisos de superusuario (root).
*   `sudo su`: Abre una sesión persistente como superusuario (se sale con `exit`).
*   `whoami`: Muestra el usuario actual.
*   `exit`: Cierra la sesión actual o la terminal.

### Gestión de paquetes (APT - Ubuntu/Debian)
*   `apt update`: Actualiza la lista de paquetes disponibles.
*   `apt upgrade`: Actualiza los paquetes instalados.
*   `apt install <paquete>`: Instala un paquete.
*   `apt remove <paquete>`: Desinstala un paquete (conserva configuración).
*   `apt autoremove`: Elimina dependencias que ya no son necesarias.
*   `apt autoclean`: Limpia paquetes antiguos de la caché.

**Ejemplo de mantenimiento completo:**
```bash
sudo apt update && sudo apt upgrade -y
(El && ejecuta el segundo comando solo si el primero termina bien. El -y acepta las confirmaciones automáticamente).
3. Navegación por Directorios

    pwd: Muestra la ruta del directorio actual (Print Working Directory).

    ls: Lista archivos y directorios.

    ls -l: Muestra información detallada (permisos, fechas, tamaño).

    ls -a: Incluye archivos ocultos (que empiezan por un punto).

    ls -la: Combina las dos opciones anteriores.

Cambiar de directorio (cd)

    cd: Accede al directorio personal (home).

    cd /: Accede al directorio raíz.

    cd ..: Sube un nivel al directorio padre.

    cd ../..: Sube dos niveles.

    cd <ruta>: Accede al directorio indicado.

    Rutas Absolutas vs. Relativas:

        Absoluta: Comienza siempre por / (ej. /etc/nginx). No depende de dónde estés.

        Relativa: Depende de tu ubicación actual (ej. ../etc o carpeta_actual).

4. Crear, Mover, Copiar y Renombrar

    touch <archivo>: Crea un archivo vacío o actualiza su fecha de modificación.

    mkdir <directorio>: Crea un directorio.

    mkdir -p <ruta/entera>: Crea directorios anidados (padre e hijo) a la vez.

    mv <origen> <destino>: Mueve archivos o directorios. También sirve para renombrar.

    cp <origen> <destino>: Copia archivos o directorios.

    Nombres con espacios: Usa comillas o barra invertida para evitar errores.
    mkdir "mis documentos" o mkdir mis\ documentos.
    Buena práctica: Usa guiones (-) o guiones bajos (_).

5. Eliminar Archivos y Directorios

    rm <archivo>: Elimina un archivo (¡no va a la papelera!).

    rm -i <archivo>: Pide confirmación antes de eliminar.

    rmdir <directorio>: Elimina un directorio vacío.

    rm -r <directorio>: Elimina un directorio y todo su contenido recursivamente.

    ⚠️ Cuidado con los comodines:
    rm t* elimina todos los archivos que empiezan por 't'.
    rm t * intenta borrar el archivo 't' y TODO lo demás. Revisa siempre qué vas a borrar.

6. Visualizar y Editar Archivos

    cat <archivo>: Muestra todo el contenido del archivo por pantalla.

    less <archivo>: Visualiza archivos largos página por página (tecla q para salir).

    nano <archivo>: Abre el editor de texto en la terminal.

Atajos en Nano:

    Ctrl + O: Guardar.

    Ctrl + X: Salir.

    Ctrl + W: Buscar texto.

7. Redirección, Comodines y Tuberías (Pipes)
Redirección (> y >>)

    >: Crea un archivo o sobrescribe su contenido.

    >>: Añade contenido al final del archivo sin borrar lo anterior.

Ejemplo:
bash

echo "Primera línea" > notas.txt
echo "Segunda línea" >> notas.txt

Comodines (Wildcards)

    ?: Representa exactamente un carácter. (test_?.txt busca test_1.txt).

    *: Representa cero o más caracteres. (*.log busca todos los logs).

Tuberías (Pipe |)

Conecta la salida de un comando con la entrada del siguiente.

    ls /etc | wc -l: Lista el contenido de /etc y se lo pasa a wc -l (que cuenta las líneas). Devuelve el número de archivos.

Comandos de manipulación de texto

    wc: Cuenta líneas, palabras y caracteres.

    sort: Ordena líneas alfabéticamente.

    uniq: Elimina líneas duplicadas consecutivas. (Se suele usar con sort primero).

Ejemplo:
bash

sort archivo.txt | uniq | wc -l

8. Archivos Ocultos y Buenas Prácticas

    En Linux, los archivos ocultos empiezan por un punto (ej. .bashrc). No tienen protección especial, simplemente ls no los muestra por defecto. Usa ls -a para verlos.

    Buenas prácticas para nombrar:

        Usar minúsculas.

        Usar guiones o guiones bajos (mi_archivo.txt).

        Evitar espacios y caracteres especiales.

        Mantener una nomenclatura coherente.

9. Documentación y Ayuda

    man <comando>: Muestra el manual de uso del comando (ej. man ls). Tecla q para salir.

10. Seguridad y Limpieza

    Cuidado con sudo: El usuario root tiene poder absoluto. Un comando mal escrito puede romper el sistema. Usa sudo solo cuando sea necesario.

    Entorno de pruebas: Practica siempre en carpetas temporales para no romper nada.
    bash

    mkdir -p /tmp/tutorial
    cd /tmp/tutorial
    # ... practicar aquí ...
    rm -r /tmp/tutorial # Limpiar al terminar

11. Resumen Rápido de Comandos
Comando	Función	Comando	Función
sudo	Ejecutar como admin	cat	Mostrar contenido
whoami	Usuario actual	less	Paginar contenido
pwd	Directorio actual	nano	Editor de texto
ls	Listar contenido	echo	Imprimir texto
cd	Cambiar directorio	wc	Contar líneas/palabras
touch	Crear archivo vacío	sort	Ordenar líneas
mkdir	Crear directorio	uniq	Quitar duplicados
mv	Mover / Renombrar	man	Manual del comando
cp	Copiar	>	Redirigir (sobrescribir)
rm	Eliminar	>>	Redirigir (añadir)
rmdir	Eliminar vacío	|	Tubería (Pipe)
