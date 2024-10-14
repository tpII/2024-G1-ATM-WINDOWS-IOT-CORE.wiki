En la presente página se detallan las actividades realizadas por semana.

# Semana 1
Del 9 al 15 de septiembre, a partir de la entrega del plan de proyecto.

* 11/09: Asignación de las primeras historias de usuario mediante Pivotal Tracker

# Semana 2
Del 16 al 22 de septiembre

* 19/09: Entrega de los materiales por parte de la cátedra.

# Semana 3:
Del 23 al 29 de septiembre

Esta semana no se avanzó con el proyecto. Nos dedicamos a realizar trabajos y entregas de otras materias.

# Semana 4:
Del 30 de septiembre al 6 de octubre

Ante la falta del IoT Dashboard como herramienta de instalación, se exploraron diferentes alternativas para instalar Windows IoT Core en la Raspberry.

## Alternativa 1: Utilizar archivos disponibles en Archive.org
### Descripción

El objetivo era conseguir la versión 17763, que constituye la última versión estable de Windows Iot Core. Al no disponer de ella, se optó por utilizar las versiones más antiguas, 1607 y 1703, halladas en Archive.org [1][2].

Tras descargar y extraer la ISO correspondiente a Windows 10 IoT Core versión 1703, se identificaron los siguientes archivos:

- Windows_10_IoT_Core_ARM_Packages.msi
- Windows_10_IoT_Core_X64_Packages.msi
- Windows_10_IoT_Core_X86_Packages.msi 

Los cuales representan paquetes de instalación para diferentes arquitecturas (ARM, X64, y X86) de Windows 10 IoT Core. Dado que la Raspberry Pi 3 utiliza una arquitectura ARM, el archivo de interés es *Windows_10_IoT_Core_ARM_Packages.msi*

Posteriormente, se ejecutó el instalador y se procedió a dar siguiente en todas las opciones. Al finalizar, el instalador nos indicó la ubicación en donde se instaló la carpeta con los archivos. En nuestro caso: C:\Program Files (X86)\Windows kits.
### Resultado:
Los archivos descargados eran del tipo formato *UUP* (Unified Update Platform), útiles solo para actualizar versiones existentes de Windows IoT Core. **Esta opción fue descartada.**

## Alternativa 2: Instalación mediante NOOBS
### Descripción
**NOOBS** (New Out Of the Box Software) es un instalador para dispositivos Raspberry Pi que facilita la instalación de diferentes sistemas operativos, incluido Windows 10 IoT Core, Raspbian y LibreELEC, entre otros.

Se procedió a realizar la instalación en base al video de referencia encontrado en Youtube. [4] La diferencia es que en el video se muestra la descarga de NOOBS a partir de la [página oficial de Raspberry Pi](https://www.raspberrypi.org/). Al observar que esta opción ya no se encontraba disponible, se procedió a descargar la herramienta mediante un repositorio en GitHub [3], el cual proporciona diferentes versiones de esta herramienta. Primero se intentó con la más actualizada que fue la 3.8.

Se formateó la tarjeta con SDcard descargada de https://www.sdcard.org/, seleccionando el sistema operativo compatible para realizar la descarga y utilizando las opciones por defecto.

Al momento de instalar los componentes en la Raspberry, se presentaron errores en 5 archivos diferentes:

![](https://github.com/user-attachments/assets/81246dae-0674-406d-92ca-ce66ccb8cfab)
![](https://github.com/user-attachments/assets/f4fe4109-9269-4817-b0d5-7ef51794b2dd)
![](https://github.com/user-attachments/assets/09bc5cf0-42f8-4c0d-bf59-b5a10c9b8b7e)
![](https://github.com/user-attachments/assets/d84d143c-2008-4de0-94dd-1782a9b66260)
![](https://github.com/user-attachments/assets/e602b5d7-3171-46a9-b637-8a8ac6173d71)

Cabe destacar, que al principio no visualizaremos todas las opciones disponibles de instalación. Para lograr esto debemos conectar nuestra Raspberry Pi a Internet, mediante el cable de Ethernet o WiFi. En este caso se optó por la segunda opción ya que el dispositivo cuenta con WiFi. Una vez conectado debemos esperar que cargue e inicialicen todas las opciones correctamente.

Se realizó esta prueba con diferentes versiones de NOOBS [5].

### Resultado

Con cada versión se presenciaron los mismos errores presentes en las imágenes. Por lo que se determinó que **esta alternativa no es viable**.

## Alternativa 3: Instalación mediante PINN

### Descripción
También se probó instalar mediante PINN [6] (similar a NOOBS pero más actualizada). El problema es que no trae el Windows IoT Core, solo tiene sistemas operativos exclusivos de Linux.

### Resultado
Esta opción de instalación **tampoco es viable**.

# Semana 5:
Del 7 de octubre al 13 de octubre

## Alternativa 4: Instalación exitosa de Windows 10 IoT Core Mediante FFU Preconstruida
 
### Descripción
Basándonos en el video [7], se investigó que el archivo ‘Windows_IoT_Core_RPI2_BUILD.zip’ descargado de [8], contiene una imagen ISO con un instalador que nos provee con una imagen FFU ‘flash.ffu’ ya preconstruida.

Al finalizar la descarga veremos el siguiente archivo:

![imagen1](https://github.com/user-attachments/assets/071d40df-c48b-4050-95f9-ecd306b1c178)

Luego extraemos en una carpeta el contenido y obtendremos el siguiente instalador:

![imagen2](https://github.com/user-attachments/assets/831b26b6-39ed-4c98-a3bf-2463433d7466)

Solo debemos aceptar las condiciones e instalar normalmente. Al finalizar la descarga buscaremos el archivo “flash.FFU”. La ubicación del mismo estará indicada por el mismo instalador antes de finalizar la instalación. Por lo general se encuentra en:
‘C:\Archivos de programa (x86)\Microsoft IoT\FFU\RaspberryPi2’

![imagen3](https://github.com/user-attachments/assets/b27f15de-94e4-426a-97b2-75ea77eb6d26)



### Resultado





# Bibliografía

[1] Enlace a la versión de Windows 10 IoT Core 1607 (visitado el 09/10/2024): https://archive.org/details/windows-10-iot-core-version-1607

[2] Enlace a la versión de Windows 10 IoT Core 1703 (visitado el 09/10/2024): https://archive.org/details/en_windows_10_iot_core_version_1703_update_march_2017_arm_x86_x64_dvd_10216670

[3] Repositorio en GitHub de NOOBS (visitado el 09/10/2024): https://github.com/raspberrypi/noobs

[4] Video de instalación de NOOBS (visitado el 09/10/2024): https://www.youtube.com/watch?v=7Zt52GG_kmE&list=WL&index=1&t=142s

[5] Versiones de NOOBS desde el año 2013 hasta el 2022 (visitado el 09/10/2024): https://downloads.raspberrypi.org/NOOBS/images/ 

[6] Repositorio de PINN (visitado el 09/10/2024): https://github.com/procount/pinn-os/tree/master/mctest
