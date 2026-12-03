---
title: 🧮 UP4.8. Configuración del router como servidor DHCP - CE4.h)
---

### RA4. Administra las funciones básicas de un «router» estableciendo opciones de configuración para su integración en la red.

| Criterio de evaluación | Tipo | Ponderación |
|:-----------|:-----:|:-----:|
| h) Se ha configurado el router como servidor de direcciones IP dinámicas. | Práctico | 10 % |

### 1. Introducción
Cuando conectamos un ordenador a una red, necesita disponer de una configuración IP adecuada para poder comunicarse con otros dispositivos. Esta configuración puede introducirse manualmente en cada equipo, pero en redes con muchos ordenadores resulta poco práctico. Para solucionar este problema existe el protocolo **DHCP (Dynamic Host Configuration Protocol)**. DHCP permite que un servidor asigne automáticamente los parámetros de configuración de red a los dispositivos que se conectan. Entre estos parámetros se encuentran:
- Dirección IP.
- Máscara de subred.
- Puerta de enlace predeterminada.
- Servidores DNS.
- Tiempo de concesión de la dirección IP.

En este criterio aprenderemos a configurar un router Cisco como servidor DHCP. De esta forma, los ordenadores conectados a sus redes podrán obtener automáticamente una dirección IP sin que tengamos que configurarla manualmente en cada uno.

#### 1.1. ¿Qué es DHCP?
DHCP es un protocolo de configuración dinámica de equipos que funciona sobre TCP/IP. Su principal objetivo es facilitar la administración del direccionamiento IP de una red. Por ejemplo, imaginemos una red local con 30 ordenadores. Si no utilizamos DHCP, tendríamos que configurar manualmente la dirección IP, la máscara, la puerta de enlace y los DNS de cada equipo. Con DHCP, configuramos un rango de direcciones en el servidor y los dispositivos solicitan automáticamente sus parámetros de red.

#### 1.2. ¿Qué dispositivos pueden actuar como servidores DHCP?
El servicio DHCP puede estar instalado en diferentes dispositivos:
- Routers.
- Servidores dedicados.
- Servidores Windows o Linux.
- Dispositivos de seguridad y cortafuegos.
- Equipos de red que incorporan esta funcionalidad.

En nuestro caso, utilizaremos un router Cisco como servidor DHCP.

#### 1.3. Ventajas de utilizar DHCP
- Automatiza la configuración IP de los equipos.
- Reduce los errores de direccionamiento.
- Evita tener que configurar manualmente cada ordenador.
- Facilita la incorporación de nuevos dispositivos.
- Permite administrar centralizadamente los rangos de direcciones.
- Facilita los cambios en la configuración de red.

Es importante recordar que DHCP no sustituye al encaminamiento. El router puede asignar direcciones IP y, además, utilizar rutas estáticas para comunicar diferentes redes, como hemos aprendido en el criterio CE f.

### 2. Funcionamiento del protocolo DHCP
Para entender cómo se configura DHCP en un router, primero debemos conocer cómo se desarrolla el proceso de asignación de direcciones IP. Cuando un ordenador se conecta a una red y necesita obtener su configuración automáticamente, inicia un intercambio de mensajes con el servidor DHCP. Este proceso se conoce habitualmente como **DORA**, por las iniciales de sus cuatro fases.

#### 2.1. Fase 1: Discover
El cliente todavía no conoce ningún servidor DHCP ni dispone de una dirección IP válida. Por ello, envía un mensaje DHCP Discover para localizar servidores DHCP disponibles. Normalmente, este mensaje se envía mediante difusión (*broadcast*) dentro de la red local.

#### 2.2. Fase 2: Offer
El servidor DHCP recibe la solicitud y comprueba si dispone de direcciones IP libres. Si puede atender al cliente, le ofrece una dirección IP y otros parámetros de configuración. Este mensaje se denomina DHCP Offer.

#### 2.3. Fase 3: Request
El cliente recibe la oferta y comunica que acepta la dirección propuesta. Para ello, envía un mensaje DHCP Request. Si existen varios servidores DHCP, este mensaje también permite indicar cuál es la oferta que ha seleccionado el cliente.

#### 2.4. Fase 4: Acknowledgement
El servidor confirma la asignación mediante un mensaje DHCP Acknowledgement, también conocido como DHCP ACK. A partir de ese momento, el cliente puede utilizar la configuración recibida durante el tiempo de concesión establecido.

#### 2.5. Esquema del proceso DORA

