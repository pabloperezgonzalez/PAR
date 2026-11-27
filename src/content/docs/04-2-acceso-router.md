---
title: 🧮 UP4.2. Métodos de acceso al modo de configuración del router - CE4.c)
---

### RA4. Administra las funciones básicas de un «router» estableciendo opciones de configuración para su integración en la red.

| Criterio de evaluación | Tipo | Ponderación |
|:-----------|:-----:|:-----:|
| c) Se han identificado las etapas de la secuencia de arranque del router. | Teórico | 5 % |

### 1. Introducción
Un router es un dispositivo de red que permite interconectar diferentes redes y dirigir el tráfico entre ellas. Para que pueda realizar correctamente estas funciones, es necesario configurarlo y administrarlo. La configuración de un router puede realizarse mediante distintos métodos de acceso. Cada método utiliza un medio de comunicación diferente y presenta unas características específicas en cuanto a comodidad, seguridad y requisitos técnicos.

En los routers Cisco que utilizaremos en **Cisco Packet Tracer**, la configuración se realiza principalmente mediante el sistema operativo Cisco IOS (Internetwork Operating System). Para administrar un router es necesario acceder a su interfaz de configuración. Dependiendo del método utilizado, podremos conectarnos:
- Mediante un cable de consola conectado directamente al router.
- A través de una conexión remota por la red, utilizando Telnet.
- A través de una conexión remota segura, utilizando SSH.
- Mediante una interfaz web, si el fabricante y el modelo del router ofrecen esta posibilidad.

### 2. Modos de acceso a la línea de comandos de Cisco IOS
Cuando accedemos a un router Cisco mediante una terminal, aparece una interfaz de línea de comandos (CLI). Desde ella podemos consultar información, modificar parámetros y administrar el dispositivo. Cisco IOS organiza los comandos en diferentes modos. Es importante conocerlos porque no todos los comandos están disponibles en cualquier modo.

#### 2.1. Modo usuario EXEC
Es el primer modo al que accedemos después de establecer una conexión con el router. Se identifica porque el indicador termina con el carácter `>`.

```text
Router>
```

Este modo permite realizar consultas básicas, pero no permite modificar la configuración del dispositivo. Algunos comandos disponibles son:

| Comando | Función |
|---|---|
| `enable` | Accede al modo privilegiado. |
| `ping` | Comprueba la conectividad con otro dispositivo. |
| `show version` | Consulta información del sistema operativo y del hardware, si está disponible en este modo. |
| `exit` | Finaliza la sesión o sale del modo actual. |

#### 2.2. Modo privilegiado EXEC
Para acceder a este modo escribimos el comando:

```text
Router> enable
Router#
```

Se identifica porque el indicador termina con el carácter `#`. Este modo permite ejecutar comandos de administración y consultar información detallada del router. Por ejemplo:

```text
Router# show running-config
Router# show ip interface brief
Router# show version
```

Para regresar al modo usuario podemos utilizar:

```text
Router# disable
Router>
```

#### 2.3. Modo de configuración global
Desde el modo privilegiado podemos acceder al modo de configuración global mediante:

```text
Router# configure terminal
Router(config)#
```

También podemos utilizar la abreviatura:

```text
Router# conf t
```

Este modo permite modificar la configuración general del router. Por ejemplo, podemos cambiar su nombre:

```text
Router(config)# hostname R1
R1(config)#
```

#### 2.4. Modos de configuración específicos
Dentro del modo de configuración global podemos acceder a otros modos para modificar elementos concretos. Por ejemplo, para configurar una interfaz:

```text
R1(config)# interface gigabitEthernet 0/0
R1(config-if)#
```

Para configurar una línea de acceso remoto:

```text
R1(config)# line vty 0 4
R1(config-line)#
```

Para regresar al modo anterior utilizamos:

```text
R1(config-if)# exit
R1(config)#
```

Para regresar directamente al modo privilegiado podemos utilizar:

```text
R1(config-if)# end
R1#
```

**Resumen de los modos de acceso:**

| Modo | Indicador | Función |
|---|---|---|
| Usuario EXEC | `Router>` | Consultas y operaciones básicas. |
| Privilegiado EXEC | `Router#` | Administración y consultas avanzadas. |
| Configuración global | `Router(config)#` | Modificación de la configuración general. |
| Configuración de interfaz | `Router(config-if)#` | Configuración de interfaces de red. |
| Configuración de línea | `Router(config-line)#` | Configuración de accesos por consola, AUX o VTY. |

