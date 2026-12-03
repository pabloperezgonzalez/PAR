---
title: 🧮 UP4.4. Comandos de configuración y administración básica del router - CE4.d)
---

### RA4. Administra las funciones básicas de un «router» estableciendo opciones de configuración para su integración en la red.

| Criterio de evaluación | Tipo | Ponderación |
|:-----------|:-----:|:-----:|
| d) Se han utilizado los comandos para la configuración y administración básica del router. | Práctico | 15 % |

### 1. Introducción
Un router es un dispositivo de red que permite interconectar diferentes redes y dirigir los paquetes de datos entre ellas. Para que pueda realizar correctamente estas funciones, es necesario configurar sus parámetros y comprobar periódicamente su estado. En los criterios anteriores hemos aprendido a interpretar los indicadores LED, identificar las etapas de la secuencia de arranque y utilizar diferentes métodos para acceder al router.

Ahora vamos a dar un paso más: aprenderemos a **configurar y administrar un router Cisco mediante los comandos de Cisco IOS**. La administración mediante comandos permite realizar operaciones como:
- Cambiar el nombre del router.
- Configurar contraseñas y usuarios.
- Asignar direcciones IP a las interfaces.
- Activar y desactivar interfaces.
- Consultar el estado del dispositivo.
- Comprobar la conectividad.
- Consultar la configuración actual.
- Guardar los cambios para que se mantengan después de reiniciar el router.
- Reiniciar el dispositivo de forma controlada.

Trabajaremos con routers Cisco en **Cisco Packet Tracer**, utilizando el sistema operativo Cisco IOS y su interfaz de línea de comandos (CLI). Es importante recordar que los comandos disponibles pueden variar ligeramente según el modelo del router y la versión de IOS. Los ejemplos de esta unidad están pensados para los routers habituales de Cisco Packet Tracer, como el modelo 2911.

### 2. Modos de acceso y funcionamiento de la línea de comandos
Para configurar un router mediante comandos debemos conocer los diferentes modos de IOS. Cada modo permite realizar unas operaciones determinadas.

#### 2.1. Modo usuario EXEC
Es el primer modo al que accedemos cuando establecemos una conexión con el router. Se identifica porque el indicador termina con el símbolo `>`.

```text
Router>
```

Desde este modo podemos ejecutar algunas consultas y operaciones básicas, pero no modificar la configuración del dispositivo. Por ejemplo:

```text
Router> ping 192.168.10.10
Router> enable
```

#### 2.2. Modo privilegiado EXEC
Para acceder a este modo utilizamos el comando:

```text
Router> enable
Router#
```

Se identifica porque el indicador termina con el símbolo `#`. Desde este modo podemos consultar información detallada y realizar operaciones de administración. Algunos comandos habituales son:

```text
Router# show version
Router# show running-config
Router# show ip interface brief
Router# copy running-config startup-config
```

Para regresar al modo usuario utilizamos:

```text
Router# disable
Router>
```

#### 2.3. Modo de configuración global
Para modificar la configuración general del router debemos acceder al modo de configuración global:

```text
Router# configure terminal
Router(config)#
```

También podemos utilizar la abreviatura:

```text
Router# conf t
```

Desde este modo podemos modificar parámetros generales del dispositivo, como su nombre, contraseñas o configuración de acceso remoto.

#### 2.4. Modos de configuración específicos
Dentro del modo de configuración global podemos acceder a diferentes submodos.

**Configuración de interfaces:**

```text
Router(config)# interface gigabitEthernet 0/0
Router(config-if)#
```

Permite configurar una interfaz de red, por ejemplo, asignar una dirección IP o activarla.

**Configuración de líneas:**

```text
Router(config)# line console 0
Router(config-line)#
```

Permite configurar el acceso mediante consola.

También podemos seleccionar las líneas VTY:

```text
Router(config)# line vty 0 4
Router(config-line)#
```

Estas líneas se utilizan para las conexiones remotas, como Telnet y SSH.