```text
+----------------+                         +----------------+
|                |                         |                |
|  Cliente DHCP  |                         |  Servidor DHCP |
|                |                         |                |
+----------------+                         +----------------+
        |                                           |
        | -------- DHCP Discover ----------------> |
        |                                           |
        | <----------- DHCP Offer ----------------- |
        |                                           |
        | --------- DHCP Request -----------------> |
        |                                           |
        | <------------ DHCP ACK ------------------ |
        |                                           |
        |        Configuración IP recibida          |
        |                                           |
```

#### 2.6. Puertos utilizados por DHCP
DHCP utiliza UDP para intercambiar información entre clientes y servidores.

| Dispositivo | Puerto UDP |
|---|---:|
| Servidor DHCP | 67 |
| Cliente DHCP | 68 |

El cliente utiliza el puerto UDP 68 y el servidor escucha en el puerto UDP 67.

#### 2.7. ¿Qué sucede cuando termina la concesión?
Las direcciones IP asignadas mediante DHCP tienen un tiempo de concesión (*lease time*). Antes de que termine ese tiempo, el cliente intenta renovar la concesión para continuar utilizando la dirección IP. Si la renovación se realiza correctamente, el cliente puede seguir utilizando la misma dirección. Si no puede renovarla y termina el periodo de concesión, deberá obtener una configuración válida nuevamente.

### 3. Parámetros que proporciona un servidor DHCP
Un servidor DHCP no se limita a entregar direcciones IP. También puede proporcionar otros parámetros necesarios para que los dispositivos funcionen correctamente dentro de la red.

#### 3.1. Dirección IP
Es la dirección que identifica al dispositivo dentro de la red. Por ejemplo:

```text
192.168.10.100
```

Cada dispositivo de una misma red debe disponer de una dirección IP adecuada y no debe existir ningún conflicto de direcciones.

#### 3.2. Máscara de subred
Indica qué parte de la dirección IP identifica la red y qué parte identifica al equipo. Por ejemplo:

```text
255.255.255.0
```

Esta máscara corresponde a una red `/24`.

#### 3.3. Puerta de enlace predeterminada
Es la dirección IP del router al que el dispositivo enviará los paquetes destinados a otras redes. Por ejemplo:

```text
192.168.10.1
```

Si un ordenador tiene la dirección `192.168.10.100/24`, normalmente utilizará `192.168.10.1` como puerta de enlace para comunicarse con redes externas a su LAN.

#### 3.4. Servidores DNS
El servidor DHCP puede indicar qué servidores DNS deben utilizar los clientes para resolver nombres de dominio. Por ejemplo:

```text
8.8.8.8
1.1.1.1
```

Estos son ejemplos de servidores DNS públicos.

#### 3.5. Tiempo de concesión
Determina durante cuánto tiempo puede utilizar el cliente la dirección IP asignada. Por ejemplo, podemos establecer una concesión de 24 horas. En Cisco IOS, el tiempo de concesión se configura mediante el comando:

```text
lease 1
```

Este ejemplo establece una concesión de un día. También podemos utilizar:

```text
lease 0 12
```

para establecer una concesión de 12 horas.

#### 3.6. Ejemplo de configuración entregada a un cliente
Imaginemos que un ordenador recibe estos parámetros:

| Parámetro | Valor |
|---|---|
| Dirección IP | 192.168.10.100 |
| Máscara | 255.255.255.0 |
| Puerta de enlace | 192.168.10.1 |
| DNS principal | 8.8.8.8 |
| Tiempo de concesión | 24 horas |

El equipo ya dispone de la información necesaria para comunicarse con otros dispositivos de su red y acceder a redes externas a través del router.

### 4. Configuración del router Cisco como servidor DHCP
Los routers Cisco que incorporan la funcionalidad correspondiente pueden actuar como servidores DHCP. Para ello, debemos crear un grupo de direcciones, también denominado *pool DHCP*, e indicar los parámetros que recibirán los clientes. En Cisco IOS utilizaremos principalmente el modo de configuración global.

#### 4.1. Comprobar la dirección IP de la interfaz LAN
Antes de configurar DHCP, debemos comprobar que la interfaz del router conectada a la red local tiene una dirección IP correcta. Por ejemplo:

```text
R1# show ip interface brief
```

Podríamos encontrar:

```text
Interface              IP-Address      Status      Protocol
GigabitEthernet0/0      192.168.10.1    up          up
GigabitEthernet0/1      10.0.0.1        up          up
```

En este ejemplo, la interfaz `GigabitEthernet0/0` conecta el router con la LAN `192.168.10.0/24`. La dirección `192.168.10.1` será la puerta de enlace de los clientes.

