---
title: 🧮 UP4.10. Gestión de listas de control de acceso (ACL) - CE4.j)
---

### RA4. Administra las funciones básicas de un «router» estableciendo opciones de configuración para su integración en la red.

| Criterio de evaluación | Tipo | Ponderación |
|:-----------|:-----:|:-----:|
| j) Se han utilizado comandos para gestionar listas de control de acceso. | Práctico | 10 % |

### 1. Introducción
En el criterio anterior hemos estudiado las capacidades de filtrado de tráfico de los routers y hemos conocido las listas de control de acceso, también denominadas ACL (*Access Control Lists*). En este criterio aprenderemos a configurar y administrar estas listas mediante comandos de Cisco IOS. Las ACL permiten controlar qué paquetes pueden atravesar un router y cuáles deben bloquearse. Para ello, establecemos una serie de reglas que analizan características de los paquetes, como las direcciones IP de origen y destino, el protocolo utilizado o los puertos TCP y UDP.

#### 1.1. ¿Qué es una ACL?
Una ACL es una lista ordenada de instrucciones que indican al router qué tráfico debe permitir y qué tráfico debe denegar. Las acciones principales son:
- `permit`: permite el tráfico que coincide con la regla.
- `deny`: bloquea el tráfico que coincide con la regla.

Las ACL se crean en la configuración del router y posteriormente se aplican a una interfaz para controlar los paquetes que entran o salen por ella.

#### 1.2. Tipos de ACL
En Cisco IOS trabajaremos principalmente con dos tipos:

| Tipo | Características |
|---|---|
| ACL estándar | Filtra principalmente según la dirección IP de origen. |
| ACL extendida | Permite filtrar según origen, destino, protocolo y puertos. |

#### 1.3. Funcionamiento general
El funcionamiento básico de una ACL sigue estos pasos:
1. El router recibe o va a enviar un paquete.
2. Comprueba si existe una ACL aplicada a la interfaz correspondiente.
3. Examina las reglas de la lista en orden.
4. Aplica la primera regla que coincide con el paquete.
5. Si ninguna regla coincide, se aplica la denegación implícita.

Es importante recordar que crear una ACL no significa que el filtrado esté activo. Para que funcione, debemos aplicarla a una interfaz y especificar el sentido de aplicación.

### 2. Conceptos necesarios para configurar ACL
Antes de comenzar a utilizar comandos, debemos comprender algunos conceptos relacionados con las direcciones IP y la sintaxis de las ACL.

#### 2.1. Direcciones IP de origen y destino
Las ACL permiten identificar los dispositivos que participan en una comunicación. Por ejemplo:

```text
192.168.10.10
```

Puede representar la dirección IP de origen de un ordenador.

```text
192.168.20.100
```

Puede representar la dirección IP de destino de un servidor. En una ACL extendida podemos indicar ambas direcciones.

#### 2.2. Comodines o wildcard masks
En Cisco IOS, las ACL utilizan máscaras wildcard para identificar rangos de direcciones IP. Una wildcard mask funciona de forma inversa a una máscara de subred:
- El valor `0` indica que el bit correspondiente debe coincidir exactamente.
- El valor `1` indica que el bit correspondiente puede tener cualquier valor.

Algunos ejemplos habituales:

| Red o dirección | Máscara wildcard |
|---|---|
| Una dirección concreta | `0.0.0.0` |
| Red `/24` | `0.0.0.255` |
| Red `/16` | `0.0.255.255` |
| Cualquier dirección IP | `255.255.255.255` |

Por ejemplo, para identificar la red `192.168.10.0/24` utilizamos:

```text
192.168.10.0 0.0.0.255
```

#### 2.3. Palabras clave `host` y `any`
Cisco IOS incorpora palabras clave que simplifican la escritura de ACL.

**host**: Permite identificar una dirección IP concreta.

```text
host 192.168.10.10
```

Equivale a indicar:

```text
192.168.10.10 0.0.0.0
```

**any**: Representa cualquier dirección IP.

```text
any
```

Equivale a:

```text
0.0.0.0 255.255.255.255
```

#### 2.4. Protocolos y puertos
Las ACL extendidas permiten identificar el protocolo y los puertos utilizados. Algunos ejemplos:

| Elemento | Significado |
|---|---|
| `ip` | Cualquier tráfico IP. |
| `tcp` | Tráfico TCP. |
| `udp` | Tráfico UDP. |
| `icmp` | Mensajes ICMP. |
| `eq 80` | Puerto 80. |
| `eq 443` | Puerto 443. |
| `eq 22` | Puerto 22. |

