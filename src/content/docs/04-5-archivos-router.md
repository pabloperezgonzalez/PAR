---
title: 🧮 UP4.5. Archivos de configuración y comandos para gestionarlos - CE4.e)
---

### RA4. Administra las funciones básicas de un «router» estableciendo opciones de configuración para su integración en la red.

| Criterio de evaluación | Tipo | Ponderación |
|:-----------|:-----:|:-----:|
| e) Se han identificado los archivos que guardan la configuración del router y se han gestionado mediante los comandos correspondientes. | Práctico | 10 % |

### 1. Introducción
Un router necesita almacenar información sobre su configuración para poder funcionar correctamente. Esta información incluye parámetros como el nombre del dispositivo, las direcciones IP de sus interfaces, las rutas, las contraseñas y los servicios de red que tiene habilitados. En los criterios anteriores hemos aprendido a acceder a un router Cisco, identificar las etapas de su secuencia de arranque y utilizar comandos para configurarlo y administrarlo.

Ahora vamos a estudiar **dónde almacena el router su configuración, qué archivos utiliza y cómo podemos gestionarlos mediante comandos de Cisco IOS**. La gestión de los archivos de configuración es fundamental para un administrador de sistemas porque permite:
- Consultar la configuración que está utilizando el router.
- Guardar los cambios realizados.
- Recuperar una configuración después de un reinicio.
- Realizar copias de seguridad.
- Restaurar configuraciones anteriores.
- Transferir archivos entre el router y otros dispositivos.
- Evitar la pérdida de información ante errores o fallos.

Trabajaremos con routers Cisco en Cisco Packet Tracer, utilizando principalmente los comandos de administración de archivos de Cisco IOS. Es importante recordar que la organización de los archivos y las ubicaciones de almacenamiento pueden variar según el modelo del router y su versión de IOS. En esta unidad nos centraremos en los conceptos y comandos habituales de los routers Cisco utilizados en nuestras prácticas.

### 2. Memorias y ubicaciones donde se almacena la configuración
Antes de estudiar los archivos de configuración, debemos recordar las memorias que intervienen en el funcionamiento de un router. Como vimos en el criterio c) cada tipo de memoria tiene una función específica durante el arranque y el funcionamiento del dispositivo.

#### 2.1. Memoria RAM
La RAM es una memoria volátil. Esto significa que pierde su contenido cuando el router se apaga o se reinicia. Entre la información que almacena encontramos:
- El sistema operativo IOS en ejecución.
- La configuración activa del router.
- Las tablas de encaminamiento.
- Las tablas ARP.
- Información temporal utilizada por los procesos del dispositivo.

La configuración activa se denomina: `running-config`

Cuando modificamos un parámetro del router desde la CLI, normalmente estamos modificando esta configuración.

#### 2.2. Memoria NVRAM
La NVRAM es una memoria no volátil que conserva su contenido aunque el router se apague. En los routers Cisco tradicionales se utiliza para almacenar la configuración de inicio: `startup-config`

Este archivo contiene los parámetros que el router debe recuperar durante el siguiente proceso de arranque. Por tanto, permite conservar los cambios realizados y guardados por el administrador.

#### 2.3. Memoria Flash
La memoria Flash es un almacenamiento no volátil que permite guardar archivos de forma permanente. Habitualmente contiene:
- La imagen del sistema operativo IOS.
- Archivos auxiliares del dispositivo.
- Otros archivos necesarios para su funcionamiento.

También puede utilizarse para almacenar copias de seguridad de la configuración.

#### 2.4. Resumen de las memorias

| Memoria | Tipo | Información principal |
|---|---|---|
| RAM | Volátil | IOS en ejecución, configuración activa y datos temporales. |
| NVRAM | No volátil | Configuración de inicio (`startup-config`). |
| Flash | No volátil | Imagen IOS y otros archivos. |
| ROM | No volátil | Código de inicio, diagnóstico y Bootstrap. |

#### 2.5. Relación con la secuencia de arranque
Durante el arranque del router se producen dos operaciones importantes:
1. IOS se localiza y se carga en la memoria RAM.
2. La configuración de inicio almacenada habitualmente en NVRAM se carga en RAM para convertirse en la configuración activa.

Podemos representarlo así:

```text
             MEMORIA NVRAM
          +------------------+
          |                  |
          |  startup-config  |
          |                  |
          +--------+---------+
                   |
                   | Carga al arrancar
                   v
             MEMORIA RAM
          +------------------+
          |                  |
          |  running-config  |
          |                  |
          +------------------+
```

Es importante comprender que `running-config` y `startup-config` representan dos estados de la configuración del router que pueden ser diferentes.

### 3. Archivo running-config: configuración activa
El archivo `running-config` contiene la configuración que el router está utilizando actualmente. Se almacena en la memoria RAM y se modifica cuando realizamos cambios desde la línea de comandos.

#### 3.1. ¿Qué información contiene?
La configuración activa puede incluir:
- Nombre del router.
- Contraseñas y usuarios.
- Direcciones IP de las interfaces.
- Configuración de acceso por consola.
- Configuración de acceso remoto mediante SSH o Telnet.
- Rutas estáticas.
- Configuración del servicio DHCP.
- Listas de control de acceso (ACL).
- Otros parámetros de funcionamiento.

Por tanto, es una representación de la configuración que está aplicando el router en ese momento.

#### 3.2. Consultar running-config
Para consultar la configuración activa utilizamos:

```text
R1# show running-config
```

El router mostrará información similar a la siguiente:

```text
Building configuration...

Current configuration : ...

!
version 15.2
!
hostname R1-AULA
!
enable secret ...
!
interface GigabitEthernet0/0
 description Conexion con SW-01
 ip address 192.168.10.1 255.255.255.0
 no shutdown
!
line console 0
 password ...
 login
!
line vty 0 4
 login local
 transport input ssh
!
end
```

El contenido exacto dependerá de la configuración realizada y de la versión de IOS.

#### 3.3. Modificar running-config
Cuando accedemos al modo de configuración global y ejecutamos comandos, los cambios se aplican a la configuración activa. Por ejemplo, para modificar el nombre del router:

```text
R1-AULA# configure terminal
R1-AULA(config)# hostname R1-CENTRO
R1-CENTRO(config)#
```

Si consultamos de nuevo la configuración:

```text
R1-CENTRO# show running-config
```

Veremos que el nombre del dispositivo ha cambiado.

#### 3.4. Características de running-config

| Característica | Descripción |
|---|---|
| Ubicación | RAM. |
| Tipo de memoria | Volátil. |
| Contenido | Configuración activa. |
| Se modifica al configurar el router | Sí. |
| Se conserva al apagar el router | No, salvo que se guarde previamente en almacenamiento no volátil. |

#### 3.5. ¿Qué ocurre si apagamos el router?
Si modificamos la configuración activa y apagamos el dispositivo sin guardar los cambios, podemos perder las modificaciones realizadas. Por ejemplo, si cambiamos el nombre del router pero no guardamos la configuración, al reiniciarlo podría recuperar el nombre anterior almacenado en `startup-config`. Por este motivo, es fundamental guardar los cambios cuando hemos comprobado que la configuración es correcta.

### 4. Archivo startup-config: configuración de inicio
El archivo `startup-config` contiene la configuración que el router recuperará durante su proceso de arranque. En los routers Cisco tradicionales se almacena en la memoria NVRAM.

#### 4.1. ¿Qué información contiene?
Puede incluir los mismos tipos de parámetros que encontramos en `running-config`:
- Nombre del dispositivo.
- Direcciones IP.
- Configuración de interfaces.
- Contraseñas y usuarios.
- Rutas estáticas.
- Configuración DHCP.
- Configuración de acceso remoto.
- Listas de control de acceso.

La diferencia principal es que `startup-config` representa la configuración guardada para el próximo arranque.

#### 4.2. Consultar startup-config
Para consultar la configuración de inicio utilizamos:

```text
R1# show startup-config
```

El router mostrará el contenido almacenado en NVRAM. Si todavía no se ha guardado ninguna configuración, puede mostrar un mensaje indicando que no existe un archivo de configuración de inicio.

#### 4.3. Guardar la configuración activa
Cuando modificamos la configuración del router, los cambios se aplican inicialmente en `running-config`. Para conservarlos debemos copiarlos a `startup-config`. El comando es:

```text
R1# copy running-config startup-config
```

También podemos utilizar:

```text
R1# write memory
```

En los equipos compatibles, ambos comandos permiten guardar la configuración activa para futuros arranques.