### 3. Acceso mediante conexión de consola
La conexión de consola es uno de los métodos más importantes para administrar un router, especialmente durante su instalación inicial. Permite acceder directamente a la línea de comandos del dispositivo sin necesitar que tenga una dirección IP configurada ni que exista conectividad de red.

#### 3.1. Características de la conexión de consola
Para establecer esta conexión necesitamos:
- Un router que disponga de puerto de consola.
- Un ordenador desde el que realizar la configuración.
- Un cable de consola compatible con los dispositivos.
- Un programa de terminal, como PuTTY o el terminal disponible en Cisco Packet Tracer.

La conexión se realiza directamente entre el ordenador y el puerto de consola del router.

#### 3.2. Conexión física
En Cisco Packet Tracer podemos realizar la conexión siguiendo estos pasos:
1. Seleccionar el cable de consola, normalmente representado por un cable de color azul claro.
2. Conectar un extremo al puerto RS-232 del ordenador.
3. Conectar el otro extremo al puerto Console del router.
4. Acceder al ordenador y abrir la aplicación Terminal.
5. Aceptar los parámetros de comunicación predeterminados o los configurados para el dispositivo.

<pre>
Ordenador                         Router
+----------------+                +----------------+
|                |                |                |
| Puerto RS-232  |================| Console        |
|                | Cable consola  |                |
+----------------+                +----------------+
</pre>

#### 3.3. Parámetros de comunicación
La comunicación serie de consola suele utilizar los siguientes parámetros:

| Parámetro | Valor habitual |
|---|---|
| Velocidad | 9600 bits/s |
| Bits de datos | 8 |
| Paridad | Ninguna |
| Bits de parada | 1 |
| Control de flujo | Ninguno |

#### 3.4. Acceso al router
Una vez abierta la terminal, aparecerá el indicador de comandos del router:

```text
Router>
```

Desde este momento podremos utilizar los comandos de Cisco IOS. Por ejemplo:

```text
Router> enable
Router# configure terminal
Router(config)# hostname R1
R1(config)#
```

#### 3.5. Ventajas e inconvenientes
**Ventajas:**
- No necesita una dirección IP configurada.
- No necesita que funcione la red.
- Permite realizar la configuración inicial del router.
- Es especialmente útil para recuperar el acceso cuando existen problemas de configuración.

**Inconvenientes:**
- Requiere acceso físico al dispositivo.
- Necesita un cable y un equipo conectado directamente.
- No resulta cómodo para administrar routers situados en ubicaciones remotas.

### 4. Acceso remoto mediante Telnet
Telnet permite acceder a la línea de comandos de un router a través de una conexión de red. A diferencia de la conexión de consola, no necesitamos estar físicamente junto al router. Basta con que el ordenador y el router tengan conectividad IP y que el servicio esté configurado.

#### 4.1. Características de Telnet
Telnet es un protocolo de acceso remoto que utiliza normalmente el puerto TCP 23. Su principal característica es que transmite la información sin cifrar. Esto significa que las credenciales y los comandos enviados pueden ser interceptados si alguien consigue capturar el tráfico de red. Por este motivo, **Telnet no se considera un método seguro para administrar dispositivos en redes reales**. Su utilización puede resultar útil en prácticas controladas, como las que realizaremos en Packet Tracer, para comprender el funcionamiento del acceso remoto.

#### 4.2. Requisitos para utilizar Telnet
Para establecer una conexión Telnet necesitamos:
- Que el router tenga una dirección IP configurada.
- Que exista conectividad entre el ordenador y el router.
- Que las líneas VTY permitan conexiones Telnet.
- Que se haya configurado un mecanismo de autenticación.

Las líneas VTY (Virtual Teletype) permiten establecer sesiones remotas mediante protocolos como Telnet o SSH.

#### 4.3. Configuración básica de Telnet
Supongamos que el router tiene configurada la dirección IP `192.168.10.1` en una de sus interfaces. Para habilitar el acceso Telnet mediante contraseña local de línea, podemos utilizar:

```text
Router> enable
Router# configure terminal
Router(config)# line vty 0 4
Router(config-line)# password cisco123
Router(config-line)# login
Router(config-line)# transport input telnet
Router(config-line)# exit
Router(config)# end
```

En este ejemplo:
- `line vty 0 4`: selecciona las líneas VTY 0 a 4.
- `password cisco123`: establece una contraseña para esas líneas.
- `login`: solicita la contraseña al iniciar la sesión.
- `transport input telnet`: permite conexiones Telnet.

