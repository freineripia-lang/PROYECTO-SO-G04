# ** SPRINT 1 DESARROLLO **

## **Los 5 puntos que aseguran la nota máxima para sprint 1**

### ** 1-VMs gráfica **
**primer punto VMs gráfica (g02-grafica)**
Iniciamos con la Instalación de Debian live versión 13.8.0 edicion 64 bits "por economizar recursos de un PC de 8GB" con particionado manual (hasta este punto se cumple que no se borro el disco evitando des conteo de puntos).
## Propiedades de la maquina virtual ya montada 
<img width="1915" height="1190" alt="Captura de pantalla 2026-12-03 195402" src="https://github.com/user-attachments/assets/cd46f9be-1789-40c1-b7d0-280b9c280af5" />
# aquí ya está montado el disco debían 
<img width="1917" height="1193" alt="Captura de pantalla 2026-12-03 201133" src="https://github.com/user-attachments/assets/935eec7c-ffc4-4223-ad09-400b0e7890f7" />
en esta parte ya está funcionando la maquina con el disco óptico, lista para hacer la partición manual 
<img width="1915" height="1197" alt="Captura de pantalla 2026-12-03 201439" src="https://github.com/user-attachments/assets/a388dbd0-92f3-4f8d-896e-bc4579313cf1" />

# MAPEO/PARTICIÓN

|ASIGNACIÓN DE MEMORIA|DIR|
|---------|-----------|
|Dev1 /sda1-| ext4     |
|Dev2 /sda2| swap      |
|Dev3 /sda3| home      |

**NO USAMOS BORRAR YA QUE DEJAMOS EL DISCO 100% REAL**

<----

# Comprobar si el disco todavía sigue ahí después de haber instalado AlmaLinux con todo y particiones
<----

## MAPEO DE PARTICIONES
| Partición | Tamaño | Porqué |
|---|---|---|
| ext4 | 15 GB | es por que es la raíz va montado el SO y el software a descargar y el instalado |
| swap | 3 GB | por si la RAM falla por alcanzar su máxima capacidad accede a la virtual |
| home | 3.9 GB | Los archivos de los usuarios documentos, descargas etc separados del sistema |

### Tabla donde se Asignan los Recursos
<----

#Captura de Pantalla de los Cuatro Códigos
<----

## Requerimiento de los Dos navegadores **Firefox y Chromium**
### Chromium (Version 158.0.8127.88 for Linux)
### Gedit (Version 46.2)

<----

**Codigos de instalacion:**
- sudo apt update
- sudo apt install -y chromium gedit
<----

### **Chromium funcionando**

<----

### Curiosidad del dia 1
- Debian live ya viene con Mozilla Firefox instalado así que solo se procederá
a mostrar junto al Chromium funcionando

## Punto 1.3 requerimiento de los Dos editores **gedit y nano**
**Codigo de instalacion:**
- sudo apt update
- sudo apt install -y chromium gedit

### Curiosidad del dia 2 
- Debian Live ya viene con Nano instalado así que solo se procederá
a mostrar junto al gedit funcionando.
- Se utiliza el mismo codigo que el chromium debido a que se instala los dos
en paquete.

## Captura de pantalla de confirmación paso completado con extito
- se procede a demostrar que el Chromium el Gedit junto con
Mozilla Firefox y Nano estan funcionando normalmente en Debian live montado en virtual box,
<----

## Captura de la maquina virtual apagada tomado una instantanea

<----

# **Punto 2 VMs de la Consola
## VMs de consola (g02-consola)

### Iniciamos con la Instalación del AlmaLinux versión 10.3 XCFE "Por que era la mas liviana de la versión DVD pesaba 16GB mucho para un equipo" con particionado manual

### Propiedades de la maquina virtual
<----

### Captura asignación de recursos
- (Estan planteados obligatoriamente en el pdf **proyecto final** para evitar desconteo de puntos)
<----

