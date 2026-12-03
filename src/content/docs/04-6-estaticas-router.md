---
title: 🧮 UP4.6. Configuración de rutas estáticas - CE4.f)
---

### RA4. Administra las funciones básicas de un «router» estableciendo opciones de configuración para su integración en la red.

| Criterio de evaluación | Tipo | Ponderación |
|:-----------|:-----:|:-----:|
| f) Se han configurado rutas estáticas. | Práctico | 15 % |

### 1. Introducción
En una red informática, los dispositivos necesitan conocer cómo llegar a otros equipos y redes. Cuando dos ordenadores pertenecen a redes diferentes, necesitan un router que permita enviar los paquetes IP de una red a otra. El router analiza la dirección IP de destino de cada paquete y consulta su **tabla de encaminamiento** para decidir por dónde debe enviarlo. Esta operación se conoce como *encaminamiento* o *routing*.

#### 1.1. ¿Qué es una ruta?
Una ruta es una entrada de la tabla de encaminamiento que indica cómo llegar a una red de destino. Por ejemplo, imaginemos que tenemos estas dos redes:
- Red A: `192.168.10.0/24`
- Red B: `192.168.20.0/24`

Si un router está conectado directamente a la Red A, pero necesita enviar paquetes a la Red B a través de otro router, debe conocer cuál es el siguiente salto al que tiene que enviar esos paquetes.

#### 1.2. ¿Qué es una ruta estática?
Una ruta estática es una ruta que configura manualmente el administrador de la red. El administrador indica al router:
- La red de destino.
- La máscara de red.
- El siguiente router al que debe enviar los paquetes o la interfaz de salida.

A diferencia de las rutas dinámicas, las rutas estáticas no se actualizan automáticamente mediante un protocolo de encaminamiento.

#### 1.3. ¿Cuándo se utilizan?
Las rutas estáticas son especialmente útiles cuando:
- Tenemos redes pequeñas y sencillas.
- La topología apenas cambia.
- Queremos controlar manualmente los caminos que siguen los paquetes.
- Tenemos una red con una salida única hacia otras redes.
- Necesitamos establecer una ruta específica hacia una red determinada.

En esta unidad aprenderemos a configurarlas utilizando Cisco IOS y Cisco Packet Tracer.

### 2. La tabla de encaminamiento de un router
La tabla de encaminamiento es una estructura de información que utiliza el router para decidir cómo enviar los paquetes IP. Cada vez que recibe un paquete, consulta su tabla para determinar si conoce alguna ruta hacia la dirección IP de destino.

#### 2.1. Información de una tabla de encaminamiento
Una entrada de la tabla puede contener:

| Campo | Descripción |
|---|---|
| Red de destino | Red a la que queremos llegar. |
| Máscara de red | Identifica el tamaño de la red de destino. |
| Siguiente salto | Dirección IP del siguiente router al que enviar el paquete. |
| Interfaz de salida | Interfaz por la que se enviará el paquete. |
| Origen de la ruta | Indica cómo se ha aprendido la ruta. |
| Métrica | Valor utilizado para comparar rutas, cuando corresponde. |

#### 2.2. Redes directamente conectadas
Cuando configuramos una dirección IP en una interfaz del router y la activamos, Cisco IOS incorpora automáticamente a la tabla la red a la que pertenece esa interfaz. Por ejemplo, si configuramos:

```text
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# ip address 192.168.10.1 255.255.255.0
R1(config-if)# no shutdown
```

El router conoce directamente la red: `192.168.10.0/24`

No necesitamos crear una ruta estática para llegar a esa red porque está conectada directamente.

#### 2.3. Redes remotas
Imaginemos que el router necesita llegar a la red `192.168.20.0/24`, pero ninguna de sus interfaces está conectada a ella. El router necesita conocer cómo alcanzar esa red. Si no dispone de una ruta válida, no sabrá dónde enviar los paquetes y normalmente los descartará.

