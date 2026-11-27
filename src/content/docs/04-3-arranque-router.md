---
title: 🧮 UP4.3. Etapas de la secuencia de arranque del router - CE4.b)
---

### RA4. Administra las funciones básicas de un «router» estableciendo opciones de configuración para su integración en la red.

| Criterio de evaluación | Tipo | Ponderación |
|:-----------|:-----:|:-----:|
| b) Se han utilizado distintos métodos para acceder al modo de configuración del router. | Teórico | 10 % |

### 1. Introducción
Un router es un dispositivo de red que necesita un sistema operativo para realizar sus funciones de encaminamiento, administración y comunicación entre redes. Al encender un router, este no comienza a funcionar inmediatamente. Antes debe realizar una serie de comprobaciones y operaciones internas que permiten verificar el hardware, cargar el sistema operativo y aplicar la configuración almacenada. A este conjunto de operaciones se le denomina **secuencia de arranque** (*boot sequence*). Conocer este proceso es importante para un administrador de sistemas, ya que permite:
- Comprender qué sucede cuando encendemos o reiniciamos un router.
- Identificar posibles problemas durante el inicio.
- Detectar errores relacionados con el hardware o el sistema operativo.
- Comprender qué ocurre cuando el router no encuentra su archivo de configuración.
- Recuperar un dispositivo que no consigue arrancar correctamente.

En los routers Cisco que utilizaremos en Cisco Packet Tracer, el proceso de arranque está relacionado con varios componentes fundamentales:
- **ROM:** contiene el programa de diagnóstico inicial y el cargador de arranque.
- **POST:** realiza comprobaciones del hardware.
- **Bootstrap:** localiza y carga el sistema operativo.
- **IOS:** sistema operativo del router.
- **NVRAM:** almacena habitualmente la configuración de inicio.
- **RAM:** almacena la configuración activa y los procesos que se ejecutan durante el funcionamiento.

### 2. Componentes que intervienen en el arranque
Para comprender la secuencia de arranque debemos conocer primero los componentes de hardware y software que participan en ella.

#### 2.1. ROM (Read Only Memory)
La ROM es una memoria no volátil que conserva su contenido aunque el router se apague. En ella se almacena el código necesario para iniciar el dispositivo, incluyendo las rutinas de diagnóstico y el programa de arranque (*bootstrap*). Sus funciones principales son:
- Ejecutar las comprobaciones iniciales del hardware.
- Iniciar el proceso de arranque.
- Proporcionar mecanismos básicos de recuperación.
- Permitir el acceso a determinados modos de mantenimiento, dependiendo del modelo.

#### 2.2. RAM (Random Access Memory)
La RAM es una memoria volátil que se utiliza mientras el router está funcionando. Cuando apagamos el dispositivo, su contenido se pierde. Durante el funcionamiento almacena, entre otros elementos:
- El sistema operativo IOS cargado en memoria.
- La configuración activa del router.
- Las tablas de encaminamiento.
- Las tablas ARP y otros datos temporales.
- Los procesos y estructuras necesarias para el funcionamiento del dispositivo.

Una parte especialmente importante es la configuración activa, denominada `running-config`.

#### 2.3. NVRAM (Non-Volatile Random Access Memory)
La NVRAM es una memoria no volátil que permite conservar información aunque el router se apague. En los routers Cisco tradicionales se utiliza para almacenar la configuración de inicio, denominada `startup-config`. Cuando el router termina de cargar IOS, puede copiar esta configuración a la RAM para aplicarla durante el funcionamiento.

#### 2.4. Memoria Flash
La memoria Flash es un almacenamiento no volátil que permite guardar archivos incluso después de apagar el dispositivo. En muchos routers Cisco se utiliza para almacenar:
- La imagen del sistema operativo IOS.
- Otros archivos necesarios para el funcionamiento del dispositivo.
- Archivos auxiliares, dependiendo del modelo.

Durante el arranque, el router puede localizar en esta memoria la imagen del sistema operativo que debe cargar.

#### 2.5. Resumen de las memorias