#### 4.2. Entrar en el modo de configuración
Accedemos al modo privilegiado y después al modo de configuración global:

```text
R1> enable
R1# configure terminal
R1(config)#
```

#### 4.3. Crear un grupo DHCP
Para crear un grupo de direcciones utilizamos:

```text
R1(config)# ip dhcp pool LAN-AULA
```

En este ejemplo, `LAN-AULA` es el nombre que hemos elegido para identificar el grupo. Al ejecutar el comando, el router entra en el modo de configuración DHCP:

```text
R1(dhcp-config)#
```

#### 4.4. Indicar la red y la máscara
Dentro del modo de configuración DHCP debemos indicar la red a la que pertenece el grupo:

```text
R1(dhcp-config)# network 192.168.10.0 255.255.255.0
```

Con este comando indicamos que el grupo DHCP proporcionará direcciones de la red `192.168.10.0/24`.

#### 4.5. Configurar la puerta de enlace
Indicamos la dirección IP del router que utilizarán los clientes como puerta de enlace:

```text
R1(dhcp-config)# default-router 192.168.10.1
```

Esta dirección debe corresponder a una interfaz del router accesible desde la red local.

#### 4.6. Configurar los servidores DNS
Podemos indicar uno o varios servidores DNS:

```text
R1(dhcp-config)# dns-server 8.8.8.8 1.1.1.1
```

Los clientes recibirán estas direcciones como servidores DNS.

#### 4.7. Configurar el tiempo de concesión
Podemos establecer una concesión de 24 horas:

```text
R1(dhcp-config)# lease 1
```

También podríamos utilizar otras duraciones, por ejemplo:

```text
R1(dhcp-config)# lease 0 12
```

En este caso, la concesión sería de 12 horas.

#### 4.8. Salir y guardar la configuración
Una vez configurado el grupo DHCP, salimos al modo privilegiado:

```text
R1(dhcp-config)# end
```

Guardamos la configuración:

```text
R1# copy running-config startup-config
```

De esta forma, la configuración DHCP quedará guardada para futuros reinicios.

#### 4.9. Ejemplo completo
La configuración de un grupo DHCP para la red `192.168.10.0/24` sería:

```text
R1(config)# ip dhcp pool LAN-AULA
R1(dhcp-config)# network 192.168.10.0 255.255.255.0
R1(dhcp-config)# default-router 192.168.10.1
R1(dhcp-config)# dns-server 8.8.8.8 1.1.1.1
R1(dhcp-config)# lease 1
R1(dhcp-config)# end
```

Con esta configuración, el router podrá asignar automáticamente direcciones IP a los dispositivos que soliciten una configuración DHCP en esa red.

### 5. Exclusión de direcciones IP del rango DHCP
Cuando configuramos un servidor DHCP, no siempre queremos que todas las direcciones de una red estén disponibles para asignación automática. Por ejemplo, los routers, servidores, impresoras de red y otros dispositivos de infraestructura suelen utilizar direcciones IP configuradas manualmente. Para evitar que DHCP asigne esas direcciones a otros equipos, debemos excluirlas del rango dinámico.

#### 5.1. ¿Por qué debemos excluir direcciones?
Imaginemos que nuestra red utiliza:

```text
192.168.10.0/24
```

El router tiene configurada esta dirección:

```text
192.168.10.1
```

Además, tenemos:
- Un servidor con IP `192.168.10.2`.
- Una impresora con IP `192.168.10.3`.
- Un punto de acceso con IP `192.168.10.4`.

Estas direcciones deben reservarse para esos dispositivos. Si el servidor DHCP las asignara a otros equipos, podrían producirse conflictos de direcciones IP.

#### 5.2. Comando para excluir direcciones
En Cisco IOS utilizamos el comando:

```text
R1(config)# ip dhcp excluded-address 192.168.10.1 192.168.10.20
```

Con esta instrucción excluimos las direcciones comprendidas entre `192.168.10.1` y `192.168.10.20`, ambas inclusive. Por tanto, el servidor DHCP no asignará automáticamente ninguna de esas direcciones.

#### 5.3. Excluir una única dirección
También podemos excluir solamente una dirección:

```text
R1(config)# ip dhcp excluded-address 192.168.10.1
```

Este comando puede utilizarse para evitar que el router entregue a un cliente su propia dirección IP.

#### 5.4. Definir un rango de asignación
Si configuramos:

```text
R1(config)# ip dhcp excluded-address 192.168.10.1 192.168.10.20
```

y hemos creado un grupo para `192.168.10.0/24`, las direcciones disponibles para asignación automática estarán, en principio, entre:

```text
192.168.10.21 - 192.168.10.254
```