Por ejemplo:

```text
permit tcp any host 192.168.20.100 eq 443
```

Permite tráfico TCP dirigido al puerto 443 del servidor `192.168.20.100`.

#### 2.5. Sentido de aplicación
Las ACL se pueden aplicar en dos sentidos:
- `in`: analiza los paquetes cuando entran por una interfaz del router.
- `out`: analiza los paquetes cuando salen por una interfaz del router.

Por ejemplo:

```text
ip access-group 10 in
```

Aplica la ACL 10 en sentido de entrada.

```text
ip access-group 10 out
```

Aplica la ACL 10 en sentido de salida.

### 3. Configuración de ACL estándar
Las ACL estándar permiten filtrar el tráfico teniendo en cuenta principalmente la dirección IP de origen. Son útiles cuando queremos permitir o bloquear las comunicaciones procedentes de determinados equipos o redes.

#### 3.1. Numeración de las ACL estándar
En Cisco IOS tradicional podemos identificar las ACL estándar mediante estos rangos:
- Del 1 al 99.
- Del 1300 al 1999.

En nuestros ejemplos utilizaremos números comprendidos entre el 1 y el 99.

#### 3.2. Crear una ACL estándar numerada
La sintaxis básica es:

```text
access-list NUMERO permit|deny DIRECCION_IP WILDCARD
```

Por ejemplo:

```text
R1(config)# access-list 10 permit 192.168.10.0 0.0.0.255
```

Esta instrucción permite el tráfico cuyo origen pertenece a la red `192.168.10.0/24`.

#### 3.3. Bloquear una dirección IP concreta
Si queremos bloquear el tráfico procedente de un equipo concreto:

```text
R1(config)# access-list 10 deny host 192.168.10.50
```

Esta regla bloquea los paquetes cuyo origen es `192.168.10.50`. 

Si queremos permitir el resto de direcciones, podemos añadir:

```text
R1(config)# access-list 10 permit any
```

La lista completa sería:

```text
access-list 10 deny host 192.168.10.50
access-list 10 permit any
```

De esta manera, se bloquea el equipo indicado y se permite el resto del tráfico que coincida con la ACL.

#### 3.4. Crear una ACL estándar con nombre
También podemos identificar una ACL mediante un nombre. Por ejemplo:

```text
R1(config)# ip access-list standard BLOQUEO-PC
R1(config-std-nacl)# deny host 192.168.10.50
R1(config-std-nacl)# permit any
R1(config-std-nacl)# exit
```

El nombre `BLOQUEO-PC` identifica la lista. Las ACL con nombre facilitan la lectura y administración de la configuración.

#### 3.5. Aplicar una ACL estándar a una interfaz
Una vez creada, debemos aplicarla a una interfaz. Por ejemplo:

```text
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# ip access-group 10 in
```

A partir de ese momento, el router analizará los paquetes que entren por esa interfaz utilizando la ACL 10.

#### 3.6. Ejemplo completo
Imaginemos que queremos bloquear el acceso de un equipo concreto, `192.168.10.50`, pero permitir el resto de direcciones. Configuramos:

```text
R1(config)# access-list 10 deny host 192.168.10.50
R1(config)# access-list 10 permit any

R1(config)# interface gigabitEthernet 0/0
R1(config-if)# ip access-group 10 in
R1(config-if)# end
```

El router bloqueará los paquetes procedentes de ese equipo y permitirá los demás que coincidan con las reglas.

> **Importante:** las ACL estándar no permiten identificar directamente la dirección IP de destino ni los puertos. Para realizar un filtrado más específico utilizaremos ACL extendidas.

### 4. Configuración de ACL extendidas
Las ACL extendidas permiten establecer condiciones más precisas que las estándar. Además de la dirección IP de origen, pueden analizar:
- Dirección IP de destino.
- Protocolo utilizado.
- Puerto de origen.
- Puerto de destino.

Esto permite controlar el acceso a servicios concretos.

#### 4.1. Numeración de las ACL extendidas
En Cisco IOS tradicional, las ACL extendidas numeradas utilizan estos rangos:
- Del 100 al 199.
- Del 2000 al 2699.

En los ejemplos utilizaremos números comprendidos entre el 100 y el 199.

