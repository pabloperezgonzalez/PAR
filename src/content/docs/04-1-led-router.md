---
title: 🧮 UP4.1. Interpretación de los LED del router - CE4.a)
---

### RA4. Administra las funciones básicas de un «router» estableciendo opciones de configuración para su integración en la red.

| Criterio de evaluación | Tipo | Ponderación |
|:-----------|:-----:|:-----:|
| a) Se ha interpretado la información que proporcionan los LED del router. | Teórico | 5 % |

### 1. Introducción
Un router es un dispositivo de red que permite interconectar diferentes redes informáticas y encaminar paquetes de datos entre ellas. Para realizar estas funciones dispone de diferentes interfaces y componentes que permiten establecer conexiones con otros dispositivos.

Los routers incorporan habitualmente una serie de indicadores luminosos, conocidos como **LED (Light Emitting Diode)**, que proporcionan información visual sobre su estado de funcionamiento. Estos indicadores suelen encontrarse en la parte frontal o superior del dispositivo y permiten conocer, entre otros aspectos:
- Si el router recibe alimentación eléctrica.
- Si el sistema operativo ha terminado correctamente el proceso de arranque.
- Si existe conexión física con otros dispositivos.
- Si los puertos Ethernet están transmitiendo o recibiendo información.
- Si existe conexión con la red WAN o con Internet.
- Si las interfaces inalámbricas están activadas.
- Si se están produciendo errores o problemas de funcionamiento.

La interpretación de estos indicadores permite realizar una primera comprobación del estado del router sin necesidad de acceder a su sistema operativo ni ejecutar comandos. Es importante tener en cuenta que **los indicadores LED no son iguales en todos los routers**. Su cantidad, ubicación, colores y significado dependen del fabricante y del modelo. Por este motivo, siempre debemos consultar la documentación técnica del dispositivo.

### 2. Características generales de los indicadores LED
Un LED es un componente electrónico que emite luz cuando circula corriente eléctrica a través de él. En los routers se utiliza para representar visualmente diferentes estados de funcionamiento. Para interpretar correctamente un indicador luminoso debemos prestar atención a tres características: su estado de iluminación, su color y su frecuencia de parpadeo.

#### 2.1. Estado de iluminación
Un LED puede encontrarse en diferentes estados:

| Estado | Significado habitual |
|---|---|
| Apagado | La función asociada puede estar desactivada, no existe conexión o no se detecta actividad. |
| Encendido permanentemente | La función está activa o existe una conexión establecida. |
| Parpadeando | Se está produciendo alguna actividad, como transmisión o recepción de datos, o una operación de inicialización. |

#### 2.2. Color de iluminación
Algunos fabricantes utilizan diferentes colores para representar los estados del dispositivo.

| Color | Significado habitual |
|---|---|
| Verde | Funcionamiento correcto o conexión establecida. |
| Azul | Función activa o conexión establecida en determinados modelos. |
| Naranja o ámbar | Advertencia, conexión limitada o velocidad inferior en determinados modelos. |
| Rojo | Error, fallo o problema de conexión. |
| Blanco | Estado normal o función activa en determinados modelos. |

Estos significados son orientativos. Un LED naranja puede indicar una conexión Ethernet a 100 Mbps en un modelo y un problema de conexión en otro.

#### 2.3. Frecuencia de parpadeo
La frecuencia con la que parpadea un LED también puede proporcionar información:

- **Parpadeo lento:** puede indicar que el dispositivo está iniciándose o realizando una operación de sincronización.
- **Parpadeo continuo:** normalmente indica transmisión o recepción de datos.
- **Parpadeo rápido:** puede indicar una operación específica, como una sincronización o un proceso de conexión.

### 3. LED de alimentación y estado del sistema
Los indicadores de alimentación y estado permiten comprobar si el router recibe energía y si su sistema está funcionando correctamente.

#### 3.1. LED Power
El indicador **Power** informa sobre el estado de la alimentación eléctrica del router.

| Estado | Interpretación habitual |
|---|---|
| Apagado | El router no recibe alimentación o está apagado. |
| Encendido fijo | El router recibe alimentación correctamente. |
| Parpadeando | Puede indicar el proceso de encendido o una operación de inicialización. |
| Rojo | Puede indicar un problema de alimentación o un error del dispositivo. |

Si el LED Power está apagado, debemos comprobar:
1. La conexión del adaptador de corriente.
2. El estado de la toma eléctrica.
3. El interruptor de alimentación, si existe.
4. El funcionamiento del adaptador de corriente.

#### 3.2. LED SYS o System
Algunos routers incorporan un indicador denominado **SYS**, **System** o **Status**. Este indicador proporciona información sobre el estado general del dispositivo.

