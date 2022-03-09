A continuación, se entrega información sobre distintas formas de desplegar el sistema.  

# Despliegue en servidor propio  

A continuación, se dan instrucciones de como desplegar el sistema en un servidor Linux utilizando NGINX y certificados SSL/TLS gratituitos entregados por Let's Encrypt . Las instrucciones se realizarán utilizando Ubuntu LTS 20.04 como referencia, pero esta distribución en específico no es necesaria.  

## Preparando el sistema de gestión de práctica  

En primer lugar, instale Node.js en el servidor. Este será utilizado para obtener las dependencias del sistema, y para generar el bundle a entregar por el servidor web. Durante la escritura de este manual, la versión recomendada de Node.js corresponde a v14.19.0, así que esta será la versión a instalar.  

Para obtener Node.js en Ubuntu, use los siguientes comandos:  

```
$ sudo apt-get install curl
$ curl -sL https://deb.nodesource.com/setup_14.x | sudo -E bash -
$ sudo apt-get install nodejs
```
Puede comprobar que Node.js se ha instalado correctamente si ingresa los siguientes comandos (Los que comienzan con el signo $), y obteniendo la respuesta en la siguiente línea. Dependiendo de la versión que instale, los números pueden variar.

```
$ node -v
v14.19.0

$npm -v
v6.14.16
```

## Instalación y configuración de NGINX  


## Instalación y obtención de certificados SSL/TLS


# Despliegue en Firebase  


# Despliegue automático en Firebase a través de GitHub Actions