La dirección de red `.0` y la dirección de difusión `.255` tampoco se asignan a los clientes como direcciones de host.

#### 5.5. Ejemplo de configuración completa con exclusiones

```text
R1(config)# ip dhcp excluded-address 192.168.10.1 192.168.10.20

R1(config)# ip dhcp pool LAN-AULA
R1(dhcp-config)# network 192.168.10.0 255.255.255.0
R1(dhcp-config)# default-router 192.168.10.1
R1(dhcp-config)# dns-server 8.8.8.8
R1(dhcp-config)# lease 1
R1(dhcp-config)# end
```

De esta forma, el router reservará las primeras 20 direcciones para dispositivos que necesiten una configuración manual y asignará automáticamente direcciones del resto del rango disponible.

#### 5.6. Buenas prácticas de direccionamiento
Antes de configurar un servidor DHCP, conviene diseñar correctamente el rango de direcciones. Una distribución habitual puede ser:

| Rango | Uso |
|---|---|
| 192.168.10.1 | Router |
| 192.168.10.2 - 192.168.10.20 | Servidores y dispositivos de infraestructura |
| 192.168.10.21 - 192.168.10.200 | Clientes DHCP |
| 192.168.10.201 - 192.168.10.254 | Direcciones disponibles para otros usos |

La organización de las direcciones facilita la administración de la red y reduce los conflictos.

### 6. Administración y supervisión del servidor DHCP
Una vez configurado el servidor DHCP, debemos comprobar que funciona correctamente y que está asignando direcciones a los clientes. Cisco IOS dispone de varios comandos para consultar el estado del servicio y las direcciones entregadas.

#### 6.1. Consultar las direcciones asignadas
El comando:

```text
R1# show ip dhcp binding
```

muestra las direcciones IP que el servidor ha asignado a los clientes. Un resultado simplificado podría ser:

```text
IP address       Client-ID/Hardware address     Lease expiration
192.168.10.21    00D0.BA12.3456                  Infinite
192.168.10.22    00E0.F712.7890                  Infinite
```

En función del dispositivo y de la versión de IOS, se mostrará información adicional o un formato diferente. Este comando permite comprobar qué direcciones están siendo utilizadas.

#### 6.2. Consultar los grupos DHCP
Utilizamos:

```text
R1# show ip dhcp pool
```

Este comando muestra información sobre los grupos DHCP configurados. Entre otros datos, podemos consultar:
- Nombre del grupo.
- Red y máscara.
- Número de direcciones disponibles.
- Número de direcciones utilizadas.
- Información sobre las direcciones excluidas.

Es útil para comprobar si el servidor dispone de direcciones libres.

#### 6.3. Consultar las estadísticas DHCP
Podemos utilizar:

```text
R1# show ip dhcp server statistics
```

Este comando muestra estadísticas del funcionamiento del servidor DHCP, como el número de mensajes recibidos y enviados. Entre los mensajes que podemos encontrar están:
- DHCP Discover.
- DHCP Offer.
- DHCP Request.
- DHCP Acknowledgement.
- DHCP Decline.
- DHCP Release.

La disponibilidad y el detalle de las estadísticas dependen de la versión de IOS.

#### 6.4. Consultar la configuración DHCP
Para revisar la configuración activa podemos ejecutar:

```text
R1# show running-config
```

Debemos localizar las líneas relacionadas con:

```text
ip dhcp excluded-address
ip dhcp pool
 network
 default-router
 dns-server
 lease
```

Así podemos comprobar que el grupo DHCP contiene los parámetros correctos.

#### 6.5. Liberar y renovar una dirección desde un ordenador
En los ordenadores de Packet Tracer podemos utilizar la configuración de escritorio para seleccionar DHCP y solicitar automáticamente una dirección. En un sistema Windows real también podemos utilizar:

```text
ipconfig /release
ipconfig /renew
```

El primer comando libera la configuración DHCP actual y el segundo solicita una nueva. En Packet Tracer, las opciones disponibles dependen del tipo de dispositivo y de su sistema operativo simulado.

#### 6.6. Eliminar concesiones DHCP
En determinados dispositivos Cisco IOS podemos eliminar concesiones mediante:

```text
R1# clear ip dhcp binding *
```

Este comando elimina las asociaciones DHCP dinámicas que mantiene el servidor.

> **Precaución:** no debe utilizarse sin motivo en una red en producción, porque los clientes pueden necesitar solicitar de nuevo sus direcciones IP.

#### 6.7. Desactivar el servicio DHCP
Si necesitamos detener el servicio DHCP del router, podemos utilizar:

```text
R1(config)# no service dhcp
```

Para volver a habilitarlo:

```text
R1(config)# service dhcp
```

En muchos routers Cisco el servicio DHCP está habilitado de forma predeterminada, pero conviene comprobarlo cuando el servidor no responde.

### 7. Configuración de varios grupos DHCP y diferentes redes
Un router puede actuar como servidor DHCP para varias redes locales. Para ello, debemos crear un grupo DHCP para cada red y configurar correctamente las interfaces del router.

#### 7.1. Ejemplo con dos redes LAN
Imaginemos que tenemos un router conectado a dos redes:

| Interfaz | Red | Dirección del router |
|---|---|---|
| G0/0 | 192.168.10.0/24 | 192.168.10.1 |
| G0/1 | 192.168.20.0/24 | 192.168.20.1 |

Cada red necesita su propio grupo DHCP.

#### 7.2. Configurar las interfaces
Primero comprobamos que las interfaces tienen las direcciones IP adecuadas:

```text
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# ip address 192.168.10.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit

R1(config)# interface gigabitEthernet 0/1
R1(config-if)# ip address 192.168.20.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# end
```

#### 7.3. Configurar el primer grupo DHCP
Reservamos las primeras direcciones:

```text
R1(config)# ip dhcp excluded-address 192.168.10.1 192.168.10.20
```

Creamos el grupo:

```text
R1(config)# ip dhcp pool LAN-10
R1(dhcp-config)# network 192.168.10.0 255.255.255.0
R1(dhcp-config)# default-router 192.168.10.1
R1(dhcp-config)# dns-server 8.8.8.8
R1(dhcp-config)# lease 1
R1(dhcp-config)# exit
```

#### 7.4. Configurar el segundo grupo DHCP
Reservamos las primeras direcciones de la segunda red:

```text
R1(config)# ip dhcp excluded-address 192.168.20.1 192.168.20.20
```

Creamos el segundo grupo:

```text
R1(config)# ip dhcp pool LAN-20
R1(dhcp-config)# network 192.168.20.0 255.255.255.0
R1(dhcp-config)# default-router 192.168.20.1
R1(dhcp-config)# dns-server 8.8.8.8
R1(dhcp-config)# lease 1
R1(dhcp-config)# end
```

#### 7.5. ¿Cómo sabe el router qué grupo utilizar?
Cuando un cliente DHCP realiza una solicitud desde una red local directamente conectada, el router identifica la interfaz por la que recibe la solicitud y selecciona el grupo DHCP que corresponde a esa red. Por tanto:
- Los clientes de `192.168.10.0/24` recibirán direcciones del grupo `LAN-10`.
- Los clientes de `192.168.20.0/24` recibirán direcciones del grupo `LAN-20`.

#### 7.6. Comprobar los dos grupos
Podemos consultar:

```text
R1# show ip dhcp pool
R1# show ip dhcp binding
```

De esta forma podemos comprobar que existen dos grupos y que las direcciones se están asignando correctamente.

#### 7.7. Importancia de las rutas
Configurar DHCP en varias redes no significa que exista automáticamente comunicación entre ellas. Para que los equipos de ambas redes puedan comunicarse, también debemos disponer de una configuración de encaminamiento adecuada. Esto conecta directamente con el criterio f), en el que aprendimos a configurar rutas estáticas.

### 8. DHCP en redes con varios routers: el agente relay
Hasta ahora hemos trabajado con redes en las que el servidor DHCP está conectado directamente a la LAN de los clientes. Pero ¿qué ocurre si el servidor DHCP está en otra red? Los mensajes DHCP iniciales se envían mediante difusión (*broadcast*) y los routers normalmente no reenvían estas difusiones entre redes. Para solucionar este problema existe el **agente DHCP Relay**.

#### 8.1. ¿Qué es un agente DHCP Relay?
Un agente DHCP Relay permite reenviar las solicitudes DHCP de una red a un servidor DHCP situado en otra red. De esta forma, no necesitamos instalar un servidor DHCP en cada LAN. El router que recibe las solicitudes de los clientes las reenvía al servidor DHCP.

#### 8.2. Ejemplo de funcionamiento
Imaginemos esta infraestructura:

```text
PC01
192.168.10.10
    |
  SW-01
    |
 R1-AULA
192.168.10.1
    |
    | 10.0.0.0/30
    |
 R2-AULA
10.0.0.2
    |
Servidor DHCP
192.168.20.10
```

En este ejemplo:
- PC01 pertenece a la red `192.168.10.0/24`.
- R1-AULA es la puerta de enlace de PC01.
- R2-AULA tiene acceso al servidor DHCP.
- El servidor DHCP está en la red `192.168.20.0/24`.