### Punto a destacar
- se opto por instalación tipo consola de Alma Linux a diferencia de Debian Live para poner en practica lo aprendido en la clase Docker en consola de Google
<----

### MAPEO/PARTICION

|ASIGNACION DE MEMORIA|DIR|
|---------|-----------|
|dev1/sda1| ext4      |
|dev2/sda2| swap      |
|dev3/sda3| home      |
|dev4/sda4| var       |

### Evidencia de que se usa la partición manual
<----

### Tabla de particion

| Partición | Tamaño | Por qué |
|---|---|---|
| / | 15 GB | El sistema base, sin entorno gráfico |
| /var | 3 GB | Docker guarda sus imágenes en /var/lib/docker |
| swap | 3 GB | Mínimo de la guía |
| /home | 4 GB | Solo guardamos archivos pequeños |

### Captura de particiones confirmadas 
<----

### Instalación ya finalizada
<----

### Maquina funcionando
<----

# Ejecución de los 4 códigos para g02-consola

|Codigo|para que sirve|
|------|--------------|
|hostname|sirve para saber el nombre del host en este caso go2-consola|
|lsblk|sirve para ver las particiones en este caso las cuatro que se crearon previamente|
|df -h|sirve para ver el espacio en disco|
|cat /etc/fstab| sirve para ver el batch|

### Código 1 host (g02-consola)
<---

### Codigo 2 lsblk (particion correcta de los /, /home, swam, /var)
<----

### Código 3 df -h (espacio de disco)

<----

### Código 4 cat /etc/fstab (para ver el contenido de archivo)
<----

# las 5 Herramientas instaladas
## Requerido obligatoriamente en el PDF

|HERRAMIENTA|PARA QUE SIRVE|VERSION|
|---|---|---|
|MAKE|para automatizar codigo que se repite verifica **GNU MAKE**|4.3|
|RSYNC|para copiar y sincronizar archivos o carpetas de manera eficiente|3.2.7 protocol v31|
|CURL|para transferir datos desde o hacia un servidor usando múltiples protocolos (HTTP, HTTPS, FTP etc)|7.76.1 red hat|
|GIT|para guardar el historial de cambios del código fuente y colaborar en proyectos de software|2.52.0|
|WGET|para descargar archivos desde internet de forma no interactiva con soporte para descargas recursivas (bajar sitios completos o múltiples carpetas)|V3|


### Código de instalación para las 5 herramientas
"sudo dnf install -y make rsync curl git wget"

### Primera herramienta make (version 4,3) 
<----

### Segunda herramienta rsync (version 3.2.7 protocol v31)
<----

### Tercera herramienta curl (versión 7.76.1)
<----

### cuarta herramienta git (versión 2.52.0)
<

### Quinta herramienta wget (version V3)
<----

### Captura (instantánea **instalacion limpia**) maquina apagada
**Es aquí en donde se finaliza el punto numero 2 instalación de la consola esta imagen simboliza que todo se cumplio correctamente para asi asegurar la nota maxima** 
<----

# **Punto numero 3 configuracion de Red **
- sabemos por medio del PDF **proyecto final** que VirtualBox usa NAT así que nuestras dos maquinas tanto la grafica como la de consola no interactuaran entre ellas a través de este tipo de red por lo que se procede a hacer la instalación de adaptadores para hacer posible una comunicación entre las maquinas virtuales se va a realizar en forma ordenada para una clara comprencion del lector.

## Configuracion inicial de VMs

**Estado inicial red maquina grafica**

<----

### Estado inicial red maquina consola
<----

## Comandos de uso para este proceso

|Codigo|Para que sirve|ejemplo|
|---|---|---|
|IP a|sirve para conocer la IP de nuestra maquina virtual asi como la NAT|192.168.56.XX|
|ping -c 4 (IP)|sirve para enviar los paquetes de datos entre las maquinas y si llegan con exito o se pierden|4 enviados, perdidos, recibidos|

