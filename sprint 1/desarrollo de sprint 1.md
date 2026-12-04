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
<img width="1917" height="1197" alt="particion manual" src="https://github.com/user-attachments/assets/0e2d1aae-086f-4ca4-b69d-afe9c388c6f3" />

# Comprobar si el disco todavía sigue ahí después de haber instalado AlmaLinux con todo y particiones
<img width="1917" height="1197" alt="memoriaraiz" src="https://github.com/user-attachments/assets/1159f35a-76df-4ef3-a7c2-b601bbe8b5f1" />

## MAPEO DE PARTICIONES
| Partición | Tamaño | Porqué |
|---|---|---|
| ext4 | 15 GB | es por que es la raíz va montado el SO y el software a descargar y el instalado |
| swap | 3 GB | por si la RAM falla por alcanzar su máxima capacidad accede a la virtual |
| home | 3.9 GB | Los archivos de los usuarios documentos, descargas etc separados del sistema |

### Tabla donde se Asignan los Recursos
<img width="1917" height="1197" alt="cfg particiones" src="https://github.com/user-attachments/assets/b50b6dcb-c0ee-4ebb-abca-0f36b31b2fd5" />

# Nombre de la maquina
<img width="1600" height="999" alt="image" src="https://github.com/user-attachments/assets/727d581e-2d2e-4199-bebe-44f606532bd7" />

# PARTICIÓN DE MEMORIA
<<img width="1600" height="999" alt="image" src="https://github.com/user-attachments/assets/bbdf8c93-689d-41f0-9b46-aad4c7ce3563" />


## Requerimiento de los Dos navegadores **Firefox y Chromium**
### Chromium (Version 158.0.8127.88 for Linux)
### Gedit (Version 46.2)

<<img width="1600" height="999" alt="image" src="https://github.com/user-attachments/assets/86a656fa-5e96-48eb-ae3b-5cd5f47bdba0" />


**Codigos de instalacion:**
- sudo apt update
- sudo apt install -y chromium gedit
<----

# **No dejaba instalar Chromiun**
<img width="1600" height="999" alt="image" src="https://github.com/user-attachments/assets/5612f223-2ca9-4bdc-b36b-641fa137f3b3" />

# **Instalar Chromiun**
<img width="1600" height="999" alt="image" src="https://github.com/user-attachments/assets/6a3d7437-f13d-40ff-85b0-e6f74c9de9fd" />


### **Chromium instalado**
<img width="1600" height="999" alt="image" src="https://github.com/user-attachments/assets/9f8514e2-99f2-4116-96b9-cfb1f0c2d4b8" />

### Curiosidad del dia 
- No dejo instalar chromiun por el tiempo del computador host con la maquina virtual

## Punto 1.3 requerimiento de los Dos editores **gedit y nano**
**Codigo de instalacion:**
- sudo apt update
- sudo apt install -y chromium gedit
  <<img width="1600" height="999" alt="image" src="https://github.com/user-attachments/assets/8391984b-3c36-4b20-866e-607396652bae" />


### Curiosidad del dia 2 
- Debian Live ya viene con Nano instalado así que solo se procederá
a mostrar junto al gedit funcionando.
- Se utiliza el mismo codigo que el chromium debido a que se instala los dos
en paquete.

## Captura de pantalla de confirmación paso completado con extito
- se procede a demostrar que el Chromium el Gedit junto con
Mozilla Firefox y Nano estan funcionando normalmente en Debian live montado en virtual box,
<img width="1600" height="999" alt="image" src="https://github.com/user-attachments/assets/2c51acbe-5d61-4d3a-be01-66f6d5fb77e2" />

## Captura de la maquina virtual apagada tomado una instantanea
<img width="1600" height="999" alt="image" src="https://github.com/user-attachments/assets/757ed7e3-ab62-4289-a792-4a3e0cf10806" />


# **Punto 2 VMs de la Consola
## VMs de consola (g02-consola)

### Iniciamos con la Instalación del AlmaLinux versión 10.3 XCFE "Por que era la mas liviana de la versión DVD pesaba 16GB mucho para un equipo" con particionado manual

### Propiedades de la maquina virtual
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
<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/76236427-f873-42e2-939a-03157604b97a" />


### Tabla de particion

| Partición | Tamaño | Por qué |
|---|---|---|
| / | 15 GB | El sistema base, sin entorno gráfico |
| /var | 3 GB | Docker guarda sus imágenes en /var/lib/docker |
| swap | 3 GB | Mínimo de la guía |
| /home | 4 GB | Solo guardamos archivos pequeños |

### Captura de particiones confirmadas 
<----
# Particion por consola
<img width="1599" height="899" alt="image" src="https://github.com/user-attachments/assets/d63d7a41-485c-491c-9555-2abd976dedbd" />
 
### Maquina funcionando
<img width="1917" height="1197" alt="maquinavirtualfuncionandosindiscooptico" src="https://github.com/user-attachments/assets/23b24abf-4e87-4246-9493-fdc78fa8a9e3" />