#### 8.3. Configurar el relay DHCP
En R1-AULA, dentro de la interfaz conectada a la LAN de PC01, configuramos:

```text
R1-AULA(config)# interface gigabitEthernet 0/0
R1-AULA(config-if)# ip helper-address 192.168.20.10
```

Con este comando indicamos que las solicitudes DHCP recibidas en esa interfaz deben reenviarse al servidor `192.168.20.10`.

#### 8.4. Configurar el servidor DHCP remoto
El servidor DHCP debe disponer de un grupo correspondiente a la red de los clientes:

```text
R2-AULA(config)# ip dhcp pool LAN-CLIENTES
R2-AULA(dhcp-config)# network 192.168.10.0 255.255.255.0
R2-AULA(dhcp-config)# default-router 192.168.10.1
R2-AULA(dhcp-config)# dns-server 8.8.8.8
R2-AULA(dhcp-config)# end
```

El servidor debe disponer de conectividad con el agente relay y conocer las rutas necesarias.

#### 8.5. Importancia de las rutas de retorno
Para que DHCP Relay funcione correctamente, debe existir conectividad IP entre el agente relay y el servidor DHCP. Además, el servidor debe poder responder al agente relay. Por tanto, debemos comprobar:
- Que R1-AULA puede alcanzar la dirección del servidor.
- Que el servidor dispone de una ruta de retorno hacia la red del agente relay.
- Que no existen ACL que bloqueen el tráfico DHCP.
- Que el grupo DHCP corresponde a la red de los clientes.

#### 8.6. Diferencia entre servidor DHCP y relay DHCP

| Función | Servidor DHCP | Agente DHCP Relay |
|---|---|---|
| Asigna direcciones IP | Sí | No |
| Mantiene grupos DHCP | Sí | No |
| Responde a solicitudes DHCP | Sí | Reenvía solicitudes al servidor |
| Permite atender clientes de otras redes | Sí, mediante relay | Sí, reenviando sus solicitudes |

El comando `ip helper-address` se configura en la interfaz que recibe las solicitudes de los clientes, no en la interfaz del servidor.

### 9. Problemas habituales y buenas prácticas de configuración DHCP
Una vez configurado el servicio DHCP, debemos conocer los problemas que pueden aparecer y cómo solucionarlos.

#### 9.1. El cliente no recibe una dirección IP
Posibles causas:
- El servicio DHCP está deshabilitado.
- No existe un grupo DHCP para la red.
- La interfaz del router está apagada.
- No quedan direcciones disponibles.
- Existe un problema de conectividad física.
- El cliente no está configurado para obtener la IP automáticamente.

Comandos para investigar:

```text
R1# show ip interface brief
R1# show ip dhcp pool
R1# show ip dhcp binding
R1# show running-config
```

#### 9.2. El cliente recibe una dirección IP incorrecta
Puede ocurrir cuando:
- El grupo DHCP tiene una red equivocada.
- El cliente está conectado a otra LAN.
- Existe otro servidor DHCP en la misma red.
- Se ha configurado incorrectamente el agente relay.

Debemos comprobar el grupo seleccionado y la dirección IP entregada.

#### 9.3. El cliente recibe una dirección, pero no puede comunicarse con otras redes
En este caso, debemos comprobar:
- La puerta de enlace entregada por DHCP.
- La dirección IP de la interfaz LAN del router.
- La tabla de encaminamiento.
- Las rutas de retorno.
- Las posibles ACL que filtren el tráfico.

Podemos utilizar:

```text
R1# show ip route
R1# show ip interface brief
```

Y desde el cliente:

```text
ping 192.168.10.1
```

#### 9.4. Se producen conflictos de direcciones IP
Un conflicto puede aparecer si DHCP asigna una dirección que ya está siendo utilizada manualmente por otro dispositivo. Para evitarlo:
- Excluir las direcciones reservadas.
- Diseñar correctamente los rangos DHCP.
- Evitar configurar manualmente direcciones dentro del rango dinámico.
- Revisar los servidores DHCP existentes en la red.

#### 9.5. El grupo DHCP se ha quedado sin direcciones
Si todos los clientes han recibido una dirección y no quedan direcciones libres, los nuevos dispositivos no podrán obtener una configuración. Podemos comprobarlo con:

```text
R1# show ip dhcp pool
```

La solución puede consistir en ampliar el rango disponible, revisar las exclusiones o diseñar una subred con mayor capacidad.