## Ejecución de los comandos para conocer la IP en ambas maquinas virtuales

**Comandos: (ip a) en grafica.
<----

**Comandos: (ip a) en consola.
<----

## DATO IMPORTANTE
- Es muy necesario anotar la IP del anfitrión en cada maquina para posteriormente completar el segundo código por ejemplo **ping -c 4 192.168.56.XX (maquina grafica)** **ping -c 4 192.168.56.XX (maquina consola)** de lo contario no podrá establecer una comunicación  

## Ejecución de los comandos para conectar enviar Datos en ambas Maquinas Virtuales

### Ping maquina grafica enviado con éxito :)

<img width="959" height="539" alt="image" src="https://github.com/user-attachments/assets/cef821fe-46a2-4990-9759-d7fb83281b13" />

### Ping maquina consola enviado con éxito :)

<img width="959" height="539" alt="image" src="https://github.com/user-attachments/assets/50e7217c-b8ae-41fa-9610-11cd70183fd0" />

# **4-SSH** 
## "SECURE SHELL controlar de manera remota la consola" El objetivo principal de este punto es saber si estamos haciendo una conexión entre ambas maquinas por SSH para controlar la consola de Rocky Linux por medio de Linux Mint la maquina virtual de la grafica.

## Comandos a utilizar para completar este punto
|Codigo|para que sirve|ejemplo|
|---|---|---|
|SSH usuario@direccion-de-la-consola|sirve para conectar la consola a la grafica a través de los servicios SSH|pepitoperez@192.168.56.xx|
|sudo systemctl status sshd|sirve para saber si el servicio esta activo de lo contario el codigo anterior no funcionara|it's rinning|

## El servicio esta activo

<img width="959" height="539" alt="image" src="https://github.com/user-attachments/assets/b687791f-4d7a-40ac-a737-37eed7718b77" />

### Captura la sesión SSH abierta con el prompt de la consola
-con esto queda evidente que lo hicimos correctamente los pasos ╰(*°▽°*)╯

<img width="959" height="539" alt="image" src="https://github.com/user-attachments/assets/7ae55ba1-a7f2-4128-9ec9-fc89407f88b2" />

# **Paso FINAL 100% DEL SPRINT 1 (instantáneas)** 
### Instantanea maquina virtual grafica Linux Mint

<img width="959" height="539" alt="image" src="https://github.com/user-attachments/assets/53bfcc7c-2261-484a-b897-f8d33e212040" />

### Instantánea maquina virtual grafica Rocky Linux 

<img width="959" height="539" alt="image" src="https://github.com/user-attachments/assets/991d3d87-1ed5-4841-bb78-333ea0765c56" />

### **-video de 3 minutos 2 commits por integrante 
- LINK: [https://youtu.be/95-AqUwfWZQ]
- LINK: [https://www.youtube.com/watch?v=pCTf1GZEyng]

## **codigo archivo codigo_sprint1.txt** 
### Este Codigo fue enviado el dia miercoles es muy necesario para obtener la nota maxima sin el es Sprint 1 queda descalificado 

## Recursos importantes para completar el paso

|recurso|para que sirve|
|---|---|
|NN02-DT7E|codigo subido al campus correspondiente al grupo 2 para que la entrega del sprint 1 sea valida|
|echo "SU CODIGO" > codigo_sprint1.txt|comando para crear el archivo txt|

## Código en Debian live 
<----

## Codigo en Alma linux
<----

## las dos maquinas funcionando correctamente
<----

## **DISTRIBUCION DE TRABAJO POR INTEGRANTE DEL EQUIPO**

| Integrante | Qué hizo | Commits |
|---|---|---|
| FREINER | instale las maquinas virtuales y añadí comits al repositorio |  |
| BAIRON | Instale y configure las maquinas virtuales, la red, SSH y las instantáneas |  |


