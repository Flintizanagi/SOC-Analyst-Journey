**Linux – Guía básica de línea de comandos**

**1. Abrir la terminal y conceptos básicos**
En Ubuntu puedes abrir la terminal desde el menú de aplicaciones o mediante Ctrl + Alt + T.
Término	Descripción
Terminal	Ventana donde introduces comandos.
Shell	Intérprete que ejecuta los comandos.
Prompt	Indicador que señala que puedes introducir instrucciones.
Directorio de trabajo	Directorio en el que te encuentras actualmente.
Importante: Linux distingue entre mayúsculas y minúsculas.

**2. Gestión del sistema y paquetes**
Permisos de administrador
Comando	Función
sudo	Ejecuta un comando con permisos de administrador.
sudo su	Abre una sesión como superusuario (root).
whoami	Muestra el usuario actual.
exit	Cierra la sesión actual.
Ejemplo:
sudo apt update
Ejecuta la actualización de la lista de paquetes con permisos de administrador.
Si utilizas sudo su, permanecerás como root hasta ejecutar exit. Es preferible utilizar sudo solo para los comandos que lo necesiten.
Gestión de paquetes con APT
APT es el gestor de paquetes utilizado en Ubuntu y otras distribuciones basadas en Debian.
Comando	Función
apt update	Actualiza la lista de paquetes disponibles.
apt upgrade	Actualiza los paquetes instalados.
apt full-upgrade	Actualiza el sistema gestionando cambios de dependencias y posibles eliminaciones.
apt install	Instala un paquete.
apt remove	Desinstala un paquete, conservando normalmente su configuración.
apt purge	Desinstala un paquete y elimina su configuración gestionada.
apt autoremove	Elimina dependencias que ya no son necesarias.
apt autoclean	Limpia paquetes antiguos de la caché.
Ejemplo de mantenimiento:
sudo apt update && sudo apt upgrade
•	&& ejecuta el segundo comando solo si el primero termina correctamente.
•	-y acepta automáticamente las confirmaciones.
Precaución: full-upgrade puede eliminar paquetes para resolver dependencias. Revisa los cambios propuestos antes de confirmar.

**3. Navegación por directorios
Consultar la ubicación y el contenido
Comando	Función
pwd	Muestra la ruta del directorio actual.
ls	Lista archivos y directorios.
ls -l	Muestra información detallada.
ls -a	Incluye archivos y directorios ocultos.
ls -la	Combina las opciones anteriores.
Cambiar de directorio
cd <ruta> permite desplazarte entre directorios.
Comando	Función
cd	Accede al directorio personal.
cd /	Accede al directorio raíz.
cd ..	Sube un nivel al directorio padre.
cd ../..	Sube dos niveles.
cd <ruta>	Accede al directorio indicado.
Ejemplo:
cd /home/usuario
cd ..
pwd
Rutas absolutas y relativas
•	Ruta absoluta: comienza por / y parte del directorio raíz. No depende de tu ubicación actual.
•	Ruta relativa: depende del directorio en el que te encuentras y no comienza por /.
Ejemplos:
cd /etc
cd ../../etc
Significado de los símbolos
Símbolo	Significado
/	Directorio raíz.
.	Directorio actual.
..	Directorio padre.
~	Directorio personal del usuario.