#### 2.5. Desplazamiento entre modos
Los comandos principales para desplazarnos entre los modos son:

| Comando | Función |
|---|---|
| `enable` | Accede al modo privilegiado. |
| `disable` | Regresa al modo usuario. |
| `configure terminal` | Accede al modo de configuración global. |
| `interface` | Accede al modo de configuración de una interfaz. |
| `line` | Accede al modo de configuración de una línea. |
| `exit` | Regresa al modo anterior o sale del modo actual. |
| `end` | Regresa directamente al modo privilegiado. |

Por ejemplo:

```text
Router> enable
Router# configure terminal
Router(config)# interface gigabitEthernet 0/0
Router(config-if)# exit
Router(config)# end
Router#
```

Es fundamental identificar el modo en el que nos encontramos antes de introducir un comando, ya que algunos comandos solamente pueden ejecutarse desde determinados modos.

### 3. Comandos generales de configuración del router
Los primeros comandos que debemos conocer permiten identificar el dispositivo y establecer algunos parámetros generales.

#### 3.1. Cambiar el nombre del router
Cuando administramos una red con varios routers, es importante que cada dispositivo tenga un nombre identificativo. Para cambiar el nombre utilizamos el comando `hostname`.

```text
Router# configure terminal
Router(config)# hostname R1
R1(config)#
```

A partir de ese momento, el indicador de comandos mostrará `R1` en lugar de `Router`. Podemos utilizar nombres como:
- `R1`: primer router.
- `R2`: segundo router.
- `R-CENTRAL`: router principal.
- `R-AULA`: router de un aula.

Es recomendable utilizar nombres claros que permitan identificar rápidamente la función o ubicación del dispositivo.

#### 3.2. Configurar una contraseña para el modo privilegiado
El modo privilegiado permite realizar operaciones de administración importantes. Por ello, debemos proteger su acceso. Podemos utilizar el comando `enable secret`:

```text
R1(config)# enable secret ClaveSegura123
```

Este comando establece una contraseña protegida para acceder al modo privilegiado. Cuando un usuario ejecute:

```text
R1> enable
```

El router solicitará la contraseña. Es preferible utilizar `enable secret` frente al antiguo comando `enable password`, porque proporciona un mecanismo de protección más adecuado para almacenar la contraseña.

#### 3.3. Configurar un mensaje de bienvenida o advertencia
Podemos mostrar un mensaje cuando un usuario accede al router. Para ello utilizamos el comando `banner motd` (*Message of the Day*):

```text
R1(config)# banner motd #ACCESO RESTRINGIDO. SOLO PERSONAL AUTORIZADO#
```

Cuando alguien acceda al dispositivo, aparecerá el mensaje configurado. Este tipo de mensajes se utiliza para advertir de que el acceso está limitado a usuarios autorizados.

#### 3.4. Cifrar las contraseñas de línea
Podemos utilizar el comando:

```text
R1(config)# service password-encryption
```

Este comando aplica un mecanismo de ofuscación a determinadas contraseñas que aparecen en la configuración, como las configuradas mediante `password` en las líneas de consola o VTY.

>**Importante:** esta protección no equivale a un cifrado robusto. Para proteger las contraseñas de administración debemos utilizar mecanismos adecuados, como `enable secret` y usuarios locales configurados con `secret`.

#### 3.5. Evitar consultas DNS accidentales
Cuando escribimos un comando incorrecto en determinados modos de IOS, el router puede intentar interpretar el texto como un nombre de dominio y realizar una consulta DNS. Podemos evitar este comportamiento mediante:

```text
R1(config)# no ip domain-lookup
```

Es especialmente útil en prácticas de laboratorio, porque evita esperas innecesarias cuando cometemos errores al escribir comandos.

#### 3.6. Ejemplo de configuración general
Podemos reunir los comandos anteriores en una configuración inicial:

```text
Router> enable
Router# configure terminal
Router(config)# hostname R1
R1(config)# enable secret ClaveSegura123
R1(config)# banner motd #ACCESO RESTRINGIDO#
R1(config)# service password-encryption
R1(config)# no ip domain-lookup
R1(config)# end
```

