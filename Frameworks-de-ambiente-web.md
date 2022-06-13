# Frameworks de Ambiente Web

## Django

### Ventajas:
* Perfecta en funcionalidad, completamente funcional: trae muchas herramientas y marcos de uso común (como paginación, autenticación, administración de derechos), adecuados para el rápido crecimiento de los sitios web empresariales.
* Documentación Perfecta: Después de más de diez años de desarrollo y mejora, Django ofrece una gran variedad de documentación en línea y casos de uso. Los desarrolladores pueden buscar soluciones en línea cuando encuentran problemas.
* Potentes componentes de acceso a la base de datos: Django Model Layer viene con componentes de base de datos ORM, lo que permite a los desarrolladores usar bases de datos fácilmente sin aprender SQL. 
* Ideas avanzadas de diseño de aplicaciones Django: aplicaciones conectables, un pequeño pensamiento. No es necesario, puede eliminarlo directamente y el efecto general en el sistema no es significativo. 
* Gestión de tablas OwnAdmin: una plataforma de control de gestión de datos back-end completa solo se puede implementar con configuraciones simples y código de varias líneas.
* Información de depuración de Django agotada: es fácil encontrar errores en el código.

### Desventajas:
* Big Bag: para algunos módulos de funcionalidad que algunas aplicaciones ligeras no necesitan, también se incluye Django, no es muy ligero.
* Overpack: muchas clases y métodos ya están empaquetados y se usan directamente, pero será más difícil cambiarlos. Contras de rendimiento: Django funciona peor que el rendimiento de C, C, por supuesto, el rendimiento de Python es el más alto, otros marcos de trabajo de Python tendrán el mismo problema después del tráfico.
* Pregunta sobre la plantilla: las plantillas de Django implementan códigos y patrones completamente separados y no permiten instrucciones de Python en la plantilla, por lo que la flexibilidad puede no ser suficiente para algunos programadores.

### ORM usado: 
QuerySets

### Instalación:

**Linux:**
La última versión es la 4.0.5. Se puede realizar la instalación con pip, usando el comando:

pip install Django==4.0.5

**Windows:** 
proceso de instalación en https://unipython.com/instalacion-de-django/

### Documentación:
https://docs.djangoproject.com/en/4.0/



## Flask

### Ventajas:
* Micro Framework: Ideal si quieres desarrollar una aplicación básica o quieres construirla de forma rápida y sencilla. Dependiendo de la aplicación, no se necesitan muchos accesorios y Flask es suficiente. 
* Incluye un servidor web para el desarrollo: Por lo tanto, no requiere una infraestructura con un servidor web para probar aplicaciones web, simplemente ejecuta un servidor web de la manera que puede observar los resultados. 
* Tiene un depurador incorporado y admite pruebas unitarias: si hay un error en el código que generaste, puedes depurarlo y también puedes ver los valores de las variables. A su vez, es posible combinar pruebas unitarias. 
* Compatibilidad con WSGI: para servir páginas web creadas con Python, se pueden usar servidores web que utilicen este protocolo, WSGI. Es compatible con Python3. 
* Buena gestión de rutas: cuando se trabaja con aplicaciones web creadas con Flask Python, tiene una consola que recibe todas las solicitudes realizadas por el cliente y debe especificar la ruta que toma el cliente para ejecutar el código correspondiente. Admite de forma nativa el uso de cookies. 
* Sin ORM: no hay ORM, pero se puede usar fácilmente una extensión. Se pueden utilizar sesiones. Ideal para crear servicios web o aplicaciones de contenido estático. 
* Documentación, lista de correo y código github. El código fuente abierto está protegido por la licencia BSD.

### Desventajas:
* Flask no tiene bibliotecas integradas, por lo que debe descargarlas para usar diferentes funciones. 
* Es un entorno que crea dificultades a la hora de realizar migraciones o pruebas unitarias. 
* También es una desventaja tener que usar el mapeo relacional de objetos externos (ORM) para conectarse a la base de datos.
* El sistema de autenticación de usuarios de Flask es muy básico, que es lo que le falta a este entorno de desarrollo de Python.


### Instalación:

Realizando la instalación
Para instalar Flask vamos a utilizar pip. Así que simplemente deberemos de escribir en nuestra línea de comandos lo siguiente:

_$ pip install Flask_

Puede ser que para la instalación necesites ser administrador. En ese caso ejecuta:

_$ sudo pip install Flask_

Flask con virtualenv
Una buena práctica dentro del mundo Python es ejecutar el código dentro de un entorno virtual o virtualenv. Dentro del entorno virtual podremos trabajar con diferentes versiones de Python y de las librerías que estemos utilizando.

Para instalar virtualenv deberás de ejecutar lo siguiente

_$ pip install virtualenv_

Una vez instalado virtualenv deberás de crear un directorio para tu proyecto.

_$ mkdir miproyecto $ cd miproyecto_

Ahora creamos el entorno virtual del proyecto:

_$ virtualenv mientornovirtual_

Se suele utilizar venv como nombre de los entornos virtuales

Ahora tenemos que saber hacer dos cosas. Por un lado activar el entorno virtual:

_$ . mientornovirtual/bin/activate_

Y desactivarlo una vez acabemos de utilizarlo

_$ deactivate_

Dentro del entorno virtual realizaremos la instalación de Flask.

### Documentación:
https://flask.palletsprojects.com/en/2.1.x/



## Symfony

### Ventajas:
* Es muy flexible: se adapta a casi cualquier necesidad, lo que le permite instalar solo las partes necesarias para el proyecto en lugar de todo el marco. 
* Es altamente extensible: según GitHub, es el proyecto php más activo, lo que garantiza que encontrará paquetes para cualquier función. 
* Es un sistema estable: Sensio Labs garantiza que todas las versiones de Symfony recibirán soporte (actualizaciones y correcciones) durante tres años, así como compatibilidad con versiones menores. 
* Sistema rápido y con poca memoria: Symfony fue desarrollado con el objetivo de brindar aplicaciones de alto rendimiento, es más rápido que otros frameworks que usan la mitad de la memoria. 
* Facilidad de uso: Gracias a la gran cantidad de documentación y tutoriales que se pueden encontrar en la web, cualquier usuario profesional o avanzado puede aprender rápidamente los conceptos más simples de Symfony. Para ello, se inspira en las mejores ideas de sus competidores, como Ruby on Rails o Django.

### Desventajas:
* La transición a nuevas versiones del marco y los esfuerzos involucrados en ajustar el código para una aplicación ya desarrollada pueden volverse muy tediosos. 
* Su rendimiento incluso se compara con otros marcos PHP. Aquí, el uso extensivo de recursos dogmáticos, la biblioteca ORM, juega un papel importante.


### ORM usado: 
Doctrine ORM

### Instalación:

Los diferentes procesos de instalación se los puede encontrar en: https://uniwebsidad.com/libros/symfony-1-4/capitulo-3/instalando-symfony#:~:text=La%20forma%20más%20sencilla%20de,%2Finstallation%2F1_4%20para%20descargarlo.&text=Si%20usas%20Windows%2C%20puedes%20descomprimir%20el%20archivo%20.

### Documentación:
https://symfony.es/documentacion/
