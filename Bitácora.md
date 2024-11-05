En la presente página se detallan las actividades realizadas por semana.

# Semana 1
Del 9 al 15 de septiembre, a partir de la entrega del plan de proyecto.

* 11/09: Asignación de las primeras historias de usuario mediante Pivotal Tracker

# Semana 2
Del 16 al 22 de septiembre

* 19/09: Entrega de los materiales por parte de la cátedra.

# Semana 3
Del 23 al 29 de septiembre

Esta semana no se avanzó con el proyecto. Nos dedicamos a realizar trabajos y entregas de otras materias.

# Semana 4
Del 30 de septiembre al 6 de octubre

Iniciando el proceso de instalación del Windows IoT Core en la Raspberry nos encontramos con que la herramienta IoT Dashboard necesaria ha sido descontinuada por Microsoft y ya no está disponible para su descarga [1].

![image](https://github.com/user-attachments/assets/3fda38d6-c615-42cb-bb91-d4c7131f6d89)

Aun así, ingresamos en diferentes páginas web en búsqueda de otro link de descarga para el mismo. Algunos de ellas fueron las siguientes:

https://www.majorgeeks.com/files/details/windows_10_iot_core_dashboard.html

https://learn.microsoft.com/en-sg/answers/questions/2070012/where-can-i-download-latest-windows-10-iot-core-pa

https://github.com/MicrosoftDocs/windows-iotcore-docs/blob/main/windows-iotcore/connect-your-device/IoTDashboard.md

https://windows-iot-core-dashboard.updatestar.com/es#google_vignette

https://windows-iot-core-dashboard.software.informer.com/versions/#google_vignette

https://www.softpedia.com/get/Programming/Other-Programming-Files/Windows-10-IoT-Core-Dashboard.shtml

Sin embargo, todas ellas hacían referencia al link de la página oficial que está caído o descargaban otra clase de archivos que no estaban relacionados a nuestra búsqueda.

Ante la falta del IoT Dashboard como herramienta de instalación, se exploraron diferentes alternativas para instalar Windows IoT Core en la Raspberry.

## Alternativa 1: Utilizar archivos disponibles en Archive.org
### Descripción
El objetivo era conseguir la versión 17763, que constituye la última versión estable de Windows Iot Core. Al no disponer de ella, se optó por utilizar las versiones más antiguas, 1607 y 1703, halladas en Archive.org [2][3].

Tras descargar y extraer la ISO correspondiente a Windows 10 IoT Core versión 1703, se identificaron los siguientes archivos:

- Windows_10_IoT_Core_ARM_Packages.msi
- Windows_10_IoT_Core_X64_Packages.msi
- Windows_10_IoT_Core_X86_Packages.msi 

Los cuales representan paquetes de instalación para diferentes arquitecturas (ARM, X64, y X86) de Windows 10 IoT Core. Dado que la Raspberry Pi 3 utiliza una arquitectura ARM, el archivo de interés es *Windows_10_IoT_Core_ARM_Packages.msi*

Posteriormente, se ejecutó el instalador y se procedió a dar siguiente en todas las opciones. Al finalizar, el instalador nos indicó la ubicación en donde se instaló la carpeta con los archivos. En nuestro caso: C:\Program Files (X86)\Windows kits.

### Resultado
Los archivos descargados eran del tipo formato *UUP* (Unified Update Platform), útiles solo para actualizar versiones existentes de Windows IoT Core. **Esta opción fue descartada.**

## Alternativa 2: Instalación mediante NOOBS
### Descripción
**NOOBS** (New Out Of the Box Software) es un instalador para dispositivos Raspberry Pi que facilita la instalación de diferentes sistemas operativos, incluido Windows 10 IoT Core, Raspbian y LibreELEC, entre otros.

Se procedió a realizar la instalación en base al video de referencia encontrado en Youtube. [4] La diferencia es que en el video se muestra la descarga de NOOBS a partir de la [página oficial de Raspberry Pi](https://www.raspberrypi.org/). Al observar que esta opción ya no se encontraba disponible, se procedió a descargar la herramienta mediante un repositorio en GitHub [5], el cual proporciona diferentes versiones de esta herramienta. Primero se intentó con la más actualizada que fue la 3.8.

Se formateó la tarjeta con SDcard descargada de https://www.sdcard.org/, seleccionando el sistema operativo compatible para realizar la descarga y utilizando las opciones por defecto.

Al momento de instalar los componentes en la Raspberry, se presentaron errores en 5 archivos diferentes:

![](https://github.com/user-attachments/assets/81246dae-0674-406d-92ca-ce66ccb8cfab)
![](https://github.com/user-attachments/assets/f4fe4109-9269-4817-b0d5-7ef51794b2dd)
![](https://github.com/user-attachments/assets/09bc5cf0-42f8-4c0d-bf59-b5a10c9b8b7e)
![](https://github.com/user-attachments/assets/d84d143c-2008-4de0-94dd-1782a9b66260)
![](https://github.com/user-attachments/assets/e602b5d7-3171-46a9-b637-8a8ac6173d71)

Cabe destacar, que al principio no visualizaremos todas las opciones disponibles de instalación. Para lograr esto debemos conectar nuestra Raspberry Pi a Internet, mediante el cable de Ethernet o WiFi. En este caso se optó por la segunda opción ya que el dispositivo cuenta con WiFi. Una vez conectado debemos esperar que cargue e inicialicen todas las opciones correctamente.

Se realizó esta prueba con diferentes versiones de NOOBS [6].

### Resultado
Con cada versión se presenciaron los mismos errores presentes en las imágenes. Por lo que se determinó que **esta alternativa no es viable**.

## Alternativa 3: Instalación mediante PINN
### Descripción
También se probó instalar mediante PINN [7] (similar a NOOBS pero más actualizada). El problema es que no trae el Windows IoT Core, solo tiene sistemas operativos exclusivos de Linux.

### Resultado
Esta opción de instalación **tampoco es viable**.

# Semana 5
Del 7 al 13 de octubre

## Alternativa 4: Construir FFU de Windows 10 IoT Core usando Windows ADK
### Descripción

Utilizando los paquetes de IoT Core para la versión 1703, seguimos la guía de manufacturación para Windows IoT Core detallada para la versión 1803 [8], pues no hallamos la documentación correspondiente a la 1703 o anteriores.

### Instalación de herramientas necesarias
Para comenzar, instalamos las herramientas necesarias indicadas por la guía [9], específicamente los paquetes de Windows IoT Core, [Windows Assessment and Deployment Kit (Windows ADK)](https://www.google.com/url?q=https://go.microsoft.com/fwlink/?linkid%3D2026036&sa=D&source=editors&ust=1728881930425857&usg=AOvVaw2_wVWpFkmgDZME2DdKlngt), los complementos de ADK de IoT Core (IoT Core ADK Add-Ons) y el BSP para la Raspberry 3.

Procedimos a descargar los paquetes de Windows 10 Iot Core para la versión 1703 [10]

Una vez completada la descarga vemos una imagen ISO:

![imagen1](https://github.com/user-attachments/assets/d4e5bbe4-5c14-4695-9ae8-4a8b1f8383e5)

Extraemos el contenido en una carpeta y visualizamos lo siguiente:

![imagen2](https://github.com/user-attachments/assets/378fe9a9-ab20-4507-85b9-2298f5f23ae7)

Nos interesa descargar los paquetes de Windows_10_IoT_Core_ARM_Packages.msi.

Ejecutamos el instalador, aceptamos las condiciones y clickeamos en instalar.

Veremos la ubicación de los paquetes instalados y damos en finalizar:

![imagen3](https://github.com/user-attachments/assets/cdbc491f-ea11-49d1-9a94-81763fcbe8e7)

Es importante que la versión del ADK se corresponda con la versión de los paquetes de IoT Core, por lo que en nuestro caso elegimos instalar la versión 1703, junto con sus respectivos complementos también provistos en el sitio de descarga del ADK [11].

![imagen4](https://github.com/user-attachments/assets/6bb382a3-e29b-4234-8c50-1ff0ce848442)

Abrimos el archivo “adksetup.exe” para comenzar con la instalación.
Elegimos la ubicación para guardar los componentes que se instalarán y damos en siguiente.

![imagen5](https://github.com/user-attachments/assets/a992bae8-d2f6-4e2d-8fc6-0df9993cff51)

Elegimos si queremos o no compartir datos con programas de Microsoft, luego le damos en siguiente nuevamente y aceptamos el contrato de licencia.

A continuación debemos dejar marcadas las opciones por defecto, además de marcar las opciones de “Herramientas de implementación” y “Diseñador de imágenes y configuraciones (ICD)”. Finalmente le damos a instalar.

![imagen6](https://github.com/user-attachments/assets/f71ff280-780b-4047-8b76-525f2d9311da)

Para instalar los complementos de IoT Core v3.2, clonamos/descargamos el repositorio de la herramienta [12].

Para finalizar con la instalación de las herramientas, descargamos el BSP para la Raspberry Pi 3 desde el enlace proporcionado por la guía [9]. Este proporciona un archivo zip que debemos descomprimir tras la descarga. (enlace disponible en [13])

![imagen7](https://github.com/user-attachments/assets/89223dcf-3380-414b-928c-f451c2ba411d)

Debemos destacar que no necesitaremos el panel de control de Windows 10 IoT Core, ya que está descontinuado y no está disponible para su descarga. Ya que el propósito de nuestra implementación es con fines académicos, no será necesario obtener el certificado de la firma de código, a menos que pensemos distribuir nuestra creación de la imagen ISO o modificar controladores propios de Windows.

Una vez realizados todos los pasos anteriores pasamos a la siguiente fase.

### Crear una imagen básica
Seguimos los pasos detallados en el laboratorio 1 de la misma guía [14].
Nos dirigimos a la carpeta en la que descargamos y extrajimos los complementos del ADK, en nuestro caso ubicados en: 
D:\DescargasChrome\iot-adk-addonkit-3.2.
Una vez dentro, nos dirigimos a la carpeta “Tools” y editamos el archivo ‘setOEM.cmd’ usando un editor de texto.

![imagen8](https://github.com/user-attachments/assets/0f92cdb5-6644-4b24-9584-0ee847ca49ce)

![imagen9](https://github.com/user-attachments/assets/be4eaa4d-7612-447b-ae06-d10e98e2fafe)

Aparecía un nombre por defecto pero decidimos cambiarlo por G1TDP2. Esto sólo requiere hacerse una vez.

![imagen10](https://github.com/user-attachments/assets/d6764ef7-3ffc-41a8-93b7-7823b9923c18)

Volviendo a la ruta “D:\DescargasChrome\iot-adk-addonkit-3.2”, ejecutamos como administrador el archivo “IoTCoreShell.cmd”.

Aparecerá lo siguiente:

![imagen11](https://github.com/user-attachments/assets/2602c7e4-a433-4d72-b4d2-9b062ee03497)

Le damos click en más información y luego en “Ejecutar de todas formas”.
Veremos lo siguiente a partir del cmd:

![imagen12](https://github.com/user-attachments/assets/c024384f-5e95-42fd-aad1-68da145dc3a6)

Deberíamos visualizar el nombre que le hemos asignado anteriormente. Luego escribimos “1” para elegir la arquitectura ARM que es la que utiliza la Raspberry.

![imagen13](https://github.com/user-attachments/assets/9fb39665-9250-4ff0-877b-9bca9c7244cc)

Desde el cmd abierto a partir del archivo “IoTCoreShell.cmd” nos dirigimos a la carpeta en la que hemos descomprimido los archivos del BSP para Raspberry. En nuestro caso “D:\DescargasChrome\rpibsp-wm”. Una vez allí, ejecutamos el archivo build.cmd, donde se presentó el siguiente error.

![imagen14](https://github.com/user-attachments/assets/9751940a-b97d-48e7-8ba9-0b3ba43a6bea)

A pesar del error previo, continuamos con los pasos de la guía y ejecutamos el comando “buildpkg All” pero nuevamente nos encontramos con otro error.

![imagen15](https://github.com/user-attachments/assets/e6867029-9020-4652-8648-65e3bee12c48)

A pesar de estos errores, procedimos con los pasos siguientes, creando el producto de prueba con el siguiente comando “newproduct ProductA rpi2”:

![imagen16](https://github.com/user-attachments/assets/9825bf54-d5bc-47a1-9715-f5ae357f96fe)

Esto nos creó la carpeta “ProductA” dentro de la carpeta “D:\DescargasChrome\iot-adk-addonkit-3.2\Source-arm\Products\ProductA”

Finalmente, tras ejecutar el comando “buildimage ProductA test” para crear la imagen de prueba se produjo el último error:

![imagen17](https://github.com/user-attachments/assets/859e8911-c9a7-4dfc-85a2-55d6dc3e1598)

Detalles del error dentro del archivo “D:\DescargasChrome\iot-adk-addonkit-3.2\Build\arm\ProductA_test.log:

Creating ProductA test Image
Build Start Time :  0:51:08,32
Building Packages with product specific contents
    Processing Registry.Version.pkg.xml
    Processing Custom.Cmd.pkg.xml
Creating Provisioning Package using D:\DescargasChrome\iot-adk-addonkit-3.2\Source-arm\Products\ProductA\prov\customizations.xml

Microsoft (C) Windows Imaging and Configuration Designer

ICD.exe: Build is in progress...
ICD.exe: El paquete se ha creado y copiado correctamente en la ruta de salida
    Processing Provisioning.Auto.pkg.xml
Creating Image...
"CreateImage ProductA test" failed with error 1”

### Resultado
A pesar de haber seguido los pasos indicados por la guía, el proceso de construcción de la imagen FFU para Windows 10 IoT Core presentó múltiples errores. A pesar de estos inconvenientes, algunos de los paquetes y configuraciones fueron generados correctamente, pero el paso final para la creación de la imagen resultó en un fallo.

## Alternativa 5: Instalación exitosa de Windows 10 IoT Core Mediante FFU Preconstruida
 
### Descripción
Basándonos en el video [15], se investigó que el archivo ‘Windows_IoT_Core_RPI2_BUILD.zip’ descargado de [16], contiene una imagen ISO con un instalador que nos provee con una imagen FFU ‘flash.ffu’ ya preconstruida.

Al finalizar la descarga veremos el siguiente archivo:

![imagen1](https://github.com/user-attachments/assets/071d40df-c48b-4050-95f9-ecd306b1c178)

Luego extraemos en una carpeta el contenido y obtendremos el siguiente instalador:

![imagen2](https://github.com/user-attachments/assets/831b26b6-39ed-4c98-a3bf-2463433d7466)

Solo debemos aceptar las condiciones e instalar normalmente. Al finalizar la descarga buscaremos el archivo “flash.FFU”. La ubicación del mismo estará indicada por el mismo instalador antes de finalizar la instalación. Por lo general se encuentra en:
‘C:\Archivos de programa (x86)\Microsoft IoT\FFU\RaspberryPi2’

![imagen3](https://github.com/user-attachments/assets/b27f15de-94e4-426a-97b2-75ea77eb6d26)

A continuación, conectamos nuestra tarjeta micro SD, previamente formateada en FAT32. Luego, abrimos el Windows PowerShell (x86), ejecutando como administrador y escribimos el comando “diskpart”:

![imagen4](https://github.com/user-attachments/assets/a979856c-042d-44d8-abbf-2c6ff9400841)

Ahora escribimos el comando “list disk” para visualizar los discos dentro de nuestro ordenador:

![imagen5](https://github.com/user-attachments/assets/503713ca-0321-49a1-abf0-ff9ef8daee87)

Luego de identificar el número de disco que fue asignado a nuestra tarjeta micro SD de 32 GB (en nuestro caso el “Disco 2”), salimos de la herramienta Diskpart con el comando 'exit' y sin cerrar el Windows Power Shell, escribimos el comando 'dism.exe /Apply-Image /ImageFile:"[A]" /ApplyDrive:\\\\.\PhysicalDrive[B] /SkipPlatformCheck' con los parámetros correspondientes. En 'A' se coloca la ubicación del archivo flash.ffu y en 'B' el número de disco (omitiendo los corchetes en ambos casos).

En nuestro caso, el comando completo fue:
'dism.exe /Apply-Image /ImageFile:"C:\flash.ffu" /ApplyDrive:\\\\.\PhysicalDrive2 /SkipPlatformCheck'

Luego de varios errores debido a que no hallaba la ruta especificada, pudimos solucionarlo al colocar el archivo FFU directamente en la ruta “C:\flash.ffu” y ejecutar el comando nuevamente. Tras el proceso de “Applying Image” se abrieron diferentes discos al finalizar, lo cual creemos que se debió a un error menor de Windows, pero el mismo no afectó el flash de la imagen.

![imagen6](https://github.com/user-attachments/assets/7d626b4d-1d39-46f8-8a51-774fdb2a0467)

Dentro del almacenamiento de la microSD veremos lo siguiente:

![imagen7](https://github.com/user-attachments/assets/ba1f4553-e96f-44b9-a3af-9084d550fd74)

Con esto concluye la instalación del sistema operativo dentro de nuestra Raspberry.

### Resultado

La instalación fue exitosa y permitió ejecutar Windows 10 IoT Core en la Raspberry Pi sin problemas. El sistema operativo se cargó correctamente desde la tarjeta microSD tras un tiempo de espera de aproximadamente 10 minutos, necesario para la configuración del dispositivo.

# Semana 6
Del 14 al 20 de octubre

# Semana 7
Del 21 al 27 de octubre

# Bibliografía
[1] Documentación del Panel de Windows 10 IoT Core: https://learn.microsoft.com/es-es/previous-versions/windows/iot-core/connect-your-device/iotdashboard

[2] Enlace a la versión de Windows 10 IoT Core 1607 (visitado el 09/10/2024): https://archive.org/details/windows-10-iot-core-version-1607

[3] Enlace a la versión de Windows 10 IoT Core 1703 (visitado el 09/10/2024): https://archive.org/details/en_windows_10_iot_core_version_1703_update_march_2017_arm_x86_x64_dvd_10216670

[4] Video de instalación de NOOBS (visitado el 09/10/2024): https://www.youtube.com/watch?v=7Zt52GG_kmE&list=WL&index=1&t=142s

[5] Repositorio en GitHub de NOOBS (visitado el 09/10/2024): https://github.com/raspberrypi/noobs

[6] Versiones de NOOBS desde el año 2013 hasta el 2022: https://downloads.raspberrypi.org/NOOBS/images/

[7] Repositorio de PINN: https://github.com/procount/pinn-os/tree/master/mctest

[8] Guía de manufacturación de IoT Core para v5.x: https://github.com/ms-iot/iot-adk-addonkit/blob/17134/Docs/iot-core-manufacturing-guide.md

[9] Get the tools needed to customize Windows IoT Core: https://github.com/ms-iot/iot-adk-addonkit/blob/17134/Docs/set-up-your-pc-to-customize-iot-core.md

[10] Paquetes oficiales de Windows 10 IoT Core para la versión 1703 build 15063: https://www.microsoft.com/en-us/download/details.aspx?id=55031

[11] Versiones de Windows ADK: https://learn.microsoft.com/en-us/windows-hardware/get-started/adk-install#other-adk-downloads

[12] Complementos de ADK para Windows 10: https://github.com/ms-iot/iot-adk-addonkit/releases/tag/v2.0

[13] Descarga de BSP para Raspberry Pi: https://github.com/ms-iot/iot-adk-addonkit/releases/download/v4.4/rpibsp-wm.zip

[14] Laboratorio 1: Crear una imagen básica: https://github.com/ms-iot/iot-adk-addonkit/blob/17134/Docs/create-a-basic-image.md

[15] Video de instalación de Windows IoT Core en Raspberry Pi 2 usando imagen ya construida: https://www.youtube.com/watch?v=jIoaWfG71EM&t=784s

[16] Descarga de la imagen ISO con el instalador de la imagen FFU de IoT Core: https://www.microsoft.com/en-us/download/details.aspx?id=53360