#### 2.4. Consultar la tabla de encaminamiento
Para visualizar la tabla de encaminamiento utilizamos:

```text
R1# show ip route
```

Este comando muestra las rutas conocidas por el router. Un ejemplo simplificado podría ser:

```text
R1# show ip route

Gateway of last resort is not set

C    192.168.10.0/24 is directly connected, GigabitEthernet0/0
L    192.168.10.1/32 is directly connected, GigabitEthernet0/0
```

En este ejemplo aparecen dos tipos de entradas:
- `C`: red directamente conectada (*Connected*).
- `L`: dirección IP local de una interfaz (*Local*).

Las rutas `L` identifican las direcciones IP propias del router.

#### 2.5. Códigos de las rutas
En la salida de `show ip route` podemos encontrar diferentes códigos:

| Código | Significado |
|---|---|
| C | Red directamente conectada. |
| L | Dirección IP local de una interfaz. |
| S | Ruta estática. |
| S* | Ruta estática candidata a ruta por defecto. |
| R | Ruta aprendida mediante RIP. |
| O | Ruta aprendida mediante OSPF. |
| D | Ruta aprendida mediante EIGRP. |

En esta unidad nos centraremos especialmente en las rutas identificadas con la letra `S`.

### 3. Funcionamiento del siguiente salto
Para configurar una ruta estática debemos comprender el concepto de siguiente salto. El siguiente salto es la dirección IP del router al que debemos entregar un paquete para que continúe su recorrido hacia la red de destino.

#### 3.1. Ejemplo de dos routers
Imaginemos esta topología:

```text
PC1                  R1                  R2                  PC2
 |                    |                   |                   |
 |---- LAN A ---------|---- Red enlace ---|------ LAN B ------|
```

Utilizaremos las siguientes redes:

| Elemento | Dirección IP |
|---|---|
| Red LAN A | 192.168.10.0/24 |
| Interfaz LAN de R1 | 192.168.10.1 |
| Enlace entre routers | 10.0.0.0/30 |
| Interfaz de R1 hacia R2 | 10.0.0.1 |
| Interfaz de R2 hacia R1 | 10.0.0.2 |
| Red LAN B | 192.168.20.0/24 |
| Interfaz LAN de R2 | 192.168.20.1 |

R1 conoce directamente:
- `192.168.10.0/24`
- `10.0.0.0/30`

Pero no conoce directamente `192.168.20.0/24`. Para llegar a esa red, R1 debe enviar los paquetes a R2, cuya dirección en el enlace entre routers es `10.0.0.2`.

#### 3.2. Recorrido de un paquete
Si PC1 quiere comunicarse con PC2, el proceso será:
1. PC1 comprueba que PC2 pertenece a otra red.
2. PC1 envía el paquete a su puerta de enlace predeterminada, R1.
3. R1 consulta su tabla de encaminamiento.
4. R1 encuentra una ruta hacia `192.168.20.0/24`.
5. R1 envía el paquete a R2, utilizando `10.0.0.2` como siguiente salto.
6. R2 recibe el paquete y lo envía a su red LAN B.
7. PC2 recibe el paquete.

Para que la comunicación funcione en ambos sentidos, R2 también necesita conocer cómo llegar a la red de PC1.

#### 3.3. Las rutas deben permitir la comunicación de vuelta
Un error habitual consiste en configurar una ruta únicamente en el router de origen. Sin embargo, las comunicaciones IP necesitan que exista también un camino de retorno. En nuestro ejemplo:
- R1 necesita una ruta hacia `192.168.20.0/24`.
- R2 necesita una ruta hacia `192.168.10.0/24`.

Si R2 recibe un paquete de PC1, pero no sabe cómo responder a la red `192.168.10.0/24`, la comunicación puede fallar.

#### 3.4. Puerta de enlace predeterminada de los ordenadores
Los ordenadores también necesitan conocer a qué router deben enviar los paquetes destinados a otras redes. En PC1 configuraremos:
- IP: `192.168.10.10`
- Máscara: `255.255.255.0`
- Puerta de enlace: `192.168.10.1`

