# 1. Cortafuegos y router con dos máquinas virtuales

El objetivo era convertir un Ubuntu Server en router y cortafuegos para un cliente que solo puede salir a internet a través de él.

## Entorno

- VirtualBox 7.2.2
- VM1: Ubuntu Server 24.04 LTS con dos tarjetas. `enp0s3` hacia fuera por DHCP y `enp0s8` en la red interna con IP fija 172.25.200.1/16. Hace de router y cortafuegos, y tiene un Apache.
- VM2: Ubuntu 24.04 de escritorio en la red interna (172.25.200.10/16), con VM1 como puerta de enlace.

## Red y enrutamiento en VM1

Configuré las dos tarjetas en `/etc/netplan/50-cloud-init.yaml`, le puse permisos 600 y lo apliqué con `sudo netplan try`.

![Netplan con una tarjeta por DHCP y la interna con IP fija](capturas/01-netplan.png)

![Las dos interfaces en estado UP](capturas/01-interfaces.png)

Para que el servidor deje pasar tráfico entre las dos redes descomenté `net.ipv4.ip_forward=1` en `/etc/sysctl.conf` y lo recargué con `sudo sysctl -p`.

![ip_forward activado en sysctl.conf](capturas/01-ip-forward.png)

## Cliente

En VM2 puse la IP a mano desde la configuración de red (IP, máscara, puerta de enlace 172.25.200.1 y DNS).

![IP estática del cliente](capturas/01-cliente-ip.png)

El ping a VM1 funcionaba, pero todavía no había salida a internet:

![Sin salida a internet antes del NAT](capturas/01-cliente-sin-salida.png)

## NAT

En VM1 actualicé el sistema, quité iptables para que no chocara con el nuevo cortafuegos e instalé nftables y Apache, y comprobé que Apache estaba en marcha. Después añadí la regla de NAT (masquerade) por la tarjeta externa en `/etc/nftables.conf` y la cargué con `sudo nft -f /etc/nftables.conf`.

![Regla de NAT en nftables.conf](capturas/01-regla-nat.png)

Con eso el cliente ya salía a internet:

![El cliente ya tiene salida](capturas/01-cliente-con-salida.png)

Con la salida funcionando instalé en el cliente `nmap`, `netcat-openbsd` y `curl` para hacer las pruebas.

## Reglas del cortafuegos

El fichero final tiene la tabla de NAT y una tabla de filtrado con dos cadenas: la de entrada al servidor, con política `drop`, y la de reenvío para el tráfico del cliente.

![nftables.conf con las reglas de los retos](capturas/01-nftables-conf.png)

Lo apliqué y lo dejé activo al arrancar:

```bash
sudo nft -f /etc/nftables.conf
sudo systemctl enable --now nftables
sudo nft list ruleset
```

![Reglas activas](capturas/01-ruleset.png)

## Comprobaciones

**Reto A.** Con la entrada en `drop` y solo el 80 permitido desde la red interna, el escaneo desde el cliente con Nmap da el 80 abierto y el 22 y el 443 filtrados.

![Nmap desde el cliente](capturas/01-nmap-reto-a.png)

**Reto B.** La regla de la cadena `forward` bloquea la navegación del cliente. Aunque el enrutamiento y el NAT siguen activos, `curl` a una web externa acaba en timeout.

![curl con timeout](capturas/01-curl-reto-b.png)

**Registro.** Las reglas llevan `log prefix` con las etiquetas `FW-WEB` y `FW-APACHE-DROP`, y se ven en los logs del kernel:

![Entradas FW-WEB en el log](capturas/01-logs-fw.png)

Solo registro el puerto 80. Si se registra todo, se llena el disco, baja el rendimiento y es más difícil encontrar lo importante entre tanto ruido.

Al final guardé las reglas en `respaldo-nftables.conf` como copia de seguridad.

![Copia de las reglas](capturas/01-respaldo.png)

## Lo que aprendí

El cortafuegos de Windows de un cliente no puede sustituir a VM1 como pasarela. Es un cortafuegos de host: solo filtra el tráfico que entra o sale de ese equipo, y no puede enrutar, filtrar el tráfico de paso entre redes ni hacer NAT.
