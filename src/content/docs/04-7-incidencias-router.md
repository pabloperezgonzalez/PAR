---
title: 🧮 UP4.7. Comandos para el seguimiento y diagnóstico de incidencias - CE4.g)
---

### RA4. Administra las funciones básicas de un «router» estableciendo opciones de configuración para su integración en la red.

| Criterio de evaluación | Tipo | Ponderación |
|:-----------|:-----:|:-----:|
| g) Se han utilizado los comandos proporcionados por el sistema operativo del router que permiten hacer el seguimiento de posibles incidencias. | Práctico | 10 % |

### 1. Introducción
Un router es un dispositivo fundamental para permitir la comunicación entre diferentes redes. Para que funcione correctamente, es necesario que sus interfaces, direcciones IP, rutas y servicios estén bien configurados. Sin embargo, durante el funcionamiento de una red pueden aparecer problemas que impidan la comunicación entre dispositivos. Algunos ejemplos de incidencias habituales son:
- Una interfaz del router está apagada.
- Un cable está desconectado o defectuoso.
- Una dirección IP está mal configurada.
- La máscara de red no es correcta.
- No existe una ruta hacia la red de destino.
- El siguiente salto de una ruta estática es incorrecto.
- Un dispositivo no responde a las solicitudes ICMP.
- Un servicio de red no funciona correctamente.
- Existe un problema de configuración que impide el acceso remoto al router.

Para localizar estos problemas, los routers Cisco incorporan diferentes comandos de diagnóstico que permiten consultar su estado y comprobar la conectividad.

#### 1.1. ¿Qué es el diagnóstico de red?
El diagnóstico de red consiste en realizar comprobaciones para identificar el origen de un problema de comunicación o funcionamiento. El administrador debe seguir un procedimiento ordenado:
1. Identificar los síntomas del problema.
2. Comprobar el estado físico de las conexiones.
3. Revisar las interfaces del router.
4. Comprobar las direcciones IP.
5. Consultar la tabla de encaminamiento.
6. Realizar pruebas de conectividad.
7. Identificar y corregir el error.
8. Verificar que la comunicación vuelve a funcionar.

#### 1.2. Importancia de los comandos de diagnóstico
Los comandos de diagnóstico permiten obtener información sin necesidad de modificar la configuración del router. Por ejemplo:

```text
R1# show ip interface brief
```

Este comando permite consultar rápidamente el estado de las interfaces y detectar si alguna está apagada.

Otro ejemplo:

```text
R1# show ip route
```

Permite comprobar si el router conoce las redes a las que necesita llegar. Estos comandos son fundamentales para cualquier administrador de redes.

### 2. Consulta del estado general del router
Antes de analizar un problema concreto, debemos conocer el estado general del dispositivo. Cisco IOS proporciona diferentes comandos que permiten consultar información sobre el router, su sistema operativo, el tiempo que lleva funcionando y su configuración.

#### 2.1. Consultar información del sistema
El comando:

```text
R1# show version
```

muestra información general del router. Entre los datos que podemos encontrar están:
- Modelo del router.
- Versión del sistema operativo IOS.
- Tiempo que lleva encendido.
- Imagen del sistema operativo utilizada.
- Memoria disponible.
- Información del procesador.
- Motivo del último reinicio.

Este comando es útil para comprobar si el router está funcionando con normalidad y conocer las características del dispositivo.

#### 2.2. Consultar el tiempo de funcionamiento
Dentro de la información proporcionada por `show version` aparece el tiempo que lleva funcionando el router (*uptime*). Por ejemplo:

```text
Router uptime is 2 hours, 15 minutes
```

Si observamos que el router se ha reiniciado recientemente y no esperábamos que lo hiciera, puede ser necesario investigar la causa.

#### 2.3. Consultar la configuración activa
El comando:

```text
R1# show running-config
```

muestra la configuración que está utilizando el router. Puede ayudarnos a detectar errores como:
- Direcciones IP incorrectas.
- Interfaces apagadas.
- Rutas estáticas mal configuradas.
- Configuración incorrecta de servicios.
- Parámetros de acceso remoto equivocados.