#### 4.2. Sintaxis básica
La estructura general de una ACL extendida es:

```text
access-list NUMERO permit|deny PROTOCOLO ORIGEN DESTINO
```

Cuando utilizamos TCP o UDP, podemos añadir condiciones relacionadas con los puertos. Por ejemplo:

```text
access-list 100 permit tcp 192.168.10.0 0.0.0.255 host 192.168.20.100 eq 443
```

Esta regla permite tráfico TCP desde la red `192.168.10.0/24` hacia el servidor `192.168.20.100` destinado al puerto 443.

#### 4.3. Permitir tráfico entre dos redes
Para permitir todo el tráfico IP desde `192.168.10.0/24` hacia `192.168.20.0/24`:

```text
R1(config)# access-list 100 permit ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255
```

Esta regla permite los paquetes IP que cumplan las condiciones de origen y destino.

#### 4.4. Bloquear el tráfico entre dos redes
Para bloquear todo el tráfico IP entre esas redes:

```text
R1(config)# access-list 100 deny ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255
```

Esta instrucción bloquea los paquetes que procedan de la primera red y tengan como destino la segunda.

#### 4.5. Permitir un servicio concreto
Imaginemos que queremos permitir únicamente conexiones HTTPS hacia un servidor. Utilizamos:

```text
R1(config)# access-list 100 permit tcp 192.168.10.0 0.0.0.255 host 192.168.20.100 eq 443
```

Esta regla permite conexiones TCP desde la red de administración hacia el puerto 443 del servidor.

#### 4.6. Bloquear un servicio concreto
Para bloquear HTTP hacia ese mismo servidor:

```text
R1(config)# access-list 100 deny tcp 192.168.10.0 0.0.0.255 host 192.168.20.100 eq 80
```

Esta regla bloquea las conexiones TCP destinadas al puerto 80.

#### 4.7. ACL extendida con nombre
También podemos crear ACL extendidas identificadas mediante nombres:

```text
R1(config)# ip access-list extended FILTRADO-WEB
R1(config-ext-nacl)# permit tcp 192.168.10.0 0.0.0.255 host 192.168.20.100 eq 443
R1(config-ext-nacl)# deny tcp 192.168.10.0 0.0.0.255 host 192.168.20.100 eq 80
R1(config-ext-nacl)# permit ip any any
R1(config-ext-nacl)# exit
```

Esta lista permite HTTPS hacia el servidor, bloquea HTTP y permite el resto del tráfico IP. La última regla es importante para evitar que el resto de comunicaciones queden bloqueadas por la denegación implícita.

### 5. Aplicación de ACL a las interfaces del router
Una ACL creada no filtra tráfico hasta que se aplica a una interfaz. En este apartado aprenderemos a asociar una lista a una interfaz y a decidir el sentido en el que debe actuar.

#### 5.1. Aplicar una ACL en sentido de entrada
Utilizamos:

```text
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# ip access-group 100 in
```

El router examina los paquetes cuando entran por `G0/0`. Por ejemplo, si `G0/0` está conectada a la red `192.168.10.0/24`, podemos controlar el tráfico que llega desde esa red.

#### 5.2. Aplicar una ACL en sentido de salida
Utilizamos:

```text
R1(config)# interface gigabitEthernet 0/1
R1(config-if)# ip access-group 100 out
```

En este caso, el router examina los paquetes antes de enviarlos por `G0/1`.

#### 5.3. Diferencia entre `in` y `out`

| Sentido | Momento de aplicación |
|---|---|
| `in` | Cuando el paquete entra por la interfaz. |
| `out` | Cuando el paquete sale por la interfaz. |

Debemos analizar la topología para determinar qué interfaz y sentido permiten controlar el tráfico deseado.

#### 5.4. Retirar una ACL de una interfaz
Si queremos dejar de aplicar una ACL, utilizamos el mismo comando precedido de `no`. Por ejemplo:

```text
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# no ip access-group 100 in
```

Esto elimina la aplicación de la ACL 100 en sentido de entrada por esa interfaz. La ACL continúa existiendo en la configuración del router.

#### 5.5. Aplicar una ACL con nombre
También podemos aplicar una ACL identificada mediante un nombre:

```text
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# ip access-group FILTRADO-WEB in
```

El funcionamiento es el mismo que con una ACL numerada.

#### 5.6. Ubicación recomendada
Como norma general:
- Las ACL estándar suelen situarse cerca del destino, porque únicamente analizan la dirección IP de origen.
- Las ACL extendidas suelen situarse cerca del origen, porque permiten especificar con precisión el tráfico que queremos controlar.

