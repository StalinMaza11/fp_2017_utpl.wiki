
# Proceso de instalación de Java en:
## Windows

### Para la instalaciónes necesario descargar un archivo ejecutable disponible en la página de descarga manual de Java y que incluye todos los archivos necesarios para que el usuario realice la instalación completa. No es necesario permanecer conectado a Internet durante la instalación. El archivo puede copiarse también e instalarse en otro equipo que no tenga conexión a Internet.
* Vaya a la página de descarga del manual.
* Haga clic en Windows fuera de línea.
* Aparecerá el cuadro de diálogo Descarga de archivos y le pedirá que ejecute o guarde el archivo descargado.
* Haga clic en Guardar para descargar el archivo en el sistema local.
* Sugerencia: guarde el archivo en una ubicación conocida de su equipo; por ejemplo, en el escritorio.
* Cierre todas las aplicaciones, incluido el explorador.
* Haga doble clic en el archivo guardado para iniciar el proceso de instalación.
* Se iniciará el proceso de instalación. Haga clic en el botón Instalar para aceptar los términos de la licencia y continuar con la instalación.
* Necesita permisos de administrador para instalar Java en Microsoft Windows.
* Oracle colabora con empresas que ofrecen distintos productos. Es posible que el instalador le ofrezca la opción de instalar estos programas como parte de la instalación de Java. Una vez seleccionados los programas que desee, haga clic en el botón Siguiente para proseguir con el proceso de instalación.
* Se abrirán varios cuadros de diálogo con información para completar las últimas etapas del proceso de instalación; haga clic en Cerrar en el último cuadro de diálogo. Con esta acción se completará el proceso de instalación de Java.
## GNU/Linux
### Este procedimiento instala Java Runtime Environment (JRE) para plataformas Linux basadas en RPM de 64 bits, como Red Hat y SuSE, mediante un archivo binario RPM (.rpm) en la ubicación del sistema. Debe ser un usuario raíz para realizar esta instalación.
* Vaya a http://java.com y haga clic en el botón Descargar.
* Debe aceptar el acuerdo de licencia para poder descargar el archivo.
* Descargue y compruebe el tamaño del archivo de descarga para asegurarse de que ha descargado el paquete de software completo y que éste no está dañado. Antes de descargar el archivo, consulte su tamaño en bytes indicado en la página de descarga del sitio web. Una vez terminada la descarga, compare ese tamaño con el del archivo descargado para asegurarse de que son iguales.
### Las instrucciones que figuran a continuación son para la instalación de la versión Java 8 Update 73 (8u73). Si va a instalar una versión distinta, cambie el número de la versión según corresponda cuando escriba los comandos en el terminal. Ejemplo: para Java 8u79, sustituya 8u73 por 8u79. Tenga en cuenta que, como en el ejemplo anterior, el número de versión va a veces precedido por la letra u, y otras veces por un guion bajo, por ejemplo, jre1.8.0_73. 
* Para convertirse en usuario raíz, ejecute el comando su e introduzca la contraseña del superusuario.
* Cambie al directorio en el que desee efectuar la instalación. Escriba:
cd nombre_acceso_ruta_directorio
Por ejemplo, para instalar el software en el directorio /usr/java/ , escriba:
cd /usr/java
* Desinstale todas las instalaciones anteriores de los paquetes Java.
rpm -e nombre_paquete
* Instale el paquete.
rpm -ivh jre-8u73-linux-x64.rpm 
* Para actualizar un paquete:
rpm -Uvh jre-8u73-linux-x64.rpm ```_****_```
* Suprima el archivo .rpm si desea ahorrar espacio en el disco.
* Salga del shell de raíz. No es necesario reiniciar.
# Proceso de instalación de Phyton en:
## Windows
* Para esto ingresamos a la página oficial de Python (https://www.python.org/downloads/), y en la sección de descargas elegimos la plataforma Windows y descargamos el paquete de instalación de Python 2.7.7.
* Después de la descarga, damos doble click al archivo python-2.7.7.msi y lo instalamos en nuestra computadora, dando siguiente hasta llegar al botón de Finalizar.
* Para poder ejecutar python desde nuestro cmd, debemos de agregar python en las variables de entorno del sistema, para esto, debes dar clic derecho sobre el icono de Equipo->Propiedades y nos abrirá una ventana Sistema, buscamos la opción Configuración avanzada del sistema. Una vez situado ahí da clic en el botón “Variables de Entorno” y nos dirigimos a “Variables del sistema” y damos click en Path y en el campo Valor de la vatiable agregamos la ruta donde se instaló python. C:\Python27\;
* Damos clic en Aceptar hasta que salgas de esas ventanas.
* Finalmente abrimos la ventana de MS-DOS (cmd) de windows y escribimos la palabra python.
## GNU/Linux
* Vamos a la pagina web oficial   de Python  y descargamos un archivo con  la extensión .tar.xz
* El archivo que descargue es Python-3.5.1.tar.xz , creamos una carpeta llamada python35 y ponemos el archivo .tar.xz alli y luego lo descomprimimos
* Despues de descomprimido vamos abrir la terminal  e ingreasamos como superusuarios(root) que es escribiendo su y luego nos pide la contraseña
* Nos desplazamos en donde esta la caperta descomprimida que esta en cd python35/Python-3.5.1
*+Recuerden antes de hacer estos pasos tienes que tener todos los permisos,por eso al principio entramos como superusuarios para no tener problemas.
* Luego escribimos:
./configure
* Despues que se termine el proceso escribimos:
 make
* Despues escribimos:
 make install