| Componente | Tipo de memoria | Información principal | ¿Pierde los datos al apagar? |
|---|---|---|---|
| ROM | No volátil | Código de inicio y diagnóstico | No |
| RAM | Volátil | IOS en ejecución y configuración activa | Sí |
| NVRAM | No volátil | Configuración de inicio | No |
| Flash | No volátil | Imagen IOS y otros archivos | No |

Es importante no confundir la configuración activa (`running-config`) con la configuración de inicio (`startup-config`). La primera se encuentra en RAM y la segunda se almacena habitualmente en NVRAM.

### 3. Primera etapa: encendido y comprobación del hardware (POST)
La secuencia de arranque comienza cuando el router recibe alimentación eléctrica y se enciende. En ese momento, el procesador comienza a ejecutar las instrucciones almacenadas en la ROM. Una de las primeras operaciones es realizar el POST (*Power-On Self-Test*), que consiste en una serie de comprobaciones destinadas a verificar que los componentes principales del dispositivo funcionan correctamente.

#### 3.1. ¿Qué comprueba el POST?
Dependiendo del modelo del router, durante esta fase se pueden comprobar elementos como:
- El procesador.
- La memoria RAM.
- Determinados componentes de la placa base.
- Las interfaces y otros elementos de hardware.
- Otros componentes internos necesarios para el arranque.

El objetivo es detectar posibles fallos antes de intentar cargar el sistema operativo.

#### 3.2. ¿Qué sucede si se produce un error?
Si el POST detecta un problema importante, el router puede:
- Mostrar mensajes de error por la consola.
- Encender determinados indicadores LED.
- Detener el proceso de arranque.
- Reiniciarse o quedar en un estado de funcionamiento limitado.

Por ejemplo, si existe un problema con la memoria RAM, el dispositivo podría no ser capaz de continuar con el proceso normal de inicio.

#### 3.3. Importancia de los indicadores LED
Durante el encendido también podemos observar los indicadores luminosos del router. Los LED pueden mostrar diferentes estados dependiendo del fabricante y del modelo. Por ejemplo:
- Un LED de alimentación puede indicar que el dispositivo recibe corriente.
- Un LED de sistema puede mostrar que se está realizando el proceso de inicio.
- Los LED de las interfaces pueden indicar el estado de los enlaces.

### 4. Segunda etapa: ejecución del programa Bootstrap
Una vez realizadas las comprobaciones iniciales, el router ejecuta el programa Bootstrap. El Bootstrap es un pequeño programa almacenado en la ROM cuya función principal es localizar y cargar el sistema operativo del dispositivo. Podemos entenderlo como el componente encargado de iniciar el sistema operativo.

#### 4.1. Funciones del Bootstrap
Entre sus funciones principales se encuentran:
1. Inicializar los elementos necesarios para continuar el arranque.
2. Consultar la información de arranque disponible.
3. Localizar una imagen válida del sistema operativo.
4. Cargar IOS en la memoria RAM.
5. Transferir el control al sistema operativo una vez cargado.

#### 4.2. Localización del sistema operativo
El router necesita saber dónde se encuentra la imagen de IOS que debe utilizar. Dependiendo del modelo y de la configuración, puede buscarla en:
- La memoria Flash.
- Un servidor de red, mediante mecanismos de recuperación o arranque por red compatibles.
- Otras ubicaciones admitidas por el dispositivo.

En los routers Cisco tradicionales, el registro de configuración (*configuration register*) y las variables de arranque pueden influir en el comportamiento del proceso.

#### 4.3. ¿Qué ocurre si no encuentra IOS?
Si el Bootstrap no consigue localizar una imagen válida del sistema operativo, el router no podrá iniciar su funcionamiento normal. Puede ocurrir que:
- Muestre mensajes de error.
- Busque imágenes alternativas.
- Entre en un entorno limitado de recuperación.
- Termine mostrando un indicador de modo ROMMON, si el modelo dispone de él.

Por ejemplo, en determinados routers Cisco podemos encontrar un indicador similar a:

```text
rommon 1 >
```

Este indicador significa que el dispositivo se encuentra en un entorno de monitorización de ROM y no ha completado el arranque normal de IOS. No debemos confundir este entorno con el modo de configuración habitual de Cisco IOS.