En PC2 configuraremos:
- IP: `192.168.20.10`
- Máscara: `255.255.255.0`
- Puerta de enlace: `192.168.20.1`

La puerta de enlace predeterminada permite que los ordenadores envíen tráfico hacia redes externas a su propia red local.

### 4. Sintaxis del comando para configurar rutas estáticas
Cisco IOS permite configurar rutas estáticas mediante el comando `ip route`. Este comando se ejecuta desde el modo de configuración global.

#### 4.1. Sintaxis general
```text
Router(config)# ip route RED_DESTINO MASCARA SIGUIENTE_SALTO
```

Sus parámetros son:

| Parámetro | Significado |
|---|---|
| `RED_DESTINO` | Dirección de la red a la que queremos llegar. |
| `MASCARA` | Máscara de la red de destino. |
| `SIGUIENTE_SALTO` | Dirección IP del router al que enviaremos los paquetes. |

#### 4.2. Ejemplo de configuración
En nuestro ejemplo, R1 necesita llegar a la red `192.168.20.0/24` a través de R2. La dirección IP de R2 en el enlace entre routers es `10.0.0.2`. En R1 ejecutamos:

```text
R1# configure terminal
R1(config)# ip route 192.168.20.0 255.255.255.0 10.0.0.2
R1(config)# end
```

Con este comando estamos indicando:
- Red de destino: `192.168.20.0`
- Máscara: `255.255.255.0`
- Siguiente salto: `10.0.0.2`

Por tanto, cualquier paquete destinado a esa red se enviará a R2.

#### 4.3. Configurar la ruta de retorno
Ahora debemos configurar R2 para que conozca la red LAN A. En R2 ejecutamos:

```text
R2# configure terminal
R2(config)# ip route 192.168.10.0 255.255.255.0 10.0.0.1
R2(config)# end
```

Ahora R2 sabe que debe enviar los paquetes destinados a `192.168.10.0/24` a R1.

#### 4.4. Comprobar las rutas configuradas
En cada router ejecutamos:

```text
R1# show ip route
```

En R1 deberíamos encontrar una entrada similar a:

```text
S    192.168.20.0/24 [1/0] via 10.0.0.2
```

En R2 deberíamos encontrar:

```text
S    192.168.10.0/24 [1/0] via 10.0.0.1
```

El código `S` indica que se trata de una ruta estática. Los valores entre corchetes representan la distancia administrativa y la métrica de la ruta. En una ruta estática estándar de Cisco IOS, la distancia administrativa habitual es 1.

### 5. Tipos de rutas estáticas
No todas las rutas estáticas se configuran exactamente de la misma manera. Según la información que proporcionemos al router, podemos encontrar diferentes tipos.

#### 5.1. Ruta estática mediante siguiente salto
Es la forma que hemos utilizado anteriormente. Indicamos la dirección IP del siguiente router:

```text
R1(config)# ip route 192.168.20.0 255.255.255.0 10.0.0.2
```

El router buscará cómo alcanzar esa dirección IP y enviará los paquetes por la interfaz correspondiente. Es una forma habitual de configurar rutas entre routers conectados mediante redes Ethernet.

#### 5.2. Ruta estática mediante interfaz de salida
También podemos indicar directamente la interfaz por la que deben salir los paquetes. La sintaxis es:

```text
Router(config)# ip route RED_DESTINO MASCARA INTERFAZ_SALIDA
```

Por ejemplo:

```text
R1(config)# ip route 192.168.20.0 255.255.255.0 serial 0/0/0
```

Esta configuración indica que los paquetes destinados a `192.168.20.0/24` deben salir por la interfaz Serial 0/0/0. Este tipo de configuración puede ser apropiado en enlaces punto a punto. En redes Ethernet multiacceso suele ser preferible especificar el siguiente salto o utilizar una ruta completamente especificada.