#### 4.4. Ejemplo de funcionamiento
Supongamos que tenemos un router llamado `R1`. Inicialmente, su configuración de inicio contiene:

```text
hostname R1
```

Modificamos el nombre:

```text
R1# configure terminal
R1(config)# hostname R1-AULA
R1-AULA(config)# end
```

Ahora tenemos:
- `running-config`: contiene `hostname R1-AULA`.
- `startup-config`: todavía contiene `hostname R1`.

Si reiniciamos el router sin guardar los cambios, recuperará la configuración anterior. Para conservar el nuevo nombre ejecutamos:

```text
R1-AULA# copy running-config startup-config
```

Ahora ambas configuraciones contienen el nuevo nombre.

#### 4.5. Características de startup-config

| Característica | Descripción |
|---|---|
| Ubicación habitual | NVRAM. |
| Tipo de memoria | No volátil. |
| Contenido | Configuración guardada para el arranque. |
| Se modifica al configurar el router | No directamente en una configuración tradicional. |
| Se modifica al guardar los cambios | Sí. |
| Se conserva al apagar el router | Sí. |

### 5. Diferencias entre running-config y startup-config
Los dos archivos son fundamentales para la administración del router, pero tienen funciones diferentes.

#### 5.1. Comparación

| Característica | running-config | startup-config |
|---|---|---|
| Función | Configuración activa. | Configuración guardada para el arranque. |
| Ubicación habitual | RAM. | NVRAM. |
| Tipo de memoria | Volátil. | No volátil. |
| Se modifica al ejecutar comandos de configuración | Sí. | No directamente. |
| Se pierde al apagar el router | Sí. | No. |
| Comando de consulta | `show running-config` | `show startup-config` |

#### 5.2. Ejemplo práctico de diferencias
Supongamos que el router tiene configurada la dirección IP `192.168.10.1` en su interfaz GigabitEthernet 0/0. El administrador modifica esa dirección:

```text
R1# configure terminal
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# ip address 192.168.20.1 255.255.255.0
R1(config-if)# end
```

Ahora la configuración activa contiene:

```text
ip address 192.168.20.1 255.255.255.0
```

Pero si no hemos guardado los cambios, la configuración de inicio puede seguir conteniendo:

```text
ip address 192.168.10.1 255.255.255.0
```

Podemos comprobarlo con:

```text
R1# show running-config
R1# show startup-config
```

#### 5.3. Flujo de trabajo recomendado
Una forma correcta de trabajar es:
1. Consultar la configuración actual.
2. Realizar los cambios necesarios.
3. Comprobar que los cambios funcionan.
4. Guardar la configuración.
5. Verificar que los cambios aparecen en `startup-config`.

El proceso puede representarse así:

```text
      CONFIGURACIÓN INICIAL
                |
                v
       running-config
                |
                | Modificaciones
                v
       NUEVA CONFIGURACIÓN
                |
                | Comprobación
                v
       copy running-config
          startup-config
                |
                v
       CONFIGURACIÓN GUARDADA
```

#### 5.4. ¿Cuándo debemos guardar?
Debemos guardar la configuración cuando:
- Hemos terminado una modificación.
- Hemos comprobado que la conectividad funciona.
- Hemos configurado correctamente una nueva interfaz.
- Hemos añadido rutas estáticas.
- Hemos configurado un servicio DHCP.
- Hemos aplicado reglas de seguridad.
- Queremos conservar los cambios para el siguiente arranque.

No es recomendable guardar una configuración sin haber comprobado previamente que funciona correctamente.

### 6. Gestión de archivos en la memoria Flash
Además de `running-config` y `startup-config`, los routers Cisco pueden utilizar la memoria Flash para almacenar imágenes del sistema operativo y otros archivos. También podemos utilizarla para guardar copias de seguridad de la configuración.

#### 6.1. Consultar el contenido de la memoria Flash
Para consultar los archivos almacenados en la memoria Flash utilizamos:

```text
R1# dir flash:
```

En algunos dispositivos también puede utilizarse:

```text
R1# show flash:
```

El resultado dependerá del modelo y del contenido de la memoria. Podemos encontrar archivos como:

```text
Directory of flash:/

c2900-universalk9-mz.SPA...
backup-config.cfg
other-file.txt
```

El nombre de la imagen IOS y los archivos disponibles varían según el dispositivo.

#### 6.2. Consultar el espacio disponible
El comando:

```text
R1# dir flash:
```

puede mostrar información sobre el espacio ocupado y disponible. Esta información es importante cuando necesitamos guardar una copia de seguridad o incorporar una nueva imagen del sistema operativo.

#### 6.3. Guardar una copia de la configuración en Flash
Podemos utilizar el comando `copy` para guardar una copia de la configuración activa en un archivo de la memoria Flash. Por ejemplo:

```text
R1# copy running-config flash:
```

El router solicitará un nombre para el archivo de destino. Podemos introducir:

```text
backup-R1.cfg
```

También podemos especificar directamente el destino:

```text
R1# copy running-config flash:backup-R1.cfg
```

Si el dispositivo admite esta operación, se creará una copia de la configuración activa en la memoria Flash.

#### 6.4. Consultar el archivo de copia de seguridad
Para comprobar que el archivo existe podemos utilizar:

```text
R1# dir flash:
```

Para visualizar su contenido, si el sistema de archivos y la versión de IOS lo permiten, podemos utilizar:

```text
R1# more flash:backup-R1.cfg
```

De esta forma podemos comprobar qué configuración contiene la copia.

#### 6.5. Importancia de las copias de seguridad
Guardar una copia de la configuración en Flash puede ser útil para recuperar información si se producen errores. Sin embargo, debemos recordar que la memoria Flash está dentro del propio router. Si el dispositivo sufre un fallo físico o se pierde, también podríamos perder esa copia. En entornos reales es recomendable conservar copias adicionales en un servidor o en otro sistema de almacenamiento externo.

### 7. Copias de seguridad y transferencia de configuraciones mediante TFTP
Una buena práctica de administración consiste en guardar copias de seguridad fuera del router. Para ello podemos utilizar protocolos de transferencia de archivos como TFTP.

#### 7.1. ¿Qué es TFTP?
TFTP (*Trivial File Transfer Protocol*) es un protocolo sencillo que permite transferir archivos entre dispositivos de una red. Utiliza normalmente UDP y el puerto 69 para iniciar las transferencias. En la administración de routers Cisco puede utilizarse para:
- Copiar configuraciones desde el router a un servidor.
- Recuperar configuraciones almacenadas en un servidor.
- Transferir imágenes del sistema operativo, si el dispositivo lo permite.
- Mantener copias de seguridad centralizadas.

TFTP no cifra las comunicaciones ni proporciona autenticación robusta. Por tanto, debe utilizarse en redes controladas y protegidas.

#### 7.2. Preparar un servidor TFTP
En Cisco Packet Tracer podemos añadir un servidor y activar el servicio TFTP. Por ejemplo, utilizaremos:

| Parámetro | Valor |
|---|---|
| Nombre del servidor | SRV-TFTP |
| Dirección IP | 192.168.10.100 |
| Máscara | 255.255.255.0 |
| Puerta de enlace | 192.168.10.1 |
| Servicio | TFTP activado |

El servidor debe estar conectado a una red desde la que el router pueda alcanzarlo.

#### 7.3. Comprobar la conectividad
Antes de transferir archivos debemos comprobar que el router puede comunicarse con el servidor. Ejecutamos:

```text
R1# ping 192.168.10.100
```

Si recibimos respuestas, existe conectividad IP entre ambos dispositivos. Si no funciona, debemos revisar:
- La dirección IP del servidor.
- La máscara de red.
- La puerta de enlace.
- El cableado.
- El estado de las interfaces.
- La configuración de red del router.

#### 7.4. Copiar la configuración al servidor TFTP
Para enviar una copia de la configuración activa al servidor utilizamos:

```text
R1# copy running-config tftp:
```

El router solicitará la dirección IP del servidor:

```text
Address or name of remote host []? 192.168.10.100
```

Después solicitará el nombre del archivo:

```text
Destination filename [R1-confg]? R1-backup.cfg
```

Si la transferencia se realiza correctamente, aparecerá un mensaje de confirmación. También podemos copiar la configuración de inicio:

```text
R1# copy startup-config tftp:
```

De esta forma podemos guardar una copia de la configuración que el router utilizará en el siguiente arranque.

#### 7.5. Recuperar una configuración desde TFTP
Si necesitamos recuperar una configuración almacenada en el servidor, podemos copiarla a la configuración activa:

```text
R1# copy tftp: running-config
```