Con estos comandos hemos establecido la identidad del router y algunas medidas básicas de administración.

### 4. Configuración de interfaces de red
Las interfaces permiten conectar el router con otros dispositivos y redes. Para que una interfaz pueda participar en la comunicación IP, normalmente debemos configurarle una dirección IP y una máscara de subred. Además, debemos comprobar que se encuentra activada.

#### 4.1. Identificar las interfaces disponibles
Antes de configurar una interfaz, debemos conocer su nombre. En un router Cisco 2911 de Packet Tracer podemos encontrar interfaces como:
- `GigabitEthernet 0/0`
- `GigabitEthernet 0/1`
- `GigabitEthernet 0/2`

El número y el tipo de interfaces dependen del modelo del router. Para consultar su estado podemos utilizar:

```text
R1# show ip interface brief
```

Este comando muestra información resumida de las interfaces, incluyendo su dirección IP y su estado.

#### 4.2. Acceder al modo de configuración de una interfaz
Para configurar una interfaz utilizamos el comando `interface`:

```text
R1# configure terminal
R1(config)# interface gigabitEthernet 0/0
R1(config-if)#
```

También podemos utilizar una abreviatura cuando IOS la reconoce de forma inequívoca:

```text
R1(config)# interface g0/0
```

#### 4.3. Asignar una dirección IP
Para configurar una dirección IP utilizamos el comando:

```text
ip address DIRECCION_IP MASCARA
```

Por ejemplo:

```text
R1(config-if)# ip address 192.168.10.1 255.255.255.0
```

Con esta configuración asignamos a la interfaz:
- Dirección IP: `192.168.10.1`.
- Máscara de subred: `255.255.255.0`.
- Red: `192.168.10.0/24`.

#### 4.4. Activar una interfaz
En algunos routers las interfaces están desactivadas administrativamente por defecto. Para activarlas utilizamos:

```text
R1(config-if)# no shutdown
```

El comando `no shutdown` elimina la desactivación administrativa de la interfaz. Para desactivarla podemos utilizar:

```text
R1(config-if)# shutdown
```

Debemos recordar que una interfaz puede estar administrativamente activada y, aun así, no tener conectividad. Por ejemplo, si el cable está desconectado o el dispositivo del otro extremo está apagado.

#### 4.5. Añadir una descripción a la interfaz
Es recomendable documentar la función de cada interfaz. Para ello utilizamos el comando `description`:

```text
R1(config-if)# description Conexion con la LAN del aula
```

La descripción no modifica el funcionamiento de la interfaz, pero facilita su identificación durante las tareas de administración.

#### 4.6. Ejemplo completo de configuración de una interfaz

```text
R1# configure terminal
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# description Conexion con SW-01
R1(config-if)# ip address 192.168.10.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# end
```

Con esta configuración, la interfaz GigabitEthernet 0/0 tiene asignada una dirección IP y está administrativamente activada.

### 5. Configuración del acceso mediante consola y SSH
Además de configurar las interfaces, debemos proteger el acceso administrativo al router. En el criterio anterior hemos estudiado los diferentes métodos de acceso. Ahora vamos a utilizar los comandos necesarios para configurar algunos de ellos.

#### 5.1. Configurar el acceso por consola
Para configurar la línea de consola utilizamos:

```text
R1# configure terminal
R1(config)# line console 0
R1(config-line)# password Consola123
R1(config-line)# login
R1(config-line)# exit
```

Los comandos realizan las siguientes funciones:
- `line console 0`: selecciona la línea de consola.
- `password`: establece la contraseña.
- `login`: indica que se debe solicitar la contraseña para acceder.

#### 5.2. Crear un usuario local
Podemos crear un usuario para administrar el router mediante:

```text
R1(config)# username administrador secret ClaveSegura123
```

Este comando crea el usuario `administrador` y establece su contraseña. La opción `secret` permite almacenar la contraseña utilizando un mecanismo de protección.

