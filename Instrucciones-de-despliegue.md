A continuación, se entrega información sobre distintas formas de desplegar el sistema.  

# Despliegue en servidor propio  

A continuación, se dan instrucciones de como desplegar el sistema en un servidor Linux utilizando NGINX. Las instrucciones se realizarán utilizando Ubuntu LTS 20.04 como referencia, pero esta distribución en específico no es necesaria. Adicionalmente, se asume que el proyecto en Firebase se encuentra correctamente funcionando, y que este no ha sido cambiado por el proyecto otra cuenta.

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

$ npm -v
v6.14.16
```

Una vez instalado Node.js, clone este repositorio, y después de que este se haya clonado correctamente, ingrese al directorio principal.

```
$ git clone https://github.com/scancino17/GestionPracticas_G2.git

$ cd GestionPracticas_G2

```

Adentro del directorio del sistema, lo primero que deberá realizar será instalar las dependencias del proyecto. Para esto, use el administrador de paquetes de Node.js (npm).

```
$ npm install

```

Al terminar exitosamente de instalar las dependencias es posible que entregue advertencias. Estas advertencias irán surgiendo con el tiempo a medida que los paquetes que utiliza el sistema son deprecados o se encuentren vulnerabilidades. La corrección de estas advertencias es una actividad que quedará como una de las primeras actividades de mantenimiento del sistema. Con lo que respecta a ejecutar el sistema, simplemente ignórelas.  

Puede probar el funcionamiento del sistema ejecutándolo localmente. La ejecución local utilizará la base de datos de producción.
Para probar que el sistema funciona correctamente, ejecute con:  

```
$ npm start

```

El sistema debería ejecutarse en localhost:3000 al mantener la configuración por defecto. Pruébelo en un navegador web usando credenciales reales del sistema. Si el sistema se ejecuta correctamente, está listo para armar el bundle.  

Para armar el bundle para producción (el sistema a ser desplegado), use el script para construir: 

```
$ npm run build

```

El bundle será guardando en el directorio GestionPracticasG2/build

## Instalación y configuración mínima de NGINX  


# Despliegue en Firebase  
