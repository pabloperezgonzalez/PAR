---
title: 🧮 UP4.9. Capacidades de filtrado de tráfico del router - CE4.i)
---

### RA4. Administra las funciones básicas de un «router» estableciendo opciones de configuración para su integración en la red.

| Criterio de evaluación | Tipo | Ponderación |
|:-----------|:-----:|:-----:|
| i) Se han descrito las capacidades de filtrado de tráfico del router. | Teórico | 10 % |

### 1. Introducción
Los routers permiten conectar diferentes redes y dirigir los paquetes IP entre ellas. Sin embargo, no todos los paquetes que llegan a un router deben tener permiso para atravesarlo. En una red informática puede ser necesario impedir determinadas comunicaciones por motivos de seguridad, privacidad o administración. Por ejemplo:
- Evitar que los equipos de una red accedan a determinados servidores.
- Impedir que usuarios externos accedan a servicios internos.
- Permitir únicamente conexiones a determinados puertos.
- Bloquear protocolos que no se utilizan.
- Restringir el acceso a los dispositivos de administración de la red.

Para conseguirlo, los routers incorporan capacidades de **filtrado de tráfico**, que permiten controlar qué paquetes pueden atravesar el dispositivo. El filtrado se realiza mediante reglas que analizan determinadas características de los paquetes y deciden si deben permitirse o bloquearse.

#### 1.1. ¿Qué es el filtrado de tráfico?
El filtrado de tráfico consiste en analizar los paquetes que recibe o envía un dispositivo de red para determinar si cumplen unas condiciones previamente establecidas. Estas condiciones pueden tener en cuenta:
- Dirección IP de origen.
- Dirección IP de destino.
- Protocolo utilizado.
- Puerto de origen.
- Puerto de destino.
- Interfaz por la que entra o sale el paquete.

Por ejemplo, podemos configurar un router para que permita las comunicaciones desde la red `192.168.10.0/24` hacia un servidor, pero bloquee las conexiones procedentes de otra red.

#### 1.2. ¿Por qué es necesario filtrar el tráfico?
Una red sin mecanismos de filtrado puede permitir comunicaciones que no deberían estar autorizadas. El filtrado permite aplicar políticas de seguridad y limitar las comunicaciones a las estrictamente necesarias. Sus principales objetivos son:
- Proteger los equipos y servidores.
- Reducir el acceso no autorizado.
- Limitar las comunicaciones entre redes.
- Controlar el acceso a determinados servicios.
- Reducir la exposición de los dispositivos.
- Aplicar las políticas de seguridad de una organización.

#### 1.3. El router como elemento de seguridad
Aunque habitualmente asociamos los routers con el encaminamiento, también pueden incorporar funcionalidades de seguridad. Un router puede realizar simultáneamente las siguientes tareas:
1. Recibir paquetes por sus interfaces.
2. Consultar su tabla de encaminamiento.
3. Aplicar reglas de filtrado.
4. Permitir o bloquear determinados paquetes.
5. Enviar los paquetes autorizados hacia su destino.

Por tanto, el router puede actuar como un punto de control entre diferentes redes.

### 2. Conceptos básicos para entender el filtrado
Para comprender cómo funciona el filtrado de tráfico, primero debemos recordar algunos conceptos relacionados con las comunicaciones IP.

#### 2.1. Dirección IP de origen
Es la dirección IP del dispositivo que envía el paquete. Por ejemplo:

```text
192.168.10.25
```

Si un ordenador de nuestra red envía información a un servidor, esta será la dirección IP de origen del paquete.

#### 2.2. Dirección IP de destino
Es la dirección IP del dispositivo al que va dirigido el paquete. Por ejemplo:

```text
192.168.20.100
```

El router puede utilizar esta información para decidir si permite o bloquea la comunicación.

#### 2.3. Protocolo
Los paquetes IP pueden transportar información de diferentes protocolos. Los más habituales en este contexto son:

| Protocolo | Función |
|---|---|
| TCP | Comunicación orientada a conexión. |
| UDP | Comunicación sin establecimiento previo de conexión. |
| ICMP | Mensajes de control y diagnóstico, como ping. |
| IP | Protocolo que permite el direccionamiento y transporte de paquetes entre redes. |

Un router puede aplicar reglas diferentes dependiendo del protocolo utilizado.

#### 2.4. Puertos TCP y UDP
Los puertos permiten identificar los servicios y aplicaciones que utilizan una comunicación. Algunos puertos conocidos son:

| Puerto | Servicio |
|---:|---|
| 20 y 21 | FTP |
| 22 | SSH |
| 23 | Telnet |
| 25 | SMTP |
| 53 | DNS |
| 67 y 68 | DHCP |
| 80 | HTTP |
| 110 | POP3 |
| 143 | IMAP |
| 443 | HTTPS |

Por ejemplo, si queremos impedir el acceso a un servidor web mediante HTTP, podemos establecer una regla que bloquee el tráfico TCP destinado al puerto 80. Es importante recordar que los puertos pertenecen a los protocolos de transporte TCP y UDP, no a las direcciones IP.

#### 2.5. Ejemplo de información que puede analizar un router
Imaginemos que un ordenador con dirección `192.168.10.25` intenta acceder a un servidor web con dirección `192.168.20.100`. La comunicación podría presentar estos datos:

| Característica | Valor |
|---|---|
| IP de origen | 192.168.10.25 |
| IP de destino | 192.168.20.100 |
| Protocolo | TCP |
| Puerto de destino | 80 |

El router puede utilizar esta información para decidir si permite que el paquete continúe su recorrido.

### 3. Listas de control de acceso (ACL)
Una de las principales herramientas de filtrado de tráfico de los routers Cisco son las **listas de control de acceso**, conocidas como ACL (*Access Control Lists*). Una ACL es un conjunto ordenado de reglas que permiten o deniegan determinados paquetes según unas condiciones. Estas reglas se aplican a las interfaces del router para controlar el tráfico que entra o sale por ellas.

#### 3.1. ¿Para qué sirven las ACL?
Las ACL permiten establecer políticas de filtrado como:
- Permitir que una red acceda a otra.
- Bloquear la comunicación desde una dirección IP concreta.
- Impedir el acceso a determinados servidores.
- Permitir únicamente determinados protocolos.
- Bloquear el acceso a determinados puertos.
- Restringir las conexiones de administración.

Por ejemplo, podríamos permitir que los equipos de la red `192.168.10.0/24` accedan a un servidor web, pero impedir que accedan a un servidor FTP.

#### 3.2. Funcionamiento de las ACL
Cuando un paquete llega a una interfaz del router, este puede comprobar si existe una ACL aplicada a dicha interfaz y en qué sentido debe analizarse. Si existe una ACL, el router examina sus reglas de forma ordenada. La primera regla que coincide con el paquete determina la acción que se realizará. Las acciones principales son:
- **Permit:** permite que el paquete continúe.
- **Deny:** bloquea el paquete.

#### 3.3. Orden de evaluación
Las reglas de una ACL se evalúan desde la primera hasta la última. Cuando una regla coincide con el paquete, se aplica su acción y no se siguen comprobando las siguientes reglas de esa lista. Por ello, el orden de las reglas es muy importante. Ejemplo conceptual:

```text
1. Permitir tráfico desde 192.168.10.10
2. Denegar tráfico desde 192.168.10.0/24
```

Un paquete procedente de `192.168.10.10` será permitido porque coincide con la primera regla. Los paquetes procedentes de otras direcciones de esa red serán bloqueados por la segunda.

#### 3.4. Denegación implícita
Las ACL de Cisco incorporan al final una regla implícita de denegación total. Esta regla no suele aparecer escrita en la configuración, pero se aplica automáticamente. Por tanto, si un paquete no coincide con ninguna regla de permiso, será bloqueado. Por ejemplo:

```text
access-list 10 permit 192.168.10.0 0.0.0.255
```

Esta ACL permite el tráfico de origen de la red `192.168.10.0/24`. El resto de direcciones quedan bloqueadas por la denegación implícita.
> **Importante:** hay que tener especial cuidado al aplicar ACL. Una lista mal diseñada puede bloquear comunicaciones legítimas, incluida la administración del propio router.

### 4. Tipos de ACL en routers Cisco
Cisco IOS dispone de diferentes tipos de listas de control de acceso. Las más importantes para este nivel son las ACL estándar y las ACL extendidas.

#### 4.1. ACL estándar
Las ACL estándar filtran los paquetes teniendo en cuenta principalmente la dirección IP de origen. Permiten o bloquean el tráfico según el dispositivo o la red desde la que procede. No permiten distinguir directamente entre diferentes servicios o puertos de destino. Ejemplo:

```text
access-list 10 permit 192.168.10.0 0.0.0.255
```

Esta regla permite el tráfico procedente de la red `192.168.10.0/24`.

#### 4.2. ACL extendidas
Las ACL extendidas permiten realizar un filtrado más específico. Pueden tener en cuenta:
- Dirección IP de origen.
- Dirección IP de destino.
- Protocolo.
- Puerto de origen.
- Puerto de destino.

Por ejemplo, podemos permitir el tráfico HTTP desde una red concreta hacia un servidor determinado y bloquear otros servicios. Ejemplo:

```text
access-list 100 permit tcp 192.168.10.0 0.0.0.255 host 192.168.20.100 eq 80
```

Esta regla permite el tráfico TCP desde la red `192.168.10.0/24` hacia el servidor `192.168.20.100` con destino al puerto 80.

#### 4.3. Diferencias entre ACL estándar y extendidas

| Característica | ACL estándar | ACL extendida |
|---|---|---|
| IP de origen | Sí | Sí |
| IP de destino | No | Sí |
| Protocolo | No | Sí |
| Puerto de origen | No | Sí |
| Puerto de destino | No | Sí |
| Nivel de detalle | Básico | Avanzado |

#### 4.4. Rangos de numeración tradicionales
En Cisco IOS tradicional se utilizan determinados rangos numéricos para identificar ACL.

| Tipo de ACL | Rangos habituales |
|---|---|
| Estándar | 1-99 y 1300-1999 |
| Extendida | 100-199 y 2000-2699 |

También existen ACL con nombre, que permiten identificar las listas mediante texto en lugar de números.

#### 4.5. ACL con nombre
Una ACL con nombre facilita la administración de las reglas. Por ejemplo:

```text
ip access-list standard BLOQUEO-RED
```

El nombre `BLOQUEO-RED` identifica la lista. Dentro de ella podemos añadir reglas como:

```text
permit 192.168.10.0 0.0.0.255
```

Las ACL con nombre pueden ser estándar o extendidas.

### 5. Ubicación y sentido de aplicación de las ACL
Una ACL no realiza ningún filtrado por el simple hecho de estar creada. Para que funcione, debemos aplicarla a una interfaz del router. Además, debemos indicar en qué sentido se analizarán los paquetes.

#### 5.1. Aplicación de una ACL en una interfaz
En Cisco IOS utilizamos el comando:

```text
ip access-group NUMERO in
```

o:

```text
ip access-group NUMERO out
```

El número identifica la ACL que queremos aplicar.

#### 5.2. Sentido de entrada (in)
Cuando aplicamos una ACL con `in`, el router analiza los paquetes cuando entran por esa interfaz. Por ejemplo:

```text
R1(config-if)# ip access-group 10 in
```

El router comprobará los paquetes que recibe por la interfaz donde se ha configurado la ACL.