#### 9.6. El router no responde a las solicitudes DHCP de otra red
Debemos comprobar:
- Que existe un agente relay.
- Que se ha configurado `ip helper-address`.
- Que la dirección indicada corresponde al servidor DHCP.
- Que existe conectividad entre el agente relay y el servidor.
- Que el servidor tiene configurado un grupo para la red de los clientes.

#### 9.7. Buenas prácticas
Al configurar un router como servidor DHCP debemos:
1. Diseñar previamente el direccionamiento IP.
2. Reservar las direcciones de infraestructura.
3. Excluir las direcciones que no deben asignarse dinámicamente.
4. Configurar correctamente la puerta de enlace.
5. Indicar servidores DNS válidos.
6. Elegir un tiempo de concesión adecuado.
7. Comprobar las asignaciones realizadas.
8. Evitar la existencia de varios servidores DHCP no coordinados en una misma LAN.
9. Guardar la configuración.
10. Verificar la conectividad después de la configuración.

#### 9.8. Comandos fundamentales

| Comando | Función |
|---|---|
| `ip dhcp pool NOMBRE` | Crea un grupo DHCP. |
| `network RED MÁSCARA` | Define la red del grupo. |
| `default-router IP` | Indica la puerta de enlace. |
| `dns-server IP` | Indica los servidores DNS. |
| `lease TIEMPO` | Configura el tiempo de concesión. |
| `ip dhcp excluded-address IP` | Excluye una dirección. |
| `show ip dhcp binding` | Consulta las direcciones asignadas. |
| `show ip dhcp pool` | Consulta los grupos DHCP. |
| `show ip dhcp server statistics` | Consulta estadísticas del servidor. |
| `ip helper-address IP` | Configura el reenvío de solicitudes DHCP. |
| `service dhcp` | Habilita el servicio DHCP. |
| `no service dhcp` | Deshabilita el servicio DHCP. |

### 10. Actividad práctica con Cisco Packet Tracer: configuración de un router como servidor DHCP
En esta actividad continuaremos trabajando con la infraestructura creada en los criterios anteriores. Partiremos de la red con dos routers y dos redes LAN. Configuraremos R1-AULA como servidor DHCP para que los ordenadores conectados a su red obtengan automáticamente sus parámetros de configuración IP.

#### Recuperar la topología anterior
Abre el archivo creado en el criterio g). La infraestructura debe contener:
- Router `R1-AULA`.
- Router `R2-AULA`.
- Switch `SW-01`.
- Switch `SW-02`.
- Ordenador `PC01-NombreApellido`.
- Ordenador `PC02-NombreApellido`.

La topología será:

```text
PC01                         PC02
   |                            |
 SW-01                        SW-02
   |                            |
 G0/0                         G0/0
R1-AULA                      R2-AULA
 G0/1                         G0/1
   |                            |
   +-------- 10.0.0.0/30 -------+
```

Mantendremos el siguiente direccionamiento:

| Dispositivo | Interfaz | Dirección IP |
|---|---|---|
| R1-AULA | G0/0 | 192.168.10.1/24 |
| R1-AULA | G0/1 | 10.0.0.1/30 |
| R2-AULA | G0/0 | 192.168.20.1/24 |
| R2-AULA | G0/1 | 10.0.0.2/30 |
| PC01 | FastEthernet0 | DHCP |
| PC02 | FastEthernet0 | 192.168.20.10/24 |

La puerta de enlace de PC02 seguirá siendo `192.168.20.1`. En esta actividad configuraremos DHCP únicamente en R1-AULA. PC02 conservará inicialmente su configuración manual. Antes de comenzar, comprueba que las interfaces de los routers están activas y que las rutas estáticas funcionan.

#### Excluir las direcciones reservadas
Vamos a reservar las primeras 20 direcciones de la red `192.168.10.0/24` para el router y otros posibles dispositivos de infraestructura. Accede a R1-AULA:

```text
R1-AULA> enable
R1-AULA# configure terminal
```

Ejecuta:

```text
R1-AULA(config)# ip dhcp excluded-address 192.168.10.1 192.168.10.20
```

Con este comando evitamos que el servidor DHCP asigne automáticamente las direcciones comprendidas entre `192.168.10.1` y `192.168.10.20`. Por tanto, los clientes podrán recibir direcciones a partir de `192.168.10.21`.

#### Crear el grupo DHCP
Creamos un grupo denominado `LAN-AULA`:

```text
R1-AULA(config)# ip dhcp pool LAN-AULA
```

Indicamos la red y la máscara:

```text
R1-AULA(dhcp-config)# network 192.168.10.0 255.255.255.0
```