También podemos consultar la configuración guardada:

```text
R1# show startup-config
```

La comparación de ambos archivos permite comprobar si los cambios realizados se han guardado correctamente, tal como hemos aprendido en el criterio CE e.

#### 2.4. Consultar los usuarios conectados
El comando:

```text
R1# show users
```

muestra las sesiones de usuario que están conectadas al router. Puede ser útil para comprobar si existen conexiones administrativas activas.

#### 2.5. Resumen de comandos

| Comando | Información que proporciona |
|---|---|
| `show version` | Información del sistema operativo y del router. |
| `show running-config` | Configuración activa. |
| `show startup-config` | Configuración guardada para el arranque. |
| `show users` | Usuarios y sesiones conectados. |

### 3. Diagnóstico de interfaces y conexiones físicas
Uno de los primeros pasos para solucionar una incidencia consiste en comprobar el estado de las interfaces del router. Si una interfaz está apagada o presenta un problema físico, el router puede perder la comunicación con una red.

#### 3.1. Consultar el estado de las interfaces
El comando más utilizado para obtener una visión general es:

```text
R1# show ip interface brief
```

Muestra información resumida de las interfaces.

Por ejemplo:

```text
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0      192.168.10.1    YES manual up                    up
GigabitEthernet0/1      10.0.0.1        YES manual up                    up
GigabitEthernet0/2      unassigned      YES unset  administratively down down
```

Debemos prestar atención a las columnas `Status` y `Protocol`.

#### 3.2. Interpretar los estados de una interfaz

| Estado | Significado |
|---|---|
| `up/up` | La interfaz está activa y el protocolo de línea funciona. |
| `down/down` | La interfaz no tiene conectividad física o el enlace no está activo. |
| `administratively down/down` | La interfaz está apagada mediante un comando de configuración. |
| `up/down` | La capa física parece activa, pero el protocolo de línea no funciona correctamente. |

El estado exacto y sus causas dependen del tipo de interfaz y de la tecnología utilizada.

#### 3.3. Activar una interfaz apagada
Si encontramos una interfaz en estado `administratively down`, podemos activarla. Por ejemplo:

```text
R1# configure terminal
R1(config)# interface gigabitEthernet 0/2
R1(config-if)# no shutdown
R1(config-if)# end
```

Para volver a comprobar el estado:

```text
R1# show ip interface brief
```

Si queremos apagar una interfaz de forma intencionada, utilizamos:

```text
R1(config)# interface gigabitEthernet 0/2
R1(config-if)# shutdown
```

#### 3.4. Consultar información detallada de una interfaz
El comando:

```text
R1# show interfaces gigabitEthernet 0/0
```

muestra información detallada de una interfaz concreta. Entre otros datos, podemos encontrar:
- Estado de la interfaz.
- Dirección MAC.
- Dirección IP, si corresponde.
- Velocidad.
- Modo dúplex.
- Contadores de paquetes.
- Errores de transmisión y recepción.
- Estado del protocolo de línea.

Es especialmente útil cuando queremos investigar problemas de conectividad o rendimiento.

#### 3.5. Consultar todas las interfaces
También podemos utilizar:

```text
R1# show interfaces
```

Este comando muestra información detallada de todas las interfaces del router. Si existen errores de recepción, descartes o problemas de enlace, podemos encontrar información que nos ayude a localizar su origen.

#### 3.6. Consultar el estado de los protocolos IP
El comando:

```text
R1# show ip protocols
```

permite consultar información sobre los protocolos de encaminamiento IP que están configurados. Es especialmente útil cuando trabajamos con protocolos dinámicos, aunque también puede proporcionar información sobre parámetros generales de encaminamiento.

### 4. Diagnóstico de direcciones IP y conectividad local
Una dirección IP incorrecta puede impedir que un dispositivo se comunique con otros equipos de su red o con redes remotas. Por este motivo, debemos comprobar el direccionamiento de las interfaces del router y de los dispositivos conectados.

#### 4.1. Comprobar las direcciones IP del router
Utilizamos:

```text
R1# show ip interface brief
```

Por ejemplo, podemos observar:

```text
Interface              IP-Address      Status      Protocol
GigabitEthernet0/0      192.168.10.1    up          up
GigabitEthernet0/1      10.0.0.1        up          up
```

Debemos comprobar que las direcciones IP corresponden al plan de direccionamiento de la red.

#### 4.2. Consultar información detallada de IP
El comando:

```text
R1# show ip interface gigabitEthernet 0/0
```

muestra información relacionada con la configuración IP de la interfaz. Puede ayudar a comprobar:
- Dirección IP y máscara.
- Estado de la interfaz.
- Características de procesamiento IP.
- Listas de control de acceso aplicadas, si existen.
- Otros parámetros de la interfaz.

#### 4.3. Comprobar la conectividad mediante ping
El comando `ping` permite comprobar si un dispositivo puede comunicarse con otro utilizando mensajes ICMP. Por ejemplo:

```text
R1# ping 192.168.10.10
```

Si el equipo responde, recibiremos mensajes de respuesta. Un resultado satisfactorio puede ser similar a:

```text
!!!!!
Success rate is 100 percent (5/5)
```

Los signos de exclamación representan respuestas satisfactorias. Si aparecen puntos, significa que algunas solicitudes no han recibido respuesta dentro del tiempo esperado.

#### 4.4. Comprobar diferentes puntos de la red
Podemos realizar pruebas progresivas para localizar dónde se encuentra el problema. Por ejemplo:

```text
R1# ping 10.0.0.2
R1# ping 192.168.20.1
R1# ping 192.168.20.10
```

En este caso:
1. Comprobamos la conectividad con el router vecino.
2. Comprobamos la conectividad con la interfaz LAN del router remoto.
3. Comprobamos la conectividad con el ordenador de la red remota.

Si una prueba funciona y la siguiente falla, podemos centrar la investigación en el tramo correspondiente.

#### 4.5. Ping con dirección de origen
En algunos dispositivos Cisco IOS podemos indicar la dirección IP de origen de la prueba:

```text
R1# ping 192.168.20.10 source 192.168.10.1
```

Esto permite comprobar la conectividad utilizando una dirección IP de origen concreta. La disponibilidad de esta sintaxis depende del modelo y de la versión de IOS.

#### 4.6. Limitaciones de ping
Que un dispositivo no responda a `ping` no significa necesariamente que esté apagado. Puede ocurrir que:
- El dispositivo bloquee los mensajes ICMP.
- Exista una ACL que impida el tráfico.
- El cortafuegos del equipo bloquee las solicitudes.
- El paquete o la respuesta se pierdan por otro motivo.

Por tanto, `ping` es una herramienta de diagnóstico, pero no permite confirmar por sí sola el estado de todos los servicios de un dispositivo.

### 5. Diagnóstico de rutas y encaminamiento
Cuando un router debe comunicarse con redes remotas, necesita conocer cómo llegar a ellas. Si una ruta está mal configurada o no existe, los paquetes pueden no alcanzar su destino. En el criterio f) hemos aprendido a configurar rutas estáticas. Ahora utilizaremos comandos para comprobar que funcionan correctamente.

#### 5.1. Consultar la tabla de encaminamiento
El comando:

```text
R1# show ip route
```

muestra todas las rutas que conoce el router. Por ejemplo:

```text
Gateway of last resort is not set

C    192.168.10.0/24 is directly connected, GigabitEthernet0/0
C    10.0.0.0/30 is directly connected, GigabitEthernet0/1
S    192.168.20.0/24 [1/0] via 10.0.0.2
```

En este ejemplo:
- `C` indica una red directamente conectada.
- `S` indica una ruta estática.
- `10.0.0.2` es el siguiente salto para llegar a `192.168.20.0/24`.

#### 5.2. Consultar solamente las rutas estáticas
Podemos utilizar:

```text
R1# show ip route static
```

Este comando muestra las rutas estáticas instaladas en la tabla de encaminamiento. Es útil cuando queremos comprobar específicamente las rutas configuradas manualmente.