No obstante, la ubicación debe decidirse teniendo en cuenta la topología, las rutas, el sentido del tráfico y el efecto sobre las demás comunicaciones.

#### 5.7. Una ACL puede afectar a más tráfico del esperado
Imaginemos que aplicamos una ACL en una interfaz que conecta dos routers. Si bloqueamos todo el tráfico IP sin tener en cuenta su origen y destino, podríamos impedir comunicaciones que necesitan otros dispositivos. Por ello, antes de aplicar una ACL debemos comprobar qué paquetes atraviesan esa interfaz.

### 6. Gestión, modificación y eliminación de ACL
Además de crear y aplicar listas, debemos saber consultar su configuración, modificar sus reglas y eliminarlas cuando sea necesario.

#### 6.1. Consultar las ACL configuradas
Para mostrar las listas de control de acceso:

```text
R1# show access-lists
```

Este comando permite consultar las ACL configuradas, tanto numeradas como con nombre. Podemos encontrar información como:
- Número o nombre de la lista.
- Reglas de permiso.
- Reglas de denegación.
- Contadores de coincidencias, si el dispositivo los muestra.

#### 6.2. Consultar una ACL concreta
Podemos consultar una lista determinada mediante:

```text
R1# show access-lists 100
```

También podemos consultar una ACL con nombre:

```text
R1# show access-lists FILTRADO-WEB
```

#### 6.3. Consultar las ACL aplicadas a las interfaces
Utilizamos:

```text
R1# show ip interface
```

Este comando muestra información de las interfaces y permite comprobar las ACL aplicadas en entrada y salida. También podemos utilizar:

```text
R1# show running-config
```

Para localizar las instrucciones:

```text
ip access-group
```

#### 6.4. Modificar una ACL numerada
En las ACL numeradas tradicionales, modificar reglas individuales puede resultar menos cómodo. Una solución sencilla es eliminar la lista y volver a crearla. Por ejemplo, para eliminar la ACL 10:

```text
R1(config)# no access-list 10
```

Después podemos crearla de nuevo:

```text
R1(config)# access-list 10 deny host 192.168.10.50
R1(config)# access-list 10 permit any
```

Si la ACL estaba aplicada a una interfaz, la aplicación puede seguir haciendo referencia a ese número. Por ello, debemos comprobar siempre el resultado final.

#### 6.5. Modificar una ACL con nombre
Las ACL con nombre permiten entrar en su modo de configuración:

```text
R1(config)# ip access-list standard BLOQUEO-PC
```

Dentro podemos añadir reglas o eliminar una instrucción concreta mediante `no`. Por ejemplo:

```text
R1(config-std-nacl)# no deny host 192.168.10.50
```

La sintaxis exacta disponible puede variar según la versión de IOS.

#### 6.6. Eliminar una ACL con nombre
Para eliminar completamente una ACL con nombre utilizamos:

```text
R1(config)# no ip access-list standard BLOQUEO-PC
```

Para una ACL extendida:

```text
R1(config)# no ip access-list extended FILTRADO-WEB
```

Antes de eliminar una lista, debemos comprobar si está aplicada a alguna interfaz.

#### 6.7. Eliminar la aplicación de una ACL
Para retirar una ACL de una interfaz:

```text
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# no ip access-group FILTRADO-WEB in
```

La lista continúa configurada, pero deja de actuar en esa interfaz y sentido.

#### 6.8. Guardar los cambios
Como con el resto de la configuración del router, debemos guardar las modificaciones:

```text
R1# copy running-config startup-config
```

Así evitamos perder los cambios cuando se reinicie el dispositivo.

### 7. Verificación y diagnóstico de ACL
Después de configurar una ACL debemos comprobar que las reglas funcionan correctamente. No es suficiente con introducir los comandos: debemos verificar que el tráfico permitido llega a su destino y que el tráfico bloqueado no puede atravesar el router.

#### 7.1. Consultar las ACL
Utilizamos:

```text
R1# show access-lists
```

Comprobamos que aparecen las reglas que hemos creado y que están en el orden correcto.

#### 7.2. Comprobar las ACL aplicadas
Utilizamos:

```text
R1# show ip interface
```

Buscamos las interfaces donde hemos aplicado las listas y comprobamos:
- Qué ACL está aplicada.
- Si está aplicada en entrada.
- Si está aplicada en salida.

