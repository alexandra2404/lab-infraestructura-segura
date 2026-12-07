# 2. Proxy con Squid y alta disponibilidad

El caso era una pequeña empresa ficticia que quiere controlar el acceso web de su red interna con un proxy y que no se quede sin servicio si se cae un servidor. Había que montarlo, provocar un fallo del nodo principal y demostrar que el servicio seguía funcionando.

## Entorno

Dos máquinas virtuales Ubuntu Server 24.04 en VirtualBox conectadas por Red Interna (interfaz `enp0s8`) con IP fija configurada con netplan y sin puerta de enlace.

| Nodo | IP | Qué lleva | VRRP |
|---|---|---|---|
| Nodo 1 | 192.168.1.11/24 | Squid (3128), HAProxy, Keepalived | MASTER (prioridad 100) |
| Nodo 2 | 192.168.1.12/24 | HAProxy, Keepalived | BACKUP (prioridad 90) |
| IP virtual | 192.168.1.100/24 | Pasa de un nodo a otro | |

## Squid

Antes de editar hice una copia del `squid.conf` original y le quité los permisos de escritura. La configuración nueva escucha en el 3128, limita la caché en memoria a 128 MB, solo deja entrar a la subred 192.168.1.0/24 y bloquea los dominios de `bloqueados.lst` (facebook.com e instagram.com). La regla de denegar va antes que la de permitir:

```
acl red_autorizada src 192.168.1.0/24
acl dominios_bloqueados url_regex "/etc/squid/bloqueados.lst"
http_access deny dominios_bloqueados
http_access allow red_autorizada
http_access deny all
```

Comprobé la sintaxis con `squid -k parse` y el servicio quedó activo:

![squid -k parse y estado del servicio](capturas/02-squid-estado.png)

Al pedir facebook.com a través del proxy, Squid devuelve su página de acceso denegado (`ERR_ACCESS_DENIED`), y en `/var/log/squid/access.log` la petición queda como `TCP_DENIED`:

![Respuesta de Squid a un dominio bloqueado](capturas/02-squid-403.png)

## HAProxy y Keepalived

Con un solo proxy, si se cae, toda la red se queda sin servicio. Por eso hay dos nodos con HAProxy y Keepalived. HAProxy escucha en el puerto 80 y tiene el panel de estadísticas en el 8404. Keepalived mantiene la IP virtual en el nodo que esté vivo mediante VRRP.

![HAProxy validado y en marcha en el nodo 1](capturas/02-haproxy-nodo1.png)

![Keepalived en el nodo 1, que entra como MASTER y coge la IP virtual](capturas/02-keepalived-nodo1.png)

## Caída y recuperación

Al principio el nodo 1 tenía la IP virtual y el panel respondía con HTTP 200:

![IP virtual en el nodo 1](capturas/02-vip-nodo1.png)

Paré Keepalived en el nodo 1. En unos segundos el nodo 2 pasó a MASTER, cogió la 192.168.1.100 y el panel siguió respondiendo con 200, así que el servicio no se cortó:

![El nodo 2 asume la IP virtual](capturas/02-failover-nodo2.png)

Al volver a arrancar el nodo 1, como tiene más prioridad (100 contra 90), recuperó el papel de MASTER y la IP virtual volvió a él:

![El nodo 1 recupera la IP virtual](capturas/02-recuperacion-nodo1.png)

## Problemas que me encontré

- `squid -k parse` daba error en `cache_mem` porque había escrito "128mb" sin espacio. Lo cambié a "128 MB" antes de reiniciar.
- Desde el nodo 2, el `curl` al 3128 daba timeout aunque el ping funcionaba. Con `nft list ruleset` vi que las máquinas tenían reglas de nftables de la práctica anterior, con política drop, que solo dejaban pasar ICMP y el puerto 80. Añadí reglas para permitir el 3128, el 8404 y VRRP (protocolo 112).
- El Apache de la práctica anterior ocupaba el puerto 80, que necesita HAProxy, así que lo desactivé.
- En HAProxy tenía dos erratas (`local10` en vez de `local0` y un `timeout client` repetido en lugar de `timeout server`). Las encontré con `haproxy -c` y las corregí.
- Keepalived avisa de que recorta `auth_pass` a 8 caracteres, porque la autenticación PASS de VRRP no admite más. Como pasa igual en los dos nodos, funciona bien.
