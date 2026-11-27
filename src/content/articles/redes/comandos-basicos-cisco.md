---
title: "Comandos básicos de Cisco IOS para routers y switches"
description: "Los comandos básicos de Cisco IOS con ejemplos: modos, configuración inicial, interfaces, VLAN, rutas estáticas, OSPF, DHCP, NAT, SSH y los show para verificar, listos para Packet Tracer."
keyword: "comandos basicos cisco"
cluster: "redes"
pubDate: 2026-11-27
author: "Valentín"
draft: false
---

Los routers y switches de Cisco se configuran con IOS, su sistema operativo, a través de una línea de comandos. En la cursada de redes en ISTEA los usábamos todo el tiempo en Packet Tracer, y los tres que más repetía eran `show running-config`, `show ip interface brief` y `ping`: ver qué está configurado, ver si las interfaces están arriba y probar si llega. Esta guía junta esos y el resto de los comandos básicos, ordenados por tarea y con ejemplos que podés copiar en un laboratorio.

En corto:

- IOS se maneja por **modos**: cada modo tiene sus comandos, y el error más común es escribir uno en el modo equivocado.
- Lo que configurás se aplica al momento, pero **se pierde al reiniciar si no lo guardás** con `copy running-config startup-config`.
- Las interfaces de un router vienen **apagadas**: sin `no shutdown`, no pasa nada.
- Para verificar, los `show` hacen casi todo el trabajo: `show ip interface brief`, `show ip route`, `show vlan brief` y `show running-config`.
- Los ejemplos usan nombres de interfaz como `GigabitEthernet0/0` o `FastEthernet0/1`; cambian según el modelo, y `show ip interface brief` te dice cuáles tiene el tuyo.

## Los modos de IOS

Cisco divide la línea de comandos en modos. Cada uno tiene un prompt distinto, así que mirar el prompt te dice dónde estás:

| Modo | Prompt | Cómo se entra | Para qué sirve |
| --- | --- | --- | --- |
| EXEC de usuario | `Router>` | Al conectarte | Ver un estado básico, hacer ping |
| EXEC privilegiado | `Router#` | `enable` | Todos los `show`, guardar, reiniciar, borrar |
| Configuración global | `Router(config)#` | `configure terminal` | Cambios que afectan a todo el equipo |
| Interfaz | `Router(config-if)#` | `interface g0/0` | Configurar un puerto |
| Línea | `Router(config-line)#` | `line console 0` o `line vty 0 4` | Acceso por consola o remoto |
| Enrutamiento | `Router(config-router)#` | `router ospf 1` | Configurar un protocolo de enrutamiento |

Para moverte entre modos:

- `exit` sube un nivel, por ejemplo de interfaz a configuración global.
- `end` o **Ctrl+Z** vuelve directo al modo privilegiado desde cualquier modo de configuración.
- `disable` vuelve del modo privilegiado al de usuario.

El orden siempre es el mismo: usuario, privilegiado, configuración global y, desde ahí, los modos específicos. A un modo de interfaz no se puede entrar sin pasar por la configuración global.

## Atajos que ahorran tiempo

- **`?` es la ayuda.** Solo, lista los comandos disponibles en ese modo; después de una palabra, como `show ?`, lista cómo puede seguir.
- **Tab completa el comando**, y IOS acepta abreviaturas mientras no sean ambiguas: `conf t` es `configure terminal`, `sh ip int br` es `show ip interface brief`.
- **La flecha hacia arriba**, o Ctrl+P, trae los comandos anteriores. `show history` los lista.
- **`do` ejecuta un comando del modo privilegiado sin salir de la configuración**: `do show ip interface brief` desde `(config)#`.
- **`no` deshace un comando.** `no shutdown` enciende una interfaz; `no ip address` le quita la IP; `no vlan 10` borra la VLAN.
- **Ctrl+Shift+6 corta** un ping o un traceroute que se quedó esperando.
- **Los filtros acortan la salida**: `show running-config | include hostname` muestra solo las líneas que contienen esa palabra; también existen `| exclude` y `| begin`.

## Configuración inicial de un router o switch

Esto es lo primero que se configura en un equipo nuevo, y sirve igual para routers y switches:

```
Router> enable
Router# configure terminal
Router(config)# hostname R1
R1(config)# no ip domain-lookup
R1(config)# enable secret ClaveSegura1
R1(config)# line console 0
R1(config-line)# password ClaveConsola
R1(config-line)# login
R1(config-line)# logging synchronous
R1(config-line)# exit
R1(config)# line vty 0 4
R1(config-line)# password ClaveRemota
R1(config-line)# login
R1(config-line)# exit
R1(config)# service password-encryption
R1(config)# banner motd #Acceso solo para personal autorizado#
R1(config)# end
R1# copy running-config startup-config
```

Qué hace cada línea:

- **`hostname`** le pone nombre al equipo. Cuando tenés varios abiertos, es lo que te dice en cuál estás.
- **`no ip domain-lookup`** evita que, si escribís mal un comando, el equipo lo tome como el nombre de un host y se quede intentando resolverlo por DNS. Ahorra esperas en cada error de tipeo.
- **`enable secret`** protege el paso al modo privilegiado y guarda la clave como hash. Existe también `enable password`, que la guarda en texto plano: si están las dos, manda `enable secret`.
- **`line console 0`** es el acceso por el cable de consola; **`line vty 0 4`**, el acceso remoto (Telnet o SSH) en las líneas 0 a 4. `login` hace que pida la clave.
- **`logging synchronous`** evita que los mensajes del sistema corten lo que estás escribiendo.
- **`service password-encryption`** oculta en la configuración las claves que quedarían en texto plano, como las de consola y vty. Es un cifrado débil y reversible: sirve para que no se lean de un vistazo, no como protección real.
- **`banner motd`** muestra un aviso al conectarse. El `#` marca dónde empieza y dónde termina el texto.

## Guardar, ver y borrar la configuración

IOS maneja dos configuraciones:

- **running-config:** la que está funcionando, en memoria RAM. Cada comando que escribís la modifica al instante.
- **startup-config:** la guardada en la memoria NVRAM, que es la que se carga al encender el equipo.

| Comando | Qué hace |
| --- | --- |
| `show running-config` | Muestra la configuración en uso |
| `show startup-config` | Muestra la configuración guardada |
| `copy running-config startup-config` | Guarda la configuración en uso (también sirve `write memory`, o `wr`) |
| `erase startup-config` | Borra la configuración guardada |
| `reload` | Reinicia el equipo |

Si cambiaste algo y querés volver atrás, un `reload` sin guardar carga la última configuración guardada. Para dejar un equipo de fábrica, `erase startup-config` y después `reload`. En los switches, las VLAN se guardan aparte, en el archivo `vlan.dat` de la memoria flash: para borrarlas también hay que ejecutar `delete flash:vlan.dat` antes del `reload`.

## Configurar interfaces

### En un router

```
R1(config)# interface GigabitEthernet0/0
R1(config-if)# description LAN de administracion
R1(config-if)# ip address 192.168.10.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit
```

Las interfaces del router vienen apagadas administrativamente, así que sin `no shutdown` la IP queda configurada pero la interfaz no levanta. `description` no cambia el funcionamiento, pero aparece en la configuración y te dice para qué es cada puerto.

Para configurar varias interfaces iguales de una vez está `interface range`, por ejemplo `interface range fa0/1 - 10`.

### En un switch

Los puertos de un switch de capa 2 no llevan IP. Para administrarlo a distancia se le da una IP a una interfaz virtual de VLAN, la SVI, y se le indica el gateway:

```
S1(config)# interface vlan 1
S1(config-if)# ip address 192.168.10.2 255.255.255.0
S1(config-if)# no shutdown
S1(config-if)# exit
S1(config)# ip default-gateway 192.168.10.1
```

A diferencia del router, los puertos físicos del switch vienen encendidos.

## VLAN y trunks

Una VLAN divide un switch en varias redes separadas. Lo que se configura es la VLAN, qué puertos van a cada una (puertos de acceso) y qué enlaces llevan varias VLAN entre switches (trunks). El concepto está explicado en la guía de [fundamentos de redes](/redes/fundamentos-de-redes-para-certificarte/).

### Crear VLAN y asignar puertos

```
S1(config)# vlan 10
S1(config-vlan)# name VENTAS
S1(config-vlan)# vlan 20
S1(config-vlan)# name SERVIDORES
S1(config-vlan)# exit
S1(config)# interface range fa0/1 - 10
S1(config-if-range)# switchport mode access
S1(config-if-range)# switchport access vlan 10
S1(config-if-range)# exit
```