#### 5.3. Sentido de salida (out)
Cuando aplicamos una ACL con `out`, el router analiza los paquetes que van a salir por esa interfaz. Por ejemplo:

```text
R1(config-if)# ip access-group 10 out
```

El filtrado se realiza antes de que los paquetes salgan por esa interfaz.

#### 5.4. ¿Dónde debemos colocar una ACL?
La ubicación depende del tipo de ACL y del objetivo del filtrado. Como regla general:
- Las ACL estándar suelen situarse cerca del destino, porque solo permiten filtrar por origen y así evitamos bloquear innecesariamente el acceso a otros destinos.
- Las ACL extendidas suelen situarse cerca del origen, porque permiten identificar con precisión el tráfico que queremos bloquear o permitir.

No obstante, estas son recomendaciones generales. La ubicación definitiva debe tener en cuenta la topología, las rutas y el efecto sobre el resto de las comunicaciones.

#### 5.5. Ejemplo de aplicación
Imaginemos que queremos filtrar el tráfico que entra desde la red `192.168.10.0/24` a través de la interfaz `G0/0`. Podemos aplicar una ACL de esta manera:

```text
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# ip access-group 10 in
```

A partir de ese momento, el router analizará los paquetes recibidos por esa interfaz según las reglas de la ACL 10.

#### 5.6. Retirar una ACL de una interfaz
Si queremos dejar de aplicar una ACL a una interfaz, utilizamos el mismo comando precedido de `no`. Por ejemplo:

```text
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# no ip access-group 10 in
```

Esto elimina la aplicación de la lista en esa interfaz y dirección, pero no elimina la ACL de la configuración del router.

### 6. Filtrado según protocolos y puertos
Una de las principales ventajas de las ACL extendidas es que permiten controlar qué protocolos y servicios pueden utilizar los dispositivos. Esto permite aplicar políticas de seguridad mucho más precisas que las ACL estándar.

#### 6.1. Filtrar tráfico TCP
TCP se utiliza en servicios como HTTP, HTTPS, SSH, FTP y correo electrónico. Podemos permitir o bloquear comunicaciones TCP según las direcciones IP y los puertos. Por ejemplo:

```text
access-list 100 permit tcp 192.168.10.0 0.0.0.255 host 192.168.20.100 eq 80
```

Esta regla permite conexiones TCP hacia el puerto 80 del servidor `192.168.20.100`.

#### 6.2. Filtrar tráfico UDP
UDP se utiliza en servicios como DNS y DHCP. Por ejemplo, podemos permitir tráfico DNS hacia un servidor concreto:

```text
access-list 100 permit udp 192.168.10.0 0.0.0.255 host 192.168.20.100 eq 53
```

Esta regla permite tráfico UDP desde la red `192.168.10.0/24` hacia el puerto 53 del servidor. Si necesitamos permitir también consultas DNS mediante TCP, tendremos que añadir una regla específica para TCP.

#### 6.3. Filtrar tráfico ICMP
ICMP se utiliza para mensajes de control y diagnóstico. Uno de sus usos más conocidos es el comando `ping`. Podemos permitir el tráfico ICMP desde una red:

```text
access-list 100 permit icmp 192.168.10.0 0.0.0.255 any
```

También podemos bloquearlo:

```text
access-list 100 deny icmp any any
```

La segunda regla bloquea el tráfico ICMP que coincida con ella, independientemente del origen y destino.

#### 6.4. Palabras clave habituales
En las ACL extendidas podemos utilizar diferentes palabras clave:

| Palabra clave | Significado |
|---|---|
| `host` | Identifica una dirección IP concreta. |
| `any` | Representa cualquier dirección IP. |
| `eq` | Igual a un puerto determinado. |
| `gt` | Mayor que un puerto determinado. |
| `lt` | Menor que un puerto determinado. |
| `range` | Define un intervalo de puertos. |

Ejemplo:

```text
access-list 100 permit tcp any host 192.168.20.100 eq 443
```