#### 5.3. Configurar el acceso remoto mediante SSH
Para utilizar SSH necesitamos configurar previamente algunos parámetros. En primer lugar, establecemos un nombre de dominio:

```text
R1(config)# ip domain-name aula.local
```

Generamos las claves RSA:

```text
R1(config)# crypto key generate rsa
```

El tamaño de clave disponible dependerá del dispositivo y de su versión de IOS. En un laboratorio de Packet Tracer podemos utilizar 1024 bits si el modelo lo permite.

A continuación, habilitamos SSH versión 2:

```text
R1(config)# ip ssh version 2
```

#### 5.4. Configurar las líneas VTY
Las líneas VTY permiten establecer sesiones de administración remota. Para configurarlas utilizamos:

```text
R1(config)# line vty 0 4
R1(config-line)# login local
R1(config-line)# transport input ssh
R1(config-line)# exit
```

Con estos comandos:
- Seleccionamos las líneas VTY 0 a 4.
- Indicamos que se utilicen los usuarios locales.
- Permitimos conexiones SSH.

Al utilizar `transport input ssh`, estas líneas no aceptarán conexiones Telnet.

#### 5.5. Comprobar el acceso remoto
Desde un ordenador conectado a la red podemos ejecutar:

```text
ssh -l administrador 192.168.10.1
```

Si la configuración es correcta, el router solicitará la contraseña del usuario. Es importante recordar que SSH necesita conectividad IP. Por tanto, debemos tener configurada y activada una interfaz que permita alcanzar el router.

### 6. Comandos de consulta y administración del router
Una parte fundamental del trabajo de un administrador consiste en consultar el estado del dispositivo. Cisco IOS dispone de numerosos comandos `show` que permiten obtener información sin modificar la configuración.

#### 6.1. Consultar la versión del sistema operativo

```text
R1# show version
```

Este comando muestra información como:
- Modelo del dispositivo.
- Versión del sistema operativo.
- Tiempo que lleva encendido.
- Información de memoria.
- Número de interfaces.
- Información del registro de configuración, cuando está disponible.

Es uno de los primeros comandos que podemos utilizar cuando necesitamos identificar un router.

#### 6.2. Consultar el estado de las interfaces

```text
R1# show ip interface brief
```

Muestra un resumen de las interfaces y sus direcciones IP.

Ejemplo orientativo:

```text
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     192.168.10.1    YES manual up                    up
GigabitEthernet0/1     unassigned      YES unset  administratively down down
GigabitEthernet0/2     unassigned      YES unset  administratively down down
```

En este ejemplo:

- `GigabitEthernet0/0` tiene una dirección IP y está operativa.
- `GigabitEthernet0/1` y `GigabitEthernet0/2` no tienen dirección IP.
- Las dos últimas interfaces están desactivadas administrativamente.

#### 6.3. Consultar información detallada de las interfaces

```text
R1# show interfaces
```

Este comando proporciona información más detallada sobre las interfaces, como:
- Estado físico y lógico.
- Dirección MAC.
- Velocidad y dúplex, si corresponde.
- Número de paquetes transmitidos y recibidos.
- Errores de transmisión.
- Información de encapsulación.

También podemos consultar una interfaz concreta:

```text
R1# show interfaces gigabitEthernet 0/0
```

#### 6.4. Consultar la configuración activa

```text
R1# show running-config
```

Muestra la configuración que el router está utilizando actualmente. Incluye, entre otros elementos:
- Nombre del dispositivo.
- Contraseñas y usuarios configurados.
- Interfaces y direcciones IP.
- Configuración de acceso remoto.
- Otros parámetros de administración.

Es uno de los comandos más importantes para comprobar qué configuración está aplicada.

#### 6.5. Consultar la configuración de inicio

```text
R1# show startup-config
```

Muestra la configuración almacenada para el siguiente arranque. Si los cambios actuales no se han guardado, es posible que existan diferencias entre `running-config` y `startup-config`.