#### 5.3. Comprobar la ruta hacia un destino
En algunas versiones de Cisco IOS podemos utilizar:

```text
R1# show ip route 192.168.20.10
```

Este comando permite consultar qué ruta utilizaría el router para llegar a una dirección concreta. Así podemos comprobar si el destino se alcanza mediante una ruta estática, una ruta por defecto u otro mecanismo de encaminamiento.

#### 5.4. Identificar problemas de encaminamiento
Algunas incidencias habituales son:

| Problema | Posible solución |
|---|---|
| No aparece una ruta estática | Revisar el comando `ip route` y la disponibilidad del siguiente salto. |
| La red de destino no aparece en la tabla | Comprobar si falta una ruta o si no se ha instalado correctamente. |
| El siguiente salto no responde | Revisar el enlace entre routers y sus direcciones IP. |
| Solo funciona la comunicación en un sentido | Comprobar la ruta de retorno. |
| No existe ruta por defecto | Configurarla si la topología la necesita. |

#### 5.5. Consultar la configuración de las rutas
También podemos buscar las rutas configuradas en:

```text
R1# show running-config
```

Debemos localizar las líneas que comienzan por:

```text
ip route
```

De esta forma podemos comparar la configuración introducida con las rutas que aparecen realmente en la tabla de encaminamiento.

### 6. Diagnóstico del recorrido de los paquetes
Cuando un dispositivo no consigue comunicarse con otro, puede ser útil conocer por qué routers pasan los paquetes. Para ello podemos utilizar `traceroute` desde el router y `tracert` desde los ordenadores.

#### 6.1. Comando traceroute
En Cisco IOS utilizamos:

```text
R1# traceroute 192.168.20.10
```

Este comando permite identificar los saltos intermedios que atraviesan los paquetes hasta llegar al destino. Por ejemplo, el resultado podría mostrar:

```text
Type escape sequence to abort.
Tracing the route to 192.168.20.10

  1 10.0.0.2
  2 192.168.20.10
```

En este ejemplo:
- El primer salto es R2, con dirección `10.0.0.2`.
- El segundo salto es el ordenador de destino.

#### 6.2. Comando tracert desde un ordenador
En los ordenadores de Packet Tracer podemos utilizar:

```text
tracert 192.168.20.10
```

El comando muestra los routers que atraviesan los paquetes hasta alcanzar el destino.

#### 6.3. ¿Cómo interpretar los resultados?
Si el recorrido se detiene en un router intermedio, puede existir un problema en:
- La tabla de encaminamiento.
- La ruta de retorno.
- El siguiente salto.
- Una ACL.
- La conectividad con el siguiente dispositivo.

Si aparece un asterisco o no se obtiene respuesta de un salto, no significa necesariamente que el router esté apagado. Puede estar configurado para no responder a las solicitudes utilizadas por `traceroute`.

#### 6.4. Diferencias entre ping y traceroute

| Comando | Función |
|---|---|
| `ping` | Comprueba si un destino responde. |
| `traceroute` | Permite conocer los saltos intermedios hasta un destino. |
| `tracert` | Comando equivalente utilizado desde los ordenadores de Packet Tracer y otros sistemas. |

Por tanto, `ping` nos ayuda a comprobar si existe conectividad, mientras que `traceroute` permite investigar el recorrido de los paquetes.

### 7. Diagnóstico de tablas ARP y direcciones MAC
Además de las rutas, los routers necesitan conocer información de las direcciones físicas para poder enviar tramas Ethernet dentro de una red local. Para ello utilizan el protocolo ARP.

#### 7.1. ¿Qué es ARP?
ARP (*Address Resolution Protocol*) permite obtener la dirección MAC asociada a una dirección IPv4 dentro de una red local. Por ejemplo, si un router necesita enviar un paquete a un dispositivo de su misma red Ethernet, debe conocer su dirección MAC. Para conseguirla puede enviar una solicitud ARP.

#### 7.2. Consultar la tabla ARP
En Cisco IOS podemos utilizar:

```text
R1# show ip arp
```