#### 7.3. Comprobar la conectividad con ping
Desde un ordenador podemos utilizar:

```text
ping 192.168.20.10
```

Si el ping funciona, existe conectividad ICMP entre ambos dispositivos. Si no funciona, debemos comprobar si la ACL está bloqueando el tráfico o si existe otro problema de configuración.

> **Importante:** que un ping falle no demuestra necesariamente que una ACL esté bloqueando la comunicación. También puede existir un problema de direccionamiento, encaminamiento, interfaz o configuración del equipo de destino.

#### 7.4. Comprobar los servicios
Para verificar una ACL que controla puertos, debemos probar el servicio correspondiente. Por ejemplo:
- HTTP: puerto TCP 80.
- HTTPS: puerto TCP 443.
- SSH: puerto TCP 22.
- DNS: puerto UDP 53, aunque también puede utilizar TCP.

Un ping correcto no garantiza que todos los servicios estén permitidos.

#### 7.5. Consultar los contadores de coincidencias
Algunas versiones de Cisco IOS muestran contadores de paquetes que coinciden con las reglas. Por ejemplo:

```text
R1# show access-lists 100
```

Si el dispositivo lo admite, podremos observar cuántos paquetes han coincidido con cada regla. Esto ayuda a identificar qué instrucciones están siendo utilizadas.

#### 7.6. Problemas habituales

| Problema | Posible causa | Comprobación |
|---|---|---|
| Todo el tráfico está bloqueado | Falta una regla `permit` | `show access-lists` |
| La ACL no filtra | No está aplicada a una interfaz | `show ip interface` |
| Se bloquea una comunicación permitida | Orden incorrecto de reglas | `show access-lists` |
| Se bloquea el acceso a otras redes | ACL demasiado restrictiva | Revisar origen y destino |
| Un servicio no funciona | Puerto o protocolo incorrecto | Revisar reglas extendidas |
| No funciona la conectividad | Puede existir otro problema de red | `ping`, `show ip route` |

#### 7.7. Procedimiento de resolución
Cuando una ACL no funciona como esperamos, podemos seguir estos pasos:
1. Comprobar que la interfaz está activa.
2. Comprobar las direcciones IP de los equipos.
3. Verificar las rutas del router.
4. Consultar las ACL configuradas.
5. Comprobar las ACL aplicadas a las interfaces.
6. Revisar el orden de las reglas.
7. Probar las comunicaciones permitidas y bloqueadas.
8. Modificar la ACL si es necesario.
9. Repetir las pruebas.
10. Guardar la configuración cuando funcione correctamente.

### 8. Buenas prácticas y precauciones al administrar ACL
Las ACL son herramientas muy útiles, pero una configuración incorrecta puede provocar problemas importantes de conectividad. Por eso, debemos aplicar una serie de buenas prácticas.

#### 8.1. Diseñar la política antes de configurar
Antes de escribir comandos, debemos saber:
- Qué redes existen.
- Qué dispositivos necesitan comunicarse.
- Qué servicios deben estar disponibles.
- Qué comunicaciones deben bloquearse.
- En qué interfaz aplicaremos la ACL.

Una tabla de permisos y denegaciones facilita el diseño.

#### 8.2. Utilizar nombres descriptivos
Cuando sea posible, es recomendable utilizar ACL con nombre. Por ejemplo:

```text
ip access-list extended BLOQUEO-HTTP
```

Este nombre permite identificar fácilmente la finalidad de la lista.

#### 8.3. Respetar el orden de las reglas
Las reglas se procesan secuencialmente. Por tanto, debemos colocar primero las condiciones más específicas y después las más generales. Por ejemplo:

```text
access-list 100 permit tcp 192.168.10.0 0.0.0.255 host 192.168.20.100 eq 443
access-list 100 deny ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255
access-list 100 permit ip any any
```

Primero permitimos HTTPS, después bloqueamos el resto del tráfico entre esas redes y finalmente permitimos las demás comunicaciones IP.

#### 8.4. Tener en cuenta la denegación implícita
Al final de toda ACL existe una regla implícita que deniega el tráfico que no haya coincidido con ninguna regla anterior. Por eso, si queremos permitir otras comunicaciones, debemos incluir las instrucciones `permit` correspondientes.