#### 5.3. Ruta estática completamente especificada
Podemos indicar tanto la interfaz de salida como la dirección IP del siguiente salto. La sintaxis es:

```text
Router(config)# ip route RED_DESTINO MASCARA INTERFAZ_SALIDA SIGUIENTE_SALTO
```

Por ejemplo:

```text
R1(config)# ip route 192.168.20.0 255.255.255.0 gigabitEthernet 0/1 10.0.0.2
```

De esta manera especificamos explícitamente ambos elementos. La disponibilidad y sintaxis exacta pueden variar según la plataforma y el tipo de interfaz.

#### 5.4. Ruta estática por defecto
Una ruta por defecto permite enviar los paquetes destinados a redes para las que el router no tiene una ruta más específica. Se utiliza habitualmente cuando un router tiene una única salida hacia el resto de la red o hacia Internet. Su sintaxis es:

```text
Router(config)# ip route 0.0.0.0 0.0.0.0 SIGUIENTE_SALTO
```

Por ejemplo:

```text
R1(config)# ip route 0.0.0.0 0.0.0.0 10.0.0.2
```

Esta ruta indica que, si R1 no encuentra una ruta más específica para el destino, enviará el paquete a `10.0.0.2`. En la tabla de encaminamiento puede aparecer identificada como:

```text
S*   0.0.0.0/0 [1/0] via 10.0.0.2
```

El símbolo `*` indica que es una ruta candidata a ruta por defecto.

#### 5.5. Ruta estática flotante
Una ruta estática flotante es una ruta de respaldo que tiene una distancia administrativa superior a la ruta principal. Por ejemplo:

```text
R1(config)# ip route 192.168.20.0 255.255.255.0 10.0.0.2
R1(config)# ip route 192.168.20.0 255.255.255.0 10.0.1.2 10
```

La primera ruta tiene la distancia administrativa habitual de 1. La segunda tiene una distancia administrativa de 10. Mientras la ruta principal esté disponible, el router preferirá utilizarla. Si deja de estar disponible y se cumplen las condiciones necesarias para retirar esa ruta de la tabla, la ruta flotante podrá utilizarse como alternativa. Este concepto se utiliza en redes con enlaces de respaldo.

### 6. Cómo decide el router qué ruta utilizar
Un router puede conocer varias rutas hacia una misma dirección de destino. Por tanto, necesita aplicar criterios para seleccionar la ruta que utilizará.

#### 6.1. Coincidencia de prefijo más largo
El criterio principal de selección de rutas es la coincidencia de prefijo más largo (*Longest Prefix Match*). El router selecciona la ruta más específica que coincide con la dirección IP de destino. Por ejemplo, imaginemos que tenemos estas rutas:

| Red de destino | Máscara |
|---|---|
| 192.168.0.0 | /16 |
| 192.168.10.0 | /24 |
| 192.168.10.128 | /25 |

Si el router recibe un paquete destinado a `192.168.10.150`, la ruta más específica que coincide es `192.168.10.128/25`. Por tanto, utilizará esa ruta.

#### 6.2. Distancia administrativa
Cuando existen varias rutas hacia el mismo prefijo aprendidas mediante diferentes fuentes, el router utiliza la distancia administrativa para valorar su preferencia. La distancia administrativa representa la confianza relativa que Cisco IOS asigna al origen de una ruta. Algunos valores habituales son:

| Origen de la ruta | Distancia administrativa |
|---|---:|
| Red directamente conectada | 0 |
| Ruta estática | 1 |
| EIGRP interno | 90 |
| OSPF | 110 |
| RIP | 120 |

En general, cuanto menor sea la distancia administrativa, mayor será la preferencia. Estos valores corresponden a los valores predeterminados habituales de Cisco IOS y pueden modificarse.

#### 6.3. Métrica
La métrica es un valor que utilizan los protocolos de encaminamiento para comparar diferentes rutas aprendidas mediante ese protocolo. Por ejemplo:
- RIP utiliza el número de saltos.
- OSPF utiliza un coste.
- EIGRP utiliza una métrica calculada a partir de diferentes parámetros.