Permite tráfico TCP hacia el puerto 443 del servidor.

#### 6.5. Ejemplo de filtrado de servicios
Imaginemos que queremos que los equipos de la red `192.168.10.0/24` puedan acceder a un servidor de la red `192.168.20.0/24` únicamente mediante HTTPS. Podríamos crear las siguientes reglas:

```text
access-list 110 permit tcp 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255 eq 443
access-list 110 deny ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255
access-list 110 permit ip any any
```

La primera regla permite HTTPS hacia la red de destino.
La segunda bloquea el resto del tráfico IP desde la red de origen hacia la red de destino.
La tercera permite el resto de comunicaciones IP que no hayan coincidido con las reglas anteriores.

### 7. Otras capacidades de filtrado y seguridad del router
Además de las ACL, los routers pueden incorporar otras funcionalidades que permiten controlar y proteger el tráfico de red. Las capacidades concretas dependen del modelo de router, la versión del sistema operativo y las licencias disponibles.

#### 7.1. Filtrado mediante ACL
Es el mecanismo que estudiaremos principalmente en este RA. Permite establecer reglas basadas en direcciones IP, protocolos y puertos. Se utiliza para controlar el tráfico que entra o sale por las interfaces del router.

#### 7.2. Filtrado de direcciones IP
El router puede bloquear comunicaciones procedentes de determinadas direcciones IP o destinadas a ellas. Por ejemplo, podemos impedir que un equipo concreto acceda a una red de servidores. Este filtrado permite aplicar restricciones a dispositivos individuales o a redes completas.

#### 7.3. Filtrado de protocolos
Podemos permitir o bloquear determinados protocolos. Por ejemplo:
- Permitir TCP.
- Permitir UDP.
- Bloquear ICMP.
- Permitir únicamente determinados tipos de tráfico IP.

Esto facilita controlar los servicios que pueden utilizar los dispositivos.

#### 7.4. Filtrado de puertos
Mediante ACL extendidas podemos controlar los puertos TCP y UDP. Por ejemplo:
- Permitir HTTPS mediante TCP 443.
- Bloquear HTTP mediante TCP 80.
- Permitir DNS mediante UDP 53.
- Restringir el acceso a SSH mediante TCP 22.

De esta manera podemos limitar los servicios disponibles entre redes.

#### 7.5. NAT y filtrado de tráfico
NAT (*Network Address Translation*) permite modificar las direcciones IP de los paquetes cuando atraviesan el router. Se utiliza habitualmente para permitir que varios equipos de una red privada compartan una dirección IP pública. NAT no debe confundirse con un cortafuegos ni con una ACL. Aunque puede ocultar las direcciones privadas de una red interna frente a redes externas, no sustituye a las reglas de filtrado de tráfico.

#### 7.6. Filtrado con estado (Stateful Firewall)
Algunos routers y dispositivos de seguridad incorporan cortafuegos con estado. Estos mecanismos mantienen información sobre las conexiones activas y pueden distinguir entre:
- Una conexión iniciada desde el interior de la red.
- Una respuesta perteneciente a esa conexión.
- Una conexión nueva iniciada desde el exterior.

Esto permite aplicar políticas de seguridad más avanzadas que las ACL tradicionales sin estado. Por ejemplo, un cortafuegos con estado puede permitir las respuestas de una conexión HTTPS iniciada desde la LAN y bloquear conexiones nuevas no autorizadas desde Internet.

#### 7.7. Protección frente a ataques
Dependiendo del dispositivo, también pueden existir funcionalidades para:
- Limitar determinados tipos de tráfico.
- Proteger frente a intentos de conexión no autorizados.
- Detectar tráfico sospechoso.
- Limitar el número de conexiones.
- Aplicar políticas de seguridad entre redes.

Estas funcionalidades suelen formar parte de soluciones de seguridad más avanzadas.

#### 7.8. Resumen de capacidades