#### 6.6. Consultar la tabla de encaminamiento

```text
R1# show ip route
```

Muestra las rutas que conoce el router y que utiliza para decidir por dónde enviar los paquetes. En esta unidad nos centraremos en la consulta de la tabla. En el criterio f) aprenderemos a configurar rutas estáticas.

#### 6.7. Consultar los usuarios conectados

```text
R1# show users
```

Permite consultar las sesiones de administración que se encuentran conectadas al router. uede resultar útil cuando necesitamos identificar quién está utilizando el dispositivo.

#### 6.8. Tabla de comandos de consulta

| Comando | Información que proporciona |
|---|---|
| `show version` | Modelo, IOS y datos generales del router. |
| `show ip interface brief` | Resumen del estado y las direcciones IP de las interfaces. |
| `show interfaces` | Información detallada de las interfaces. |
| `show running-config` | Configuración activa. |
| `show startup-config` | Configuración guardada para el siguiente arranque. |
| `show ip route` | Tabla de encaminamiento IPv4. |
| `show users` | Sesiones de administración conectadas. |

Estos comandos son fundamentales para comprobar el estado del router antes y después de realizar cambios.

### 7. Comandos para comprobar la conectividad y diagnosticar problemas básicos
Además de consultar la configuración, debemos comprobar que el router puede comunicarse con otros dispositivos. Para ello disponemos de diferentes comandos.

#### 7.1. Comando ping
El comando `ping` permite comprobar si otro dispositivo responde a través de la red.

Por ejemplo:

```text
R1# ping 192.168.10.10
```

El router enviará paquetes ICMP al destino indicado y esperará una respuesta. Si el dispositivo responde, podremos comprobar que existe conectividad IP entre ambos equipos. Un resultado satisfactorio puede mostrar algo similar a:

```text
!!!!!
Success rate is 100 percent (5/5)
```

Cada signo de exclamación representa una respuesta recibida. Si no hay respuesta, puede aparecer un resultado como:

```text
.....
Success rate is 0 percent (0/5)
```

Esto indica que no se han recibido respuestas. No significa necesariamente que el destino esté apagado: también puede existir un problema de configuración, una ruta inexistente o un filtrado de tráfico.

#### 7.2. Comando traceroute
El comando `traceroute` permite conocer los routers intermedios por los que pasa un paquete hasta llegar a su destino. Por ejemplo:

```text
R1# traceroute 192.168.20.10
```

Es especialmente útil cuando existen varias redes y queremos identificar dónde puede estar interrumpida la comunicación. En algunos sistemas de escritorio se utiliza `tracert`, mientras que en Cisco IOS el comando habitual es `traceroute`.

#### 7.3. Consultar la tabla ARP
El router utiliza ARP para relacionar direcciones IPv4 con direcciones MAC dentro de una red local. Para consultar la tabla ARP utilizamos:

```text
R1# show arp
```

La información puede ayudar a comprobar si el router ha aprendido la dirección MAC de otro dispositivo.

#### 7.4. Consultar las interfaces y los protocolos
También podemos utilizar:

```text
R1# show protocols
```

Este comando proporciona información sobre el estado de las interfaces y los protocolos de red.

#### 7.5. Diferenciar problemas físicos y de configuración
Cuando un equipo no responde, debemos comprobar diferentes elementos:

| Comprobación | Comando o acción |
|---|---|
| Estado de las interfaces | `show ip interface brief` |
| Información detallada de una interfaz | `show interfaces` |
| Configuración activa | `show running-config` |
| Tabla de rutas | `show ip route` |
| Conectividad con otro equipo | `ping` |
| Recorrido hacia un destino | `traceroute` |
| Correspondencia IP-MAC | `show arp` |

El objetivo es localizar el origen del problema antes de modificar la configuración. En el criterio g) de este RA profundizaremos en los comandos de seguimiento y diagnóstico de incidencias.