No debemos confundir la métrica con la distancia administrativa:
- La distancia administrativa compara rutas procedentes de diferentes fuentes.
- La métrica permite comparar rutas dentro de un mismo protocolo de encaminamiento.

#### 6.4. Orden de selección simplificado
Para comprender el funcionamiento básico podemos recordar:
1. El router busca rutas que coincidan con la dirección IP de destino.
2. Selecciona la coincidencia más específica.
3. Si existen varias rutas equivalentes para el mismo prefijo, aplica los criterios de preferencia correspondientes, como la distancia administrativa.
4. Si corresponde, utiliza la métrica para seleccionar entre rutas del mismo protocolo.

Este proceso permite que el router tome decisiones de encaminamiento.

### 7. Verificación y diagnóstico de rutas estáticas
Configurar una ruta estática no garantiza automáticamente que la comunicación funcione. Debemos comprobar que la ruta aparece en la tabla, que el siguiente salto es alcanzable y que existe conectividad de extremo a extremo. Para ello utilizaremos comandos de Cisco IOS que ya conocemos del criterio CE d.

#### 7.1. Consultar la tabla de encaminamiento
El comando principal es:

```text
R1# show ip route
```

Permite comprobar:
- Las redes conectadas directamente.
- Las rutas estáticas.
- Las rutas aprendidas mediante protocolos dinámicos.
- La ruta por defecto, si existe.

#### 7.2. Consultar únicamente las rutas estáticas
Podemos utilizar:

```text
R1# show ip route static
```

Este comando permite consultar las rutas estáticas instaladas en la tabla. Si no aparece una ruta que acabamos de configurar, debemos comprobar si existe algún problema con la configuración o con el siguiente salto.

#### 7.3. Consultar la configuración activa
También podemos revisar el comando que hemos utilizado:

```text
R1# show running-config
```

Buscaremos líneas similares a:

```text
ip route 192.168.20.0 255.255.255.0 10.0.0.2
```

Así comprobamos si la ruta está configurada en `running-config`.

#### 7.4. Comprobar las interfaces
El comando:

```text
R1# show ip interface brief
```

permite consultar rápidamente el estado de las interfaces y sus direcciones IP. Debemos comprobar que las interfaces necesarias aparecen como `up/up`. Si una interfaz está apagada, no podremos utilizarla para alcanzar el siguiente salto.

#### 7.5. Comprobar conectividad con ping
El comando `ping` permite comprobar si un dispositivo responde a mensajes ICMP. Por ejemplo:

```text
R1# ping 10.0.0.2
```

Comprueba si R1 puede comunicarse con la interfaz de R2. Después podemos probar:

```text
R1# ping 192.168.20.10
```

Esto permite comprobar la conectividad con un equipo de la red remota.

#### 7.6. Analizar el recorrido con traceroute
El comando:

```text
R1# traceroute 192.168.20.10
```

permite observar los saltos que atraviesan los paquetes hasta alcanzar el destino. Es útil para identificar en qué punto puede producirse un problema de encaminamiento. En algunos entornos de Packet Tracer la implementación de `traceroute` puede ser limitada.

#### 7.7. Problemas habituales

| Problema | Posible causa |
|---|---|
| No aparece la ruta estática | Error en el comando o siguiente salto no alcanzable. |
| La interfaz aparece `administratively down` | Falta ejecutar `no shutdown`. |
| El ping al siguiente salto falla | Error de direccionamiento, cableado o interfaz. |
| El router alcanza el destino, pero el PC no | Configuración incorrecta de la puerta de enlace o ruta de retorno. |
| La comunicación funciona en un sentido | Falta una ruta de retorno o existe un problema en el camino inverso. |
| La ruta por defecto no funciona | Siguiente salto incorrecto o no alcanzable. |