**4. Crear, mover, copiar y renombrar archivos y carpetas**
Crear archivos y directorios
Comando	Función
touch	Crea un archivo vacío si no existe; si existe, actualiza sus marcas de tiempo.
mkdir	Crea un directorio.
mkdir -p	Crea directorios anidados, incluidos los directorios padre necesarios.
Ejemplo:
mkdir -p proyectos/linux/practicas
touch proyectos/linux/practicas/notas.txt
Mover y renombrar
mv <origen> <destino> mueve archivos o directorios. También permite cambiar sus nombres.
mv notas.txt notas_antiguas.txt
mv notas_antiguas.txt proyectos/
Copiar archivos
cp <origen> <destino> crea una copia sin eliminar el original.
cp notas.txt copia_notas.txt
Nombres con espacios
Los espacios separan argumentos. Para trabajar con nombres que contienen espacios, utiliza comillas o una barra invertida.
mkdir "mis documentos"
mkdir mis\ archivos
Buena práctica: utiliza guiones (-) o guiones bajos (_) para evitar problemas con los espacios.
Atajos para escribir comandos
•	Flecha arriba y abajo: recuperan comandos del historial.
•	Flechas izquierda y derecha: desplazan el cursor.
•	Backspace: elimina el carácter situado a la izquierda.
•	Delete: elimina el carácter situado bajo el cursor.
________________________________________
**5. Eliminar archivos y directorios**
Comando	Función
rm	Elimina archivos.
rm -i	Solicita confirmación antes de eliminar.
rmdir	Elimina un directorio vacío.
rmdir -p	Elimina directorios vacíos y sus directorios padre vacíos.
rm -r	Elimina un directorio y todo su contenido.
Ejemplo:
rm -i archivo.txt
Precauciones:
•	rm no envía los archivos a la papelera.
•	rmdir solo elimina directorios vacíos.
•	rm -r elimina directorios y su contenido.
•	Comprueba siempre la ruta antes de eliminar.
•	Evita utilizar rm -rf si no estás completamente seguro de lo que estás eliminando.
Cuidado con los espacios y comodines:
rm t*
Elimina los elementos cuyo nombre comienza por t.
En cambio:
rm t *
Intenta eliminar el archivo t y también todos los elementos que coincidan con * en el directorio actual.

**6. Visualizar y editar archivos**
Mostrar contenido
Comando	Función
cat	Muestra o concatena archivos.
less	Visualiza archivos página por página.
nano	Abre un editor de texto en la terminal.
Ejemplo:
cat archivo.txt
Para archivos extensos, less permite desplazarse por el contenido sin mostrarlo todo de golpe. Pulsa q para salir.
Editar con Nano
nano archivo.txt
Atajos principales:
Atajo	Función
Ctrl + O	Guarda el archivo.
Ctrl + X	Cierra Nano.
Ctrl + W	Busca texto.
Ctrl + K	Corta una línea.
Ctrl + U	Pega una línea cortada.
Si el archivo no existe, puedes crearlo al guardar los cambios.

**7. Redirección, comodines y canalizaciones**
Redirección de salida
Permite guardar la salida de un comando en un archivo.
Operador	Función
>	Crea o sobrescribe el archivo.
>>	Añade contenido al final del archivo.
Ejemplo:
echo "Primera línea" > notas.txt
echo "Segunda línea" >> notas.txt
echo muestra texto por pantalla. Combinado con la redirección, permite escribir texto en archivos.
Caracteres comodín (Wildcards)
Permiten seleccionar archivos utilizando patrones en sus nombres.
Comodín	Significado
?	Representa exactamente un carácter.
*	Representa cero o más caracteres.
Ejemplo:
cat test_?.txt
Puede mostrar archivos como test_1.txt o test_a.txt.
Precaución: comprueba qué archivos coinciden con un comodín antes de utilizarlo junto con operaciones de escritura o eliminación.
Canalizaciones (Pipe)
El operador | conecta comandos: la salida de uno se convierte en la entrada del siguiente.
ls /etc | wc -l
•	ls /etc: lista el contenido del directorio.
•	|: envía la salida al siguiente comando.
•	wc -l: cuenta las líneas recibidas.
Comandos para manipular texto
Comando	Función
wc	Cuenta líneas, palabras y caracteres.
sort	Ordena líneas alfabéticamente.
uniq	Elimina líneas duplicadas consecutivas.
Ejemplo combinado:
sort archivo.txt | uniq | wc -l
1.	sort ordena las líneas.
2.	uniq elimina las repeticiones consecutivas.
3.	wc -l cuenta las líneas restantes.
Importante: uniq solo detecta duplicados consecutivos. Por eso se utiliza sort antes, para agrupar las líneas iguales.

**8. Archivos ocultos y buenas prácticas**
Archivos y directorios ocultos
En Linux, los nombres que comienzan por un punto (.) se consideran ocultos. Se utilizan habitualmente para almacenar configuraciones y datos personales.
Ejemplo:
mv archivo.txt .archivo.txt
El archivo pasa a tener un nombre oculto.
Para mostrar archivos ocultos:
ls -a
Visualizar directorios con Tree
tree permite representar la estructura de directorios en forma de árbol.
Instalación:
sudo apt install tree
Comando	Función
tree	Muestra la estructura de directorios.
tree -a	Incluye archivos y directorios ocultos.
Sensibilidad a mayúsculas y minúsculas
Linux distingue entre mayúsculas y minúsculas. Estos nombres representan archivos diferentes:
a.txt
A.TXT
A.txt
Buenas prácticas para nombrar archivos
•	Utilizar preferentemente letras minúsculas.
•	Utilizar números cuando sea necesario.
•	Separar palabras mediante guiones (-) o guiones bajos (_).
•	Evitar espacios.
•	Evitar caracteres especiales y puntuación innecesaria.
•	Mantener una nomenclatura coherente.
Ejemplos recomendados:
mi_archivo.txt
registro_sistema.log
proyecto-linux
configuracion_red.txt
Importante: los archivos ocultos no tienen protección especial. Simplemente comienzan por un punto y no aparecen en los listados normales de ls.

