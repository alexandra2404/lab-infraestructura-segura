# 3. Acceso remoto cifrado

El planteamiento de la práctica: estás conectada a la wifi abierta de una cafetería y alguien en la mesa de al lado está capturando el tráfico. La idea era comprobar en la práctica qué protege el cifrado.

## Entorno

- CyberChef en el navegador
- PowerShell en Windows con el cliente OpenSSH
- Wireshark

## Cifrar y descifrar con AES

En CyberChef cifré un mensaje de prueba con `AES Encrypt` (clave de 16 caracteres, modo CBC). El resultado es una cadena hexadecimal que no se puede leer.

![Mensaje cifrado con AES en CyberChef](capturas/03-cyberchef-cifrar.png)

Después cambié la operación por `AES Decrypt` con la misma clave y recuperé el mensaje original entero.

![Mensaje descifrado con la misma clave](capturas/03-cyberchef-descifrar.png)

## Par de claves SSH

Generé un par de claves ed25519 desde PowerShell:

```
ssh-keygen -t ed25519 -C 'equipo-alumno'
cat ~/.ssh/id_ed25519.pub
```

La clave privada se queda en el equipo y la pública es la que se comparte con el servidor.

![Generación del par de claves](capturas/03-ssh-keygen.png)

## Comprobar el cifrado con Wireshark

Me conecté por SSH desde PowerShell a un equipo de prácticas, escribí un texto que hacía de "clave secreta", comprobé el usuario con `whoami` y cerré la sesión.

![Sesión SSH](capturas/03-sesion-ssh.png)

Después capturé con Wireshark una conexión SSH al puerto 22 y la filtré por su flujo TCP. Tras el intercambio de claves, todos los paquetes salen como `Encrypted packet`. En la captura he tapado las direcciones IP:

![Paquetes SSH en Wireshark](capturas/03-wireshark-ssh.png)

Al seguir el flujo TCP solo se ve legible la negociación inicial (versiones y algoritmos). El resto es ilegible y no aparece ni el usuario, ni la contraseña, ni lo que escribí.

![Flujo TCP de la conexión SSH](capturas/03-wireshark-flujo.png)

## Conclusión

Nunca hay que entrar a un servidor por Telnet (puerto TCP 23) en una red pública, porque toda la comunicación va en texto plano. Cualquiera conectado a la misma wifi puede capturar los paquetes con Wireshark y leer el usuario, la contraseña y los comandos.

Lo de Telnet lo comprobé en otra práctica: [pentesting-metasploitable](https://github.com/alexandra2404/pentesting-metasploitable/blob/main/03-telnet-texto-plano.md).