### 8. Configuración, modificación y eliminación de rutas estáticas
Las rutas estáticas pueden modificarse o eliminarse cuando cambia la topología de la red. Es importante conocer cómo administrar estas entradas sin afectar al resto de la configuración.

#### 8.1. Añadir una ruta estática
Para añadir una ruta utilizamos:

```text
R1(config)# ip route 192.168.20.0 255.255.255.0 10.0.0.2
```

La ruta se incorpora a la configuración activa si se cumplen las condiciones necesarias para instalarla en la tabla de encaminamiento.

#### 8.2. Modificar una ruta
Para modificar una ruta estática, normalmente introducimos otra configuración para el mismo destino con los nuevos parámetros. Por ejemplo, si el siguiente salto cambia de `10.0.0.2` a `10.0.0.3`:

```text
R1(config)# ip route 192.168.20.0 255.255.255.0 10.0.0.3
```

Debemos comprobar la tabla de encaminamiento para verificar qué rutas han quedado instaladas.

#### 8.3. Eliminar una ruta estática
Para eliminar una ruta utilizamos el mismo comando precedido de `no`. Por ejemplo:

```text
R1(config)# no ip route 192.168.20.0 255.255.255.0 10.0.0.2
```

La ruta dejará de estar configurada en `running-config`. Si existen varias rutas estáticas hacia el mismo destino con diferentes siguientes saltos o distancias administrativas, debemos identificar correctamente cuál queremos eliminar.

#### 8.4. Eliminar una ruta por defecto
Para eliminar una ruta por defecto:

```text
R1(config)# no ip route 0.0.0.0 0.0.0.0 10.0.0.2
```

Debemos utilizar los parámetros que correspondan a la ruta configurada.

#### 8.5. Guardar los cambios
Cuando hayamos comprobado que la configuración funciona, debemos guardar los cambios:

```text
R1# copy running-config startup-config
```

De esta forma las rutas configuradas se conservarán después de reiniciar el router. También podemos realizar una copia de seguridad en Flash:

```text
R1# copy running-config flash:backup-rutas.cfg
```

Esta operación enlaza directamente con lo aprendido en el criterio CE e sobre gestión de archivos de configuración.

### 9. Buenas prácticas al configurar rutas estáticas
La configuración de rutas estáticas debe realizarse de forma ordenada. Un error en una dirección IP o en una máscara puede provocar que el router envíe los paquetes por un camino incorrecto.

#### 9.1. Planificar las redes
Antes de configurar rutas debemos conocer:
- Las redes existentes.
- Las direcciones IP de las interfaces.
- Las máscaras de red.
- Los enlaces entre routers.
- Las direcciones IP de los siguientes saltos.
- Las redes a las que necesitamos llegar.

Es recomendable disponer de un esquema de direccionamiento.

#### 9.2. Comprobar el siguiente salto
El siguiente salto debe ser alcanzable desde el router que está configurando la ruta. Por ejemplo, si configuramos:

```text
R1(config)# ip route 192.168.20.0 255.255.255.0 10.0.0.2
```

Debemos comprobar que R1 dispone de conectividad con `10.0.0.2`.

#### 9.3. Configurar rutas de ida y vuelta
Debemos revisar los dos sentidos de la comunicación. Si R1 puede enviar paquetes a R2, pero R2 no sabe cómo regresar a la red de R1, la comunicación puede fallar. Por tanto, debemos comprobar las tablas de encaminamiento de todos los routers implicados.

#### 9.4. Evitar rutas innecesarias
No debemos añadir rutas sin conocer su finalidad. Una tabla de encaminamiento clara facilita el diagnóstico de problemas y reduce el riesgo de errores.

#### 9.5. Utilizar una ruta por defecto cuando corresponda
Si un router tiene una única salida hacia el resto de la red, puede ser suficiente configurar una ruta por defecto en lugar de introducir numerosas rutas individuales. Por ejemplo:

```text
R1(config)# ip route 0.0.0.0 0.0.0.0 10.0.0.2
```