| Capacidad | Función principal |
|---|---|
| ACL estándar | Filtrar según la IP de origen. |
| ACL extendida | Filtrar según origen, destino, protocolo y puertos. |
| NAT | Traducir direcciones IP. |
| Firewall con estado | Controlar conexiones y sus respuestas. |
| Filtrado de protocolos | Permitir o bloquear determinados protocolos. |
| Filtrado de puertos | Controlar el acceso a servicios concretos. |

### 8. Limitaciones y consideraciones de seguridad del filtrado
El filtrado de tráfico es una herramienta fundamental para proteger una red, pero debemos conocer sus limitaciones y utilizarlo correctamente.

#### 8.1. Una ACL no sustituye a un cortafuegos avanzado
Las ACL tradicionales realizan un filtrado basado en las características de los paquetes. No mantienen, por sí solas, el seguimiento completo del estado de las conexiones como hace un cortafuegos con estado. Por tanto, no debemos considerar que una ACL proporciona todas las funcionalidades de seguridad de un firewall avanzado.

#### 8.2. El orden de las reglas es fundamental
Las ACL se evalúan de forma secuencial. Una regla demasiado general situada al principio puede impedir que se apliquen reglas más específicas. Ejemplo incorrecto:

```text
access-list 100 deny ip any any
access-list 100 permit tcp 192.168.10.0 0.0.0.255 host 192.168.20.100 eq 443
```

La primera regla bloquea todo el tráfico IP, por lo que la segunda nunca llegará a aplicarse.

#### 8.3. La denegación implícita puede provocar bloqueos
Si una ACL no contiene reglas que permitan el tráfico necesario, se bloquearán los paquetes que no coincidan con ninguna regla. Por ello, antes de aplicar una ACL debemos comprobar qué comunicaciones deben seguir funcionando.

#### 8.4. Una ACL mal ubicada puede afectar a otras redes
Una lista aplicada en una interfaz puede afectar a múltiples comunicaciones. Por ejemplo, si bloqueamos todo el tráfico procedente de una red, podríamos impedir el acceso a servidores, servicios DNS o incluso la administración de los dispositivos. Debemos analizar la topología antes de aplicar las reglas.

#### 8.5. El filtrado no cifra la información
Permitir una comunicación no significa que los datos estén protegidos. Por ejemplo, permitir Telnet mediante una ACL no cifra las credenciales transmitidas. Para administrar routers es preferible utilizar SSH en lugar de Telnet.

#### 8.6. El filtrado no elimina la necesidad de otras medidas de seguridad
Para proteger correctamente una red debemos combinar diferentes mecanismos:
- Contraseñas seguras.
- Administración mediante SSH.
- Actualizaciones del sistema operativo.
- Segmentación de redes.
- Copias de seguridad de la configuración.
- ACL correctamente diseñadas.
- Cortafuegos cuando sean necesarios.
- Monitorización y revisión de registros.

#### 8.7. Relación con los criterios anteriores del RA4
El filtrado debe integrarse con el resto de las funciones que hemos estudiado:

| Criterio | Relación con el filtrado |
|---|---|
| CE b) Acceso al router | Permite administrar las reglas de filtrado. |
| CE d) Configuración básica | Necesaria para preparar las interfaces y la administración. |
| CE e) Archivos de configuración | Permite guardar y recuperar las ACL. |
| CE f) Rutas estáticas | Determina por dónde circulan los paquetes. |
| CE g) Diagnóstico | Permite comprobar la conectividad y localizar bloqueos. |
| CE h) DHCP | Proporciona direcciones IP a los equipos que posteriormente serán filtrados. |
| CE j) ACL | Permite implementar las reglas de filtrado estudiadas en este criterio. |

En el siguiente criterio configuraremos ACL en los routers de nuestra topología para aplicar restricciones reales entre las dos redes.

