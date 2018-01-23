# ¡Bienvenido al wiki de NEBackup!

## Esquema:
![Esquema](https://raw.githubusercontent.com/jsamaniegog/nebackup/master/Esquema.png)

## Requisitos:
* GLPI, por supuesto.
* Un servidor TFTP (Asegúrese de que el servicio está iniciado). Debe activar las opciones que le permitan crear directorios en las peticiones entrantes, en caso contrario deberá crear las rutas manualmente. También la opción que permita sobrescribir los archivos ya existentes sino obtendrá un error cuando el archivo ya exista. A partir de la versión 2.2.0 puede optar por otros protocolos como: FTP, SFTP, SCP o RCP (véase [Configuraciones adicionales según protocolo](https://github.com/jsamaniegog/nebackup/wiki/Wiki-en-Espa%C3%B1ol#configuraciones-adicionales-seg%C3%BAn-protocolo)).
* Comandos Net-SNMP. (Instalar en CentOS: **yum install net-snmp**)
* Si desea descargar los archivos desde la página de "Dispositivos de red", debe instalar el cliente tftp en el servidor GLPI. (En CentOS: **yum install tftp**).
* Version >= 2.0.0: para realizar copias de los switches HP Procurve debe instalar el cliente telnet en el servidor GLPI. (En CentOS: **yum install telnet**)
* Configuración según protocolos

## Advertencias:
* Este plugin solo ha sido probado en un servidor GLPI con linux (concretamente con CentOS 7).
* Si instalas el cliente tftp y el servicio tftp está caído obtendrás un tiempo de espera agotado, y la página de equipamiento de red tardará más tiempo en cargar. Si tú servidor no está activo lo mejor es que elimines la configuración de la entidad correspondiente.

## Pasos para instalar:

1. Descargue [Last Release](/jsamaniegog/nebackup/releases/latest).
2. Descomprima la carpeta y súbala al servidor GLPI en la carpeta glpi/plugins/. Nombre la carpeta como «nebackup».
3. Vaya a la configuración de complementos(plugins) y presione **Instalar y Activar**.
4. Haga clic en el nombre del complemento o en el menú **Configuración > NEBackup** (la segunda opción no funciona con la versión 0.90 de GLPI) y configure NEBackup con sus preferencias.
5. Vaya a la página de entidades, seleccione su entidad y haga clic en la pestaña NEBackup, luego escriba el nombre de su servidor TFTP, la comunidad de sus switches (Comunidad de Lectura/Escritura SNMP, ejemplo: private) y si se aplica a entidades hijas o no. Haga clic en el botón Añadir para guardar.
6. Vaya a Tareas automáticas y seleccione la tarea nebackup. Ejecútelo y compruebe si los archivos se generan en el servidor.
7. Busque un switch en GLPI del que tenga copia, verá en la parte inferior el enlace para descargar el archivo.

## Actualizaciones:
* [2.0.0] La nueva opción "Usar autentificación SNMP de FusionInventory" permite establecer la comunidad SNMP por switch en lugar de por entidad.
* [2.0.0] Añadido soporte para switches HP Procurve a través de telnet. Para su configuración se añade un nuevo campo en la configuración de la entidad o se usa la autentifiación SNMP de FusionInventory si tenemos activada la opción "Usar autentificación SNMP de FusionInventory". Si se escoge la segunda opción la comunidad SNMP se utilizará como contraseña telnet. El usuario utilizado en cualquier caso es admin (actualización 2.2.0 actualiza este uso).
* [2.1.3] Añadida opción para seleccionar los diferentes estados para los que se hace la copia, además de estado vacío que se hace siempre.
* [2.2.0] Posibilidad de seleccionar otros protocolos como: ftp, sftp, scp y rcp.
* [2.2.0] Usuario y contraseña de Telnet para HP Procurve configurable a nivel de entidad y de equipamiento de red.

## Notificaciones:
* Ir a: Configuración > Notificaciones > Notificaciones.
* Buscar la notificación: "NEBackup errors" y dentro de esta la pestaña "Destinatarios".
* Buscar los destinatarios necesarios y guardar cambios.

## Configuraciones adicionales según protocolo:
* Para tftp:
  - No necesita de usuario ni contraseña.

* Para ftp:
  - Necesario usuario y contraseña.
  - Necesario crear la estructura de carpetas en el servidor si no activa la opción «Crear directorios».

* Para scp, sftp:
  - Necesario usuario y contraseña.
  - Necesario copiar id_rsa.pub de GLPI en authorized_keys del servidor para descarga de archivos.
  - Necesario crear la estructura de carpetas en el servidor si no activa la opción «Crear directorios».

* Para rcp:
  - Usuario necesaria, contraseña no necesaria.
  - Añadir host GLPI y usuario apache(o el que sea según tu servidor web) a fichero .rhosts.
  - [PENDIENTE DE REVISAR] Por algún motivo las pruebas realizadas dan un error cuando especificas la ruta y es necesario modificar el parámetro de configuración «Ruta raíz en el servidor» a blanco para que guarde el archivo sin directorio.
  - Necesario crear la estructura de carpetas en el servidor si no activa la opción «Crear directorios».
  - Necesario rsh para crear directorios automáticamente.

* Posibles errores vistos en «error_log»:
  - `Permission denied, please try again. Permission denied, please try again. Permission denied (publickey,gssapi-keyex,gssapi-with-mic,password)`: es necesario copiar id_rsa.pub de GLPI al authorized_keys del servidor para descarga de archivos.
  - `Error in packet.`
`Reason: inconsistentValue (The set value is illegal or unsupported in some way)`
`Failed object: SNMPv2-SMI::enterprises.9.9.96.1.1.1.1.2.?`: el equipo de red no soporta el protocolo.

# NOTAS
* NEBackup sólo guarda una copia de la configuración del switch en un servidor, este archivo se sobrescribe en cada copia, si desea una copia de seguridad incremental y las versiones de restauración del archivo, utilice un software de copia de seguridad sobre estos archivos.
* HP Procurve solo se soporta vía TFTP, por lo tanto si se tiene una infraestructura heterogénea con Cisco y HP es necesario utilizar un servidor TFTP ya que no se pueden configurar protocolos y servidores independientes según el fabricante.