### 8. Guardar, restaurar y reiniciar la configuración
Una de las tareas más importantes de la administración de un router consiste en conservar los cambios realizados. Como hemos estudiado en el criterio anterior sobre la secuencia de arranque, la configuración activa se encuentra habitualmente en RAM y la configuración de inicio se almacena en NVRAM.

#### 8.1. Guardar la configuración
Cuando modificamos la configuración, los cambios se aplican normalmente sobre `running-config`. Para guardarlos y conservarlos después de reiniciar el dispositivo, utilizamos:

```text
R1# copy running-config startup-config
```

El router puede solicitar el nombre del archivo de destino. Normalmente podemos aceptar el valor predeterminado pulsando Enter. También podemos utilizar la abreviatura:

```text
R1# write memory
```

En los equipos que admiten este comando, realiza la misma operación de guardar la configuración activa en la configuración de inicio.

#### 8.2. Comprobar que se han guardado los cambios
Podemos consultar la configuración activa:

```text
R1# show running-config
```

Y compararla con la configuración de inicio:

```text
R1# show startup-config
```

Si hemos guardado correctamente los cambios, ambas configuraciones deberían coincidir en los parámetros que hayamos modificado, siempre que no se hayan realizado otras modificaciones posteriores.

#### 8.3. Reiniciar el router
Para reiniciar el dispositivo utilizamos:

```text
R1# reload
```

El router puede solicitar confirmación antes de reiniciarse. Si existen cambios que todavía no se han guardado, puede preguntar si queremos guardarlos. Antes de confirmar un reinicio debemos comprobar que no vamos a perder cambios importantes.

#### 8.4. Borrar la configuración de inicio
En determinadas tareas de laboratorio puede ser necesario eliminar la configuración guardada. En los routers Cisco que admiten el comando, podemos utilizar:

```text
R1# erase startup-config
```

Este comando elimina la configuración de inicio almacenada en NVRAM. No debe ejecutarse en un dispositivo en producción sin autorización y sin disponer previamente de una copia de seguridad. Además, borrar `startup-config` no equivale a borrar inmediatamente la configuración activa que se encuentra en RAM. Para aplicar el estado inicial será necesario reiniciar el dispositivo y completar el proceso correspondiente.

#### 8.5. Importancia de las copias de seguridad
En entornos reales es recomendable guardar copias de seguridad de la configuración antes de realizar cambios importantes. Esto permite recuperar el estado anterior si una modificación provoca problemas. En el criterio e) estudiaremos con más detalle los archivos de configuración y su gestión.

#### 8.6. Resumen de comandos

| Comando | Función |
|---|---|
| `copy running-config startup-config` | Guarda la configuración activa. |
| `write memory` | Guarda la configuración activa en equipos compatibles. |
| `show running-config` | Consulta la configuración activa. |
| `show startup-config` | Consulta la configuración de inicio. |
| `reload` | Reinicia el router. |
| `erase startup-config` | Elimina la configuración de inicio. |

> **Precaución:** los comandos de borrado y reinicio deben utilizarse con cuidado. En un entorno real pueden provocar interrupciones del servicio o pérdida de información.

### 9. Ayuda, abreviaturas y buenas prácticas al utilizar Cisco IOS
La administración mediante comandos requiere conocer la sintaxis de IOS y utilizar correctamente sus herramientas de ayuda. No es necesario memorizar todos los comandos: el propio sistema proporciona mecanismos para consultar las opciones disponibles.

#### 9.1. Ayuda contextual con el signo de interrogación
El signo `?` permite consultar los comandos disponibles en el modo actual. Por ejemplo:

```text
R1# ?
```

Muestra los comandos que podemos utilizar desde el modo privilegiado. También podemos consultar las opciones de un comando concreto:

```text
R1# show ?
```

O las opciones disponibles después de introducir una parte del comando:

```text
R1(config)# interface ?
```

#### 9.2. Completar comandos con la tecla Tab
Cisco IOS permite utilizar la tecla Tab para completar comandos. Por ejemplo, si escribimos:

```text
R1# conf
```