#### 8.5. Evitar bloquear servicios necesarios
Debemos tener especial cuidado con servicios como:
- DHCP.
- DNS.
- SSH.
- ICMP, cuando sea necesario para el diagnóstico.
- Otros servicios de infraestructura.

Por ejemplo, si bloqueamos incorrectamente el tráfico DHCP, los equipos podrían dejar de recibir direcciones IP.

#### 8.6. Guardar una copia de la configuración
Antes de modificar una ACL en una red real, es recomendable disponer de una copia de seguridad. Podemos consultar la configuración:

```text
R1# show running-config
```

Y guardar los cambios:

```text
R1# copy running-config startup-config
```

Recuerda que `running-config` contiene la configuración activa en memoria RAM y `startup-config` conserva la configuración guardada para el siguiente arranque.

#### 8.7. No confundir ACL con NAT
NAT permite traducir direcciones IP, mientras que las ACL permiten filtrar tráfico. Aunque ambas funcionalidades pueden utilizarse en una misma política de red, sus objetivos son diferentes.

#### 8.8. No confundir ACL con un firewall con estado
Las ACL tradicionales no realizan por sí solas un seguimiento completo de las conexiones. Un cortafuegos con estado puede mantener información sobre las conexiones activas y distinguir entre conexiones nuevas y respuestas pertenecientes a conexiones existentes. Por tanto, las ACL son un mecanismo de filtrado importante, pero no sustituyen todas las funcionalidades de seguridad de un firewall avanzado.

### 9. Resumen de comandos para gestionar ACL
En este apartado reunimos los comandos fundamentales que debemos conocer para crear, aplicar, consultar, modificar y eliminar listas de control de acceso.

#### 9.1. Crear ACL estándar numerada

```text
access-list 10 permit 192.168.10.0 0.0.0.255
```

Permite el tráfico cuyo origen pertenece a la red `192.168.10.0/24`.

```text
access-list 10 deny host 192.168.10.50
```

Deniega el tráfico procedente del equipo indicado.

#### 9.2. Crear ACL estándar con nombre

```text
ip access-list standard BLOQUEO-PC
 deny host 192.168.10.50
 permit any
```

Crea una ACL estándar identificada mediante el nombre `BLOQUEO-PC`.

#### 9.3. Crear ACL extendida numerada

```text
access-list 100 permit tcp 192.168.10.0 0.0.0.255 host 192.168.20.100 eq 443
```

Permite tráfico TCP desde la red de origen hacia el puerto 443 del servidor.

#### 9.4. Crear ACL extendida con nombre

```text
ip access-list extended FILTRADO-WEB
 permit tcp 192.168.10.0 0.0.0.255 host 192.168.20.100 eq 443
 deny tcp 192.168.10.0 0.0.0.255 host 192.168.20.100 eq 80
 permit ip any any
```

Permite HTTPS, bloquea HTTP y permite el resto del tráfico IP.

#### 9.5. Aplicar una ACL
En sentido de entrada:

```text
interface gigabitEthernet 0/0
 ip access-group 100 in
```

En sentido de salida:

```text
interface gigabitEthernet 0/1
 ip access-group 100 out
```

#### 9.6. Retirar una ACL de una interfaz

```text
interface gigabitEthernet 0/0
 no ip access-group 100 in
```

Retira la ACL de esa interfaz y sentido, pero no elimina la lista.

#### 9.7. Consultar las ACL

```text
show access-lists
```

Muestra las listas de control de acceso configuradas.

```text
show access-lists 100
```

Muestra la ACL numerada 100.

```text
show ip interface
```

Permite comprobar las ACL aplicadas a las interfaces.

#### 9.8. Eliminar una ACL numerada

```text
no access-list 100
```

Elimina la ACL numerada 100.

#### 9.9. Eliminar una ACL con nombre

```text
no ip access-list standard BLOQUEO-PC
```

Elimina la ACL estándar indicada.

Para una ACL extendida:

```text
no ip access-list extended FILTRADO-WEB
```

#### 9.10. Guardar la configuración

```text
copy running-config startup-config
```

Guarda la configuración activa para que los cambios se conserven después de reiniciar el router.

#### 9.11. Tabla resumen