| Estado | Interpretación habitual |
|---|---|
| Apagado | El sistema puede estar apagado o presentar un problema de funcionamiento. |
| Parpadeando | El router puede estar iniciándose o ejecutando operaciones internas. |
| Encendido fijo | El sistema puede haber terminado correctamente el arranque. |
| Rojo | Puede indicar un error del sistema o un fallo durante el arranque. |

#### 3.3. Importancia de estos indicadores
Antes de comprobar la conectividad de una red, debemos verificar que el router está correctamente alimentado y que su sistema ha terminado de iniciarse. Si el dispositivo no recibe alimentación o no consigue completar el arranque, no tendrá sentido comenzar comprobando las conexiones de red.

### 4. LED de los puertos Ethernet LAN
Los routers suelen disponer de varios puertos Ethernet que permiten conectar ordenadores, switches, servidores y otros dispositivos de red. Estos puertos suelen identificarse como:
- LAN 1.
- LAN 2.
- LAN 3.
- LAN 4.

Cada puerto puede disponer de uno o varios indicadores luminosos. Los LED de los puertos Ethernet proporcionan información sobre el estado del enlace y la actividad de comunicación.

#### 4.1. Indicador de enlace (Link)
El indicador **Link** permite comprobar si existe una conexión física entre el router y otro dispositivo.

| Estado | Interpretación habitual |
|---|---|
| Apagado | No se detecta un enlace físico. |
| Encendido fijo | Existe un enlace Ethernet establecido. |
| Parpadeando | Puede indicar actividad de transmisión o recepción. |

Por ejemplo, si conectamos un ordenador al puerto LAN 1 del router y el indicador correspondiente se enciende, significa que se ha establecido un enlace físico Ethernet. Sin embargo, esto no garantiza que el ordenador tenga una dirección IP correcta ni que pueda comunicarse con otros dispositivos.

#### 4.2. Indicador de actividad (ACT)
El indicador **ACT (Activity)** muestra si se están transmitiendo o recibiendo datos a través del puerto. En algunos modelos, el mismo LED representa tanto el enlace como la actividad.

| Estado | Interpretación habitual |
|---|---|
| Apagado | No existe enlace o no se detecta actividad. |
| Encendido fijo | Existe enlace, pero puede no haber tráfico en ese instante. |
| Parpadeando | Se están transmitiendo o recibiendo datos. |

#### 4.3. Indicador de velocidad
Algunos routers incorporan indicadores que permiten identificar la velocidad negociada del enlace Ethernet. Por ejemplo:

| Indicador | Velocidad habitual |
|---|---|
| Verde | 1 Gbps. |
| Naranja | 10/100 Mbps. |

La velocidad negociada entre dos dispositivos depende de las capacidades de ambos extremos y de las condiciones del enlace.

### 5. LED de conexión WAN e Internet
Los routers utilizan una interfaz **WAN (Wide Area Network)** para conectarse a una red externa, normalmente la red del proveedor de servicios de Internet. En los routers domésticos, esta conexión suele realizarse mediante un puerto Ethernet identificado como WAN o Internet. En otros dispositivos, especialmente los routers que incorporan módem, pueden existir indicadores específicos para DSL, fibra u otras tecnologías de acceso.

#### 5.1. LED WAN
El indicador WAN informa sobre el estado de la conexión física con el dispositivo situado en el otro extremo del enlace.

| Estado | Interpretación habitual |
|---|---|
| Apagado | No existe enlace físico WAN. |
| Encendido fijo | Existe conexión física con el equipo externo. |
| Parpadeando | Se está transmitiendo o recibiendo información. |
| Rojo o naranja | Puede indicar un problema en la conexión. |

#### 5.2. LED Internet
Algunos routers disponen de un indicador específico denominado **Internet**. Este indicador puede proporcionar información sobre la disponibilidad de la conexión a Internet.

| Estado | Interpretación habitual |
|---|---|
| Apagado | La conexión a Internet puede estar desactivada o no disponible. |
| Verde fijo | Conexión a Internet establecida. |
| Parpadeando | Puede indicar tráfico de datos. |
| Rojo | Puede indicar un problema de conexión o autenticación. |

Es importante diferenciar entre conexión física WAN y acceso a Internet. Por ejemplo, el LED WAN puede estar encendido porque el router está conectado físicamente al equipo del proveedor, pero el LED Internet puede indicar un error porque no se ha obtenido una dirección IP o no se ha completado correctamente la conexión. Por tanto:

- El enlace WAN indica que existe una conexión física.
- El acceso a Internet depende también de la configuración de red y de los servicios del proveedor.

### 6. LED de conexiones inalámbricas Wi-Fi y WPS
Muchos routers incorporan puntos de acceso inalámbricos que permiten conectar dispositivos mediante Wi-Fi. Estos dispositivos suelen disponer de indicadores específicos para mostrar el estado de la conexión inalámbrica.