**9. Documentación y ayuda**
Comando man
Muestra el manual de un comando y permite consultar sus opciones y funcionamiento.
man ls
Puedes sustituir ls por cualquier otro comando para consultar su manual.
Para salir, pulsa q.
Consejo: las páginas de manual suelen ser técnicas y concisas. Son útiles para consultar el significado de opciones concretas.

**10. Seguridad y limpieza del entorno**
Seguridad al utilizar privilegios administrativos
El superusuario root tiene permisos para modificar o eliminar prácticamente cualquier archivo del sistema. Por eso, un comando incorrecto ejecutado como administrador puede provocar daños importantes.
Recomendaciones:
•	Utiliza sudo únicamente cuando sea necesario.
•	Evita trabajar habitualmente como root.
•	No ejecutes comandos encontrados en Internet sin comprender qué hacen.
•	Comprueba los comandos que descargan archivos, modifican permisos o añaden repositorios externos.
•	Siempre que sea posible, instala programas desde los repositorios oficiales.
•	Revisa las operaciones propuestas por APT antes de confirmar cambios importantes.
Preparar un entorno de prácticas
Es recomendable practicar en una carpeta temporal para evitar modificar archivos importantes.
mkdir -p /tmp/tutorial
cd /tmp/tutorial
Puedes utilizar este directorio para practicar la creación, copia, modificación y eliminación de archivos.
Limpiar el entorno de prácticas
Antes de eliminarlo, comprueba tu ubicación y asegúrate de que la ruta es correcta.
rm -r /tmp/tutorial
Este comando elimina el directorio de prácticas y todo su contenido.
Para cerrar la sesión de la shell, utiliza exit o el atajo Ctrl + D.

**11. Resumen rápido de comandos**
Comando u operador	Función
sudo	Ejecuta comandos como administrador.
sudo su	Abre una sesión como root.
whoami	Muestra el usuario actual.
exit	Cierra la sesión actual.
apt	Gestiona paquetes del sistema.
pwd	Muestra el directorio actual.
ls	Lista archivos y directorios.
cd	Cambia de directorio.
touch	Crea archivos vacíos.
mkdir	Crea directorios.
mv	Mueve o renombra elementos.
cp	Copia archivos.
rm	Elimina archivos.
rmdir	Elimina directorios vacíos.
cat	Muestra o concatena archivos.
less	Visualiza archivos página por página.
nano	Edita archivos de texto.
echo	Muestra texto por pantalla.
wc	Cuenta líneas, palabras y caracteres.
sort	Ordena líneas.
uniq	Elimina duplicados consecutivos.
tree	Muestra la estructura de directorios.
man	Abre el manual de un comando.
>	Redirige sobrescribiendo.
>>	Redirige añadiendo contenido.
|	Conecta comandos.
?	Comodín de un carácter.
*	Comodín de cero o más caracteres.
.	Directorio actual.
..	Directorio padre.
~	Directorio personal.

**12. Precauciones importantes**
•	Comprueba tu ubicación con pwd antes de manipular archivos.
•	Recuerda que las rutas relativas dependen de tu ubicación actual.
•	Ten cuidado con > porque sobrescribe archivos existentes.
•	Utiliza >> para conservar el contenido anterior.
•	Comprueba las rutas antes de utilizar rm.
•	Ten especial cuidado al combinar comodines con comandos de eliminación.
•	Utiliza rm -i cuando necesites confirmación.
•	Respeta las mayúsculas y minúsculas.
•	Evita trabajar habitualmente como root.
•	Revisa las operaciones propuestas por APT antes de confirmar cambios importantes.
•	Practica inicialmente en /tmp/tutorial para evitar modificar archivos importantes.