Y pulsamos Tab, IOS puede completar el comando:

```text
R1# configure
```

Esto facilita la escritura y reduce los errores.

#### 9.3. Utilizar abreviaturas
Podemos utilizar abreviaturas siempre que sean suficientemente claras y no generen ambigüedades. Por ejemplo:

| Comando completo | Abreviatura habitual |
|---|---|
| `enable` | `en` |
| `configure terminal` | `conf t` |
| `show running-config` | `show run` |
| `show ip interface brief` | `show ip int brief` |
| `interface gigabitEthernet 0/0` | `int g0/0` |

Aunque las abreviaturas son útiles, es recomendable escribir los comandos completos durante las primeras prácticas para comprender mejor su significado.

#### 9.4. Recuperar comandos anteriores
IOS dispone de un historial de comandos que permite recuperar instrucciones introducidas anteriormente. Podemos utilizar las teclas de flecha arriba y abajo para desplazarnos por el historial. También podemos consultar el historial mediante:

```text
R1# show history
```

#### 9.5. Cancelar o salir de una operación
Algunas combinaciones de teclas pueden resultar útiles:
- `Ctrl + Z`: sale del modo de configuración y regresa al modo privilegiado.
- `Ctrl + C`: permite cancelar determinadas operaciones o entradas.
- `exit`: sale del modo actual.
- `end`: regresa directamente al modo privilegiado.

El comportamiento concreto de algunas combinaciones puede depender del terminal utilizado.

#### 9.6. Buenas prácticas de administración
Al configurar un router debemos seguir una metodología ordenada:
1. Identificar el dispositivo y comprobar su estado inicial.
2. Acceder mediante un método de administración adecuado.
3. Consultar la configuración existente antes de modificarla.
4. Realizar cambios de forma progresiva.
5. Comprobar el resultado después de cada modificación.
6. Guardar la configuración cuando hayamos verificado que funciona.
7. Mantener copias de seguridad.
8. Utilizar nombres y descripciones claros.
9. Proteger las credenciales.
10. Evitar comandos de borrado o reinicio sin comprobar sus consecuencias.

La administración de un router no consiste únicamente en introducir comandos: también implica comprobar que los cambios producen el resultado esperado y que no afectan negativamente al funcionamiento de la red.

### 10. Actividad práctica con Cisco Packet Tracer: configuración y administración básica de R1
En esta actividad vamos a aplicar los comandos de configuración y administración básica de un router Cisco. Realizaremos operaciones de configuración general, configuración de interfaces, consulta del estado del dispositivo y almacenamiento de los cambios.

#### Crear una topología de red
La topología debe contener:
- Un router Cisco 2911 llamado `R1`.
- Un switch Cisco 2960 llamado `SW-01`.
- Un ordenador llamado `PC01-NombreApellido`.
- Una conexión entre `R1` y `SW-01`.
- Una conexión entre `SW-01` y `PC01-NombreApellido`.
- Una conexión de consola entre el ordenador y el router.

La configuración de partida debe incluir:

| Parámetro | Valor |
|---|---|
| Router | R1 |
| Interfaz LAN | GigabitEthernet 0/0 |
| IP del router | 192.168.10.1/24 |
| IP del PC | 192.168.10.10/24 |
| Puerta de enlace del PC | 192.168.10.1 |
| Usuario local | alumno |
| Acceso remoto | SSH |

#### Consultar el estado inicial del router
Accede a `R1` mediante la conexión de consola o mediante SSH.

Entra en el modo privilegiado:

```text
R1> enable
```

Consulta la versión del sistema operativo:

```text
R1# show version
```

Consulta el estado de las interfaces:

```text
R1# show ip interface brief
```

Consulta la configuración activa:

```text
R1# show running-config
```

Identifica:
- El nombre del router.
- Las interfaces disponibles.
- Las direcciones IP configuradas.
- El estado de las interfaces.
- Los usuarios y las líneas de administración.

El objetivo es conocer el estado inicial antes de realizar modificaciones.