Este comando muestra las asociaciones entre direcciones IPv4 y direcciones MAC que conoce el router. Un ejemplo simplificado sería:

```text
Protocol  Address         Age  Hardware Addr   Type  Interface
Internet  192.168.10.10     2  00D0.BA12.3456  ARPA  GigabitEthernet0/0
```

Podemos observar:
- Dirección IP del dispositivo.
- Dirección MAC asociada.
- Tiempo desde la última actualización.
- Interfaz por la que se ha aprendido la información.

#### 7.3. ¿Para qué sirve la tabla ARP?
Puede ayudarnos a investigar problemas como:
- Un dispositivo no responde dentro de la red local.
- No se consigue resolver una dirección IP.
- Existe un problema de comunicación en una LAN.
- Se ha modificado la tarjeta de red de un dispositivo.
- Hay información ARP que no coincide con el direccionamiento esperado.

#### 7.4. Consultar las direcciones MAC de las interfaces
El comando:

```text
R1# show interfaces gigabitEthernet 0/0
```

también permite consultar información de la interfaz, incluida su dirección MAC. Esta información puede ser útil para comprobar la identificación física de una interfaz.

#### 7.5. Diferencia entre ARP y la tabla de encaminamiento
No debemos confundir ambas tablas:

| Tabla | Información almacenada |
|---|---|
| Tabla de encaminamiento | Redes de destino y caminos para alcanzarlas. |
| Tabla ARP | Asociaciones entre direcciones IPv4 y direcciones MAC. |

La tabla de encaminamiento permite decidir hacia dónde enviar los paquetes IP. ARP permite resolver la dirección MAC necesaria para la entrega local mediante Ethernet.

### 8. Otros comandos de diagnóstico y seguimiento de incidencias
Cisco IOS dispone de otros comandos que permiten consultar el funcionamiento del router y detectar problemas más específicos.

#### 8.1. Consultar los mensajes del sistema
El comando:

```text
R1# show logging
```

permite consultar los mensajes registrados por el sistema. Estos mensajes pueden proporcionar información sobre:
- Cambios en el estado de las interfaces.
- Errores del sistema.
- Problemas de configuración.
- Eventos relacionados con protocolos.
- Reinicios o incidencias del dispositivo.

Por ejemplo, si una interfaz cambia de estado, el router puede generar un mensaje indicando el cambio.

#### 8.2. Consultar los contadores de una interfaz
El comando:

```text
R1# show interfaces gigabitEthernet 0/0
```

muestra contadores de paquetes y errores. Entre los datos que podemos encontrar están:
- Paquetes recibidos.
- Paquetes transmitidos.
- Errores de entrada.
- Errores de salida.
- Descartes.
- Colisiones, cuando corresponda.
- Estado de la interfaz.

Si observamos un número elevado de errores, debemos investigar posibles problemas físicos o de configuración.

#### 8.3. Consultar procesos y utilización de recursos
En algunos modelos y versiones de IOS podemos utilizar:

```text
R1# show processes
```

Este comando permite consultar información sobre los procesos que se ejecutan en el router. También podemos consultar:

```text
R1# show processes cpu
```

para obtener información sobre la utilización del procesador, si el dispositivo admite esta variante. Estos comandos son más habituales en tareas de administración y diagnóstico avanzado.

#### 8.4. Consultar la memoria
Podemos utilizar:

```text
R1# show memory
```

En los dispositivos compatibles, este comando muestra información sobre la memoria utilizada y disponible. Puede ser útil cuando sospechamos que el router tiene problemas relacionados con los recursos del sistema.

#### 8.5. Consultar información de DHCP
Cuando el router actúa como servidor DHCP, podemos utilizar:

```text
R1# show ip dhcp binding
```

Este comando muestra las direcciones IP que el servidor DHCP ha asignado a los clientes. También podemos consultar:

```text
R1# show ip dhcp pool
```

para obtener información sobre los grupos de direcciones configurados. Estos comandos serán especialmente útiles cuando trabajemos el criterio h).

