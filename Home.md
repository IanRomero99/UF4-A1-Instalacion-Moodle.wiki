MANUAL DE INSTALACION MOODLE ###

REQUISITOS NECCESARIOS:  
 El espacio de disco mínimo son 200MB 
 El procesador recomendando puede ser mínimo 1Ghz
 La memoria recomendada es de 1GB pero es mejor tener más memoria
 
INSTALACIÓN:

Empezamos primero buscamos (Moodle) en el buscador de cualquier navegador para poder descargarlo en local y en la imagen aparecerá para poder instalar de dos maneras en .tar o en .zip en mi caso lo he instalado en .zip 
![](https://github.com/IanRomero99/UF4-A1-Instalacion-Moodle/blob/main/Captura%201%20moodle.JPG)

En esta captura nos muestra donde guardar y descargar la carpeta comprimida, en mi caso lo voy a dejar aquí en descargas  
![](https://github.com/IanRomero99/UF4-A1-Instalacion-Moodle/blob/main/Captura%202%20moodle.JPG)

Cuando se termine la instalación o quede poco para terminar la instalación en la página web nos saldrá como un agradecimiento por la instalación
![](https://github.com/IanRomero99/UF4-A1-Instalacion-Moodle/blob/main/Captura%203%20moodle.JPG) 


Aquí podemos ver que queda muy poco para que se instale Moodle en local en nuestro ordenador
![](https://github.com/IanRomero99/UF4-A1-Instalacion-Moodle/blob/main/Captura%204%20moodle.JPG)

Ahora que ha terminado de establecerse el Moodle lo que hay que hacer ahora es extraer la carpeta
![](https://github.com/IanRomero99/UF4-A1-Instalacion-Moodle/blob/main/Captura%205%20moodle.JPG)

Cuando se extraiga la carpeta habrá que pegarla dentro de C:\xampp\htodocs 
![](https://github.com/IanRomero99/UF4-A1-Instalacion-Moodle/blob/main/Captura%206%20moodle.JPG)

Ahora que la hemos pegado la carpeta del Moodle en la ruta que he dicho anteriormente, esto va a tardar un rato 
![](https://github.com/IanRomero99/UF4-A1-Instalacion-Moodle/blob/main/Captura%207%20moodle.JPG)

Seguidamente buscamos en nuestro navegador esto: localhost/moodle
![](https://github.com/IanRomero99/UF4-A1-Instalacion-Moodle/blob/main/Captura%208%20moodle.JPG)

Nos aparecerá esto que nos muestra en que ruta esta todo, en mi caso no he tocado nada por que todo parece estar correcto 
![](https://github.com/IanRomero99/UF4-A1-Instalacion-Moodle/blob/main/Captura%2010%20moodle.JPG) 

En la siguiente ventana nos saldrá para escoger el idioma que deseemos ponerle al Moodle en local   
![](https://github.com/IanRomero99/UF4-A1-Instalacion-Moodle/blob/main/Captura%209%20moodle.JPG)

Aquí tendremos que cambiar la opción y poner MariaDB  
![](https://github.com/IanRomero99/UF4-A1-Instalacion-Moodle/blob/main/Captura%2011%20moodle.JPG)

En este ventana tendremos que dejar lo mismo puesto 
![](https://github.com/IanRomero99/UF4-A1-Instalacion-Moodle/blob/main/Captura%20moodle%20danny.JPG) 

Ahora en este momento es lo ideal para crear la base de datos en mi caso ya la he creado, para crearla es muy fácil le tienes que dar arriba donde pone (nueva) y ponemos el nombre de Moodle 
![](https://github.com/IanRomero99/UF4-A1-Instalacion-Moodle/blob/main/Captura%2013%20moodle.JPG)

Seguidamente nos aparecerá esta ventana que es para confirmar los términos y las condiciones que ofrece Moodle 
![](https://github.com/IanRomero99/UF4-A1-Instalacion-Moodle/blob/main/Captura%2014%20moodle.JPG)

falta captura del error


para poder solucionar el error hay que quitarle el punto y coma a la extension=intl y reinicar el apache 
![](https://github.com/IanRomero99/UF4-A1-Instalacion-Moodle/blob/main/Captura%20xampp%20moodle.JPG)

Y ya se nos habría arreglado el problema 
![](https://github.com/IanRomero99/UF4-A1-Instalacion-Moodle/blob/main/Captura%2016%20moodle.JPG)