### 5. Tercera etapa: carga del sistema operativo IOS
Una vez localizada una imagen válida, el Bootstrap inicia su carga en la memoria RAM. IOS (*Internetwork Operating System*) es el sistema operativo tradicional de numerosos dispositivos Cisco. Es el encargado de proporcionar las funciones necesarias para administrar y controlar el router.

#### 5.1. ¿Qué funciones realiza IOS?
Entre sus principales funciones se encuentran:
- Gestionar las interfaces de red.
- Encamin ar paquetes entre diferentes redes.
- Mantener tablas de encaminamiento.
- Gestionar protocolos de red.
- Proporcionar mecanismos de seguridad.
- Permitir la administración mediante comandos.
- Gestionar servicios como DHCP, cuando el modelo y la versión lo permiten.

#### 5.2. Carga en memoria RAM
El sistema operativo se carga desde su ubicación de almacenamiento hasta la memoria RAM. De esta forma, IOS puede ejecutarse y utilizar los recursos del dispositivo. El proceso puede representarse de la siguiente manera:

```text
+-------------------+
| Memoria Flash     |
|                   |
| Imagen de IOS     |
+---------+---------+
          |
          | Carga del sistema operativo
          v
+-------------------+
| Memoria RAM       |
|                   |
| IOS en ejecución  |
+-------------------+
```

#### 5.3. Mensajes durante la carga
Mientras se carga IOS, es posible observar mensajes en la consola. Por ejemplo, en determinados dispositivos Cisco pueden aparecer mensajes relacionados con la descompresión de la imagen:

```text
System Bootstrap, Version ...
Loading "flash:..."
...
```

#### 5.4. Problemas durante esta etapa
Algunos problemas que pueden impedir la carga correcta de IOS son:
- Imagen del sistema operativo dañada.
- Imagen incompatible con el modelo del router.
- Archivo inexistente.
- Memoria Flash con problemas.
- Configuración de arranque incorrecta.

Cuando se produce alguno de estos problemas, el router puede no completar el arranque normal.

### 6. Cuarta etapa: búsqueda y carga de la configuración de inicio
Una vez cargado IOS, el router debe obtener la configuración que utilizará durante su funcionamiento. En los routers Cisco tradicionales, esta configuración se encuentra habitualmente en la NVRAM, dentro del archivo `startup-config`.

#### 6.1. ¿Qué información contiene la configuración de inicio?
El archivo de configuración puede incluir información como:
- Nombre del router.
- Direcciones IP de las interfaces.
- Máscaras de red.
- Rutas estáticas.
- Configuración del servicio DHCP.
- Contraseñas y usuarios.
- Configuración de acceso remoto.
- Listas de control de acceso (ACL).
- Otros parámetros de funcionamiento.

Por tanto, la configuración de inicio determina cómo debe comportarse el router después de completar el arranque.

#### 6.2. Copia de la configuración a RAM
Cuando IOS encuentra una configuración de inicio válida, normalmente la carga en la memoria RAM. De esta forma, el router dispone de una configuración activa que puede utilizar durante su funcionamiento. El proceso puede representarse así:

```text
+-------------------+
| NVRAM             |
|                   |
| startup-config    |
+---------+---------+
          |
          | Carga de configuración
          v
+-------------------+
| RAM               |
|                   |
| running-config    |
+-------------------+
```

#### 6.3. ¿Qué ocurre si no existe configuración de inicio?
Si el router no encuentra una configuración de inicio válida, puede iniciar un proceso de configuración inicial. En determinados routers Cisco aparece un mensaje similar a:

```text
Would you like to enter the initial configuration dialog? [yes/no]:
```

Este mensaje permite iniciar un asistente de configuración inicial. Si no queremos utilizarlo, podemos responder:

```text
no
```

A continuación, podremos acceder a la línea de comandos y configurar el router manualmente.

#### 6.4. Diferencia entre configuración de inicio y configuración activa