#### 8.6. Consultar las ACL aplicadas
Cuando estudiemos las listas de control de acceso, podremos utilizar:

```text
R1# show access-lists
```

Este comando muestra las ACL configuradas y, cuando está disponible, sus contadores de coincidencias. También podemos consultar:

```text
R1# show ip interface
```

para comprobar si existen listas de control de acceso aplicadas a las interfaces.

#### 8.7. Resumen de comandos adicionales

| Comando | Función |
|---|---|
| `show logging` | Consulta los mensajes del sistema. |
| `show processes` | Consulta los procesos del router. |
| `show processes cpu` | Consulta información sobre el uso de CPU, si está disponible. |
| `show memory` | Consulta información de memoria, si está disponible. |
| `show ip dhcp binding` | Consulta las asignaciones DHCP. |
| `show ip dhcp pool` | Consulta los grupos DHCP. |
| `show access-lists` | Consulta las listas de control de acceso. |
| `show ip arp` | Consulta la tabla ARP. |

La disponibilidad de algunos comandos depende del modelo de router y de la versión de IOS.

### 9. Procedimiento general para resolver incidencias
Un administrador de redes debe seguir un procedimiento ordenado para localizar y solucionar problemas. No es recomendable modificar parámetros sin conocer previamente el origen de la incidencia.

#### 9.1. Primer paso: identificar el problema
Debemos conocer qué ocurre exactamente. Por ejemplo:
- Un ordenador no puede acceder a Internet.
- Dos redes no pueden comunicarse.
- Un router no responde a `ping`.
- Una interfaz aparece apagada.
- Los clientes no reciben direcciones IP.
- Un usuario no puede acceder a un servicio.

Cuanto más concreto sea el síntoma, más fácil será localizar el problema.

#### 9.2. Segundo paso: comprobar el estado físico
Revisaremos:
- Indicadores LED del router.
- Cableado.
- Conexiones entre dispositivos.
- Estado de las interfaces.
- Alimentación de los equipos.

Podemos consultar las interfaces con:

```text
R1# show ip interface brief
```

#### 9.3. Tercer paso: comprobar el direccionamiento
Consultaremos las direcciones IP del router:

```text
R1# show ip interface brief
```

También comprobaremos las direcciones IP, máscaras y puertas de enlace de los ordenadores.

#### 9.4. Cuarto paso: comprobar la tabla de encaminamiento
Consultaremos:

```text
R1# show ip route
```

Debemos comprobar que existen rutas hacia las redes de destino. Si utilizamos rutas estáticas, podemos consultar:

```text
R1# show ip route static
```

#### 9.5. Quinto paso: realizar pruebas de conectividad
Realizaremos pruebas progresivas con `ping`. Por ejemplo:

```text
R1# ping 10.0.0.2
R1# ping 192.168.20.1
R1# ping 192.168.20.10
```

Así podremos identificar en qué tramo deja de existir conectividad.

#### 9.6. Sexto paso: analizar el recorrido
Si es necesario, utilizaremos:

```text
R1# traceroute 192.168.20.10
```

Esto permite identificar los saltos intermedios y orientar el diagnóstico.

#### 9.7. Séptimo paso: consultar registros y contadores
Si el problema continúa, podemos consultar:

```text
R1# show logging
R1# show interfaces
R1# show ip arp
```

Estos comandos pueden proporcionar información adicional sobre errores y problemas de comunicación.

#### 9.8. Octavo paso: corregir y verificar
Una vez identificado el problema, realizaremos únicamente los cambios necesarios. Por ejemplo, si una interfaz está apagada:

```text
R1(config)# interface gigabitEthernet 0/1
R1(config-if)# no shutdown
```

Después comprobaremos que la interfaz funciona y repetiremos las pruebas de conectividad.

#### 9.9. Noveno paso: guardar la configuración
Cuando hayamos comprobado que la solución funciona, guardaremos los cambios:

```text
R1# copy running-config startup-config
```

También podemos realizar una copia de seguridad en Flash:

```text
R1# copy running-config flash:backup-diagnostico.cfg
```

Esta operación permite conservar una copia de la configuración después de solucionar la incidencia.