El router solicitará:
- La dirección IP del servidor.
- El nombre del archivo que queremos recuperar.

Debemos tener cuidado: al copiar una configuración sobre `running-config`, IOS puede combinar los comandos recibidos con la configuración activa, en lugar de sustituirla completamente. Por ello, antes de restaurar una configuración debemos conocer el procedimiento adecuado para el dispositivo y comprobar el resultado.

#### 7.6. Tabla resumen de transferencias

| Comando | Función |
|---|---|
| `copy running-config tftp:` | Copia la configuración activa al servidor TFTP. |
| `copy startup-config tftp:` | Copia la configuración de inicio al servidor TFTP. |
| `copy tftp: running-config` | Incorpora una configuración del servidor a la configuración activa. |
| `copy tftp: startup-config` | Copia una configuración del servidor a la configuración de inicio, en equipos compatibles. |

La disponibilidad de estas operaciones depende del dispositivo, la versión de IOS y las funciones implementadas en Packet Tracer.

### 8. Restauración, borrado y gestión de la configuración
Además de guardar copias de seguridad, debemos saber cómo recuperar una configuración y cómo eliminarla cuando sea necesario. Estas operaciones deben realizarse con precaución, ya que un error puede dejar el router sin la configuración necesaria para funcionar.

#### 8.1. Restaurar una configuración desde Flash
Si tenemos una copia de seguridad en Flash, podemos copiarla a la configuración activa:

```text
R1# copy flash:backup-R1.cfg running-config
```

El resultado dependerá del contenido del archivo y de la forma en la que IOS procese la configuración. Después debemos comprobar el resultado:

```text
R1# show running-config
```

Si la configuración es correcta y queremos conservarla después de reiniciar:

```text
R1# copy running-config startup-config
```

#### 8.2. Restaurar una configuración desde TFTP
Si tenemos una copia guardada en un servidor TFTP:

```text
R1# copy tftp: running-config
```

Introducimos la dirección IP del servidor y el nombre del archivo. Una vez finalizada la transferencia, debemos revisar la configuración y comprobar que las interfaces y los servicios funcionan correctamente.

#### 8.3. Borrar la configuración de inicio
En los routers Cisco tradicionales podemos eliminar la configuración de inicio mediante:

```text
R1# erase startup-config
```

En algunos modelos también puede utilizarse:

```text
R1# write erase
```

Estos comandos eliminan la configuración guardada para el siguiente arranque. No debemos confundir esta operación con la eliminación inmediata de `running-config`. La configuración activa puede continuar en RAM hasta que se reinicie el dispositivo o se modifique manualmente.

#### 8.4. Reiniciar el router después de borrar la configuración
Para iniciar el router sin la configuración de inicio anterior podemos utilizar:

```text
R1# reload
```

Si el router solicita confirmación, debemos comprobar que realmente queremos reiniciarlo. Después del reinicio, si no existe otra configuración de inicio válida, el dispositivo puede iniciar el asistente de configuración inicial.

#### 8.5. Precauciones antes de borrar o restaurar
Antes de realizar operaciones de borrado o restauración debemos:
1. Comprobar qué archivo estamos modificando.
2. Verificar que disponemos de una copia de seguridad.
3. Identificar si el comando afecta a `running-config` o a `startup-config`.
4. Comprobar que tenemos acceso al router después de la operación.
5. Evitar borrar archivos de IOS o de funcionamiento del dispositivo.
6. Guardar la configuración únicamente cuando hayamos verificado que es correcta.

> **Importante:** nunca debemos utilizar comandos como `erase startup-config` o `reload` en un router en producción sin autorización y sin conocer sus consecuencias.

### 9. Buenas prácticas para gestionar los archivos de configuración
La gestión de archivos es una tarea habitual de los administradores de redes. Una configuración incorrecta puede provocar la pérdida de conectividad o impedir que el router funcione correctamente después de reiniciarse. Por ello, debemos seguir unas pautas de trabajo.

#### 9.1. Consultar antes de modificar
Antes de realizar cambios debemos conocer el estado del dispositivo. Podemos utilizar:

```text
R1# show running-config
R1# show startup-config
R1# show version
R1# show ip interface brief
```

Estos comandos permiten conocer la configuración activa, la configuración guardada, la versión del sistema operativo y el estado de las interfaces.

