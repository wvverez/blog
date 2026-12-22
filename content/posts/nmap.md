---
title: "Nmap - Diferentes modos de escaneo"
date: 2026-12-22
author: "wvverez"
tags: ["nmap", "Escaneo", "Enumeración", "Parámetros"]
categories: ["Cybersecurity", "Pentesging"]
---

# Índice

- [Sobre Nmap](#sobre-nmap)
- [Sintaxis para establecer puertos](#sintaxis-para-establecer-puertos)
- [Acelerar tiempo de escaneos](#acelerar-tiempo-de-escaneos)

# Sobre Nmap

Es una herramienta que nos permite ver servicios y puertos expuestos esto es fundamental y primordial para la enumeración de sistemas. En total existen 65535 puertos.

nmap que es abreviatura de Network Mapper, nos permite explorar una red para descubrir qué equipos están conectados, qué puertos tienen expuestos y qué servicios ofrecen. Es, en pocas palabras, una forma de dibujar el mapa de una red.

Hoy lo usan administradores de sistemas, auditores y pentesters. Sirve para hacer inventario de una red, detectar servicios que no deberían estar expuestos, comprobar que un firewall funciona como se espera y, en una auditoría, realizar la fase de enumeración, que es la base de todo lo que viene después.

Para mi caso lo haremos con la mía de mi red local.

```sh
route -n
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
0.0.0.0         172.20.XX.X     0.0.0.0         UG    100    0        0 enp0s3
172.17.0.0      0.0.0.0         255.255.0.0     U     0      0        0 docker0
172.20.XX.X     0.0.0.0         255.255.255.240 U     100    0        0 enp0s3
```

# Sintaxis para establecer puertos

Una vez tenemos esto podemos partir de una sintaxis sencilla

```sh
nmap -p1-65535 172.20.XX.X
```

Que de esta forma con el parámetro `-p` lo que le indicamos es el puerto o rango de puertos que queremos que escane.

Si quisieramos que englobe todo el rango de puertos podemos hacer lo siguiente:

```sh
nmap -p- 172.20.XX.X
```

Con ese parámetro le decimos que englobe todo el rango de puertos y al no especificar nos puede mostrar puertos **abiertos, filtrados o cerrados** hay que diferenciar bastante esto, un puerto abierto pues como el nombre indica significa que está abierto es decir ofreciendo un servicio. 

Muchas veces muchos puertos filtrados son por que la herramienta `nmap` no es capaz de averiguar si se encuentra abierto puede ser por reglas específicas de el firewall o por otros factores.



A lo mejor en muchos casos no te interesa especificar el rango total de puertos por la lentitud que va a coger el escaneo y te interesa usar un rango entre los más comunes por ejemplo. Para esto puedes englobar un rango o usar el parámetro `--top-ports 500` por ejemplo que lo que hace es escanear los puertos más comunes con la cantidad que le indiques

```sh
nmap --top-ports 500 <IP>
```

Si se quiere que use los más comunes pero que solo reporte por pantalla los que se encuentran abiertos podemos usar la flag `--open`.

```sh
nmap --top-ports 500 --open <IP>
```

Bien si le metieramos de todos los puertos para que nos vaya mostrando por pantalla los puertos que va encontrando podemos usar `-v` de verbose.

```sh
nmap -p- --open <IP> -v
```

# Acelerar tiempo de escaneos

Todo esto está muy bien pero siguen siendo escaneos muy lentos, para agilzar este proceso podemos empezar evitando que aplique resolución DNS.

Que lo que hace es traducir nombres de dominio a direcciones IP y viceversa, la resolución DNS es la que nos permite acceder a los sitios web a partir de nombres de dominio. 

```sh
nmap -p- --open <IP> -v -n # Para que no aplique resolución DNS
```

Tambien para aplicar temporizado podemos usar -T[0-5] siendo 5 lo más rápido posible.

```sh
nmap -p- --open <IP> -v -n -T5
```