#### 6.1. LED Wi-Fi o WLAN
El indicador **Wi-Fi** o **WLAN (Wireless Local Area Network)** informa sobre el estado de la red inalámbrica.

| Estado | Interpretación habitual |
|---|---|
| Apagado | La red inalámbrica está desactivada. |
| Encendido fijo | La interfaz Wi-Fi está activa. |
| Parpadeando | Existe actividad de transmisión o recepción inalámbrica. |
| Rojo | Puede indicar un problema en la interfaz inalámbrica. |

Algunos routers disponen de indicadores separados para las bandas de frecuencia de 2,4 GHz y 5 GHz. Por ejemplo:

- Wi-Fi 2,4 GHz.
- Wi-Fi 5 GHz.

En determinados modelos también puede existir una tercera banda de frecuencia.

#### 6.2. LED WPS
**WPS (Wi-Fi Protected Setup)** es un mecanismo que permite facilitar la conexión de determinados dispositivos a una red inalámbrica mediante un procedimiento de configuración simplificado. El router puede disponer de un indicador WPS.

| Estado | Interpretación habitual |
|---|---|
| Apagado | WPS no está activo. |
| Parpadeando | El router está esperando que otro dispositivo complete el proceso de conexión. |
| Encendido fijo | El proceso de conexión puede haberse completado correctamente. |
| Parpadeo prolongado o error | Puede indicar que ha finalizado el tiempo de espera o que la conexión ha fallado. |

#### 6.3. Consideraciones de seguridad
Aunque WPS facilita la conexión de dispositivos, es importante conocer sus implicaciones de seguridad. En determinados routers, especialmente en modelos antiguos, la implementación de WPS mediante PIN puede presentar vulnerabilidades. Por este motivo, en redes donde se prioriza la seguridad puede ser recomendable desactivar WPS y configurar manualmente las conexiones inalámbricas.

### 7. Otros indicadores LED del router
Además de los indicadores anteriores, algunos routers incorporan LED adicionales para informar sobre el estado de otras interfaces o funciones.

#### 7.1. LED DSL
Los routers que incorporan un módem DSL pueden disponer de un indicador específico para la línea telefónica utilizada para acceder a Internet.

| Estado | Interpretación habitual |
|---|---|
| Apagado | No se detecta señal DSL. |
| Parpadeando | Se está intentando sincronizar con la central del proveedor. |
| Encendido fijo | La conexión DSL se ha sincronizado correctamente. |
| Rojo | Puede indicar un problema de sincronización. |

#### 7.2. LED USB
Algunos routers disponen de puertos USB que permiten conectar dispositivos de almacenamiento, impresoras u otros periféricos. El indicador USB puede mostrar:

- Si existe un dispositivo USB conectado.
- Si el dispositivo está siendo reconocido.
- Si se está realizando una operación de lectura o escritura.

#### 7.3. LED de telefonía
Los routers que incorporan servicios de telefonía IP pueden disponer de indicadores específicos para las líneas telefónicas. Estos indicadores pueden mostrar si el servicio está registrado, disponible o en uso.

#### 7.4. LED de fibra óptica
En equipos que incorporan una interfaz óptica o funciones de terminación de fibra, pueden aparecer indicadores como PON o LOS.

- **PON:** suele indicar el estado de la conexión óptica con la infraestructura del proveedor.
- **LOS (Loss of Signal):** suele indicar pérdida de señal óptica.

Estos indicadores son especialmente útiles para detectar problemas en la conexión de fibra, aunque su interpretación concreta depende del equipo.

### 8. Interpretación conjunta de los indicadores y diagnóstico inicial
La interpretación de los LED resulta más útil cuando se analizan varios indicadores de forma conjunta. Un único LED puede proporcionar información limitada, mientras que la combinación de varios permite identificar posibles problemas. Por ejemplo, imaginemos que un ordenador no puede acceder a Internet. Podemos observar los siguientes indicadores:

| Indicador | Estado | Interpretación |
|---|---|---|
| Power | Verde fijo | El router recibe alimentación. |
| SYS | Verde fijo | El sistema parece funcionar correctamente. |
| LAN 1 | Verde parpadeando | Existe enlace y actividad de red. |
| LAN 2 | Verde fijo | Existe enlace físico, aunque no se observa actividad en ese instante. |
| WAN | Verde fijo | Existe conexión física con el equipo del proveedor. |
| Internet | Rojo | Puede existir un problema de acceso a Internet. |
| Wi-Fi | Verde fijo | La red inalámbrica está activada. |