### Configurar un trunk

```
S1(config)# interface g0/1
S1(config-if)# switchport mode trunk
S1(config-if)# switchport trunk native vlan 99
S1(config-if)# switchport trunk allowed vlan 10,20,99
```

La VLAN nativa es la que viaja sin etiqueta por el trunk, y tiene que coincidir en los dos extremos. En switches que soportan más de un tipo de encapsulación, como el 3560, primero hay que indicar el estándar con `switchport trunk encapsulation dot1q`; si no, el comando `switchport mode trunk` da error.

### Enrutar entre VLAN con un router

Las VLAN no se hablan entre sí sin un equipo de capa 3. Con un router y un solo cable al switch se usa una subinterfaz por VLAN, lo que se conoce como *router-on-a-stick*:

```
R1(config)# interface g0/0
R1(config-if)# no shutdown
R1(config-if)# interface g0/0.10
R1(config-subif)# encapsulation dot1Q 10
R1(config-subif)# ip address 192.168.10.1 255.255.255.0
R1(config-subif)# interface g0/0.20
R1(config-subif)# encapsulation dot1Q 20
R1(config-subif)# ip address 192.168.20.1 255.255.255.0
```

El puerto del switch que va al router tiene que estar en modo trunk, y la IP de cada subinterfaz es el gateway de las PC de esa VLAN. El armado paso a paso, con los errores típicos, está en la sección [CCNA desde cero](/redes/curso-ccna-como-prepararte/#ccna-desde-cero).

### VTP

En la red más completa que armé en la cursada usaba VTP, que copia las VLAN de un switch servidor a los clientes para no crearlas a mano en cada uno:

```
S1(config)# vtp domain EMPRESA
S1(config)# vtp mode server
S1(config)# vtp password ClaveVTP
```

En los demás switches va el mismo dominio y la misma clave con `vtp mode client`. VTP solo viaja por los trunks, y un cliente no puede crear VLAN. `show vtp status` muestra el modo, el dominio y el número de revisión. Ojo con ese número: un switch que se suma con una revisión más alta puede pisar las VLAN del resto, así que antes de conectar un switch usado conviene revisarlo.

## Rutas estáticas y OSPF

### Rutas estáticas

```
R1(config)# ip route 192.168.20.0 255.255.255.0 10.0.0.2
R1(config)# ip route 0.0.0.0 0.0.0.0 10.0.0.2
```

La primera dice que para llegar a la red 192.168.20.0/24 hay que mandar los paquetes a 10.0.0.2, el siguiente router. La segunda es la ruta por defecto: todo lo que no tenga una ruta más específica va a ese destino, típicamente la salida a Internet. Las dos redes tienen que tener ruta de ida y de vuelta: si el otro router no sabe volver, el ping falla igual.

### OSPF en una sola área

```
R1(config)# router ospf 1
R1(config-router)# router-id 1.1.1.1
R1(config-router)# network 192.168.10.0 0.0.0.255 area 0
R1(config-router)# network 10.0.0.0 0.0.0.3 area 0
R1(config-router)# passive-interface g0/0
```

- El `1` de `router ospf 1` es un número de proceso local; no tiene que coincidir entre routers.
- `router-id` identifica al router dentro de OSPF. Si no lo configurás, lo elige solo a partir de sus IP.
- `network` usa **wildcard**, no máscara: es la máscara invertida. Para una /24 (255.255.255.0) es 0.0.0.255; para una /30 (255.255.255.252), 0.0.0.3.
- El **área** sí tiene que coincidir entre vecinos. Con una sola área se usa la 0.
- `passive-interface` deja de mandar mensajes de OSPF por una interfaz que da a las PC, donde no hay routers con los que hablar, pero la red se sigue anunciando.

En versiones más nuevas de IOS también se puede activar OSPF por interfaz, con `ip ospf 1 area 0` dentro de cada una.

## DHCP y NAT

### El router como servidor DHCP

```
R1(config)# ip dhcp excluded-address 192.168.10.1 192.168.10.10
R1(config)# ip dhcp pool VENTAS
R1(dhcp-config)# network 192.168.10.0 255.255.255.0
R1(dhcp-config)# default-router 192.168.10.1
R1(dhcp-config)# dns-server 8.8.8.8
```

`excluded-address` reserva direcciones que no se reparten, como la del router o las de los servidores con IP fija. Si el servidor DHCP está en otra red, el router de la red de las PC necesita `ip helper-address` con la IP del servidor, en la interfaz que da a esas PC, para reenviarle los pedidos.

### NAT con sobrecarga (PAT)

Es lo que hace cualquier router hogareño: muchas IP privadas salen a Internet con una sola IP pública.

```
R1(config)# access-list 1 permit 192.168.0.0 0.0.255.255
R1(config)# ip nat inside source list 1 interface g0/1 overload
R1(config)# interface g0/0
R1(config-if)# ip nat inside
R1(config-if)# interface g0/1
R1(config-if)# ip nat outside
```

La lista de acceso define qué direcciones se traducen; `overload` hace que todas compartan la IP de la interfaz g0/1. El error más común es marcar al revés `inside` y `outside`: inside es la red interna, outside la que da a Internet.

## SSH para administrar a distancia

Telnet manda todo sin cifrar, claves incluidas. Para administrar un equipo a distancia se usa SSH. Este es el esquema del documento de Cisco sobre SSH en routers:

```
R1(config)# hostname R1
R1(config)# ip domain-name empresa.local
R1(config)# username admin privilege 15 secret ClaveAdmin1
R1(config)# crypto key generate rsa general-keys modulus 2048
R1(config)# ip ssh version 2
R1(config)# line vty 0 4
R1(config-line)# login local
R1(config-line)# transport input ssh
```

- Las claves RSA necesitan que el equipo tenga **nombre y dominio**: sin `hostname` ni `ip domain-name`, el comando `crypto key` da error. En versiones nuevas de IOS el comando es `ip domain name`, sin guion.
- El ejemplo de Cisco usa una clave de 4096 bits; usá el tamaño más grande que soporte el equipo.
- `login local` hace que pida el usuario y la clave creados con `username`, y `transport input ssh` deja entrar solo por SSH.

Para probarlo desde una PC, en Packet Tracer en **Desktop > Command Prompt**: `ssh -l admin 192.168.10.1`. En el equipo, `show ip ssh` confirma que SSH está activo y en qué versión.

## Los comandos show para verificar

| Comando | Qué muestra |
| --- | --- |
| `show running-config` | Toda la configuración en uso |
| `show ip interface brief` | Cada interfaz con su IP y su estado |
| `show interfaces g0/0` | Detalle de una interfaz: velocidad, dúplex, errores |
| `show ip route` | La tabla de enrutamiento |
| `show vlan brief` | Las VLAN y qué puertos de acceso tiene cada una |
| `show interfaces trunk` | Los trunks, su VLAN nativa y las VLAN permitidas |
| `show mac address-table` | Qué dirección MAC aprendió el switch en cada puerto |
| `show cdp neighbors` | Los equipos Cisco conectados directamente |
| `show ip ospf neighbor` | Los vecinos OSPF y el estado de la relación |
| `show ip protocols` | Qué protocolos de enrutamiento corren y qué redes anuncian |
| `show ip dhcp binding` | Qué IP entregó el DHCP y a qué equipo |
| `show ip nat translations` | Las traducciones de NAT activas |
| `show vtp status` | Modo, dominio y revisión de VTP |
| `show version` | Modelo, versión de IOS, memoria y tiempo encendido |

Y para probar conectividad:

- **`ping 192.168.20.10`** manda paquetes ICMP. En IOS, cada `!` es una respuesta y cada `.` una que no llegó. Que el primero falle y el resto responda (`.!!!!`) suele ser normal: el equipo estaba resolviendo la MAC de destino con ARP.
- **`traceroute 192.168.20.10`** muestra por qué routers pasa el paquete. Desde una PC con Windows o en Packet Tracer el comando es `tracert`.

### Cómo leer show ip interface brief

Es el comando que más usaba. Las dos últimas columnas, Status y Protocol, dicen casi todo:

| Status / Protocol | Qué significa |
| --- | --- |
| `up` / `up` | Funciona |
| `administratively down` / `down` | Falta `no shutdown` |
| `up` / `down` | Problema de capa 2: el otro extremo, la encapsulación o el enlace serial |
| `down` / `down` | No hay conexión física: cable, puerto o el otro equipo apagado |

## Errores comunes

- **Olvidar `no shutdown`** en las interfaces del router. Se ve como `administratively down` en `show ip interface brief`.
- **No guardar.** En un equipo real, un reinicio o un corte de luz sin `copy running-config startup-config` borra todo lo hecho desde el último guardado. Conviene tomarse el hábito también en Packet Tracer.
- **Escribir en el modo equivocado.** `% Invalid input detected at '^' marker` suele significar que el comando no existe en ese modo: `ip address` en configuración global en vez de en la interfaz, o un `show` dentro de la configuración sin `do`.
- **Abreviar de más.** `% Ambiguous command` aparece cuando la abreviatura coincide con más de un comando; `% Incomplete command`, cuando faltan parámetros.
- **El trunk que no levanta**: VLAN nativa distinta en cada extremo, la VLAN no está en la lista de permitidas o, en un 3560, falta la encapsulación.
- **Rutas de ida sin vuelta.** El ping sale, pero el otro router no tiene ruta hacia tu red y la respuesta se pierde.
- **La laptop que no toma el Wi-Fi.** En Packet Tracer, la laptop viene con una placa de red Ethernet, y por más que el punto de acceso esté bien configurado, no se conecta. Me pasó más de una vez. Hay que ir a la pestaña **Physical**, apagarla con el botón de encendido, arrastrar fuera la placa que trae (PT-LAPTOP-NM-1CFE), poner la inalámbrica WPC300N y volver a encenderla. Recién ahí aparece la configuración inalámbrica en la pestaña Config, para poner el SSID y la clave.

## Pestaña Config o línea de comandos en Packet Tracer

En Packet Tracer, los routers y switches tienen dos formas de configurarse:

- **La pestaña Config**: formularios para lo básico, como el nombre, la IP de las interfaces, las VLAN o las rutas estáticas. Abajo muestra los comandos IOS equivalentes a lo que vas tocando, lo que sirve para aprenderlos.
- **La pestaña CLI**: la línea de comandos, igual que en un equipo real.

Mi forma de trabajar era un mix: lo básico por Config, para ir rápido, y lo más avanzado, como OSPF, NAT o los trunks, por CLI. Para un examen conviene manejarse por CLI, porque en un equipo real no hay formularios, y las preguntas basadas en desempeño del CCNA piden configurar.

Si todavía no lo tenés instalado, la guía de [Packet Tracer](/redes/packet-tracer-que-es-y-como-descargarlo/) explica cómo descargarlo gratis y qué practicar primero.

## Para qué certificaciones sirven estos comandos

- **CCST Networking:** el [examen 100-150](/redes/ccst-networking-examen/) es de entrada y pide sobre todo conceptos, pero incluye configurar y verificar conexiones; los `show` y el `ping` de esta guía son la base.
- **CCNA:** el [temario del 200-301](/redes/ccna-200-301-temario/) incluye configurar y verificar VLAN, trunks, rutas estáticas, OSPFv2, NAT, DHCP y el acceso remoto por SSH, casi todo lo que aparece acá. Las rutas para prepararlo están en la guía de [curso CCNA](/redes/curso-ccna-como-prepararte/).
- **CompTIA Network+:** no está atada a una marca, así que no evalúa la sintaxis de Cisco, pero sí los mismos conceptos. Más detalle en la guía de [Network+](/redes/comptia-network-plus/).

## Fuentes

- [Using the Cisco IOS Command-Line Interface (Cisco)](https://www.cisco.com/c/en/us/td/docs/ios/fundamentals/configuration/guide/12_2sr/cf_12_2sr_book/cf_cli-basics.html): modos de comandos, ayuda con `?`, formas `no` y `default`, historial, atajos y filtrado de la salida.
- [Using the Cisco IOS Command-Line Interface, IOS XE (Cisco)](https://www.cisco.com/c/en/us/td/docs/routers/ios-xe/system-management/system-management/m_cf-cli-basics.html): el orden de los modos y la diferencia entre la configuración en uso y la guardada.
- [Configure SSH on Routers (Cisco)](https://www.cisco.com/c/en/us/support/docs/security-vpn/secure-shell-ssh/4145-ssh.html): la configuración de SSH con usuario local y claves RSA.
- [CCNA Exam Topics (Cisco Learning Network)](https://learningnetwork.cisco.com/s/ccna-exam-topics): los temas de configuración que evalúa el CCNA.

*Comandos revisados el 27 de noviembre de 2026 con la documentación de Cisco.*