La contraseña del ejemplo es únicamente didáctica y no debe utilizarse en entornos reales.

#### 4.4. Establecer una conexión Telnet
Desde un ordenador que tenga conectividad con el router podemos ejecutar:

```text
telnet 192.168.10.1
```

Si la configuración es correcta, el router solicitará la contraseña:

```text
Trying 192.168.10.1 ...
Password:
Router>
```

Una vez autenticados, podremos acceder a los diferentes modos de Cisco IOS.

#### 4.5. Ventajas e inconvenientes
**Ventajas:**
- Permite administrar el router desde otro equipo de la red.
- No requiere acceso físico al dispositivo.
- Es sencillo de configurar.
- Puede utilizarse para comprender el funcionamiento de las conexiones remotas.

**Inconvenientes:**
- No cifra las comunicaciones.
- Las contraseñas pueden viajar por la red sin protección.
- No es recomendable para administrar dispositivos en redes reales.

### 5. Acceso remoto seguro mediante SSH
SSH (Secure Shell) permite administrar un router de forma remota mediante una conexión cifrada. Es el método recomendado para sustituir a Telnet cuando necesitamos administrar dispositivos a través de una red. SSH utiliza normalmente el puerto TCP 22.

#### 5.1. Características de SSH
SSH proporciona mecanismos de seguridad que permiten:
- Cifrar la comunicación entre el ordenador y el router.
- Proteger las credenciales durante el proceso de autenticación.
- Evitar que los comandos transmitidos puedan leerse fácilmente mediante una captura de tráfico.
- Autenticar al dispositivo remoto mediante claves criptográficas.

#### 5.2. Requisitos para configurar SSH
Para habilitar SSH en un router Cisco necesitamos:
- Un nombre de dispositivo configurado.
- Un nombre de dominio.
- Un usuario local y su contraseña.
- Unas claves criptográficas RSA.
- Una dirección IP configurada en una interfaz.
- Líneas VTY configuradas para aceptar conexiones SSH.

#### 5.3. Configuración básica de SSH
Supongamos que queremos configurar el router con los siguientes datos:

| Parámetro | Valor |
|---|---|
| Nombre del router | R1 |
| Dominio | aula.local |
| Usuario | administrador |
| Dirección IP | 192.168.10.1 |
| Tipo de acceso | SSH |
| Versión SSH | 2 |

Ejecutamos los siguientes comandos:

```text
Router> enable
Router# configure terminal
Router(config)# hostname R1
R1(config)# ip domain-name aula.local
R1(config)# username administrador secret ClaveSegura123
R1(config)# crypto key generate rsa
```

Cuando el sistema solicite el tamaño de la clave RSA, podemos introducir, por ejemplo, 1024 bits si el dispositivo lo admite. En un entorno real debe utilizarse un tamaño y una configuración criptográfica adecuados a las recomendaciones actuales y a las capacidades del equipo. A continuación, habilitamos SSH versión 2:

```text
R1(config)# ip ssh version 2
```

Configuramos las líneas VTY:

```text
R1(config)# line vty 0 4
R1(config-line)# login local
R1(config-line)# transport input ssh
R1(config-line)# exit
R1(config)# end
```

Con `login local` indicamos que la autenticación debe realizarse utilizando los usuarios locales configurados en el router. Con `transport input ssh` permitimos conexiones SSH y evitamos que esas líneas acepten Telnet.

#### 5.4. Establecer una conexión SSH
Desde un ordenador con un cliente SSH podemos ejecutar:

```text
ssh -l administrador 192.168.10.1
```

El sistema solicitará la contraseña del usuario. Si la autenticación es correcta, accederemos a la línea de comandos:

```text
R1>
```

Desde este momento podremos administrar el router según los permisos y la configuración establecidos.

#### 5.5. Ventajas e inconvenientes
**Ventajas:**
- Cifra las comunicaciones.
- Protege las credenciales.
- Permite administrar routers de forma remota.
- Es el método recomendado frente a Telnet.

**Inconvenientes:**
- Requiere una configuración inicial.
- Necesita que el router disponga de una dirección IP accesible.
- Depende de que el sistema operativo del router admita SSH.

### 6. Acceso mediante interfaz web
Algunos routers permiten realizar su configuración mediante una interfaz web accesible desde un navegador. Este método es habitual en routers domésticos y en determinados equipos profesionales que incorporan herramientas de administración gráfica.

#### 6.1. Características de la administración web
Para acceder a la interfaz web necesitamos:
- Un router que disponga de administración web.
- Una dirección IP de administración.
- Un ordenador conectado a una red con acceso al router.
- Un navegador web.
- Las credenciales de administración.