#### 9.2. Guardar copias de seguridad
Antes de realizar modificaciones importantes es recomendable guardar una copia de seguridad. Podemos utilizar la memoria Flash:

```text
R1# copy running-config flash:backup-R1.cfg
```

O un servidor TFTP:

```text
R1# copy running-config tftp:
```

Las copias deben tener nombres claros y permitir identificar el dispositivo y la fecha de creación. Por ejemplo:
- `R1-backup-inicial.cfg`
- `R1-backup-2026-11-26.cfg`
- `R1-backup-antes-ACL.cfg`

#### 9.3. Comprobar los cambios antes de guardarlos
No debemos guardar automáticamente cualquier modificación. Primero debemos comprobar:
- Que las interfaces están correctamente configuradas.
- Que existe conectividad.
- Que el acceso administrativo sigue funcionando.
- Que las rutas son correctas.
- Que los servicios configurados funcionan.

Una vez realizadas las comprobaciones, podemos guardar:

```text
R1# copy running-config startup-config
```

#### 9.4. Mantener copias externas
Una copia almacenada en el propio router no protege frente a todos los problemas. Por ejemplo, si se produce una avería física en el dispositivo, podríamos perder los archivos almacenados en su memoria Flash. Por ello, en redes reales es recomendable mantener copias externas en servidores o sistemas de almacenamiento centralizados.

#### 9.5. Documentar las configuraciones
Es recomendable documentar:
- Nombre del router.
- Dirección IP de administración.
- Interfaces utilizadas.
- Redes conectadas.
- Fecha de la copia de seguridad.
- Cambios realizados.
- Ubicación de los archivos de respaldo.

Esta documentación facilita las tareas de mantenimiento y recuperación.

#### 9.6. Resumen de los comandos más importantes

| Comando | Función |
|---|---|
| `show running-config` | Consulta la configuración activa. |
| `show startup-config` | Consulta la configuración de inicio. |
| `copy running-config startup-config` | Guarda la configuración activa. |
| `copy running-config flash:archivo.cfg` | Guarda una copia en Flash. |
| `dir flash:` | Consulta los archivos de Flash. |
| `more flash:archivo.cfg` | Muestra el contenido de un archivo, si está disponible. |
| `copy running-config tftp:` | Envía la configuración activa a un servidor TFTP. |
| `copy startup-config tftp:` | Envía la configuración de inicio a un servidor TFTP. |
| `copy tftp: running-config` | Recupera una configuración desde TFTP hacia la configuración activa. |
| `erase startup-config` | Elimina la configuración de inicio. |
| `reload` | Reinicia el router. |

### 10. Actividad práctica con Cisco Packet Tracer: gestión de archivos de configuración
En esta actividad aprenderemos a consultar, guardar, comparar, respaldar y restaurar los archivos de configuración de un router Cisco. Continuaremos utilizando la infraestructura que hemos construido en el criterio d) del RA4. La actividad permitirá practicar las operaciones de administración de archivos que serán necesarias cuando configuremos rutas estáticas, DHCP y ACL.

#### Recuperar la topología anterior
Abre el archivo de Packet Tracer utilizado en el criterio d). La topología debe incluir:
- Router `R1-AULA`.
- Switch `SW-01`.
- Ordenador `PC01-NombreApellido`.
- Conexión entre el router y el switch.
- Conexión entre el switch y el ordenador.
- Acceso por consola y SSH.

La configuración inicial debe conservar:

| Parámetro | Valor |
|---|---|
| Router | R1-AULA |
| Interfaz LAN | GigabitEthernet 0/0 |
| IP del router | 192.168.10.1/24 |
| IP del PC | 192.168.10.10/24 |
| Puerta de enlace del PC | 192.168.10.1 |
| Usuario local | alumno |
| Acceso remoto | SSH |

Si has utilizado otro nombre de archivo en la práctica anterior, abre el último archivo guardado con la configuración de R1-AULA.

#### Consultar los archivos de configuración
Accede al router mediante consola o SSH. Entra en el modo privilegiado:

```text
R1-AULA> enable
```

Consulta la configuración activa:

```text
R1-AULA# show running-config
```

Consulta la configuración de inicio:

```text
R1-AULA# show startup-config
```

Compara ambas configuraciones. A continuación, consulta el contenido de la memoria Flash:

```text
R1-AULA# dir flash:
```