Configuramos la puerta de enlace:

```text
R1-AULA(dhcp-config)# default-router 192.168.10.1
```

Indicamos los servidores DNS:

```text
R1-AULA(dhcp-config)# dns-server 8.8.8.8 1.1.1.1
```

Establecemos un tiempo de concesión de un día:

```text
R1-AULA(dhcp-config)# lease 1
```

Salimos de la configuración:

```text
R1-AULA(dhcp-config)# end
```

La configuración completa será:

```text
ip dhcp excluded-address 192.168.10.1 192.168.10.20

ip dhcp pool LAN-AULA
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8 1.1.1.1
 lease 1
```

#### Configurar PC01 como cliente DHCP
Ahora vamos a configurar PC01 para que obtenga automáticamente su dirección IP.
1. Haz clic en `PC01-NombreApellido`.
2. Accede a la pestaña **Desktop**.
3. Abre **IP Configuration**.
4. Selecciona la opción **DHCP**.

El ordenador enviará una solicitud DHCP a R1-AULA. Si todo funciona correctamente, recibirá una configuración similar a esta:

| Parámetro | Valor esperado |
|---|---|
| Dirección IP | 192.168.10.21 o superior |
| Máscara | 255.255.255.0 |
| Puerta de enlace | 192.168.10.1 |
| DNS | 8.8.8.8 |

La dirección exacta puede variar dependiendo de las concesiones existentes. Comprueba que PC01 ha recibido una dirección válida y que pertenece a la red `192.168.10.0/24`.

#### Comprobar las asignaciones DHCP en el router
Vuelve a R1-AULA y consulta las direcciones asignadas:

```text
R1-AULA# show ip dhcp binding
```

Deberías encontrar una asociación entre la dirección IP entregada a PC01 y su identificador de cliente o dirección hardware. Consulta también el grupo DHCP:

```text
R1-AULA# show ip dhcp pool
```

Comprueba:
- Que existe el grupo `LAN-AULA`.
- Que corresponde a la red `192.168.10.0/24`.
- Que se ha utilizado alguna dirección.
- Que todavía quedan direcciones disponibles.

Por último, consulta la configuración:

```text
R1-AULA# show running-config
```

Localiza las instrucciones `ip dhcp excluded-address` e `ip dhcp pool`.

#### Comprobar la conectividad
Desde PC01 abre la consola de comandos y ejecuta:

```text
ipconfig
```

Comprueba que la configuración IP coincide con la esperada. Después realiza las siguientes pruebas:

```text
ping 192.168.10.1
ping 10.0.0.2
ping 192.168.20.1
ping 192.168.20.10
```

Con estas pruebas verificamos:
1. La comunicación entre PC01 y su puerta de enlace.
2. La comunicación entre los dos routers.
3. La comunicación con la interfaz LAN de R2-AULA.
4. La comunicación con PC02.

Si las rutas estáticas están correctamente configuradas y los dispositivos están activos, las pruebas deberían funcionar. Recuerda que recibir una dirección IP mediante DHCP no garantiza por sí solo la conectividad con otras redes. También necesitamos que el encaminamiento funcione correctamente.

#### Provocar y solucionar una incidencia DHCP
Vamos a provocar un error eliminando temporalmente la puerta de enlace del grupo DHCP.

En R1-AULA ejecuta:

```text
R1-AULA# configure terminal
R1-AULA(config)# ip dhcp pool LAN-AULA
R1-AULA(dhcp-config)# no default-router 192.168.10.1
R1-AULA(dhcp-config)# end
```

Ahora PC01 puede conservar temporalmente su configuración anterior. Para comprobar el problema, vuelve a solicitar una dirección mediante DHCP desde **Desktop → IP Configuration**.

Si Packet Tracer no actualiza la configuración automáticamente, vuelve a seleccionar DHCP para forzar una nueva solicitud.

Comprueba la configuración recibida con:

```text
ipconfig
```

Observa que el cliente ya no recibe correctamente la puerta de enlace.

Intenta comunicarte con PC02:

```text
ping 192.168.20.10
```

La comunicación con equipos de otras redes debería fallar porque el ordenador no dispone de una puerta de enlace predeterminada.

**Solución:**
Recupera la configuración:

```text
R1-AULA# configure terminal
R1-AULA(config)# ip dhcp pool LAN-AULA
R1-AULA(dhcp-config)# default-router 192.168.10.1
R1-AULA(dhcp-config)# end
```

Solicita de nuevo la configuración DHCP desde PC01 y comprueba que vuelve a recibir la puerta de enlace.
Repite el ping hacia PC02.