### 9. Interpretación de políticas de filtrado: ejemplos prácticos
Antes de configurar ACL, debemos ser capaces de interpretar una política de seguridad y determinar qué comunicaciones deben permitirse y cuáles deben bloquearse. A continuación, se presentan varios ejemplos.

#### 9.1. Permitir el acceso de una red a otra
Una organización tiene dos redes:
- Red de administración: `192.168.10.0/24`.
- Red de servidores: `192.168.20.0/24`.

La política establece que los equipos de administración pueden acceder a los servidores. Una posible regla sería:

```text
access-list 100 permit ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255
```

Esta regla permite el tráfico IP desde la red de administración hacia la red de servidores.

#### 9.2. Bloquear el acceso a un servidor concreto
Queremos impedir que un equipo con dirección `192.168.10.50` acceda al servidor `192.168.20.100`. La regla conceptual sería:

```text
access-list 100 deny ip host 192.168.10.50 host 192.168.20.100
```

Esta regla bloquea el tráfico IP entre ambos dispositivos.

#### 9.3. Permitir únicamente HTTPS
Queremos que los equipos de la red `192.168.10.0/24` accedan al servidor web `192.168.20.100` únicamente mediante HTTPS. La regla sería:

```text
access-list 100 permit tcp 192.168.10.0 0.0.0.255 host 192.168.20.100 eq 443
```

Esta regla permite las comunicaciones TCP dirigidas al puerto 443 del servidor. Para impedir otros accesos a ese servidor, debemos añadir reglas de denegación específicas antes de permitir el resto del tráfico.

#### 9.4. Bloquear el tráfico ICMP
Queremos impedir que los equipos de una red realicen pruebas de conectividad mediante ping hacia otra red. Una regla posible es:

```text
access-list 100 deny icmp 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255
```

Esta regla bloquea el tráfico ICMP entre ambas redes. Debemos tener en cuenta que ICMP también se utiliza para otras funciones de diagnóstico y control, por lo que bloquearlo completamente puede dificultar la resolución de problemas.

#### 9.5. Permitir SSH y bloquear Telnet
Queremos permitir la administración de un servidor mediante SSH y bloquear Telnet. Las reglas conceptuales serían:

```text
access-list 100 permit tcp 192.168.10.0 0.0.0.255 host 192.168.20.100 eq 22
access-list 100 deny tcp 192.168.10.0 0.0.0.255 host 192.168.20.100 eq 23
```

La primera permite SSH y la segunda bloquea Telnet. Si se pretende permitir únicamente esos servicios, también será necesario bloquear el resto del tráfico hacia el servidor.

#### 9.6. Interpretar una política de seguridad
Imaginemos la siguiente política:

| Origen | Destino | Servicio | Acción |
|---|---|---|---|
| 192.168.10.0/24 | 192.168.20.100 | HTTPS | Permitir |
| 192.168.10.0/24 | 192.168.20.100 | HTTP | Bloquear |
| 192.168.10.0/24 | 192.168.20.100 | SSH | Permitir |
| 192.168.20.0/24 | 192.168.10.0/24 | Cualquier servicio | Bloquear |

Antes de configurar las ACL debemos transformar esta tabla en reglas ordenadas. También debemos determinar en qué interfaz y sentido se aplicará cada lista.

### 10. Caso práctico: diseño de una política de filtrado para una red empresarial
Una pequeña empresa dispone de dos redes locales conectadas mediante dos routers. La primera red corresponde al departamento de administración y la segunda contiene los equipos de otros trabajadores y algunos servicios internos. La infraestructura es la misma que hemos utilizado en los criterios anteriores del RA4.

```text
         RED ADMINISTRACIÓN
          192.168.10.0/24

       PC01-NombreApellido
                 |
               SW-01
                 |
              R1-AULA
             192.168.10.1
                 |
                 | 10.0.0.0/30
                 |
              R2-AULA
             192.168.20.1
                 |
               SW-02
                 |
       PC02-NombreApellido

          RED TRABAJADORES
          192.168.20.0/24
```