#### 9.10. Resumen del procedimiento

| Orden | Comprobación | Comando principal |
|---|---|---|
| 1 | Información general del router | `show version` |
| 2 | Estado de las interfaces | `show ip interface brief` |
| 3 | Configuración activa | `show running-config` |
| 4 | Tabla de encaminamiento | `show ip route` |
| 5 | Conectividad | `ping` |
| 6 | Recorrido de los paquetes | `traceroute` |
| 7 | Tabla ARP | `show ip arp` |
| 8 | Mensajes del sistema | `show logging` |
| 9 | Guardar la configuración | `copy running-config startup-config` |

### 10. Actividad práctica con Cisco Packet Tracer: diagnóstico y resolución de incidencias en una red con dos routers
En esta actividad continuaremos trabajando con la infraestructura que hemos creado en el criterio f). Tenemos dos redes LAN conectadas mediante dos routers y hemos configurado rutas estáticas para permitir la comunicación entre ellas. Ahora provocaremos diferentes incidencias de forma controlada y utilizaremos los comandos de Cisco IOS para identificarlas y solucionarlas.

#### Recuperar la topología anterior
Abre el archivo de Packet Tracer creado en el criterio f). La infraestructura debe contener:
- Router `R1-AULA`.
- Router `R2-AULA`.
- Switch `SW-01`.
- Switch `SW-02`.
- Ordenador `PC01-NombreApellido`.
- Ordenador `PC02-NombreApellido`.

La topología será:

```text
PC01                         PC02
192.168.10.10                192.168.20.10
   |                            |
 SW-01                        SW-02
   |                            |
 G0/0                         G0/0
R1-AULA                      R2-AULA
 G0/1                         G0/1
   |                            |
   +-------- 10.0.0.0/30 -------+
```

El direccionamiento debe mantenerse:

| Dispositivo | Interfaz | Dirección IP |
|---|---|---|
| R1-AULA | G0/0 | 192.168.10.1/24 |
| R1-AULA | G0/1 | 10.0.0.1/30 |
| R2-AULA | G0/0 | 192.168.20.1/24 |
| R2-AULA | G0/1 | 10.0.0.2/30 |
| PC01 | FastEthernet0 | 192.168.10.10/24 |
| PC02 | FastEthernet0 | 192.168.20.10/24 |

Las puertas de enlace de los ordenadores serán:
- PC01: `192.168.10.1`
- PC02: `192.168.20.1`

Antes de comenzar, comprueba que la comunicación funciona: 

Desde PC01:

```text
ping 192.168.20.10
```

Desde PC02:

```text
ping 192.168.10.10
```

Si las pruebas funcionan, podemos empezar a provocar incidencias.

#### Practicar los comandos básicos de diagnóstico
Accede a R1-AULA y ejecuta los siguientes comandos:

```text
R1-AULA# show version
R1-AULA# show running-config
R1-AULA# show startup-config
R1-AULA# show ip interface brief
R1-AULA# show ip route
R1-AULA# show ip arp
R1-AULA# show logging
```

Repite las comprobaciones en R2-AULA. Presta atención a:
- El tiempo que lleva funcionando cada router.
- Las direcciones IP de sus interfaces.
- El estado de las interfaces.
- Las redes directamente conectadas.
- Las rutas estáticas.
- Las direcciones IP y MAC que aparecen en ARP.
- Los mensajes registrados por el sistema.

Después ejecuta:

```text
R1-AULA# show interfaces gigabitEthernet 0/0
R2-AULA# show interfaces gigabitEthernet 0/0
```

Identifica los datos principales de las interfaces LAN.

#### Incidencia 1: una interfaz está apagada
Vamos a provocar un problema en la conexión entre R1-AULA y R2-AULA. En R1-AULA ejecuta:

```text
R1-AULA# configure terminal
R1-AULA(config)# interface gigabitEthernet 0/1
R1-AULA(config-if)# shutdown
R1-AULA(config-if)# end
```

Ahora comprueba el estado:

```text
R1-AULA# show ip interface brief
```