A partir de esta información podemos deducir que:
1. El router recibe alimentación.
2. El sistema parece haber terminado el arranque.
3. Existe conexión física entre el ordenador y el router.
4. Existe conexión física con el equipo del proveedor.
5. Sin embargo, puede existir un problema en la configuración o disponibilidad de la conexión a Internet.

#### Tabla de diagnóstico inicial

| Síntoma observado | Posible causa | Comprobación recomendada |
|---|---|---|
| Power apagado | Falta de alimentación. | Comprobar el adaptador y la toma eléctrica. |
| SYS indica error | Problema durante el arranque. | Consultar el estado del sistema y los mensajes de arranque. |
| LED LAN apagado | No existe enlace físico. | Revisar el cable y los dispositivos conectados. |
| LED LAN parpadeando | Actividad de red. | Comprobar si existe tráfico. |
| LED WAN apagado | No existe enlace con el equipo externo. | Revisar el cable WAN y el equipo del proveedor. |
| LED Internet rojo | Problema de acceso a Internet. | Comprobar la configuración WAN y los parámetros de conexión. |
| LED Wi-Fi apagado | Interfaz inalámbrica desactivada. | Revisar la configuración inalámbrica. |
| LED DSL parpadeando continuamente | Posible problema de sincronización. | Revisar la línea y contactar con el proveedor si procede. |

### 9. Procedimiento y buenas prácticas para interpretar los LED
La interpretación de los indicadores luminosos debe realizarse siguiendo un procedimiento ordenado.

#### 9.1. Consultar la documentación del fabricante
Antes de interpretar un LED, es necesario identificar el modelo exacto del router y consultar su manual. No se debe asumir que un color o patrón de parpadeo tiene el mismo significado en todos los dispositivos.

#### 9.2. Comprobar primero la alimentación
El primer indicador que debemos comprobar es Power. Si el router no recibe alimentación, no tiene sentido analizar los indicadores de conexión.

#### 9.3. Comprobar el estado del sistema
Una vez verificada la alimentación, debemos comprobar si el router ha terminado correctamente el proceso de arranque. Un problema durante el arranque puede impedir que las interfaces funcionen correctamente.

#### 9.4. Revisar las conexiones físicas
A continuación, debemos observar los indicadores de los puertos LAN y WAN. Estos indicadores permiten detectar problemas relacionados con:
- Cables desconectados.
- Conectores defectuosos.
- Dispositivos apagados.
- Ausencia de enlace físico.

#### 9.5. Comprobar los servicios de red
Finalmente, debemos revisar los indicadores relacionados con Internet, Wi-Fi, DSL u otros servicios disponibles. Es importante recordar que un LED encendido no garantiza que todos los servicios funcionen correctamente. Por ejemplo, una conexión Ethernet puede estar establecida aunque el ordenador tenga una dirección IP incorrecta.

#### 9.6. Registrar las incidencias
En un entorno profesional es recomendable documentar las incidencias detectadas. Un registro básico puede incluir:
- Modelo del router.
- Indicador afectado.
- Estado y color del LED.
- Momento en el que se produce la incidencia.
- Comprobaciones realizadas.
- Posible causa del problema.

### 10. Caso práctico: diagnóstico del estado de un router mediante sus LED
Una pequeña empresa dispone de un router que proporciona conexión a Internet a los equipos de su red local. Una mañana, los trabajadores comunican que no pueden acceder a Internet, aunque algunos equipos siguen teniendo conexión con otros dispositivos de la red local. El técnico se desplaza hasta el armario de comunicaciones y observa los siguientes indicadores en el router:

| Indicador | Estado observado |
|---|---|
| Power | Verde fijo |
| SYS | Verde fijo |
| LAN 1 | Verde parpadeando |
| LAN 2 | Verde fijo |
| LAN 3 | Apagado |
| LAN 4 | Apagado |
| WAN | Verde fijo |
| Internet | Rojo fijo |
| Wi-Fi | Verde parpadeando |
| WPS | Apagado |

Responde a las siguientes cuestiones justificando todas las respuestas:
1. ¿Recibe alimentación eléctrica el router? ¿Qué indicador permite comprobarlo?
2. ¿Parece que el router ha terminado correctamente su proceso de arranque?
3. ¿Qué información proporciona el LED LAN 1?
4. ¿Qué significa que el LED LAN 2 esté encendido permanentemente?
5. ¿Podemos afirmar que hay un dispositivo conectado al puerto LAN 3? Justifica la respuesta.
6. ¿Existe conexión física entre el router y el equipo del proveedor de Internet?
7. ¿Podemos afirmar que la empresa dispone de acceso a Internet? ¿Por qué?
8. ¿Qué información proporciona el indicador Wi-Fi?
9. ¿Significa que WPS esté apagado que la red inalámbrica no funciona?
10. ¿Qué comprobaciones realizarías para localizar el problema de acceso a Internet?