El direccionamiento es:

| Dispositivo | Dirección IP |
|---|---|
| R1-AULA G0/0 | 192.168.10.1/24 |
| R1-AULA G0/1 | 10.0.0.1/30 |
| R2-AULA G0/0 | 192.168.20.1/24 |
| R2-AULA G0/1 | 10.0.0.2/30 |
| PC01 | DHCP |
| PC02 | 192.168.20.10/24 |

R1-AULA actúa como servidor DHCP de la red de administración, tal como hemos configurado en el criterio CE h.

#### Política de seguridad
La empresa quiere establecer las siguientes restricciones:
1. Los equipos de administración deben poder comunicarse con la red de trabajadores.
2. Los trabajadores no deben poder iniciar comunicaciones hacia la red de administración.
3. Los trabajadores deben poder acceder a los servicios autorizados de administración.
4. No se debe bloquear innecesariamente la conectividad entre los routers.
5. La configuración debe permitir seguir administrando los dispositivos de red.

En este caso práctico todavía no vamos a implementar las ACL. Nuestro objetivo es aprender a interpretar la política de seguridad y determinar cómo se podría aplicar.

#### Identificar las comunicaciones
Completa mentalmente la siguiente tabla indicando si las comunicaciones deben permitirse o bloquearse:

| Origen | Destino | Acción |
|---|---|---|
| PC01 | PC02 | Permitir |
| PC02 | PC01 | Bloquear |
| PC01 | R2-AULA | Permitir |
| PC02 | R1-AULA | Bloquear |
| PC01 | R1-AULA | Permitir |

Razona por qué cada comunicación debe tener esa acción según la política establecida.

#### Seleccionar el tipo de ACL
Indica qué tipo de ACL sería más apropiado para cada situación:
- Bloquear todo el tráfico procedente de una dirección IP concreta.
- Permitir únicamente conexiones HTTPS hacia un servidor.
- Bloquear el tráfico ICMP entre dos redes.
- Permitir únicamente tráfico procedente de una red determinada.

Recuerda que las ACL estándar filtran principalmente por dirección IP de origen, mientras que las extendidas permiten utilizar también el destino, el protocolo y los puertos.

#### Determinar la ubicación de las ACL
Analiza dónde sería más adecuado aplicar las ACL:
- En la interfaz de R1-AULA conectada a la red de administración.
- En la interfaz de R1-AULA conectada a R2-AULA.
- En la interfaz de R2-AULA conectada a la red de trabajadores.
- En la interfaz de R2-AULA conectada a R1-AULA.

Para cada opción, indica si el filtrado se realizaría en sentido de entrada (`in`) o de salida (`out`). Ten en cuenta que una ACL aplicada a una interfaz puede afectar a más comunicaciones de las que inicialmente pretendemos controlar.

#### Interpretar una ACL
Analiza las siguientes instrucciones:

```text
access-list 110 permit tcp 192.168.10.0 0.0.0.255 host 192.168.20.10 eq 443
access-list 110 deny ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255
access-list 110 permit ip any any
```

Responde:
1. ¿Qué tipo de ACL es?
2. ¿Qué tráfico permite la primera regla?
3. ¿Qué tráfico bloquea la segunda regla?
4. ¿Qué función tiene la tercera regla?
5. ¿Por qué es importante el orden de estas instrucciones?

#### Analizar posibles errores
Imagina que se aplica una ACL que bloquea todo el tráfico IP entre las dos redes. Sin embargo, después de aplicarla, los usuarios indican que han perdido el acceso a los servicios internos. Identifica:
- Qué puede haber ocurrido.
- Qué comandos utilizarías para comprobar la conectividad.
- Qué información revisarías en la configuración del router.
- Cómo comprobarías si la ACL está aplicada en la interfaz correcta.
- Por qué es importante guardar una copia de la configuración antes de realizar cambios.