Observa que la interfaz G0/1 aparece apagada.

Desde PC01 intenta comunicarte con PC02:

```text
ping 192.168.20.10
```

La comunicación debería fallar porque se ha interrumpido el enlace entre los routers.

Consulta también:

```text
R1-AULA# show logging
```

Comprueba si aparecen mensajes relacionados con el cambio de estado de la interfaz.

**Solución de la incidencia:**
Activa de nuevo la interfaz:

```text
R1-AULA# configure terminal
R1-AULA(config)# interface gigabitEthernet 0/1
R1-AULA(config-if)# no shutdown
R1-AULA(config-if)# end
```

Comprueba el estado:

```text
R1-AULA# show ip interface brief
```

Realiza nuevamente el ping desde PC01 hacia PC02.

#### Incidencia 2: una ruta estática ha desaparecido
Ahora vamos a eliminar temporalmente la ruta que permite a R1-AULA llegar a la red de PC02.

En R1-AULA ejecuta:

```text
R1-AULA# configure terminal
R1-AULA(config)# no ip route 192.168.20.0 255.255.255.0 10.0.0.2
R1-AULA(config)# end
```

Consulta la tabla de encaminamiento:

```text
R1-AULA# show ip route
```

Comprueba que la ruta hacia `192.168.20.0/24` ya no aparece.

Intenta realizar:

```text
R1-AULA# ping 192.168.20.10
```

La comunicación debería fallar porque R1-AULA no dispone de una ruta hacia la red de destino.

**Solución de la incidencia:**
Vuelve a configurar la ruta estática:

```text
R1-AULA# configure terminal
R1-AULA(config)# ip route 192.168.20.0 255.255.255.0 10.0.0.2
R1-AULA(config)# end
```

Comprueba la tabla:

```text
R1-AULA# show ip route
```

Realiza de nuevo el ping.

#### Incidencia 3: dirección IP incorrecta en una interfaz
Vamos a modificar temporalmente la dirección IP del enlace entre los routers.

En R1-AULA ejecuta:

```text
R1-AULA# configure terminal
R1-AULA(config)# interface gigabitEthernet 0/1
R1-AULA(config-if)# ip address 10.0.0.5 255.255.255.252
R1-AULA(config-if)# end
```

Ahora R1-AULA tiene una dirección que no pertenece a la misma subred que la interfaz `10.0.0.2` de R2-AULA.

Comprueba la configuración:

```text
R1-AULA# show ip interface brief
R1-AULA# show ip route
```

Intenta realizar:

```text
R1-AULA# ping 10.0.0.2
```

La comunicación debería fallar porque las direcciones ya no pertenecen a la misma red del enlace.

**Solución de la incidencia:**
Recupera la dirección original:

```text
R1-AULA# configure terminal
R1-AULA(config)# interface gigabitEthernet 0/1
R1-AULA(config-if)# ip address 10.0.0.1 255.255.255.252
R1-AULA(config-if)# end
```

Comprueba que el enlace vuelve a funcionar:

```text
R1-AULA# ping 10.0.0.2
```

#### Diagnóstico completo de la red
Ahora que conocemos diferentes tipos de incidencias, vamos a realizar una comprobación general.

En R1-AULA ejecuta:

```text
R1-AULA# show version
R1-AULA# show ip interface brief
R1-AULA# show interfaces
R1-AULA# show ip route
R1-AULA# show ip arp
R1-AULA# show logging
```

En R2-AULA ejecuta los mismos comandos.

Comprueba también la conectividad:

Desde R1-AULA:

```text
ping 10.0.0.2
ping 192.168.20.1
ping 192.168.20.10
```

Desde R2-AULA:

```text
ping 10.0.0.1
ping 192.168.10.1
ping 192.168.10.10
```

Desde PC01:

```text
ping 192.168.20.10
tracert 192.168.20.10
```

Desde PC02:

```text
ping 192.168.10.10
tracert 192.168.10.10
```

El objetivo es comprobar que todos los dispositivos pueden comunicarse y que los paquetes atraviesan correctamente los dos routers.