El acceso suele realizarse mediante HTTP o HTTPS. Por ejemplo:

```text
http://192.168.1.1
```

O, preferiblemente cuando está disponible:

```text
https://192.168.1.1
```

#### 6.2. Funcionamiento
Una vez introducida la dirección IP en el navegador, aparecerá una página de autenticación. Después de introducir las credenciales, podremos acceder a las opciones de configuración disponibles. Dependiendo del fabricante y del modelo, podremos encontrar apartados como:
- Configuración de la conexión a Internet.
- Administración de interfaces LAN y WAN.
- Configuración del servicio DHCP.
- Configuración de redes inalámbricas.
- Gestión de usuarios y contraseñas.
- Reglas de filtrado y seguridad.
- Actualización del firmware.

<pre>
+-------------------------------------------+
|          ADMINISTRACIÓN DEL ROUTER        |
+-------------------------------------------+
|                                           |
|  Estado del dispositivo                   |
|  Configuración LAN                        |
|  Configuración WAN                        |
|  Servidor DHCP                            |
|  Red inalámbrica                          |
|  Seguridad                                |
|  Administración                           |
|                                           |
+-------------------------------------------+
</pre>

#### 6.3. Ventajas e inconvenientes
**Ventajas:**
- Presenta una interfaz gráfica sencilla.
- No es necesario memorizar comandos.
- Facilita la configuración de opciones habituales.
- Resulta adecuada para usuarios con poca experiencia en CLI.

**Inconvenientes:**
- No todos los routers disponen de interfaz web.
- Las opciones disponibles dependen del fabricante.
- Puede ofrecer menos posibilidades que la línea de comandos.
- Si se utiliza HTTP sin cifrar, las credenciales y la información transmitida pueden quedar expuestas.

En entornos profesionales es importante restringir el acceso a la administración web y utilizar HTTPS siempre que esté disponible y correctamente configurado.

### 7. Acceso mediante puerto AUX y otros métodos de administración
Además de los métodos anteriores, algunos routers Cisco incorporan un puerto AUX (Auxiliary) que permite establecer una conexión de administración mediante un módem u otro sistema de comunicación compatible.

#### 7.1. Puerto AUX
El puerto AUX permite acceder a la línea de comandos del router mediante una conexión serie. Tradicionalmente se ha utilizado para administrar dispositivos de forma remota a través de una línea telefónica y un módem. Sus características principales son:
- No necesita utilizar una conexión Ethernet para establecer la sesión.
- Puede permitir la administración cuando la conectividad de red no está disponible.
- Requiere hardware y configuración compatibles.
- Su utilización depende del modelo del router.

#### 7.2. Comparación de los métodos de acceso

| Método | Medio de acceso | Requiere dirección IP | Seguridad |
|---|---|---|---|
| Consola | Cable conectado directamente | No | Depende de la protección física y de la configuración de autenticación |
| Telnet | Red IP | Sí | Baja: no cifra la comunicación |
| SSH | Red IP | Sí | Alta si está correctamente configurado |
| Interfaz web | Navegador y red IP | Sí | Depende de HTTP/HTTPS y de su configuración |
| AUX | Conexión serie o módem compatible | No necesariamente | Depende del sistema de comunicación y autenticación |

#### 7.3. ¿Qué método debemos utilizar?
La elección depende de la situación:
- **Primera configuración:** conexión de consola, porque todavía puede no existir una dirección IP configurada.
- **Administración remota habitual:** SSH, porque proporciona comunicaciones cifradas.
- **Prácticas de aprendizaje:** consola, Telnet y SSH permiten conocer diferentes formas de administración.
- **Administración doméstica:** interfaz web, si el router dispone de ella.
- **Acceso alternativo mediante conexión serie:** puerto AUX, cuando el equipo y la infraestructura lo permiten.

En redes profesionales debemos evitar Telnet y otros mecanismos que transmitan credenciales sin cifrar.

### 8. Seguridad y buenas prácticas en el acceso al router
Un router es un dispositivo fundamental para el funcionamiento de una red. Si una persona no autorizada consigue acceder a su configuración, podría modificar rutas, deshabilitar interfaces, cambiar las contraseñas o alterar las reglas de seguridad. Por este motivo, es imprescindible proteger los diferentes métodos de administración.

#### 8.1. Proteger el acceso por consola
Podemos configurar una contraseña para el acceso mediante consola:

```text
Router# configure terminal
Router(config)# line console 0
Router(config-line)# password Consola123
Router(config-line)# login
Router(config-line)# exit
```

De esta forma, el router solicitará la contraseña cuando alguien intente acceder mediante el puerto de consola. En entornos reales también debemos proteger físicamente el dispositivo y limitar el acceso al armario o sala donde esté instalado.

#### 8.2. Utilizar usuarios locales
Es recomendable crear usuarios individuales para administrar el router:

```text
Router(config)# username administrador secret ClaveSegura123
```

El comando `secret` almacena la contraseña utilizando un mecanismo de protección, en lugar de guardarla como texto directamente visible en la configuración.

#### 8.3. Utilizar SSH en lugar de Telnet
Siempre que sea posible, debemos utilizar SSH para las conexiones remotas. Una configuración habitual de las líneas VTY sería:

```text
Router(config)# line vty 0 4
Router(config-line)# login local
Router(config-line)# transport input ssh
```

De esta forma, las líneas VTY utilizarán los usuarios locales y solamente aceptarán conexiones SSH.

#### 8.4. Limitar los accesos de administración
También es recomendable:
- Permitir la administración únicamente desde redes autorizadas.
- Utilizar contraseñas robustas y diferentes para cada dispositivo.
- Evitar compartir las credenciales entre usuarios.
- Deshabilitar los servicios de administración que no se utilicen.
- Mantener actualizado el sistema operativo del router.
- Realizar copias de seguridad de la configuración.

#### 8.5. Comprobar la configuración de acceso
Podemos utilizar diferentes comandos para comprobar el estado del dispositivo y sus líneas de administración:

```text
Router# show running-config
Router# show users
Router# show ip interface brief
Router# show line
```

> **Importante:** las contraseñas utilizadas en los ejemplos son ficticias y únicamente tienen una finalidad didáctica. En una instalación real deben emplearse credenciales seguras.

### 9. Comparación y selección del método de acceso adecuado
A lo largo de esta unidad hemos estudiado diferentes formas de acceder a un router. Aunque todas permiten administrar el dispositivo, no son equivalentes. La elección dependerá de la ubicación del administrador, del estado de la red, de las características del router y de los requisitos de seguridad.

#### 9.1. Tabla comparativa

| Característica | Consola | Telnet | SSH | Web | AUX |
|---|---|---|---|---|---|
| Acceso físico directo | Sí | No | No | No | Según instalación |
| Necesita IP configurada | No | Sí | Sí | Sí | No necesariamente |
| Administración remota | No directamente | Sí | Sí | Sí | Sí, con infraestructura compatible |
| Cifrado de la comunicación | No de forma inherente | No | Sí | Con HTTPS | Depende del sistema |
| Uso habitual | Configuración inicial | Prácticas o redes controladas | Administración profesional | Routers con interfaz gráfica | Casos específicos |

#### 9.2. Situaciones habituales
**Situación 1. Router recién instalado**
El router acaba de salir de su embalaje y todavía no tiene ninguna dirección IP configurada. El método más adecuado es la conexión de consola, ya que no depende de la conectividad de red.

**Situación 2. Router situado en otra planta del edificio**
El router ya tiene configurada una dirección IP y existe conectividad entre el ordenador del administrador y el dispositivo. El método recomendado es SSH, porque permite administrar el router de forma remota y segura.

**Situación 3. Práctica de administración remota**
El alumnado necesita aprender cómo funciona una conexión Telnet. Puede utilizarse en un entorno de laboratorio controlado, siempre que se comprenda que no cifra las comunicaciones.

**Situación 4. Router doméstico**
Un usuario quiere cambiar la contraseña de la red Wi-Fi o modificar la configuración DHCP. Si el fabricante ofrece una interfaz web, puede utilizarla desde un navegador.

**Situación 5. Pérdida de conectividad**
Un router deja de responder a través de la red y no es posible acceder mediante SSH. Si se dispone de acceso físico, la conexión de consola permite intentar diagnosticar y recuperar el dispositivo.

#### 9.3. Ideas fundamentales
Debemos recordar los siguientes conceptos:
1. La conexión de consola es especialmente importante durante la configuración inicial.
2. Telnet permite administrar un router remotamente, pero no cifra la comunicación.
3. SSH permite administrar el router de forma remota mediante una conexión cifrada.
4. La interfaz web facilita la administración mediante herramientas gráficas.
5. El puerto AUX proporciona una alternativa de administración en determinados modelos.
6. Para modificar la configuración de Cisco IOS debemos acceder al modo de configuración correspondiente.
7. La administración remota debe protegerse mediante autenticación y mecanismos de comunicación seguros.