#### Modificar la configuración general
Vamos a actualizar algunos parámetros de administración.

Accede al modo de configuración global:

```text
R1# configure terminal
```

Configura el nombre del router:

```text
R1(config)# hostname R1-AULA
```

Establece una contraseña para el modo privilegiado:

```text
R1-AULA(config)# enable secret Examen123
```

Configura un mensaje de advertencia:

```text
R1-AULA(config)# banner motd #ACCESO RESTRINGIDO#
```

Activa el mecanismo de protección de las contraseñas de línea:

```text
R1-AULA(config)# service password-encryption
```

Desactiva las consultas DNS accidentales:

```text
R1-AULA(config)# no ip domain-lookup
```

Comprueba que el nombre del router ha cambiado y que el indicador de comandos muestra:

```text
R1-AULA(config)#
```

#### Modificar la configuración de la interfaz LAN
Ahora vamos a configurar la interfaz que conecta el router con el switch.

Accede a su modo de configuración:

```text
R1-AULA(config)# interface gigabitEthernet 0/0
```

Añade una descripción:

```text
R1-AULA(config-if)# description Conexion con SW-01
```

Comprueba que tiene la dirección IP correcta:

```text
R1-AULA(config-if)# ip address 192.168.10.1 255.255.255.0
```

Activa la interfaz:

```text
R1-AULA(config-if)# no shutdown
```

Sal del modo de configuración de interfaz:

```text
R1-AULA(config-if)# exit
```

Comprueba que la interfaz se encuentra activa:

```text
R1-AULA# show ip interface brief
```

Si la interfaz no aparece como `up/up`, revisa el cableado, el estado del switch y la configuración de ambos dispositivos.

#### Consultar y comprobar la conectividad
Desde el modo privilegiado, ejecuta los siguientes comandos:

```text
R1-AULA# show version
R1-AULA# show ip interface brief
R1-AULA# show interfaces gigabitEthernet 0/0
R1-AULA# show running-config
R1-AULA# show ip route
```

A continuación, comprueba la conectividad desde el router:

```text
R1-AULA# ping 192.168.10.10
```

También puedes realizar la comprobación desde el ordenador:
1. Accede a `PC01-NombreApellido`.
2. Abre **Desktop > Command Prompt**.
3. Ejecuta:

```text
ping 192.168.10.1
```

Si recibes respuestas, existe conectividad entre el ordenador y el router.

#### Comprobar el acceso SSH
Como hemos cambiado el nombre del router, debemos comprobar que la administración remota sigue funcionando.

Desde el ordenador ejecuta:

```text
ssh -l alumno 192.168.10.1
```

Introduce la contraseña del usuario local configurado en la actividad anterior.

Si la conexión se establece correctamente, accede al modo privilegiado:

```text
R1-AULA> enable
```

Introduce la nueva contraseña privilegiada:

```text
Examen123
```

Comprueba que puedes consultar información del dispositivo:

```text
R1-AULA# show ip interface brief
```

Si SSH no funciona, revisa la configuración de las líneas VTY, el usuario local, la generación de claves RSA y la conectividad IP.

#### Guardar la configuración y comprobar su persistencia
Una vez comprobado que todo funciona correctamente, guarda los cambios:

```text
R1-AULA# copy running-config startup-config
```

Consulta la configuración de inicio:

```text
R1-AULA# show startup-config
```

Comprueba que aparecen los cambios realizados, como el nuevo nombre del router y la configuración de la interfaz.

Ahora puedes reiniciar el router:

```text
R1-AULA# reload
```

Confirma el reinicio cuando el sistema lo solicite. Si pregunta si quieres guardar cambios pendientes, asegúrate de que ya has guardado la configuración.

Cuando el router termine de arrancar, vuelve a acceder mediante consola o SSH y comprueba:

```text
R1-AULA# show running-config
R1-AULA# show ip interface brief
```

Verifica que el nombre, la dirección IP y el resto de los parámetros configurados se mantienen después del reinicio.