Identifica los archivos que aparecen y localiza, si existe, la imagen del sistema operativo.

#### Modificar la configuración activa
Vamos a modificar temporalmente el nombre del router para comprobar las diferencias entre los dos archivos. Ejecuta:

```text
R1-AULA# configure terminal
R1-AULA(config)# hostname R1-PRUEBA
R1-PRUEBA(config)# end
```

Consulta de nuevo la configuración activa:

```text
R1-PRUEBA# show running-config
```

Después consulta la configuración de inicio:

```text
R1-PRUEBA# show startup-config
```

Comprueba que el nombre puede ser diferente en ambos archivos, porque todavía no hemos guardado el cambio.

#### Guardar los cambios en startup-config
Ahora vamos a conservar el nuevo nombre. Ejecuta:

```text
R1-PRUEBA# copy running-config startup-config
```

Comprueba que la configuración de inicio contiene el nuevo nombre:

```text
R1-PRUEBA# show startup-config
```

Compara de nuevo ambos archivos:

```text
R1-PRUEBA# show running-config
R1-PRUEBA# show startup-config
```

Comprueba que las modificaciones realizadas se han guardado.

#### Crear una copia de seguridad en Flash
Ahora vamos a guardar una copia de la configuración activa en la memoria Flash. Ejecuta:

```text
R1-PRUEBA# copy running-config flash:backup-R1.cfg
```

Si el dispositivo solicita un nombre de archivo, introduce:

```text
backup-R1.cfg
```

Consulta el contenido de Flash:

```text
R1-PRUEBA# dir flash:
```

Comprueba que aparece el archivo de copia de seguridad. Si el modelo de Packet Tracer lo permite, visualiza su contenido:

```text
R1-PRUEBA# more flash:backup-R1.cfg
```

#### Configurar un servidor TFTP y realizar una copia externa
Añade un servidor al escenario y conéctalo al switch `SW-01`. Configura el servidor con los siguientes parámetros:

| Parámetro | Valor |
|---|---|
| Nombre | SRV-TFTP |
| Dirección IP | 192.168.10.100 |
| Máscara | 255.255.255.0 |
| Puerta de enlace | 192.168.10.1 |

En el servidor:
1. Accede a **Services**.
2. Selecciona **TFTP**.
3. Activa el servicio.
4. Comprueba que está disponible.

Desde el router, comprueba la conectividad:

```text
R1-PRUEBA# ping 192.168.10.100
```

Si responde, realiza una copia de la configuración activa:

```text
R1-PRUEBA# copy running-config tftp:
```

Introduce los datos solicitados:

```text
Address or name of remote host []? 192.168.10.100
Destination filename [R1-PRUEBA-confg]? R1-backup.cfg
```

Comprueba que el archivo aparece en la lista de archivos del servicio TFTP del servidor.

#### Recuperar una copia de seguridad
Vamos a comprobar el procedimiento de recuperación desde el archivo almacenado en Flash. En primer lugar, modifica el nombre del router:

```text
R1-PRUEBA# configure terminal
R1-PRUEBA(config)# hostname R1-MODIFICADO
R1-MODIFICADO(config)# end
```

Ahora recupera la configuración guardada en Flash:

```text
R1-MODIFICADO# copy flash:backup-R1.cfg running-config
```

Comprueba el resultado:

```text
R1-MODIFICADO# show running-config
```

Si la configuración se ha recuperado correctamente, el nombre del router debería volver a ser `R1-PRUEBA`. Recuerda que la operación copia los comandos del archivo a la configuración activa. No debe interpretarse como una sustitución completa de todos los parámetros del router. Si queremos conservar la configuración recuperada después de un reinicio, debemos guardarla:

```text
R1-PRUEBA# copy running-config startup-config
```

#### Comprobaciones
Realiza las siguientes comprobaciones:
1. Consulta `running-config` y `startup-config`.
2. Comprueba que ambos archivos contienen la configuración esperada.
3. Consulta el contenido de Flash.
4. Comprueba que existe `backup-R1.cfg`.
5. Comprueba que el servidor TFTP contiene `R1-backup.cfg`.
6. Modifica el nombre del router y comprueba cómo cambia `running-config`.
7. Recupera la configuración desde Flash.
8. Guarda la configuración recuperada.
9. Comprueba que el router mantiene la configuración después de un reinicio controlado.