#### 9.6. Guardar y realizar copias de seguridad
Antes de modificar rutas importantes es recomendable realizar una copia de seguridad de la configuración. Una vez comprobado el funcionamiento, guardaremos los cambios:

```text
R1# copy running-config startup-config
```

También podemos conservar una copia externa mediante TFTP, como hemos aprendido en el criterio CE e.

#### 9.7. Secuencia recomendada de trabajo
Podemos resumir el procedimiento de configuración de rutas estáticas en estos pasos:
1. Identificar las redes de destino.
2. Identificar los routers y enlaces que conectan esas redes.
3. Comprobar las direcciones IP de las interfaces.
4. Configurar las rutas necesarias.
5. Consultar la tabla de encaminamiento.
6. Comprobar la conectividad con `ping`.
7. Analizar el recorrido con `traceroute`, cuando esté disponible.
8. Comprobar que existe una ruta de retorno.
9. Guardar la configuración.
10. Realizar una copia de seguridad si los cambios son importantes.

### 10. Actividad práctica con Cisco Packet Tracer: interconexión de redes mediante rutas estáticas
Vamos a ampliar la infraestructura de red que hemos construido durante los criterios anteriores del RA4. Hasta ahora hemos trabajado con un router, un switch y un ordenador. Ahora incorporaremos un segundo router y otra red LAN para aprender a comunicar redes diferentes mediante rutas estáticas.

#### Recuperar la infraestructura anterior
Abre el archivo de Packet Tracer de la actividad anterior del criterio e). Utilizaremos esa infraestructura como punto de partida. La red existente será la LAN A:

| Dispositivo | Interfaz | Dirección IP |
|---|---|---|
| R1-AULA | G0/0 | 192.168.10.1/24 |
| PC01-NombreApellido | FastEthernet0 | 192.168.10.10/24 |
| PC01 | Puerta de enlace | 192.168.10.1 |

Añade los siguientes dispositivos:
- Un segundo router Cisco 2911, con nombre `R2-AULA`.
- Un switch Cisco 2960, con nombre `SW-02`.
- Un ordenador, con nombre `PC02-NombreApellido`.

La topología final será:

```text
 PC01-NombreApellido                         PC02-NombreApellido
 192.168.10.10                                192.168.20.10
       |                                             |
       |                                             |
    SW-01                                         SW-02
       |                                             |
       |                                             |
    G0/0                                          G0/0
   R1-AULA                                        R2-AULA
    G0/1                                          G0/1
       |                                             |
       +--------------- Red de enlace ---------------+
```

Utilizaremos la red `10.0.0.0/30` para conectar los dos routers.

#### Plan de direccionamiento
Configura las direcciones IP siguiendo esta tabla:

| Dispositivo | Interfaz | Dirección IP | Máscara |
|---|---|---|---|
| R1-AULA | G0/0 | 192.168.10.1 | 255.255.255.0 |
| R1-AULA | G0/1 | 10.0.0.1 | 255.255.255.252 |
| R2-AULA | G0/0 | 192.168.20.1 | 255.255.255.0 |
| R2-AULA | G0/1 | 10.0.0.2 | 255.255.255.252 |
| PC01 | FastEthernet0 | 192.168.10.10 | 255.255.255.0 |
| PC02 | FastEthernet0 | 192.168.20.10 | 255.255.255.0 |

Configura también las puertas de enlace:

| Ordenador | Puerta de enlace |
|---|---|
| PC01 | 192.168.10.1 |
| PC02 | 192.168.20.1 |

Utiliza cables adecuados para conectar:
- R1-AULA G0/0 con SW-01.
- SW-01 con PC01.
- R2-AULA G0/0 con SW-02.
- SW-02 con PC02.
- R1-AULA G0/1 con R2-AULA G0/1.

Si Packet Tracer no establece automáticamente el enlace entre los routers, revisa el tipo de cable y el estado de las interfaces.

#### Configurar las interfaces de R1-AULA
Accede a R1-AULA y configura las dos interfaces:

```text
R1-AULA> enable
R1-AULA# configure terminal

R1-AULA(config)# interface gigabitEthernet 0/0
R1-AULA(config-if)# description Conexion con SW-01
R1-AULA(config-if)# ip address 192.168.10.1 255.255.255.0
R1-AULA(config-if)# no shutdown
R1-AULA(config-if)# exit

R1-AULA(config)# interface gigabitEthernet 0/1
R1-AULA(config-if)# description Enlace con R2-AULA
R1-AULA(config-if)# ip address 10.0.0.1 255.255.255.252
R1-AULA(config-if)# no shutdown
R1-AULA(config-if)# end
```

Comprueba el estado de las interfaces:

```text
R1-AULA# show ip interface brief
```

Debemos comprobar que las interfaces necesarias aparecen como `up/up`.

#### Configurar las interfaces de R2-AULA
Accede al segundo router y configura sus interfaces:

```text
R2-AULA> enable
R2-AULA# configure terminal

R2-AULA(config)# hostname R2-AULA

R2-AULA(config)# interface gigabitEthernet 0/0
R2-AULA(config-if)# description Conexion con SW-02
R2-AULA(config-if)# ip address 192.168.20.1 255.255.255.0
R2-AULA(config-if)# no shutdown
R2-AULA(config-if)# exit

R2-AULA(config)# interface gigabitEthernet 0/1
R2-AULA(config-if)# description Enlace con R1-AULA
R2-AULA(config-if)# ip address 10.0.0.2 255.255.255.252
R2-AULA(config-if)# no shutdown
R2-AULA(config-if)# end
```

Comprueba las interfaces:

```text
R2-AULA# show ip interface brief
```

#### Comprobar las redes directamente conectadas
Antes de configurar las rutas estáticas, consulta las tablas de encaminamiento. En R1-AULA:

```text
R1-AULA# show ip route
```

Deberías encontrar las redes directamente conectadas:
- `192.168.10.0/24`
- `10.0.0.0/30`

En R2-AULA:

```text
R2-AULA# show ip route
```

Deberías encontrar:
- `192.168.20.0/24`
- `10.0.0.0/30`

Comprueba también la conectividad entre las interfaces de los routers:

Desde R1-AULA:

```text
R1-AULA# ping 10.0.0.2
```

Desde R2-AULA:

```text
R2-AULA# ping 10.0.0.1
```

Si no hay respuesta, revisa el direccionamiento, el cableado y el estado de las interfaces antes de continuar.

#### Configurar las rutas estáticas
Ahora vamos a configurar las rutas necesarias para que los routers puedan comunicarse con las redes LAN remotas.

En R1-AULA configuramos una ruta hacia la LAN B:

```text
R1-AULA# configure terminal
R1-AULA(config)# ip route 192.168.20.0 255.255.255.0 10.0.0.2
R1-AULA(config)# end
```

En R2-AULA configuramos la ruta de retorno hacia la LAN A:

```text
R2-AULA# configure terminal
R2-AULA(config)# ip route 192.168.10.0 255.255.255.0 10.0.0.1
R2-AULA(config)# end
```

Consulta las tablas de encaminamiento:

```text
R1-AULA# show ip route
R2-AULA# show ip route
```

Comprueba que aparecen las rutas estáticas identificadas con la letra `S`.

#### Comprobar la conectividad entre las redes
Desde PC01, abre la consola y realiza las siguientes pruebas:

```text
ping 192.168.10.1
ping 10.0.0.2
ping 192.168.20.1
ping 192.168.20.10
```

Desde PC02:

```text
ping 192.168.20.1
ping 10.0.0.1
ping 192.168.10.1
ping 192.168.10.10
```

Si todas las pruebas funcionan, los dos ordenadores pueden comunicarse a través de los routers.

También puedes utilizar `tracert` desde los ordenadores para observar el recorrido de los paquetes:

```text
tracert 192.168.20.10
```

El recorrido debe atravesar R1-AULA y R2-AULA.