### Captura (instantánea **instalacion limpia**) maquina apagada
**Es aquí en donde se finaliza el punto numero 2 instalación de la consola esta imagen simboliza que todo se cumplio correctamente para asi asegurar la nota maxima** 
<img width="1600" height="999" alt="image" src="https://github.com/user-attachments/assets/28d39af0-97e0-48e9-ab4b-6ccfdae4da54" />


# **Punto numero 3 configuracion de Red **
- sabemos por medio del PDF **proyecto final** que VirtualBox usa NAT así que nuestras dos maquinas tanto la grafica como la de consola no interactuaran entre ellas a través de este tipo de red por lo que se procede a hacer la instalación de adaptadores para hacer posible una comunicación entre las maquinas virtuales se va a realizar en forma ordenada para una clara comprencion del lector.
<img width="1600" height="999" alt="image" src="https://github.com/user-attachments/assets/2aa40831-a4df-48ba-8f0c-89484c462728" />


## Configuracion inicial de VMs

**Estado inicial red maquina grafica** MAKE Y GIT YA VIENEN INSTALADAS EN EL ALMA LINUX

## Comandos de uso para este proceso

|Codigo|Para que sirve|ejemplo|
|---|---|---|
|IP a|sirve para conocer la IP de nuestra maquina virtual asi como la NAT|192.168.56.XX|
|ping -c 4 (IP)|sirve para enviar los paquetes de datos entre las maquinas y si llegan con exito o se pierden|4 enviados, perdidos, recibidos|

## DATO IMPORTANTE
- Es muy necesario anotar la IP del anfitrión en cada maquina para posteriormente completar el segundo código por ejemplo **ping -c 4 192.168.56.XX (maquina grafica)** **ping -c 4 192.168.56.XX (maquina consola)** de lo contario no podrá establecer una comunicación  

## Ejecución de los comandos para conectar enviar Datos en ambas Maquinas Virtuales

### Ping maquina grafica enviado con éxito :)
<img width="1600" height="999" alt="image" src="https://github.com/user-attachments/assets/83d1e43d-af87-4df4-a0e2-e799fe88dfb3" />


### Ping maquina consola enviado con éxito :)


# **4-SSH** 
## "SECURE SHELL controlar de manera remota la consola" El objetivo principal de este punto es saber si estamos haciendo una conexión entre ambas maquinas por SSH para controlar la consola de Alma Linux por medio de Debian Live en la maquina virtual de la grafica.

## Comandos a utilizar para completar este punto
|Codigo|para que sirve|ejemplo|
|---|---|---|
|SSH usuario@direccion-de-la-consola|sirve para conectar la consola a la grafica a través de los servicios SSH|pepitoperez@192.168.56.xx|
|sudo systemctl status sshd|sirve para saber si el servicio esta activo de lo contario el codigo anterior no funcionara|it's rinning|

### Captura la sesión SSH abierta con el prompt de la consola
Con esto queda evidente que lo hicimos correctamente los pasos.
<img width="1600" height="999" alt="image" src="https://github.com/user-attachments/assets/c97ba0c9-67a2-41d7-bf52-c45c25ffd513" />


# **Paso FINAL 100% DEL SPRINT 1 (instantáneas)** 
### Instantanea maquina virtual grafica Debian Live
<<img width="1600" height="999" alt="image" src="https://github.com/user-attachments/assets/eb614ff5-2b07-4f0b-a4bc-8d415a1bf97b" />

### Instantánea maquina virtual grafica Alma Linux 
<img width="1599" height="899" alt="image" src="https://github.com/user-attachments/assets/e944601c-7af9-4692-b625-027e5cea82ff" />


### **-video de 3 minutos 2 commits por integrante 
- LINK: [https://youtube.com/shorts/larOLCyAW_Y?si=w5WfCZQK2avoXIR1]

## **codigo archivo codigo_sprint1.txt** 
### Este Código fue enviado el día jueves ya que es muy necesario para obtener la nota máxima sin el es Sprint 1 queda descalificado 
<img width="1600" height="999" alt="image" src="https://github.com/user-attachments/assets/b1c19991-7601-428b-94e5-ecc70e4af6de" />

## Recursos importantes para completar el paso

|recurso|para que sirve|
|---|---|
|NN02-DT7E|codigo subido al campus correspondiente al grupo 2 para que la entrega del sprint 1 sea valida|
|echo "SU CODIGO" > codigo_sprint1.txt|comando para crear el archivo txt|

## **DISTRIBUCION DE TRABAJO POR INTEGRANTE DEL EQUIPO**

| Integrante | Qué hizo | Commits |
|---|---|---|
| FREINER | instale las maquinas virtuales y añadí comits al repositorio |  |
| BAIRON | Instale y configure las maquinas virtuales, la red, SSH y las instantáneas |  |