| Característica | startup-config | running-config |
|---|---|---|
| Ubicación habitual | NVRAM | RAM |
| Persistencia al apagar | Sí | No |
| Contenido | Configuración guardada para el próximo arranque | Configuración actualmente activa |
| Modificación | Mediante comandos de copia o gestión de archivos | Mediante comandos de configuración |

Es fundamental comprender esta diferencia. Si modificamos la configuración del router y no guardamos los cambios, podemos perderlos cuando el dispositivo se apague o reinicie.

### 7. Quinta etapa: inicialización de interfaces y puesta en funcionamiento
Una vez cargados IOS y la configuración de inicio, el router continúa inicializando los elementos necesarios para ofrecer sus servicios. Entre otras operaciones, se aplican los parámetros de configuración y se ponen en funcionamiento los procesos y las interfaces que correspondan.

#### 7.1. Inicialización de interfaces
El router aplica la configuración de sus interfaces de red. Por ejemplo, si tenemos una interfaz configurada con:

```text
interface gigabitEthernet 0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
```

El router intentará activar dicha interfaz. Debemos tener en cuenta que una interfaz puede encontrarse administrativamente apagada si no se ha configurado `no shutdown`.

#### 7.2. Estados de las interfaces
Para consultar el estado de las interfaces podemos utilizar:

```text
Router# show ip interface brief
```

El comando muestra información resumida sobre las interfaces, sus direcciones IP y su estado. Algunos estados habituales son:

| Estado | Significado |
|---|---|
| `up/up` | La interfaz está activa y el protocolo de línea funciona correctamente. |
| `administratively down/down` | La interfaz está deshabilitada mediante configuración. |
| `down/down` | La interfaz no dispone de un enlace físico operativo o existe otro problema de nivel físico. |
| `up/down` | La capa física está activa, pero el protocolo de línea no funciona correctamente. |

#### 7.3. Inicio de los servicios de red
El router también inicializa los procesos y servicios que tiene configurados. Por ejemplo:
- Protocolos de encaminamiento.
- Servicio DHCP.
- Funciones de traducción de direcciones (NAT), si están configuradas.
- Listas de control de acceso.
- Servicios de administración remota.

#### 7.4. Comprobación del funcionamiento
Una vez completado el arranque, podemos realizar algunas comprobaciones básicas:

```text
Router# show version
Router# show ip interface brief
Router# show running-config
Router# show ip route
```

Estos comandos permiten consultar información sobre el sistema operativo, las interfaces, la configuración activa y las rutas conocidas por el router.

### 8. Resumen de la secuencia completa de arranque
La secuencia de arranque de un router Cisco tradicional puede resumirse en las siguientes etapas.

#### 8.1. Diagrama del proceso

```text
             ENCENDIDO DEL ROUTER
                     |
                     v
          +----------------------+
          | 1. Ejecución de ROM  |
          +----------------------+
                     |
                     v
          +----------------------+
          | 2. POST              |
          | Comprobación hardware|
          +----------------------+
                     |
                     v
          +----------------------+
          | 3. Bootstrap         |
          | Programa de arranque |
          +----------------------+
                     |
                     v
          +----------------------+
          | 4. Localización de   |
          |    la imagen IOS     |
          +----------------------+
                     |
                     v
          +----------------------+
          | 5. Carga de IOS      |
          |    en memoria RAM    |
          +----------------------+
                     |
                     v
          +----------------------+
          | 6. Búsqueda de       |
          |    startup-config    |
          +----------------------+
                     |
                     v
          +----------------------+
          | 7. Carga de la       |
          |    configuración     |
          +----------------------+
                     |
                     v
          +----------------------+
          | 8. Inicialización    |
          | de interfaces y      |
          | servicios de red     |
          +----------------------+
                     |
                     v
             ROUTER OPERATIVO
```

#### 8.2. Tabla resumen

| Etapa | Operación | Componente principal |
|---|---|---|
| 1 | Encendido y ejecución inicial | ROM |
| 2 | Comprobación del hardware (POST) | ROM y hardware |
| 3 | Ejecución del programa de arranque | Bootstrap |
| 4 | Localización de IOS | Bootstrap y almacenamiento |
| 5 | Carga del sistema operativo | Flash y RAM |
| 6 | Búsqueda de la configuración de inicio | NVRAM |
| 7 | Carga de la configuración activa | NVRAM y RAM |
| 8 | Inicialización de interfaces y servicios | IOS |