### 10. Caso práctico: Métodos de acceso al modo de configuración del router
Una empresa de informática ha incorporado un router Cisco para gestionar la comunicación entre su red local y otras redes. El administrador de sistemas debe realizar la configuración inicial del dispositivo y posteriormente permitir que otros técnicos puedan administrarlo de forma remota. El router todavía no tiene configurado ningún método de acceso remoto. Por tanto, el administrador deberá conocer las diferentes formas de acceder al dispositivo y seleccionar la más adecuada según las circunstancias.

#### Información del dispositivo
El router dispone de las siguientes características:

| Elemento | Características |
|---|---|
| Modelo | Cisco 2911 |
| Nombre inicial | Router |
| Puerto de consola | Console |
| Interfaces de red | GigabitEthernet 0/0 y 0/1 |
| Acceso remoto inicial | No configurado |
| Sistema operativo | Cisco IOS |

La empresa dispone de un ordenador portátil con puerto USB y un cable de consola compatible con el router.

#### Situación 1: configuración inicial mediante consola
El administrador recibe el router recién instalado. Como todavía no tiene dirección IP ni configuración de acceso remoto, debe conectarse físicamente al dispositivo. Responde a las siguientes cuestiones:
1. ¿Qué método de acceso debería utilizar el administrador?
2. ¿Qué puerto del router debe utilizar?
3. ¿Qué cable necesita para conectar el ordenador al router?
4. ¿Qué programa puede utilizar desde el ordenador para establecer la conexión?
5. ¿Es necesario que el router tenga una dirección IP configurada para utilizar este método?
6. ¿Qué ventajas ofrece este método durante la configuración inicial?

#### Situación 2: acceso remoto mediante Telnet
Una vez configurado el router, la empresa quiere que los técnicos puedan administrarlo desde otros equipos de la red local. Uno de los técnicos propone utilizar Telnet porque permite acceder al router sin necesidad de desplazarse físicamente hasta él. Responde a las siguientes cuestiones:
1. ¿Qué diferencia existe entre acceder mediante consola y hacerlo mediante Telnet?
2. ¿Qué necesita tener configurado el router para permitir conexiones Telnet?
3. ¿Qué protocolo de transporte utiliza Telnet?
4. ¿Qué puerto utiliza habitualmente?
5. ¿Qué problema de seguridad presenta Telnet?
6. ¿Recomendarías utilizarlo en una red empresarial? Justifica tu respuesta.

#### Situación 3: acceso remoto mediante SSH
El responsable de seguridad informática revisa la propuesta anterior y decide que los técnicos deben utilizar SSH en lugar de Telnet. Responde a las siguientes cuestiones:
1. ¿Qué ventajas ofrece SSH frente a Telnet?
2. ¿Qué protocolo de transporte utiliza SSH?
3. ¿Qué puerto utiliza habitualmente?
4. ¿Por qué es importante cifrar las comunicaciones de administración?
5. ¿Qué información debe configurar el administrador para habilitar SSH en un router Cisco?
6. ¿Qué programa puede utilizar un técnico para conectarse mediante SSH?

#### Situación 4: administración mediante interfaz web
Otro técnico propone utilizar un navegador web para administrar el router, ya que considera que resulta más sencillo que utilizar comandos. Responde a las siguientes cuestiones:
1. ¿En qué consiste la administración mediante interfaz web?
2. ¿Qué diferencia existe entre administrar el router mediante una interfaz web y hacerlo mediante CLI?
3. ¿Qué protocolo puede utilizarse para acceder a la interfaz web?
4. ¿Qué ventaja puede ofrecer una interfaz gráfica a un administrador principiante?
5. ¿Qué precauciones de seguridad deben adoptarse si se habilita la administración web?
6. ¿Todos los routers Cisco ofrecen necesariamente las mismas posibilidades de administración web?

#### Seguridad de los métodos de acceso
La empresa quiere establecer una política de administración de sus routers para evitar accesos no autorizados. Elabora una propuesta que responda a las siguientes cuestiones:
1. ¿Qué método utilizarías para realizar la configuración inicial?
2. ¿Qué método utilizarías para la administración remota habitual?
3. ¿Por qué debería evitarse Telnet?
4. ¿Qué medidas adicionales aplicarías para proteger el acceso al router?
5. ¿Qué ventajas tiene limitar la administración remota a determinados equipos o redes?