| Operación | Comando |
|---|---|
| Crear ACL estándar | `access-list 10 permit ...` |
| Crear ACL extendida | `access-list 100 permit ...` |
| Crear ACL estándar con nombre | `ip access-list standard NOMBRE` |
| Crear ACL extendida con nombre | `ip access-list extended NOMBRE` |
| Aplicar ACL de entrada | `ip access-group NUMERO in` |
| Aplicar ACL de salida | `ip access-group NUMERO out` |
| Retirar ACL de una interfaz | `no ip access-group NUMERO in` |
| Consultar ACL | `show access-lists` |
| Consultar una ACL | `show access-lists NUMERO` |
| Consultar interfaces y ACL | `show ip interface` |
| Eliminar ACL numerada | `no access-list NUMERO` |
| Guardar configuración | `copy running-config startup-config` |

### 10. Actividad práctica con Cisco Packet Tracer: configuración y gestión de ACL
En esta actividad continuaremos trabajando con la infraestructura que hemos utilizado en los criterios anteriores del RA4. Partiremos de la red con dos routers, dos switches y dos redes LAN. Configuraremos diferentes ACL para controlar las comunicaciones entre los equipos.

#### Recuperar la topología anterior
Abre el archivo creado en el criterio h). La topología debe contener:
- Router `R1-AULA`.
- Router `R2-AULA`.
- Switch `SW-01`.
- Switch `SW-02`.
- Ordenador `PC01-NombreApellido`.
- Ordenador `PC02-NombreApellido`.

La infraestructura será:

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

PC01 debe recibir su dirección IP automáticamente mediante el servidor DHCP configurado en R1-AULA durante el criterio h).
PC02 conservará su configuración manual.

Antes de comenzar, comprueba que los equipos pueden comunicarse:

Desde PC01:

```text
ping 192.168.10.1
ping 192.168.20.10
```

Desde PC02:

```text
ping 192.168.20.1
ping 192.168.10.1
```

Si alguna comunicación falla, revisa las rutas estáticas, las interfaces y el direccionamiento antes de continuar.

#### Actividad 1: crear una ACL estándar
Vamos a crear una ACL estándar para bloquear el tráfico procedente de PC01. Para realizar esta prueba, utilizaremos la dirección IP que PC01 haya recibido mediante DHCP.

En R1-AULA consulta la configuración del cliente:

```text
R1-AULA# show ip dhcp binding
```

Supongamos que PC01 ha recibido la dirección `192.168.10.21`.

Creamos una ACL estándar:

```text
R1-AULA# configure terminal
R1-AULA(config)# access-list 10 deny host 192.168.10.21
R1-AULA(config)# access-list 10 permit any
```

Aplicamos la ACL a la interfaz que conecta con la red de administración:

```text
R1-AULA(config)# interface gigabitEthernet 0/0
R1-AULA(config-if)# ip access-group 10 in
R1-AULA(config-if)# end
```

Ahora prueba desde PC01:

```text
ping 192.168.20.10
```

La comunicación debería estar bloqueada porque el tráfico procedente de PC01 coincide con la primera regla.

Desde PC02 intenta comunicarte con R1-AULA y con otros dispositivos de la red. Observa qué comunicaciones se mantienen.

> **Importante:** la ACL se aplica a los paquetes que entran por G0/0. No bloquea automáticamente todas las comunicaciones que tengan como destino PC01.

#### Actividad 2: consultar y retirar la ACL
En R1-AULA consulta las listas:

```text
R1-AULA# show access-lists
```

Comprueba que aparece la ACL 10.

Consulta también las interfaces:

```text
R1-AULA# show ip interface
```

Localiza la interfaz `GigabitEthernet0/0` y comprueba que tiene aplicada la ACL en sentido de entrada.

Ahora retira la ACL de la interfaz:

```text
R1-AULA# configure terminal
R1-AULA(config)# interface gigabitEthernet 0/0
R1-AULA(config-if)# no ip access-group 10 in
R1-AULA(config-if)# end
```

Vuelve a realizar el ping desde PC01:

```text
ping 192.168.20.10
```

La comunicación debería volver a funcionar, siempre que el resto de la configuración de red sea correcta. Observa que retirar una ACL de una interfaz no significa eliminarla del router.

#### Actividad 3: crear una ACL extendida
Ahora vamos a controlar las comunicaciones utilizando una ACL extendida. Queremos bloquear el tráfico ICMP desde la red de administración hacia la red de trabajadores, pero permitir el resto del tráfico IP.

En R1-AULA ejecuta:

```text
R1-AULA# configure terminal
R1-AULA(config)# access-list 100 deny icmp 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255
R1-AULA(config)# access-list 100 permit ip any any
```

Aplicamos la ACL en la interfaz que conecta R1-AULA con la red de administración:

```text
R1-AULA(config)# interface gigabitEthernet 0/0
R1-AULA(config-if)# ip access-group 100 in
R1-AULA(config-if)# end
```

Desde PC01 intenta realizar:

```text
ping 192.168.20.10
```

El ping debería fallar porque utiliza ICMP.

Sin embargo, el resto del tráfico IP que no coincida con la primera regla está permitido por la segunda.

Para comprobar que la ACL está funcionando, consulta:

```text
R1-AULA# show access-lists 100
```

#### Actividad 4: permitir un servicio y bloquear otro
Vamos a simular una política de acceso a servicios web. La política será:
- Permitir HTTPS hacia PC02.
- Bloquear HTTP hacia PC02.
- Permitir el resto del tráfico IP.

Para esta prueba, PC02 debe disponer de un servicio web HTTP activado en Packet Tracer. Puedes hacerlo desde **Services → HTTP** si el dispositivo utilizado es un servidor compatible. Crea una ACL extendida con nombre:

```text
R1-AULA# configure terminal
R1-AULA(config)# ip access-list extended ACCESO-WEB
R1-AULA(config-ext-nacl)# permit tcp 192.168.10.0 0.0.0.255 host 192.168.20.10 eq 443
R1-AULA(config-ext-nacl)# deny tcp 192.168.10.0 0.0.0.255 host 192.168.20.10 eq 80
R1-AULA(config-ext-nacl)# permit ip any any
R1-AULA(config-ext-nacl)# exit
```

Retira primero la ACL 100 de la interfaz:

```text
R1-AULA(config)# interface gigabitEthernet 0/0
R1-AULA(config-if)# no ip access-group 100 in
```

Aplica la nueva lista:

```text
R1-AULA(config-if)# ip access-group ACCESO-WEB in
R1-AULA(config-if)# end
```

Desde PC01 abre el navegador web de Packet Tracer e intenta acceder a:

```text
http://192.168.20.10
```

La comunicación HTTP debería estar bloqueada por la ACL. La regla permite tráfico TCP al puerto 443, pero para comprobar HTTPS el servidor debe tener el servicio HTTPS disponible y correctamente configurado.

> **Nota:** si el modelo de dispositivo de Packet Tracer no permite simular HTTPS, puedes verificar la ACL consultando su configuración y sus contadores, si están disponibles.

#### Actividad 5: aplicar una ACL en sentido de salida
Ahora vamos a practicar la aplicación de una ACL en sentido de salida.

En R2-AULA crearemos una ACL que bloquee el tráfico ICMP que salga hacia la red de trabajadores.

```text
R2-AULA# configure terminal
R2-AULA(config)# access-list 120 deny icmp any 192.168.20.0 0.0.0.255
R2-AULA(config)# access-list 120 permit ip any any
```

Aplicamos la ACL a la interfaz G0/0 en sentido de salida:

```text
R2-AULA(config)# interface gigabitEthernet 0/0
R2-AULA(config-if)# ip access-group 120 out
R2-AULA(config-if)# end
```

Ahora intenta realizar pruebas de conectividad entre los equipos.

Comprueba cómo cambia el resultado cuando el tráfico debe salir por G0/0 de R2-AULA.

Retira la ACL cuando hayas terminado:

```text
R2-AULA# configure terminal
R2-AULA(config)# interface gigabitEthernet 0/0
R2-AULA(config-if)# no ip access-group 120 out
R2-AULA(config-if)# end
```

#### Actividad 6: modificar y eliminar ACL
Vamos a practicar la administración de las listas.

Primero consulta todas las ACL:

```text
R1-AULA# show access-lists
```

Elimina la ACL 100:

```text
R1-AULA# configure terminal
R1-AULA(config)# no access-list 100
```

Elimina la ACL con nombre `ACCESO-WEB`:

```text
R1-AULA(config)# no ip access-list extended ACCESO-WEB
```

Comprueba que han desaparecido:

```text
R1-AULA# show access-lists
```

Si alguna ACL continúa aplicada a una interfaz, retira también su aplicación utilizando `no ip access-group`.

Por último, comprueba las interfaces:

```text
R1-AULA# show ip interface
R2-AULA# show ip interface
```

El objetivo es que sepas diferenciar entre:

- Crear una ACL.
- Aplicar una ACL.
- Retirar una ACL de una interfaz.
- Eliminar una ACL de la configuración.