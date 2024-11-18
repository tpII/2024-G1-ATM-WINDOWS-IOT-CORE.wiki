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

### - Instalación de herramientas necesarias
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

### - Crear una imagen básica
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

## Alternativa 5: Instalación exitosa de Windows 10 IoT Core versión 1607 compilación 14393 mediante FFU preconstruida
 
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

## Instalación de Visual Studio 2015

### Descripción
Contamos con la versión de Windows 10 IoT Core 1607 y número de compilación 14393. A partir de las especificaciones del sistema operativo instalado, se detallaba que Visual Studio 2015 Update 3, contaba con el soporte necesario para dicha compilación.  
Se procede a descargar este entorno de desarrollo a partir del sitio oficial de Microsoft. [17]

Puede iniciar la descarga automáticamente clickeando en [18].

Una vez finalizada la descarga, ejecutamos el instalador:

![vs2015](https://github.com/user-attachments/assets/701d758a-9fa5-4449-885c-de2844f01ecf)

El sistema detectará si ya existe una instalación previa de Visual Studio 2015 (ya sea la versión base o alguna actualización anterior). En caso afirmativo, el instalador actualizará automáticamente todas las herramientas, bibliotecas y componentes a la versión Update 3.
Se procede a realizar la instalación aceptando los permisos de administrador requeridos.

![imagen1](https://github.com/user-attachments/assets/9e769b92-5d97-4b21-85f6-6e6b0f300fe3)

Al visualizar el siguiente error, lo recomendable es seleccionar la opción “Download packages from the internet” para que el instalador descargue automáticamente los archivos faltantes o dañados.

![imagen2png](https://github.com/user-attachments/assets/360a7703-82e3-459c-ba3f-49ad799e232d)

Después de varios intentos con distintas opciones y de omitir la búsqueda de los paquetes dañados, el proceso llegó a un punto en el que no fue posible continuar, sin importar la opción seleccionada.

![imagen3](https://github.com/user-attachments/assets/ec1b7258-de24-4e4e-ae82-2ad0f071f9a0)

### Resultado
A pesar de intentar la instalación de Visual Studio 2015 Update 3 desde el instalador oficial y de probar distintas opciones para reparar o descargar los paquetes dañados, el proceso no pudo completarse exitosamente. Cada intento resultó en un error que impidió la instalación, sin importar las opciones seleccionadas.

## Instalación de Visual Studio Community 2022

### Descripción
Dado que no fue posible obtener versiones anteriores, optamos por instalar la última versión disponible Visual Studio Community 2022 desde el sitio oficial de Microsoft. [19]

![imagen4](https://github.com/user-attachments/assets/181216ab-257d-4bb3-93d0-ccfe9e0a4a58)

Antes de seguir con la instalación, añadimos las siguientes herramientas:

![imagen5](https://github.com/user-attachments/assets/4b58a035-99e2-4b68-bbbf-6770f98f6bfa)

### Resultado
La instalación de Visual Studio Community 2022 se completó con éxito, y las herramientas adicionales se integraron correctamente al entorno. Aún así, es recomendable monitorear la compatibilidad del proyecto con Visual Studio 2022, dado que ciertas funciones o bibliotecas específicas podrían comportarse de manera diferente en comparación con la versión recomendada.

# Semana 7
Del 21 al 27 de octubre

## Instalación de Windows 11 para arquitectura ARM

### Descripción
Considerando la posibilidad de probar un sistema operativo no específicamente diseñado para IoT, decidimos realizar una prueba de funcionamiento en la Raspberry Pi integrando Windows 11.

Descargamos la herramienta para crear una imagen ISO para Raspberry desde la página Wordproject. [20]

Debemos asegurarnos de cumplir con los requisitos mencionados en el sitio web para poder seguir con la descarga e instalación de Windows 10. Seleccionamos la opción “Download version 2.3.1”.

![imagen6](https://github.com/user-attachments/assets/7f0d6a00-ec76-4238-ade0-2f376acc87f4)

Extraemos el contenido en una carpeta:

![imagen7](https://github.com/user-attachments/assets/5b66a7cf-c77e-41ec-a532-5b73046e97b2)

Ahora nos dirigimos al sitio web de UUP dump. [21]


Elegimos la opción “arm64” que está incluida en  “Latest Public Release build”.

![imagen8](https://github.com/user-attachments/assets/f2f4c4d7-fa5e-4b02-ab38-871f8a11f695)

Seleccionamos la última versión estable de Windows que aparezca, en nuestro caso:

![imagen9](https://github.com/user-attachments/assets/96ae0cba-6988-4c2d-bb50-e9856769ea47)

Elegimos el idioma y damos “Next”.

![imagen10](https://github.com/user-attachments/assets/d976860b-e50c-4b0f-a760-7b7dbf009ec0)

Seleccionamos la versión Pro y desmarcamos la versión Home.

![imagen11](https://github.com/user-attachments/assets/fbc5fe6c-c196-4d89-83bb-de8a1d13a1a8)

Dejamos marcadas solamente las opciones que se presentan a continuación y clickeamos en “Create download package” para que empiece la descarga del paquete:

![imagen12](https://github.com/user-attachments/assets/d3407665-5baf-4bfb-848b-349d90892fc0)

Al finalizar la descarga, extraemos el contenido del archivo en una carpeta.

![imagen13](https://github.com/user-attachments/assets/53156334-0734-46c9-af34-4242ad5a3bd3)

Ingresamos dentro de la carpeta extraída y ejecutaremos como administrador el archivo “uup_dowload_windows.cmd”.

![imagen14](https://github.com/user-attachments/assets/3a779c5c-3ab8-4b0d-ac19-398c127aa23b)

En caso de visualizar una advertencia de seguridad “Windows protegió su PC”, solo debemos hacer click en “Más información” y luego en “Ejecutar de todas formas”. A partir de este momento se abrirá la terminal de comandos (cmd) de Windows, y comenzará la instalación de los componentes necesarios. Este proceso puede tardar un tiempo considerable (en nuestro caso, aproximadamente 3 horas y media) dependiendo de la velocidad de nuestro ordenador. Es importante no cerrar la terminal hasta que la instalación haya finalizado exitosamente.

![imagen15](https://github.com/user-attachments/assets/4668b1ce-6a83-4c94-a4ff-1f30d1dab375)

Al finalizar la operación deberemos visualizar lo siguiente:

![imagen16](https://github.com/user-attachments/assets/78cc1d71-8b26-4687-bdca-cde7f9d076aa)

Regresamos a la carpeta que habíamos extraído al principio con el creador de imágenes para nuestra Raspberry y ejecutamos el archivo WoR.exe.

![imagen17](https://github.com/user-attachments/assets/1e698c2a-b965-4860-aaee-5266b2fc5245)

A continuación colocaremos nuestra micro SD que previamente ha sido formateada en formato FAT32.

Seleccionamos el idioma:

![imagen18](https://github.com/user-attachments/assets/e5b91448-e930-42dd-8965-0438a29685e3)

Elegimos nuestra micro SD para almacenar el sistema operativo y el modelo de Raspberry que tenemos:

![imagen19](https://github.com/user-attachments/assets/0ca7d3a9-507e-4ab0-9759-a74b04d7c3f6)

Seleccionamos la imagen ISO que se nos ha creado luego de ejecutar el archivo “uup_dowload_windows.cmd” dentro de esa misma carpeta y esperamos que se monte la imagen.

![imagen20](https://github.com/user-attachments/assets/718db13f-1876-4850-86d2-8bc3a071383b)

Aceptamos las condiciones de la licencia las veces que aparezca (dos veces en nuestro caso), y finalmente hacemos click en instalar:

![imagen21](https://github.com/user-attachments/assets/bbea977f-289c-4f69-97c0-38361d2590f6)

Verificamos que todo el contenido esté dentro de nuestra micro SD y ya tenemos todo listo para colocarla en nuestra Raspberry.

![imagen22](https://github.com/user-attachments/assets/900c87cf-803d-42da-a068-2a311975a16b)

Después de varios intentos de instalación y tras esperar aproximadamente una hora en el proceso, se llega a la parte de configuración del idioma. Sin embargo, el sistema deja de responder, se reinicia automáticamente y comienza el proceso desde el principio. Una posible causa de este problema es que Windows 11 requiere un mínimo de 4 GB de RAM para funcionar correctamente, mientras que nuestra Raspberry Pi solo cuenta con 1 GB de RAM.

Esto es lo que observamos cada vez que volvía a reiniciarse el sistema operativo:

![imagen23](https://github.com/user-attachments/assets/81295118-672b-4d15-a47c-127c7a0e8f48)

### Resultado
Windows 11 no logró funcionar correctamente en la Raspberry Pi. Una posible causa es que el sistema operativo requiere al menos 4 GB de RAM, mientras que la Raspberry Pi utilizada solo tiene 1 GB de RAM. Además, se observó un símbolo de advertencia relacionado con la alimentación adicional, aunque según varios foros, esto no afecta al rendimiento del sistema. Debido a las limitaciones de hardware, se evaluará la opción de probar la versión "Home" de Windows 11, ya que la versión "Pro" incluye funciones adicionales.

## Instalación de la última versión de Windows 10 para arquitectura ARM

### Descripción
Escribimos en la barra de búsqueda de UUP dump [21] “Windows 10 22h2” para que nos aparezcan las últimas versiones de Windows 10. Seleccionamos la última versión disponible para arquitectura ARM y repetimos todo el procedimiento descrito anteriormente para la preparación del sistema operativo Windows 11 ARM.

![imagen24](https://github.com/user-attachments/assets/3c7a695b-9377-4125-9e0f-13c979ddd36e)

### Resultado
A pesar de seguir el mismo procedimiento que para la instalación de Windows 11, el sistema operativo nunca inició. Después de más de 6 horas de espera, no se logró completar el arranque del sistema. Podría decirse que la Raspberry Pi no es capaz de soportar adecuadamente esta versión de Windows 10 debido a limitaciones de hardware.

# Semana 8
Del 28 de octubre al 3 de noviembre

## Instalación de Windows 10 IoT Core versión 1703 compilación 15063

### Descripción
Se descarga el archivo a partir del sitio oficial de Microsoft. [22]
Se siguen exactamente los mismos pasos realizados para la versión 1607 compilación 14393 (Alternativa 5: Instalación exitosa de Windows 10 IoT Core versión 1607 compilación 14393 mediante FFU preconstruida).

### Resultado
La instalación fue exitosa y permitió ejecutar Windows 10 IoT Core en la Raspberry Pi sin problemas.

## Pruebas de Windows 10 IoT Core versión 1607

### Descripción
Al intentar usar la terminal dentro de la Raspberry Pi, se presentó un problema que indicaba la necesidad de habilitar los comandos ejecutándolos como administrador. Sin embargo, esto no fue posible directamente en el dispositivo, ya que no hay forma de abrir la terminal con privilegios de administrador desde la Raspberry Pi. El mensaje sugirió que esta acción debía realizarse externamente, ya sea a través de Windows Device Portal o PowerShell. Al intentar resolverlo mediante Windows Device Portal, no se logró con éxito ya que esta versión no contaba con la interfaz necesaria para realizar la configuración por este método, por lo que se optó por utilizar PowerShell.

![imagen25](https://github.com/user-attachments/assets/ce79e58d-1c58-4d9c-9a91-4c1d7178c5c4)

Se presentaron diferentes errores al realizar la conexión con el dispositivo:

![imagen26](https://github.com/user-attachments/assets/bbef28df-7911-45dc-8e69-f71c5ab52c03)

![imagen27](https://github.com/user-attachments/assets/a1d10cfa-f302-4d43-b00d-d02dec820731)

![imagen28](https://github.com/user-attachments/assets/027d6752-7d7c-4c8b-92d4-78d05e7114bc)

Describiremos todos los pasos realizados de forma ordenada para que no se repitan los mismos problemas.

Primero habilitamos la opción "Para programadores" de Windows. Para ello, accedemos a la barra de búsqueda y abrimos la sección de "Configuración". Luego, nos dirigimos a "Actualización y seguridad".

Habilitamos las siguientes opciones:

![imagen29](https://github.com/user-attachments/assets/991ea8ca-0f0c-4267-afc7-0c94ea9a29af)

Podemos elegir el nombre del usuario y la contraseña que deseamos. Luego ejecutamos el localhost y se nos abrirá en nuestro navegador predeterminado, allí nos pedirá que ingresemos el usuario y la contraseña que hemos establecido.

![imagen30](https://github.com/user-attachments/assets/5bd39516-79c4-47f9-bf55-71d8d2d7de83)

![imagen31](https://github.com/user-attachments/assets/60f3343c-6b6e-43e0-a26a-3debdccf3e47)

Si todo está ingresado correctamente veremos lo siguiente:

![imagen32](https://github.com/user-attachments/assets/992a668c-f20f-4b33-a8a8-45920edafef5)

Al principio, se presentó un error al intentar acceder a localhost, ya que el navegador bloqueaba el acceso por una conexión no segura y no permitía continuar. Este problema se resolvió cambiando el navegador predeterminado, ya que en el nuevo navegador nos aparecía el mismo mensaje, pero ahora sí podíamos marcar la opción "continuar con una conexión insegura" al seleccionar "ver detalles". Además, el problema también se resolvió al actualizar Windows 10 a la versión más reciente en la PC.

Luego abrimos una nueva pestaña y escribimos en la barra de búsqueda: 
http://”ip de nuestra raspberry”:8080

La información la veremos en la interfaz gráfica de nuestro dispositivo. En nuestro caso la ip era: 192.168.0.163
Entonces escribimos en la barra de búsqueda: 
http://192.168.0.163:8080

Luego de eso, se abrirá un nuevo portal similar al Windows Device Portal, el cual pedirá nuevamente el usuario y la contraseña de nuestro dispositivo. Debemos ingresar los datos que configuramos al iniciar Windows 10 IoT Core en la Raspberry Pi. En caso de no haber configurado nada previamente (como fue nuestro caso), los datos por defecto son:
- Usuario: Administrator
- Contraseña: p@ssw0rd

En la contraseña, se debe ingresar el símbolo @ (arroba) y el número 0 (cero).

Vamos a la sección “Remote” que se ubica en el panel de la izquierda y una vez allí, marcamos la opción Windows IoT Remote Server.

![imagen33](https://github.com/user-attachments/assets/f107fe5e-a971-43a8-8ee4-b5927ff0301a)

Como paso siguiente abrimos Powershell ejecutando como administrador e ingresamos el siguiente comando: 

winrm quickconfig

Escribiremos "y" para aceptar las dos opciones que se nos presentan para habilitar la comunicación con otros dispositivos de la red local.

![imagen34](https://github.com/user-attachments/assets/af5a8e2c-8db8-449b-a48f-fff184c84d6b)

Colocamos el siguiente comando: 
Set-Item WSMan:\localhost\Client\TrustedHosts -Value "192.168.0.138" -Force

Dentro de “value” colocamos la dirección ip de la raspberry. Esto nos permitirá que el dispositivo sea confiable para el administrador y se pueda comunicar con él. Luego hacemos un ping a nuestro dispositivo para comprobar que se comunica satisfactoriamente con nuestra pc. Simplemente escribimos el comando “ping” seguido de la dirección ip de la raspberry.

![imagen35](https://github.com/user-attachments/assets/636dd2a0-d449-4068-8509-2e751c428798)

Al ver que todos los paquetes se han enviado y recibido correctamente procedemos con el siguiente comando: 

Enter-PSSession -ComputerName 192.168.0.138 -Credential Administrator

Luego de “ComputerName” colocamos nuevamente la dirección de la raspberry. 
Se nos abrirá una ventana donde colocaremos el nombre del administrador y la contraseña por defecto del dispositivo que hemos mencionado anteriormente.

Si colocamos todo correctamente, veremos lo siguiente:

![imagen36](https://github.com/user-attachments/assets/7b7679a9-310a-41d2-bcee-cf8acd323a43)

A partir de este momento, ya nos encontramos dentro el dispositivo. Ejecutamos el siguiente comando que se nos solicitaba para poder utilizar la terminal dentro de windows 10 iot core:

reg ADD "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Embeddedmode\ProcessLauncher"

![imagen37](https://github.com/user-attachments/assets/f8906907-b015-45db-a553-b54e827e50ca)

### Resultado
A pesar de que el problema de ejecutar comandos desde la terminal de Windows IoT Core persistió, logramos establecer comunicación con la Raspberry Pi a través de PowerShell en nuestro ordenador. Desde PowerShell, pudimos reiniciar y apagar el dispositivo correctamente, lo que confirmó que la comunicación era exitosa.

## Instalación de Windows 10 ARM con una versión estable

### Descripción
En esta ocasión utilizaremos la versión de Windows 10 versión 1903 arm64. Lo hemos tomado de referencia del video [23].

Primero nos dirigimos al repositorio de github donde descargaremos la herramienta necesaria [24].

Una vez allí, vamos a la sección de releases, ubicamos la versión “WOA Deployer 2.1.1 for Raspberry Pi”, y desde los “Assets” descargamos el archivo “WOA.Deployer.zip”.

![imagen38](https://github.com/user-attachments/assets/69c69dcf-2807-4738-9288-1f3616a30e12)

Extraemos el contenido en una carpeta y buscamos el archivo “WoaDeployer.exe”.

![imagen39](https://github.com/user-attachments/assets/81ad4c86-93da-4d9d-991c-a77346f49c91)

Luego nos dirigimos al sitio web de UUP RG. [25]

Rellenamos los campos de la siguiente manera:

![imagen40](https://github.com/user-attachments/assets/ada3be9a-1d35-40a3-a078-aed90a64bc8f)

Luego descargamos el archivo ".cmd" que se nos generó, el cual contiene los scripts necesarios para crear la imagen ISO de Windows 10.
Al descargarse ejecutamos como administrador el siguiente archivo:

![imagen41](https://github.com/user-attachments/assets/7c43a9f0-b656-4f90-8446-3d46f8f24e89)

Ejecutamos el archivo como administrador y presionamos "enter" para iniciar la instalación, siguiendo el mismo procedimiento que con los archivos descargados desde UUP dump. El proceso puede tardar varias horas, dependiendo de la velocidad del ordenador (6 horas en nuestro caso).

Es importante no mover el archivo de ubicación. Debe ejecutarse desde su carpeta predeterminada de "Descargas", ya que si se cambia de lugar, podrían ocurrir conflictos al intentar encontrar las rutas necesarias para la instalación, debido a que la configuración predeterminada está hecha para esa ubicación.

Además, debemos desactivar temporalmente la protección del antivirus del ordenador, ya que, de lo contrario, la descarga podría interrumpirse y generar errores durante el proceso.

Al finalizar la ejecución veremos lo siguiente:

![imagen42](https://github.com/user-attachments/assets/ed0f00dd-0b40-485f-8a91-00c9f32d2869)

Colocamos nuestra memoria micro SD previamente formateada en FAT32 y abrimos el archivo “WoaDeployer.exe”.
Seleccionamos el disco que hace referencia a nuestra micro SD y buscamos el archivo ".wim". Para encontrar este archivo, debemos ir a "Este equipo", veremos un disco adicional que no corresponde a la micro SD, sino a la unidad generada tras la ejecución del script con las herramientas de Windows 10 ARM. Cuando nos encontramos dentro del disco vamos a la siguiente ruta: sources\install.wim:

![imagen43](https://github.com/user-attachments/assets/c12cb60e-fe3e-4f23-87bf-879d56dc50b7)

### Resultado
Al momento de seleccionar el archivo "install.wim" y proceder con la herramienta "WOA Deployer", la aplicación se cerraba automáticamente sin completar el proceso. Ejecutar el script que contiene las herramientas necesarias para Windows 10 de forma reiterada y diferentes ordenadores, pensando que los archivos no se habían generado correctamente, pero el mismo problema persistió: la herramienta se cerraba sin ofrecer ningún mensaje de error.

Además, probamos con todas las versiones disponibles de "WOA Deployer" en el repositorio de GitHub, pero el comportamiento se mantuvo igual, lo que impedía completar la instalación de Windows 10 en la micro SD.

## Instalación Windows 10 IoT Core Versión 1809 compilación 17763

### Descripción
Luego de haber descartado la opción de instalar Windows 10 Iot Core versión 1809, siendo esta la última lanzada por Microsoft, finalmente el equipo logró encontrar la imagen ffu preconstruida dentro del sitio web Rendered Obsolete. [26]

Podemos iniciar la descarga automáticamente haciendo click en [27].

Seguimos exactamente los mismos pasos que hemos realizado para la instalación y preparación de la imagen FFU con el archivo de Windows 10 IoT Core 1607 y 1703 explicado anteriormente.

### Resultado
La interfaz presenta más aplicaciones y funcionalidades que las versiones obtenidas anteriormente. El único problema es que no fue posible conectarse a la red de internet, ya sea por WiFi o por cable ethernet. Al principio pensamos que esto se debía a que los drivers no estaban incluidos dentro del paquete instalado.

Luego de realizar la búsqueda drivers y paquetes de actualización para la última versión obtenida, nos decidimos por realizar nuevamente el proceso de preparación de la imagen FFU. Al iniciar el sistema operativo nuevamente dentro de la Raspberry, marcamos la opción para habilitar el acceso a nuestra ubicación por parte de Microsoft, posterior a esto, automáticamente la red WiFi y el cable de ethernet fueron detectados por el dispositivo. De esta manera el problema de la conexión a internet presentado en esta versión fue solucionado.

La instalación de la versión 1809 de Windows 10 IoT Core fue exitosa. Las aplicaciones y la terminal integradas funcionan correctamente. Además, esta versión resolvió el problema de acceso denegado con los comandos de la terminal que se había presentado en versiones anteriores, permitiendo ejecutar los comandos sin restricciones.  

# Semana 9
Del 4 al 10 de noviembre

## Instalación de Visual Studio 2017

### Descripción
Los ejemplos disponibles para Windows 10 IoT Core están diseñados para ser utilizados con Visual Studio 2017, que es la versión recomendada por el sistema operativo según sus especificaciones. Se encontró el enlace de descarga en la descripción del video de YouTube [28].

Seguimos los mismos pasos de instalación que se describen en la sección "Instalación de Visual Studio Community 2022".

Es importante asegurarse de seleccionar las siguientes opciones antes de iniciar la instalación, ya que de lo contrario no podremos ver las referencias que se explicarán en la siguiente sección:

![imagen1](https://github.com/user-attachments/assets/861936ad-258c-4d54-9d65-4f00e4a57c3b)

## Aplicación básica dentro de Windows 10 IoT Core versión 1809

### Descripción

Para comenzar abrimos Visual Studio 2017 y creamos un nuevo proyecto.

Seleccionamos “Aplicación vacía (Windows universal)”.

![imagen1](https://github.com/user-attachments/assets/c0a11a51-3a50-424f-9511-1f0b352f0f1f)

Elegimos las siguiente opciones que corresponden a la versión 1809:

![imagen2](https://github.com/user-attachments/assets/3d72043c-73f0-49d1-ab5a-a9a66fb2bbba)

Luego de dar aceptar, esperamos a que se cree nuestro proyecto (puede demorar varios minutos dependiendo nuestro ordenador). Debemos recodar mantener activado el modo “para desarrolladores” que se ha explicado en la sección “Pruebas de Windows 10 IoT Core versión 1607”.

Para realizar el primer ejemplo básico, utilizaremos el repositorio de github [29].

En él encontraremos diferentes ejemplos implementados por la comunidad de Microsoft. En este caso, empezaremos por visualizar una interfaz que diga “Hola mundo” en nuestro dispositivo.

Nos dirigimos a referencias, hacemos click derecho y elegimos la opción de “Agregar referencia”.

![imagen3](https://github.com/user-attachments/assets/342aa46f-11d2-4515-af13-09535d7ed588)

En la sección “Universal Windows”, seleccionamos “extensiones” y marcamos la opción “Windows 10 IoT Extensions for the UWP” de la versión 10.0.17134.0.

De esta manera configuramos las librerías que el dispositivo con IoT Core necesita para funcionar.

![imagen4](https://github.com/user-attachments/assets/69ae0122-b5b1-4a63-b2b2-8179c2723944)

Luego de aceptar y agregar la referencia, abrimos el archivo “MainPage.xaml”.

![imagen5](https://github.com/user-attachments/assets/ec9551bc-eb2e-42e9-b6bf-80b126fb3b84)

Copiamos lo siguiente en el código de edición:

```
<Page

    x:Class="App1.MainPage"

    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"

    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"

    xmlns:local="using:App1"

    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"

    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"

    mc:Ignorable="d">

    <Grid Background="{ThemeResource ApplicationPageBackgroundThemeBrush}">

        <StackPanel HorizontalAlignment="Center" VerticalAlignment="Center">

            <TextBox x:Name="HelloMessage" Text="Hello, World!" Margin="10" IsReadOnly="True"/>

            <Button x:Name="ClickMe" Content="Click Me!"  Margin="10" HorizontalAlignment="Center" Click="ClickMe_Click"/>

        </StackPanel>

    </Grid>

</Page>

```

![imagen6](https://github.com/user-attachments/assets/44d3e57f-feaf-4d36-864e-af38e83ad8fe)


Ahora vamos al archivo “MainPage.xaml.cs”.

Agregamos el siguiente método dentro:

```
        private void ClickMe_Click(object sender, RoutedEventArgs e)

        {

            this.HelloMessage.Text = "Hello, Windows 10 IoT Core!";

        }
```

![imagen7](https://github.com/user-attachments/assets/8ada0898-e4cd-4527-993d-903425ec89d6)

Hacemos ctrl + S en cada archivo para guardar el código que hemos creado. Luego compilamos para asegurarnos que todo está correctamente implementado.

A continuación presentamos los posibles errores que pueden aparecer cuando el programa no reconoce la función implementada para el botón y sus posibles soluciones:

- Error "Método ClickMe_Click no encontrado": Esto ocurre si hay un error de sintaxis o si Visual Studio no reconoce el método. Para resolverlo, debemos asegurarnos de que el nombre ClickMe_Click en el archivo .xaml sea idéntico al nombre del método en MainPage.xaml.cs.

- Recompilar el Proyecto: Limpiamos y recompilamos el proyecto desde el menú en Build > Clean Solution seguido de Build > Rebuild Solution.

- Eliminar el Click en el XAML y Añadir el Método Manualmente: Eliminamos la propiedad Click="ClickMe_Click" en el XAML. Luego, hacemos doble clic en el botón desde el diseñador de Visual Studio; esto genera automáticamente el método ClickMe_Click en MainPage.xaml.cs.

Una vez compilado seleccionamos “ARM” como plataforma de solución.

![imagen8](https://github.com/user-attachments/assets/29cfc0fb-6942-4f3d-9346-850694f150cc)

En “properties” podemos elegir el nombre que tendrá nuestra app dentro del dispositivo luego de ser instalada.

![imagen9](https://github.com/user-attachments/assets/25e5b364-78c8-4128-b715-bfa9cc1c4013)

Seleccionamos la opción de “Equipo Remoto” dentro de “Device”.

![imagen10](https://github.com/user-attachments/assets/56466f47-e523-467e-ab1c-9dab5baa4f18)

Colocamos la dirección IP de nuestra Raspberry y dejamos el modo de autenticación Universal.

![imagen11](https://github.com/user-attachments/assets/9ba48fc2-067c-4490-bf13-10924186329b)

Si realizamos estos pasos correctamente y el programa ha compilado sin problemas, sólo nos queda ejecutar y esperar que se realice el proceso de instalación de la aplicación dentro de nuestro dispositivo.

Luego de un tiempo de espera deberíamos Visualizar lo siguiente en el monitor que hemos conectado a la Raspberry:

![imagen12](https://github.com/user-attachments/assets/267dbafc-3714-4aae-9aeb-39f016396d56)

En la sección “Apps” de Windows IoT Core podremos ver todas las aplicaciones que hayamos ejecutado en nuestro dispositivo, además de poder ejecutarlas desde el mismo, ya que cada una de ellas queda almacenada. Todas las aplicaciones se identifican con el nombre que le hemos asignado previamente antes de ejecutarla desde Visual Studio.

![imagen13](https://github.com/user-attachments/assets/bc509c7b-e3cf-4d14-975e-12039b5e0cc6)

### Resultado
La aplicación se compiló, instaló y ejecutó correctamente en la Raspberry Pi. El mensaje "Hello, World!" se mostró en la interfaz y, al hacer clic en el botón, el texto cambió como se esperaba. Posteriormente la aplicación quedó instalada dentro de la sección "Apps" de Windows IoT Core.
 
## Preparación de herramientas necesarias para el desarrollo de la interfaz web de usuario dentro de la Raspberry

## - Activación del protocolo SPI 

### Descripción

Primero intentamos conectarnos a Windows Device Portal colocando la IP de nuestra Raspberry, de la misma manera en la que se ha explicado en la sección “Pruebas de Windows 10 IoT Core versión 1607”.

Debido a que no es posible realizar la activación del protocolo SPI a través de esta plataforma, debemos utilizar las librerías que ofrece Microsoft para este propósito. 

Se crea un proyecto de prueba para comprobar que se ha activado el protocolo SPI.

Probamos el siguiente código dentro del archivo “MainPage.xaml.cs”:

```
using System;

using Windows.Devices.Spi;

using Windows.Devices.Enumeration;

using Windows.UI.Xaml.Controls;

namespace ActivarSPI

{

    public sealed partial class MainPage : Page

    {

        private SpiDevice spiDevice;


        public MainPage()

        {

            this.InitializeComponent();

            InitSPI();

        }

        private async void InitSPI()

        {

            try

            {

                // Configuración de SPI

                var settings = new SpiConnectionSettings(0); // Canal 0 para SPI Chip Select

                settings.ClockFrequency = 500000; // Frecuencia de 500 kHz

                settings.Mode = SpiMode.Mode0;


                // Selector de dispositivo para SPI0

                string spiSelector = SpiDevice.GetDeviceSelector("SPI0");

                var devicesInfo = await DeviceInformation.FindAllAsync(spiSelector);


                // Inicializar dispositivo SPI

                spiDevice = await SpiDevice.FromIdAsync(devicesInfo[0].Id, settings);


                if (spiDevice != null)

                {

                    // Mostrar el mensaje en la pantalla

                    MessageTextBlock.Text = "SPI inicializado correctamente";

                }

                else

                {

                    MessageTextBlock.Text = "No se pudo inicializar SPI";

                }

            }

            catch (Exception ex)

            {

                MessageTextBlock.Text = "Error al inicializar SPI: " + ex.Message;

            }

        }

    }

}
```

Creamos una interfaz para visualizarlo en la Raspberry escribiendo el siguiente código dentro de “MainPage.xaml”:

```
<Page

    x:Class="ActivarSPI.MainPage"

    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"

    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"

    xmlns:local="using:ActivarSPI"

    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"

    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"

    mc:Ignorable="d">

    <Grid Background="{ThemeResource ApplicationPageBackgroundThemeBrush}">

        <StackPanel HorizontalAlignment="Center" VerticalAlignment="Center">

            <!-- TextBlock para mostrar el mensaje -->

            <TextBlock x:Name="MessageTextBlock" Text="Inicializando..." FontSize="24" Margin="20" TextAlignment="Center"/>

        </StackPanel>

    </Grid>

</Page>
```

Si todo funciona correctamente visualizaremos por el monitor conectado al dispositivo si efectivamente se ha inicializado el protocolo SPI, como ocurrió en nuestro caso.

![imagen14](https://github.com/user-attachments/assets/79d58c7f-a0fc-42ee-a513-f2e5b07206df)

### Resultado
Al ejecutar el proyecto en la Raspberry Pi, el protocolo SPI se inicializó correctamente. El mensaje "SPI inicializado correctamente" se mostró en la interfaz, lo que confirmó que la configuración y la activación del protocolo SPI fueron exitosas.

## - Instalación de WinSCP para la transferencia de archivos mediante SSH

### Descripción
Ahora debemos habilitar SSH para la transferencia segura de archivos con nuestro dispositivo.

Se probó realizarlo mediante power shell, pero se presentaba el siguiente error:

![imagen15](https://github.com/user-attachments/assets/0c8cc495-01de-4dfd-80cc-9251edda3a01)

Entonces optamos por descargar WinSCP que cuenta con una interfaz gráfica para poder cumplir con este propósito utilizando SSH.

se descarga haciendo click a partir del enlace [30].

Luego de la instalación abrimos WinSCP. Colocamos la IP, el nombre y usuario de nuestra Raspberry conectada a la red. Dejamos seleccionado el protocolo SFTP y finalmente conectamos.

![imagen16](https://github.com/user-attachments/assets/f4e1f5e8-0ef2-40f2-a725-5e6a92ebf1f3)

Si la conexión se ha realizado correctamente, a la izquierda se verá el panel que hace referencia a nuestra pc y a la derecha el panel que hace referencia a la Raspberry.

![imagen17](https://github.com/user-attachments/assets/2cda2e51-a104-44cd-b25c-0a0e12f8f75f)

Cuando queramos pasar un archivo de nuestra pc a la Raspberry solo debemos buscarlo dentro de las carpetas que aparecen en el panel izquierdo y arrastrarlo a la ubicación deseada dentro del panel derecho.

### Resultado
La instalación y configuración de WinSCP fue exitosa. Al conectar el programa a la Raspberry Pi mediante SSH, se estableció la conexión correctamente. Los archivos pudieron transferirse sin problemas entre la PC y el dispositivo.

## - Instalación de Python para arquitectura ARM32

### Descripción

Continuamos con la instalación de Python para arquitectura ARM32, siguiendo los pasos de la página oficial de Microsoft. [31]

Al momento de ejecutar el siguiente comando:

pcbuild\build.bat -p ARM --no-tkinter

Nos encontramos con el siguiente problema:

![imagen18](https://github.com/user-attachments/assets/157dcf72-19f8-4c2b-8181-0901226a9c1b)

Entonces nos dirigimos al repositorio en github de openSSL. [32]

Descargamos la última versión dentro de la sección “Releases” seleccionando la opción “openssl-3.4.0.tar.gz”.

![imagen19](https://github.com/user-attachments/assets/481038b4-7c45-40a7-b8f1-93638a0c8167)

Una vez descargado y extraído en una carpeta, seguimos los pasos para la compilación e instalación dentro del mismo repositorio de github. [33]

Descargamos Perl a partir de su sitio oficial. [34]

Seleccionamos el archivo “MSI” de la última versión estable y realizamos el proceso de instalación normalmente.

![imagen20](https://github.com/user-attachments/assets/bf981fef-4f42-4ad4-b634-a7d8780b3d61)

Verificamos que efectivamente las herramientas de Perl están instaladas para ser usadas desde la terminal con el siguiente comando:

perl -v

En nuestro caso se presentó el problema de que no se reconocía el comando. Esto se solucionó yendo a la siguiente ruta instalada por defecto en nuestro sistema:

C:\Strawberry\perl\bin

Posteriormente agregamos al PATH esa dirección dentro de las variables de entorno de nuestro sistema. En caso de que ya esté colocada esta dirección (como fue en nuestro caso), simplemente la modificamos y pegamos la misma dirección otra vez, o la eliminamos y agregamos nuevamente. Realizar estos pasos solucionó el error de que no se reconociera el comando mencionado anteriormente dentro de la terminal.

Al consultar la versión de Pearl, deberíamos ver lo siguiente:

![imagen21](https://github.com/user-attachments/assets/04ed6acf-cef0-4444-8412-f30ede0cf438)

Ahora descargaremos NASM a partir de su sitio oficial. [35]

Elegimos la última versión, la carpeta que corresponda a nuestro sistema operativo, en nuestro caso Win64 y dentro de esa carpeta elegimos el archivo con extensión “.exe” que contiene el paquete de instalación guiado. Si descargamos el “.zip” deberemos realizar las configuraciones manualmente.

Ejecutamos el instalador y dejamos todas las opciones marcadas por defecto durante este proceso.

Nuevamente verificamos si la herramienta fue instalada correctamente con el siguiente comando en la terminal:

nasm -v

Deberíamos ver lo siguiente:

![imagen22](https://github.com/user-attachments/assets/8b854a7a-667b-4efd-b26d-b018f076c9f3)

Ejecutamos como administrador el “Símbolo del sistema para desarrolladores de VS 2017” que contiene por defecto el entorno de compilación para 32 bits que es lo que necesitamos.

![imagen23](https://github.com/user-attachments/assets/37151550-8df0-43ff-94e2-5f95080ec28f)

En la terminal que se abrirá nos dirigimos a la carpeta en la que hemos colocado la carpeta de openSSL. En nuestro caso: C:\openssl-3.4.0\openssl-3.4.0.

Dentro de esa carpeta ejecutamos el comando:

perl Configure VC-WIN32

Deberemos ver lo siguiente:

![imagen24](https://github.com/user-attachments/assets/d08a831d-52bb-40bc-a653-dd6201acf312)

Ahora ejecutamos el comando: nmake.

Este proceso puede tardar varios minutos (30 minutos en nuestro caso). Esto compilará el código fuente de OpenSSL, generando los archivos binarios y bibliotecas necesarios para su funcionamiento.

Ejecutamos el comando: nmake test.

En este caso, el proceso tomó una hora. Esto nos permitirá saber si todas las pruebas de openSSL se ejecutaron correctamente y que no hubo errores. Si este es el caso, veremos lo siguiente:

![imagen25](https://github.com/user-attachments/assets/41e40b8c-fd4a-4ca0-a1a0-8d6d2e56693a)

Por último ejecutamos el comando: nmake install.

Esto realizará la instalación final en el sistema después de compilarlo y probarlo. Este proceso tomó 20 minutos.

Si todo a finalizado, verificamos que openSSL ha sido instalado correctamente con el siguiente comando que nos dirá la versión que se encuentra en nuestro ordenador: openssl -v.

![imagen26](https://github.com/user-attachments/assets/9d36d461-8c7c-4859-ad7c-578055f4c5e2)

Después de concluir con los pasos anteriores el error persistía, se probó agregar las siguientes variables de entorno:

Nombre de la variable: LIB

Valor de la variable: C:\Program Files (x86)\OpenSSL\lib;%LIB%

![imagen27](https://github.com/user-attachments/assets/01d4ca19-f2c7-41fa-ad3a-4e12cc5acd9c)

Nombre de la variable: INCLUDE

Valor de la variable: C:\Program Files (x86)\OpenSSL\include;%INCLUDE%

![imagen28](https://github.com/user-attachments/assets/f32f54a2-a5fc-4a33-8419-bd4b523bd2a3)

Pero esto tampoco logró resolver el problema.

Se siguen los pasos encontrados a partir del siguiente repositorio de Github [36].

Al intentar ejecutar los siguientes comandos tal como se muestra en la guía:

```
$python_zip = "https://globalcdn.nuget.org/packages/python.3.7.4.nupkg"

if($env:PROCESSOR_ARCHITECTURE -ieq "x86") {

    $python_zip = "https://www.nuget.org/api/v2/package/pythonx86/3.7.4"

}

Invoke-WebRequest $python_zip -OutFile c:\data\python.zip

Expand-Archive C:\data\python.zip -DestinationPath c:\python_temp

move C:\python_temp\tools c:\python

rd C:\python_temp -Recurse -Force

del C:\data\python.zip
```

Se presentaban los siguientes errores:

![imagen29](https://github.com/user-attachments/assets/0ed00815-a877-4347-bc27-ae96ff84bb0c)

Esto se debía a que la carpeta “data”. Entonces ejecutamos previamente el siguiente comando para crear la carpeta desde power shell:

New-Item -ItemType Directory -Path C:\data

Luego volvemos a ejecutar el comando presentado en la guía y si todo se ejecuta correctamente, empezará el proceso de instalación y al finalizar veremos lo siguiente:

![imagen30](https://github.com/user-attachments/assets/a448c3db-c981-4b82-8b55-ff2eb064fbcb)

Debemos recordar ejecutar power shell como administrador, de lo contrario al agregar python a las rutas del sistema con los siguientes comandos, veremos el error de acceso denegado al momento de asignarlas:

```
cmd /c 'setx PATH "%PATH%";c:\python;c:\python\scripts /M'

$env:Path += ";c:\python;c:\python\scripts"
```

Si se asignan correctamente veremos:

![imagen31](https://github.com/user-attachments/assets/0dfbb713-c4a3-48f6-9b91-cf3108b05283)

Al verificar la versión de pip descubrimos que no había sido instalada dentro del sistema, por lo que fue necesario instalarla manualmente a partir del siguiente enlace [37].

Elegimos esta versión, ya que era la que era compatible al momento de ejecutar el script como se nos solicitaba desde el power shell. Dentro de esa página debemos “guardar como” o “ctrl + s”, y guardar el archivo donde se desea.

Navegamos desde el power shell hacia la ubicación del archivo “get-pip.py” que hemos descargado y ejecutamos el siguiente comando con la ruta completa:

C:\python\python.exe get-pip.py

Empezará la descarga y al finalizar veremos lo siguiente:

![imagen32](https://github.com/user-attachments/assets/86284b50-d016-473b-9ff7-ec5c09eb4415)

A partir del siguiente comando verificamos si pip se ha instalado correctamente con su versión correspondiente:

C:\python\python.exe -m pip --version

![imagen33](https://github.com/user-attachments/assets/99881865-3145-4fe2-81aa-bcdf90874ea2)

Por alguna razón los comandos de Python solo se ejecutan colocando la ruta completa. Se ha verificado el PATH dentro de las variables de entorno y todo está correctamente asignado. También se probó eliminar y asignar nuevamente las rutas, pero el error persistía. Cerrar y abrir nuevamente el power shell tampoco dió resultado. Luego se evaluará reiniciar la pc para verificar que todos los cambios se vean reflejados.

Lo que debemos colocar antes de ejecutar los comandos de python es colocar:

C:\python\python.exe

Por ejemplo para ver si tenemos la última versión de pip, debemos hacer:

```
 C:\python\python.exe -m pip install --upgrade pip
```

![imagen34](https://github.com/user-attachments/assets/7a59da25-bf29-4fb4-ae6f-5126f1e26ddd)

A pesar de haber realizado esto, el problema continúa.

Se prueba con corregir la advertencia del “vcruntime*.dll” descargando el siguiente paquete a nuestras herramientas de visual studio 2017:

![image](https://github.com/user-attachments/assets/f68ca722-9412-44ec-b917-e9de8e34302d)

Volvemos a intentar los pasos a seguir desde el sitio oficial de Microsoft para instalar Python pero esta vez para arquitectura ARM64

Durante el paso 1 de la sección “Uso de Python en Windows IoT Core ARM64” se presentó el siguiente error al ejecutar el archivo “.bat”:

![imagen35](https://github.com/user-attachments/assets/0d35e85b-c5f1-46a5-89c2-7ac36cee139f)

Este error se solucionó instalando la versión de python 3.13.0 para 32 bits desde su sitio oficial. [38]

El error del PATH sobre los comandos de Python, los cuales solo podían ejecutarse colando la ruta completa, se solucionó desactivando el “Alias de ejecución de aplicaciones”, donde el PATH referenciaba Python de “Microsoft Store” lo cual afectaba a la correcta identificación de las rutas configuradas. Esta opción podemos encontrara dentro de “ Configuración > Aplicaciones y características > Alias de ejecución de aplicaciones. Una vez aquí, desactivamos las siguientes opciones:

![imagen36](https://github.com/user-attachments/assets/07f307a2-86a8-4bf6-ac3b-4be3c574b62d)

Al realizar el paso 2 se nos presenta este error:

```
Starting cygwin install, version 2.932

mbox : Cygwin is not supported on 32-bit Windows

AddAccessAllowedAceEx(, owner) failed: 1337

AddAccessAllowedAceEx(, group) failed: 1337

mbox fatal: Cannot open log file C:\cpython\setup.log for writing

unattended_mode is set at mbox: returning default value

ERROR LIBFFI_SOURCE environment variable not set

Before running prepare_libffi.bat

  LIBFFI_SOURCE environment variable must be set to the location of

    of python-source-deps clone of libffi branch

  VCVARSALL must be set to location of vcvarsall.bat

  cygwin must be installed (see below)

  SH environment variable must be set to the location of sh.exe

Tested with cygwin-x86 from https://www.cygwin.com/install.html

Select http://mirrors.kernel.org as the download site

Include the following cygwin packages in cygwin configuration:

    make, autoconf, automake, libtool, dejagnu

NOTE: dejagnu is only required for running tests.

      set LIBFFI_TEST=1 to run tests (optional)

Based on https://github.com/libffi/libffi/blob/master/.appveyor.yml

Available flags:

  -x64    enable x64 build

  -x86    enable x86 build

  -arm32  enable arm32 build

  -arm64  enable arm64 build

  -?      this help

  --install-cygwin  install cygwin to c:\cygwin
```

Se intenta solucionar instalando cygwin desde su sitio oficial. [39]

Durante el proceso de instalación elegimos “https://mirrors.kernel.org” como sitio de descarga. Además debemos buscar el paquete “autoconf” entre las opciones que se nos presentan, que será necesario para ejecutar comandos posteriores:

![imagen37](https://github.com/user-attachments/assets/b196471e-b374-4faa-8522-6a8151e2720d)

Al finalizar la instalación, volvimos a intentar la ejecución del comando que causaba conflictos, sin embargo, el error persistía. Esto se debe a que se necesitan estrictamente los paquetes de la versión x86 de cygwin, pero se encuentra fuera de soporte y no es posible instalarla a partir del sitio oficial.

![imagen38](https://github.com/user-attachments/assets/01f6e936-cdff-41ae-a413-c6b64321675b)

Se intenta instalar la versión x86 a partir de la guía del siguiente sitio web [40].

Al momento de seleccionar los paquetes, no debemos olvidarnos de seleccionar el paquete “autoconf” como lo hemos hecho para la versión x64.

### Resultado
No se logró completar la instalación de Python en Windows 10 IoT Core debido a errores relacionados con las bibliotecas de OpenSSL, específicamente con la inclusión de archivos como openssl/opensslv.h. Además, se presentaron problemas con las bibliotecas de Cygwin, lo que impidió avanzar en el proceso de compilación. Se buscarán alternativas para reintentar la instalación más adelante.

# Semana 10
Del 11 al 17 de noviembre

## Prueba del módulo lector RFID RC522

### Descripción
Se parte de la implementación realizada a partir del siguiente repositorio [41].

El ejemplo anterior está contenido dentro del repositorio que contiene implementaciones de Microsoft [29] que hemos utilizado anteriormente para el ejemplo de “Hola mundo” dentro de la Raspberry Pi. Clonamos este repositorio en la ubicación deseada.

Nos movemos a la siguiente ubicación dentro de la carpeta que ha sido clonada:

Windows-iotcore-samples\Samples\RFIDForIoT\CS

Abrimos el proyecto “RFIDForIoT.sln” en nuestro visual studio 2017.

Dentro de la carpeta RFIDForIoT (Universal Windows) agregamos la referencia que hemos explicado anteriormente en la sección “Aplicación básica dentro de Windows 10 IoT Core versión 1809”.

Luego nos dirigimos a la sección de Properties dentro de la misma carpeta y cambiamos las versiones de compilación, seleccionando Windows 10, version 1809 (10.0; compilación 17763) para ambas opciones (mínima y destino).

![imagen2](https://github.com/user-attachments/assets/f76574e0-e0cf-47fe-9dd9-037b597b1f77)

Realizamos las configuraciones para poder ejecutar la aplicación dentro de nuestra Raspberry de la misma manera que hemos realizado anteriormente.

Debemos asegurarnos de conectar los pines del lector a la Raspberry antes de iniciar la ejecución del programa. Si conectamos el lector luego de ejecutar la aplicación, el protocolo SPI no se inicializará correctamente, por lo que no podrá llevarse a cabo la lectura de tarjetas al momento de aproximarlas al lector. 

Realizamos modificaciones a la interfaz que estaba incluida en el ejemplo para visualizar el ID de la tarjeta leída. Si todo se ejecuta correctamente veremos:

![Screenshot_2024-11-17_20-34-30](https://github.com/user-attachments/assets/71dbc105-1553-4538-a060-894afe9e1850)

### Resultado
Aunque se presentaron algunos warnings relacionados con las versiones del SDK de Windows, firmas y licencias durante la compilación, estos no afectaron el funcionamiento del sistema. Los resultados demuestran que el lector RFID RC522 es completamente funcional dentro del entorno configurado.


# Bibliografía
[1] Documentación del Panel de Windows 10 IoT Core: 
https://learn.microsoft.com/es-es/previous-versions/windows/iot-core/connect-your-device/iotdashboard

[2] Enlace a la versión de Windows 10 IoT Core 1607 (visitado el 09/10/2024): 
https://archive.org/details/windows-10-iot-core-version-1607

[3] Enlace a la versión de Windows 10 IoT Core 1703 (visitado el 09/10/2024): https://archive.org/details/en_windows_10_iot_core_version_1703_update_march_2017_arm_x86_x64_dvd_10216670

[4] Video de instalación de NOOBS (visitado el 09/10/2024): https://www.youtube.com/watch?v=7Zt52GG_kmE&list=WL&index=1&t=142s

[5] Repositorio en GitHub de NOOBS (visitado el 09/10/2024): https://github.com/raspberrypi/noobs

[6] Versiones de NOOBS desde el año 2013 hasta el 2022: https://downloads.raspberrypi.org/NOOBS/images/

[7] Repositorio de PINN: https://github.com/procount/pinn-os/tree/master/mctest

[8] Guía de manufacturación de IoT Core para v5.x: 
https://github.com/ms-iot/iot-adk-addonkit/blob/17134/Docs/iot-core-manufacturing-guide.md

[9] Get the tools needed to customize Windows IoT Core: 
https://github.com/ms-iot/iot-adk-addonkit/blob/17134/Docs/set-up-your-pc-to-customize-iot-core.md

[10] Paquetes oficiales de Windows 10 IoT Core para la versión 1703 build 15063: 
https://www.microsoft.com/en-us/download/details.aspx?id=55031

[11] Versiones de Windows ADK: https://learn.microsoft.com/en-us/windows-hardware/get-started/adk-install#other-adk-downloads

[12] Complementos de ADK para Windows 10: https://github.com/ms-iot/iot-adk-addonkit/releases/tag/v2.0

[13] Descarga de BSP para Raspberry Pi: https://github.com/ms-iot/iot-adk-addonkit/releases/download/v4.4/rpibsp-wm.zip

[14] Laboratorio 1: Crear una imagen básica: https://github.com/ms-iot/iot-adk-addonkit/blob/17134/Docs/create-a-basic-image.md

[15] Video de instalación de Windows IoT Core en Raspberry Pi 2 usando imagen ya construida: 
https://www.youtube.com/watch?v=jIoaWfG71EM&t=784s

[16] Descarga de la imagen ISO con el instalador de la imagen FFU de IoT Core versión 1607:
https://www.microsoft.com/en-us/download/details.aspx?id=53360

[17] Sitio oficial de Microsoft con la documentación de Visual Studio 2015: 
https://learn.microsoft.com/en-us/previous-versions/mt752379(v=vs.140) 

[18] Descarga de Visual Studio 2015: https://aka.ms/vs/14/release/2015_Update3

[19] Sitio oficial de Microsoft para la descarga de Visual Studio Community 2022: https://visualstudio.microsoft.com/es/downloads/

[20] Sitio web de Wordproject: https://worproject.com/downloads 

[21] Sitio web de UUP dump: https://uupdump.net/

[22] Descarga de la imagen ISO con el instalador de la imagen FFU de IoT Core versión 1703: 
https://www.microsoft.com/en-ca/download/details.aspx?id=55029

[23] Video explicativo para la instalación de Windows 10 versión 1903 arm64 : https://www.youtube.com/watch?v=OoTE-jqUUU0

[24] Repositorio en github de WoaDeployer: https://github.com/WOA-Project/WOA-Deployer-Rpi 

[25] Sitio web de UUP RG: https://uup.rg-adguard.net/ 

[26] Sitio web de Rendered Obsolete: https://rendered-obsolete.github.io/2018/09/02/win10-iot-core-raspi.html 

[27] Descarga de la imagen ISO con el instalador de la imagen FFU de IoT Core versión 1809: 
https://go.microsoft.com/fwlink/?LinkId=846058 

[28] Video explicativo para la instalación de Visual Studio 2017:
https://www.youtube.com/watch?v=TTd7mDrEn5w

[29] Repositorio de Microsoft con ejemplos de Windows 10 IoT Core:
https://github.com/microsoft/Windows-iotcore-samples

[30] Descarga directa de WinSCP: https://winscp.net/download/WinSCP-6.1.2-Setup.exe

[31] Guía oficial de Microsoft para la instalación de Python para arquitectura ARM:
https://learn.microsoft.com/es-es/previous-versions/windows/iot-core/developer-tools/python

[32] Repositorio de OpenSSL:  https://github.com/openssl/openssl

[33] Compilación e instalación de OpenSSL para Windows: https://github.com/openssl/openssl/blob/master/NOTES-WINDOWS.md

[34] Sitio oficial de Strawberryperl: https://strawberryperl.com/

[35] Sitio oficial de NASM: https://www.nasm.us/

[36] Repositorio para la instalación de Python en Windows IoT Core: 
https://github.com/MicrosoftDocs/windows-iotcore-docs/blob/main/windows-iotcore/developer-tools/python.md

[37] Script para la instalación de PIP: https://bootstrap.pypa.io/pip/3.7/get-pip.py

[38] Sitio oficial de Python: https://www.python.org/downloads/release/python-3130/

[39] Sitio oficial de CYGWIN: https://cygwin.com/

[40] Guía de instalación de CYGWIN x86: 
https://whackahack.com/foro/threads/instalar-cygwin-y-devkitarm-en-windows-de-32-bits-x86-o-64-bits-x64-instalador-offline-1-link-mediafire-100-real-no-fake.66984/

[41] Repositorio con la librería del módulo RFID RC522: 
https://github.com/microsoft/Windows-iotcore-samples/tree/develop/Samples/RFIDForIoT/CS