#### 8.3. Diferencia entre arrancar y configurar un router
Es importante distinguir dos procesos:
- **Arranque:** conjunto de operaciones que permiten que el dispositivo pase de estar apagado a funcionar con su sistema operativo y configuración.
- **Configuración:** modificación de los parámetros que determinan cómo debe funcionar el router.

Por ejemplo, cuando encendemos R1 se ejecuta su secuencia de arranque. Cuando posteriormente accedemos mediante consola y modificamos la dirección IP de una interfaz, estamos realizando una operación de configuración.

#### 8.4. ¿Qué ocurre cuando reiniciamos el router?
Cuando reiniciamos un router se vuelve a ejecutar la secuencia de arranque. El dispositivo vuelve a comprobar el hardware, cargar IOS y buscar su configuración de inicio. Si hemos guardado correctamente los cambios en `startup-config`, el router podrá recuperarlos durante el siguiente arranque. Si no los hemos guardado, puede volver a utilizar la configuración anterior. Por tanto, guardar la configuración es una operación fundamental para mantener los cambios realizados.

### 9. Problemas habituales durante la secuencia de arranque
Conocer las etapas del arranque también permite identificar dónde puede encontrarse el origen de una incidencia. A continuación, estudiaremos algunos problemas habituales.

#### 9.1. Fallo durante el POST
**Síntoma:** el router muestra mensajes de error durante el encendido o no consigue continuar con el proceso de inicio.
**Posibles causas:**
- Problemas de memoria.
- Fallos de hardware.
- Problemas en la placa base.
- Fallos de alimentación.

**Actuación inicial:**
- Comprobar la alimentación.
- Observar los indicadores LED.
- Consultar los mensajes que aparecen por consola.
- Revisar el hardware del dispositivo.

#### 9.2. No se encuentra la imagen de IOS
**Síntoma:** el router no consigue cargar el sistema operativo y puede terminar en un entorno ROMMON.
**Posibles causas:**
- No existe una imagen IOS en la memoria Flash.
- El archivo está dañado.
- La imagen no es compatible.
- La variable de arranque apunta a una ubicación incorrecta.

**Actuación inicial:**
- Comprobar el contenido de la memoria Flash, si es posible.
- Revisar la imagen disponible.
- Consultar los parámetros de arranque.
- Recuperar una imagen compatible siguiendo el procedimiento del fabricante.

#### 9.3. No se encuentra la configuración de inicio
**Síntoma:** IOS se carga correctamente, pero el router inicia un asistente de configuración inicial o aparece sin la configuración esperada.
**Posibles causas:**
- No existe un archivo `startup-config`.
- Se ha borrado la configuración.
- Se ha producido un problema en la NVRAM.
- El dispositivo está configurado para ignorar la configuración de inicio.

**Actuación inicial:**
- Comprobar si existe una configuración guardada.
- Revisar el contenido de `startup-config`, cuando sea posible.
- Recuperar una copia de seguridad si está disponible.
- Evitar guardar una configuración vacía sobre una configuración anterior que pueda necesitarse.

#### 9.4. El router arranca, pero las interfaces no funcionan
**Síntoma:** IOS se carga y el router permite acceder a la CLI, pero algunas interfaces no tienen conectividad.
**Posibles causas:**
- La interfaz está administrativamente apagada.
- El cable está desconectado.
- El dispositivo del otro extremo está apagado.
- Existe un problema de configuración IP.
- Hay una incompatibilidad o un problema físico.

**Actuación inicial:**
Consultar:

```text
Router# show ip interface brief
Router# show interfaces
Router# show running-config
```

#### 9.5. El router pierde los cambios después de reiniciarse
**Síntoma:** se modifica la configuración, pero después de reiniciar el router aparecen los valores anteriores.
**Causa habitual:** los cambios se realizaron en `running-config`, pero no se guardaron en `startup-config`.
Para guardar los cambios utilizamos:

```text
Router# copy running-config startup-config
```

#### 9.6. Relación con el diagnóstico de incidencias
Los problemas de arranque pueden estar relacionados con diferentes elementos:
- Hardware.
- Sistema operativo.
- Memorias.
- Archivos de configuración.
- Parámetros de inicio.
- Interfaces de red.

### 10. Caso práctico: análisis de la secuencia de arranque de un router
Vamos a analizar el proceso de arranque de un router Cisco y diferentes situaciones que pueden producirse durante su inicio. El objetivo es que el alumnado sea capaz de identificar las etapas del proceso, relacionar cada una con los componentes del dispositivo y reconocer posibles incidencias. Este caso práctico es de carácter teórico, por lo que no será necesario realizar una configuración en Packet Tracer.

#### a) Situación inicial
Un centro educativo dispone de un router Cisco que conecta diferentes redes del edificio. El administrador ha realizado una serie de cambios en su configuración y necesita reiniciar el dispositivo para comprobar que funciona correctamente. Al encenderlo, observa que aparecen diferentes mensajes por consola y que los indicadores LED cambian de estado durante los primeros segundos. El administrador sabe que el router debe realizar varias operaciones antes de estar completamente operativo.

#### b) Información del dispositivo
El router dispone de los siguientes componentes:

| Componente | Información |
|---|---|
| ROM | Contiene el programa de arranque. |
| RAM | Almacena IOS y la configuración activa. |
| NVRAM | Contiene la configuración de inicio. |
| Flash | Almacena la imagen del sistema operativo. |
| IOS | Sistema operativo del router. |

La configuración guardada incluye:
- Nombre del dispositivo: `R1`.
- Dirección IP de la interfaz LAN: `192.168.10.1/24`.
- Una ruta estática hacia otra red.
- Configuración de acceso remoto mediante SSH.

#### c) Desarrollo de la situación
Durante el encendido, el administrador identifica las siguientes operaciones:

**Situación A**
El router recibe alimentación y comienza a ejecutar las instrucciones almacenadas en la ROM. Se realizan comprobaciones para verificar que los componentes principales funcionan correctamente.

**Situación B**
Una vez completadas las comprobaciones iniciales, se ejecuta el programa Bootstrap, que se encarga de localizar el sistema operativo.

**Situación C**
El router encuentra la imagen de IOS almacenada en la memoria Flash y comienza a cargarla en la memoria RAM.

**Situación D**
Una vez iniciado IOS, el router busca el archivo de configuración de inicio almacenado en la NVRAM.

**Situación E**
El router carga la configuración de inicio en la memoria RAM y aplica los parámetros configurados.

**Situación F**
Finalmente, se inicializan las interfaces y los servicios de red. El router queda preparado para realizar sus funciones.

#### d) Identificación de las etapas
Relaciona cada situación con la etapa correspondiente:

| Situación | Etapa que debes identificar |
|---|---|
| A | ______________________________ |
| B | ______________________________ |
| C | ______________________________ |
| D | ______________________________ |
| E | ______________________________ |
| F | ______________________________ |

#### e) Análisis de incidencias
El administrador detecta tres situaciones diferentes en otros routers del centro:

**Incidencia 1**
El router realiza las comprobaciones iniciales, pero no encuentra ningún archivo IOS válido en la memoria Flash.
- ¿En qué etapa se encuentra el problema?
- ¿Qué componente interviene en esta fase?
- ¿Qué consecuencias puede tener para el funcionamiento del router?

**Incidencia 2**
El router carga IOS correctamente, pero no encuentra ningún archivo de configuración de inicio.
- ¿Qué etapa del arranque se ha completado correctamente?
- ¿Qué información no ha podido recuperar?
- ¿Qué puede hacer el administrador para configurar el dispositivo?

**Incidencia 3**
El router arranca correctamente y permite acceder a la línea de comandos, pero después de reiniciarlo pierde los cambios realizados anteriormente.
- ¿Qué diferencia existe entre la configuración activa y la configuración de inicio?
- ¿Qué operación debería haber realizado el administrador?
- ¿Qué comando permite guardar los cambios?