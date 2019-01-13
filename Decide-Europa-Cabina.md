#### Grupo 1
#### ID de opera: 120

#### Miembros del grupo (en orden alfabético): 
1. Sergio Clemente Baltasar
2. Carlos Ortiz Prieto
3. Alejandro Sánchez Villarín
4. Alejandro Santos Montaño

#### Escala de esfuerzo
* Clemente Baltasar, Sergio: 5
* Ortiz Prieto, Carlos: 5
* Sánchez Villarín, Alejandro: 5
* Santos Montaño, Alejandro: 5

#### Enlaces de interés

[Repositorio de código](https://github.com/decide-europa-cabina/decide-europa-cabina)
[Wiki del grupo](https://github.com/decide-europa-cabina/decide-europa-cabina/wiki)
[Sistema desplegado](http://decide-europa-cabina.herokuapp.com/)

## Resumen

Durante la realización de la práctica, nos hemos centrado en acercar la cabina de votación a un mayor número de personas. Para ello nuestro esfuerzo se ha centrado en crear distintos clientes para votar: Android, aplicación de escritorio y Telegram. Estas plataformas fueron escogidas dada la cantidad de usuarios tan diferentes que pueden abarcar así como la cantidad de dispositivos donde están disponibles. Además, para hacer las votaciones más sencillas se ha optado por guiar al usuario a la hora de votar y mejorar la versión web, entre otras mejoras.

## Introducción y contexto

Con el *boom* de las nuevas tecnologías, el mundo se va adaptando cada vez más a las comodidades que un entorno tecnológico ofrece. Neveras inteligéntes, bombillas conectadas con tu teléfono móvil, son solo algunos de los ejemplos de cómo de personal se ha vuelto la tecnología en las últimas decadas que hasta ya se empieza a hablar de **democracia electrónica**.

### La democracia electrónica

La democracia electrónica o digital busca ser el siguiente paso en las sociedades democráticas con alto nivel de desarrollo tecnológico, buscando pasar las lógicas democráticas: los debates, votaciones, foros, etc, de un plano físico a uno on-line donde pueda a llegar a más personas, buscando así que las democracias representativas, aquellas en las que la soberanía popular es traspasada a representantes elegido por las urnas, a una democracia mucho más directa en la que los ciudadanos jueguen un papel clave en la dirección de un país para de esta forma ganar su confianza en el sistema político y aumentar la participación ciudadana en la política común, uno de los mayores problemas de las actuales democracias.

### El papel de Decide

Para llevar a cabo esa democracia electrónica hacen falta herramientas que sean capaces de asegurar que el principal proceso democrático, las votaciones, no se vea amenazado por injerencias externas. Es ahí donde entra Decide, una plataforma que permite a los organismos del Estado o ciudadanos comunes realizar votaciones de forma totalmente segura.

### Decide para cada ciudadano

Nuestro papel en toda esta historia es avanzar en el objetivo de la democracia electrónica, de devolver la soberanía a las manos de los ciudadanos. Si existe la herramienta pero no llega a quien debe, es una herramienta inútil. Es por ello que hemos desarrollado varias implementaciones de la cabina de votación (en Android, escritorio y Telegram) creada en Decide para que de esta forma, cualquier persona desde y cualquier dispostivo pueda ser capaz de votar.

## Descripción del sistema

### Descripción técnica y funcional 

Nuestro proyecto se engloba dentro de decide-europa, trabajando en el subsistema **cabina de votación**, la cual se encarga de la interfaz para votar. Por lo tanto, nuestro subsistema será el encargado de realizar una vista que muestre la pregunta y las respuestas de una votación, permitiendo al usuario "depositar" su voto de la forma más rápida y sencilla posible.
Dentro del proyecto, el módulo cabina necesita de otros subsistemas, como son:
* Autenticación: para iniciar sesión antes de realizar la votación.
* Votaciones: para modificar le modo en el que se presenta una votación, si esta tiene varias preguntas necesitaría una interfaz preparada.
* Almacenamiento de votos: una vez votada la opción desde la interfaz, se debe guardar el voto escogido.

### Cambios del sistema

Los cambios que se ha llevado a cabo en el sistema son los siguientes: 
1. Se ha añadido en la interfaz de la cabina información acerca de si la votación ha comenzado y la fecha de inicio y fin de la misma.
2. Las votaciones cuyas respuestas son Sí y No se modificaron para que no aparezca el botón de votar y para votar solo sea necesario pulsar en la respuesta, así como crear estilos para los nuevos botones.
3. Se mejoró el cambio anterior de tal manera que independientemente del número de respuestas solo haya que pulsar a la respuesta para votar, así como crear estilos para los nuevos botones.
4. Cuando votas, el sistema te pregunta si quieres cerrar sesión.
5. Se ha añadido la descripción de la votación en la vista de cabina.
6. Se ha mejorado en gran medida los estilos de la cabina de votación, estando todo mucho más centrado y estético.
7. Se ha diseñado un proceso guiado de votación, para que cuando se entra en una votación el sistema dé la bienvenida y pregunte si se quiere tener una votación guiada, dicha guía explicará mediante cuadros de texto el contenido de la vista.
8. Implementación de la cabina de votación en Android.
9. Implementación de la cabina de votación en un cliente de escritorio usando Electron.
10. Creación de una herramienta para la automatización de la construcción y las pruebas en local: `ejecutar.py`.
11. Implementación de un bot de telegram que te permite votar desde esta aplicación.
12. Se ha creado una página con un listado de votaciones con enlaces para acceder a sus cabinas para votar.

## Planificación del proyecto

### Planificación del trabajo

Las sesiones de trabajo del grupo se dividen principalmente en dos tipos. En primer lugar, se encuentran las reuniones en grupo en las cuales nos encargábamos de definir entre todos los miembros los distintos documentos y de organizar el proyecto. Por otro lado, cada miembro realiza sesiones individuales de trabajo en las cuales el miembro del equipo desarrolla sus cambios.

Una gran parte del trabajo realizado por los miembros del grupo, se basa en la revisión de los cambios de otros compañeros.

### Tareas

#### Iteración 1

Durante esta primera iteración los cuatro miembros del grupo trabajamos simultáneamente en las reuniones que se planificaron con el objetivo de crear los documentos necesarios para el proyecto. Se elaboraron las primeras *issues* de cambios futuros, Carlos Ortiz Prieto realizó una iteración funcional que consistió en un cambio que enseñamos el día de la defensa y Sergio Clemente Baltasar investigó como hacer el despliegue usando Docker utilizando el proyecto del repositorio local en vez de utilizar el remoto alojado en GitHub.

#### Iteración 2

En esta iteración, entre los cuatro miembros del equipo nos dedicamos a cambiar las inconsistencias en los documentos que presentamos en el primer Milestone. Se agregaron dos nuevos cambios funcionales por parte de Carlos Ortiz Prieto y Alejandro Sánchez Villarín, que fueron la creación del archivo de construcción y despliegue en local, y las votaciones de sí y no respectivamente. Además, en esta iteración Sergio Clemente Baltasar realizó un cambio funcional que consistió en integrar Travis con Heroku.

#### Iteración 3

Esta ha sido la iteración donde ha habido una mayor carga de trabajo. Todos los miembros del equipo han desarrollado distintos cambios. Al inicio de la iteración se volvieron a revisar los documentos entre todos y se han seguido mejorando a lo largo de la misma. Las tareas que hacen alusión a iteraciones funcionales (que no son commits, cada tarea puede tener mayor complejidad o duración que otras) realizadas por cada miembro del equipo son:

**Sergio Clemente Baltasar**
1. Modificación de los documentos en los que se definen los distintos procesos de gestión del equipo.
2. Crear un cliente de escritorio de la cabina de votación.

**Carlos Ortiz Prieto**
1. Crear una aplicación en Android para ver las votaciones y poder escoger una.
2. Mejorar la aplicación para la automatización de la construcción y los test.
3. Configurar TravisCI y Heroku para el repositorio Decide-Europa.

**Alejandro Sánchez Villarín**
1. Mejorar la votación para varias respuestas.
2. Mejorar el estilo de la cabina de votación.
3. Desarrollo de un bot en Telegram para realizar las votaciones.

**Alejandro Santos Montaño**
1. Mejorar la interfaz de votación, para que un usuario se pueda desautenticar después de haber votado.
2. Añadir estilos para que se muestre en la vista de cabina la descripción de la votación en la que se va a participar.
3. Crear un proceso guiado de votación a la hora de votar.
4. Diseñar un listado de las votaciones aún no cerradas.

## Entorno de desarrollo

A continuación detallaremos lo necesario para la instalación de los requisitos de los diferentes desarrollos:

##### Requisitos para el desarrollo la aplicación de Android

* Android Studio 3.2.1
* JRE actuaizado
* Dispositivo Android a partir de la versión 4.3

##### Requisitos para el desarrollo del bot de Telegram

* pyhto-telegram-bot
* Aplicación web o de escritorio de Telegram

##### Requisitos para el desarrollo de la aplicación de escritorio
* NodeJS a partir de la versión 8
* Electron 4.0.1
* React 16.7
* Enzyma

### Antes que nada
Se deberá asegurar que Decide está corriendo de forma correcta en Heroku en las siguientes páginas:

https://decide-europa-cabina.herokuapp.com/
https://decide-europa.herokuapp.com/

No se pueden indicar los pasos para subir algo a Heroku dado que solo puede realizarlo quien haya creado la *app*.

### Desarrollo web

Para el desarrollo de los avances realizados en el módulo de la cabina de votación hemos utilizado como proyecto base Decide 1.0.0, y el editor de texto Visual Studio Code 1.30.2 y Eclipse Java EE IDE for Web Developers 2018-09 (4.9.0).

Además, la base de datos utilizada ha sido PostgreSQL 10 y para el despliegue usamos Docker 17.12.1-ce.

### Desarrollo Android

Para el desarrollo de la aplicación Android hemos hecho uso de Android Studio 3.2.1 con Build #AI-181.5540.7.32.5056338 y JRE 1.8.0_52-release.

Para poder ejecutar la aplicación, necesitamos generar a partir del proyecto el .apk

Para ello, en _Build_ creamos un .apk firmado. Como se puede ver en la Figura 1.

![](https://i.imgur.com/JzvMSs4.png)
*Figura 1: Proceso crear un .apk firmado*

A continuación, elegimos la clave con la que queremos firmar la aplicación y rellenamos el usuario de la firma, su contraseña y la contraseña de la propia firma. Podemos ver un ejemplo en la Figura 2.

![](https://i.imgur.com/dkwUiO4.png)
*Figura 2: Datos firma*

En el siguiente paso, simplemente escogemos la opción _V1 (Jar Signature)_ y pulsamos en finalizar. Vemos un ejemplo en la Figura 3.

![](https://i.imgur.com/MjamJnP.png)
*Figura 3: Finalizar firma*

Dentro de nuestro proyecto, en _app/release/app-release.apk_ encontramos el .apk generado.

Tenemos que instalarlo en el dispositivo android en el que queramos usar la aplicación. Para llevar a cabo esta instalación, hay que desactivar los orígenes conocidos de Android y confiar en el desarrollador de la aplicación.

Estos dos últimos pasos difieren según la versión que tengamos de Android. No obstante, al realizar la instalación de la aplicación, Android preguntará si queremos llevar a cabo dichas acciones.

### Desarrollo Telegram

Para el desarrollo del bot se ha utilizado [BotFather](https://telegram.me/botfather) para la creación y personalización del mismo, por otro lado utilizamos [Telegram Bot API](https://core.telegram.org/bots/api) y [python-telegram-bot](https://github.com/python-telegram-bot/python-telegram-bot) para la implementación, haciendo uso de la API que nos facilita el trabajo y nos ofrece gran variedad de comandos diferentes.
Además, como entorno de desarrollo utilizamos PyCharm 2018.3.3 Professional Edition y Telegram Desktop 1.5.7.

Para instalar el entorno de desarrollo usado deberá:
1. Instalar python-telegram-bot:
>Si tiene instalado pip3:
>pip3 install python-telegram-bot
>Si tiene problemas con el comando anterior:
>python3 -m pip install python-telegram-bot
>Si no tiene instalado pip3:
>sudo apt update && sudo apt install python3-pip -y
2. Instalar Pycharm 2018.3.3:
>Nos dirigimos a su [página oficial](https://www.jetbrains.com/pycharm/download/?utm_source=product&utm_medium=link&utm_campaign=PY&utm_content=2018.2#section=windows) y seleccionamos nuestro sistema.
3. Instalamos algún cliente de Telegram:
>[Versión web Telegram](https://web.telegram.org/)
>[Versión de escritorio Telegram](https://desktop.telegram.org/)

4. Clonar el repositorio [decide-europa-cabina](https://github.com/decide-europa-cabina/decide-europa-cabina).
5. Navegar hasta la carpeta **decide-europa-telegram**.
5. Desde ahí ejecutar el comando: $ python3 decide_bot.py.
6. Una vez con todo instalado podemos usar el bot desde su [ruta](https://t.me/decide_europa_cabina_bot).

### Desarrollo de la aplicación de escritorio

Para el desarrollo de la aplicación de escritorio hemos utilizado Electron 4.0.1 y React 16.7, se ha escrito el código utilizando Visual Studio Code 1.30.2.

Para instalar el entorno de desarrollo usado deberá:

1. Instalar [Visual Studio Code](https://code.visualstudio.com/).
2. Instalar [NodeJS](https://nodejs.org/es/).
3. Clonar el repositorio [decide-europa](https://github.com/decide-europa/decide-europa).
4. Navegar hasta la carpeta **decide-europa-desktop**.
5. Desde ahí ejecutar el comando: $ npm install, para instalar las dependencias del proyecto (Electron, React, etc).
6. Una vez con todo instalado podemos iniciar la aplicación usando: $ npm start

## Gestión de incidencias
La gestión de incidencias será llevada acabado con GitHub, en la pestaña *[Issues](https://github.com/decide-europa-cabina/decide-europa-cabina/issues)* del repositorio [decide-europa-cabina](https://github.com/decide-europa-cabina/decide-europa-cabina). Ya sea una *issue* creada por un miembro externo o interno, primeramente deberá seguir estos pasos:

### En caso de fallos

Explicaremos este proceso mediante un ejemplo: hemos encontrado un fallo a la hora de votar con respuestas dicotómicas, en la que al pulsar en la primera opción envia al servidor la segunda.

1. Abrir una *issue*.
2. Poner un título descriptivo.
> Error en las votaciones con respuesta dicotómicas.

3. Rellenar la descripción con los siguientes apartados:

	1. **Breve descripción**: en la que se describa en una o dos lineas el error que hemos encontrado.
	2. **Pasos para reproducir la incidencia**: serie de pasos explicitamente definidos para llegar al fallo.
	3. **Salida obtenida / Salida esperada**: de forma breve se explicará cuál es la salida que obtenemos al realizar los pasos del anterior apartado y cual es la salida que en realida deberíamos esperar.
	4. **Información adicional**: en este apartado se añadirá cualquier información adicional que pueda ser de ayuda como versión del producto utilizado, sistema operativo, navegador, dispositivo, 

	> #### Breve descripción
	> Tras crear una votación con preguntas que tengan dos respuestas (dicotómicas), al seleccionar la repuesta 1, el sistema guarda mi respuesta como si hubiera escogido la segunda opción.
	> #### Pasos para reproducir la incidencia
	> 1. Crear votación con preguntas que tengan dos respuestas
	> 2. Ir a la pagína de la votación
	> 3. Seleccionar una opción
	> 4. Votar
	>
	> #### Salida obtenida / Salida esperada
	> Marca que he votado la opción 2, cuando en realidad debería guardar mi respuesta como la opción 1.
	> #### Información adicional
	> Utilizo la versión x.x.x de decide-europa-cabina en un MacBook Pro con la versión 10.13.3 de macOS.

4. Añadiremos una **etiqueta** en la que se indique el tipo de incidencia, estas pueden ser:
	1. **LOGIC ERROR**: es aquel que supone una anomalía en la lógica espera del software.
	2. **DESIGN ERROR**: cuando el diseño tiene inconsistencias o existen fallos de visualización en las vistas.
	3. **TYPO**: faltas de ortografía en la redacción en cualquiera de los textos del software.
	4. **SECURITY FAILURE**: aquel fallo que nos permite acceder a zonas restringuidas o realizar acciones limitadas sin los permisos necesarios.

	> En nuestro caso le añadiremos la etiqueta **LOGIC ERROR**.
	
5. En caso de que sea un cambio en la vista, se deberá escribir de la forma más detallada posible un *check list* que reuna una serie de premisas que debe cumplir el cambio. Por ejemplo, si la *issue* trata de un cambio en la validación del formulario para iniciar sesión, el *check list* deberá ser algo así:

	> [ ] Cuando se introduzca un usuario y contraseña incorrecto deberá mostrar una notificación.
	>
	> [ ] El nombre de usuario debe tener una longitud mayor de tres caracteres.

### En caso de incremento

Un incremento es toda aquella petición de cambio que no viene derivado de un fallo sino que se produce como mejora en el software. En caso de querer realizar/proponer un incremento debemos:

1. Abrir una *issue*.
2. Poner un título descriptivo.
3. Realizar una descripción lo más detallada posible del incremento. En caso de no disponer de toda la información disponible en el momento de abrir la *issue* se deberá escribir en los **comentarios** de la misma los detalles del cambio conforme se vayan sabiendo.
4. Añadir la etiqueta **INCREMENTAL**.


### Gestión de incidencias internas
Dentro del equipo decide-europa-cabina se contemplan los siguientes roles:

* Coordinador del grupo: Carlos Ortiz Prieto
* Coordinador de las *issues*: Alejandro Santos Montaño
* Encargado de una *issue*: es la persona encargada de resolver una *issue*, este rol lo puede ocupar cualquier miembro de dedice-europa-cabina
* Revisor de una *issue*: es la persona encargada de asumir el proceso de revisión, este rol lo puede ocupar cualquier miembro de decide-europa-cabina.

Se han definido procesos de actuación que contemplan los pasos a seguir por cada rol en determinadas situaciones:

#### Proceso de actuación ante una incidencia para un miembro de decide-europa-cabina

Un miembro de decide-europa-cabina puede reportar y solucionar él mismo una incidencia sin necesidad de actuación del *coordinador de issues*, Alejandro Santos Montaño, esta figura solo aparecerá cuando comience el proceso de revisión. A los pasos anteriormente descritos en los apartados **Incidencia** e **Incremento**, se añaden:

1. Determinar la prioridad que tendrá la incidencia (las etiquetas son explicadas en el siguiente apartado **Proceso de actuación para el coordinador de *issues* de decide-europa-cabina**)
2. Añadir otra etiqueta en la que se indique el estado de la misma (explicadas en el siguiente apartado **Proceso de actuación para el coordinador de *issues* de decide-europa-cabina**)
3. Tras esto se deberán seguir los pasos descritos en el apartado **Proceso de actuación para el encargador de resolver la *issue***

#### Proceso de actuación para el coordinador de *issues* de decide-europa-cabina cuando la incidencia ha sido creada por un miembro externo.

Si un miembro de Decide-Europa crea una incidencia para Decide-Europa-Cabina, esta incidencia será creada en el repositorio de Decide-Europa y será Carlos Ortiz como coordinador el encargado de escalarla al repositorio de Decide-Europa-Cabina.

Los pasos a seguir por el coordinador cuando se le avise serán:

1. Determinar la prioridad que tendrá la incidencia, y se le añadirá una etiqueta: 
	1. **CRITICAL**: usualmente se añadirá cuando sea un error, el cual debe ser resuelto de forma inmediata pues afecta de forma directa a los usuario de *decide*.
	2. **HIGH**: incidencia relevante que paraliza en parte el progreso del equipo.
	3. **MEDIUM**: incidencia con cierta urgencia sin que esta sea bloqueante.
	4. **LOW**: no existe ninguna prisa para resolver la incidencia dado que es irrelevante.
2. Añadir otra etiqueta en la que se indique el estado de la misma: 
	1. **INVALID**: la incidencia abierta no cumple con el cometido del equipo de cabina de decide-europa.
	2. **DENIED**: el equipo no va a proceder a realizar esa incidencia.
	3. **ACCEPTED**: la incidencia tiene toda la información necesaria.
	4. **DUPLICATED**: la incidencia ya ha sido reportada/propuesta.
	5. **IN PROGRESS**: la resolución de la incidencia está en progreso.
	6. **COMPLETE**: la incidencia ha sido resuelta de forma exitosa.
3. Asignar la incidencia en el apartado *Assignees* a una persona encargada de arreglarla y otras dos personas para el proceso de revisión. El coordinador añadirá un comentario donde mencione (utilizando @) a los dos revisores, siguiendo el siguiente formato:

	> Los revisores de esta incidencia serán @usuario1 y @usuario2 
	
4. Si el encargado de resolver una *issue* le solicita que le asigne revisores a su *issue*, porque aún no los tiene, el coordinador deberá añadir las personas que crea disponibles y capacitadas para llevar a cabo la revisión.
	
5. En caso de que el proceso para resolver la incidencia no se realice de forma inmediata se puede asignar dicha incidencia a un **milestone** concreto.

Además, el coordinador deberá controlar que la persona encargada de resolver las incidencias y de revisarla hagan el trabajo.

##### Posibles problemas
Si la **incidencia** reportada está ya **duplicada**, el coordinador pondrá un **comentario** donde se **referencie** a la **incidencia original** y se **cerrará la duplicada**. 

En caso de que la incidencia haya sido reportada por un miembro externo, y **no aporte la información suficiente**, el coordinador o el encargado de resolverla podrá decidir **rechazarla** y cerrarla o **pedir más información** a Carlos Ortiz Prieto a través del sistema de comentarios.

#### Proceso de actuación de los revisores

Un revisor será el encargado de comprobar las siguientes cosas:

1. **Que esté completo**: se considerará completo cuando estén implementados todos los cambios que se reflejen en la *issue* asociado a la rama.
2. **Que sea estable**: se considerará estable cuando tengan al menos tres pruebas unitarias que corroboren que lo realizado no produzca ningún fallo. En casos más particulares que no permitan realizar pruebas unitarias, como cambios de diseño, validaciones en el front-end, etc, deberá cumplir un *checklist* reflejado en la *issue*. Esto será así solamente en los cambios que tengan sentido, dado que un cambio de documentación, de configuracion, etc, puede no servir estos métodos y simplemente usar comprobaciones manuales.

El procedimiento de revisión será el siguiente:

1. El revisor utilizando los comandos descritos en el documento *Trabajando con ramas* se descargará la rama con los cambios.
2. Realizará distintas pruebas para asegurar la integridad del sistema mediante la ejecución de las pruebas unitarias y realizando de forma manual comprobaciones usando la interfaz de la web.
3. En caso de que el encargado del cambio haya realizado las pruebas unitarias se revisarán y ejecutarán, si se ha realizado un *checklist* se comprobará cada punto del mismo.
4. Si surgen dudas sobre la implementación se puede preguntar al encargado utilizando los comentarios de *issue*.
5. Si se observan fallos, el revisor puede considerar que es un fallo en el que merece la pena crear una *issue* hija, como se describe en el apartado "*Issues* anidadas", en la que prosiga la discusión sobre ese fallo en concreto. En caso contrario, puede reportar los fallos en los comentarios de la *issue* tratando siempre de ser lo más detallado posible.
6. En caso de un incremento, si el encargado de realizarla ha realizado *issues* anidadas, el revisor también deberá comprobar las mismas sin necesidad de que se les asigne en la *issue* hija.
7. En caso de no observar ningún tipo de fallo se añadirá un comentario especificando que todo está correcto por parte del revisor.


#### Proceso de actuación para el encargado de resolver la *issue*

1.  En caso de ser necesario, el encargado de resolver la *issue* puede requerir información al creador de la misma mencionándolo utilizando el @.
2. La persona encargada de resolver la incidencia, primero deberá cambiar la etiqueta de **ACCEPTED** a **IN PROGRESS**, si no lo está todavía.
3. Luego deberá resolver la incidencia siempre siguiendo lo descrito en los documentos **Estrategia de ramas** y **Política de commits** disponibles en la [wiki](https://github.com/decide-europa-cabina/decide-europa-cabina/wiki) de decide-europa-cabina.
5. Cada vez que se quiera que los revisores comprueben algo se avisará a los mismos mencionandolos en un comentario o se avisará al coordinador (usando los comentarios) para que los asigne si aún no lo están, indicando que esta *issue* está lista para el proceso de revisión o la *issue* hija o cualquier parte que quieres que comprueben, también se puede especificar si no se quiere que comprueben algo o advertencias.
6. Durante el proceso de revisión, cada vez que los revisores mencionen un fallo que debas cambiar, al subir ese cambio deberás avisarlos diciendo que ya está arreglado el fallo que menciona @revisor1.
7. Una vez completado el proceso de revisión, si la incidencia fue creada por un miembro externo, se mencionara a este miembro para que compruebe si realmente el cambio realizado cumple con lo esperado. Si el usuario no reporta ningún otro fallo y está de acuerdo con la solución ofrecida, el encargado procederá a cerrar la incidencia, cambiar la etiqueta a **COMPLETE** y a realizar un *merge* al *master*.

Toda incidencia creada por un miembro externo y resuelta por un encargado, si no recibe una nueva respuesta por parte del usuario en un plazo de 10 días, será cerrada.


#### *Issues* anidadas

Durante el proceso de realización de incrementos significativos (desarrollo de un módulo de votación con gran carga lógica) o durante el proceso de revisión se pueden crear *issues* derivadas de la *issue* principal. En ambos casos se pondrá un comentario en la *issue* padre en el que diga:

>Se tratará el siguiente problema ****describe el problema en lineas muy generales**** en la *issue* #ID\_ISSUE_HIJA

Cabe destacar que los cambios de esa *issue* anidada se pueden realizar en la rama de la *issue* padre sin necesidad de que crear una nueva rama

Dos casos:

##### *Issues* derivadas del proceso de revisión

En caso de que a raiz del proceso de revisión del cambio en una *issue* se observen otros fallos, el revisor puede considerar si la magnitud del fallo (porque pueda producir muchos comentarios y no tiene una estricta relación con la *issue* que se está tratando) merece la pena abrir una nueva *issue* derivada de la que está revisando. Esto se realizará con el objetivo de no emborronar los comentarios de una *issue* que debe mantenerse legible.

En la *issue* hija creada por el revisor se asignará en el apartado *Asignees* al encargado de resolver la *issue* padre y a él mismo y deberá seguir los pasos indicados en el apartado **Incidencias** de este documento.

##### Grandes *issues*

El programador Juan Molina tiene una *issue* donde está programando un framework JavaScript para manejar el front-end de la aplicación. Dado que es una incidencia que conllevará cierta cantidad de commits, se pueden crear *issues* hijas en las cuales se realicen ciertos cambios.

Por ejemplo Juan, podría tener su *issue*: 
> Crear framework para el front-end de la web

Y sus hijas: 
> Enrutador del framework
> 
> Uso de plantillas

Los revisores de las *issues* de incremento que se deriven en otras *issues*, tal y como se explica en este apartado, deberán también revisar esas *issues* derivadas.

#### En caso de *issue* cerrada

1. Si una persona, o el mismo encargado de la *issue*, encuentra un fallo relacionado con una *issue* ya cerrada **puede volver a abrir la issue** escribiendo un comentario que guarde una estructura similar a lo comentado en el apartado **Incidencia** del presente documento para describir el fallo encontrado o con un simple comentario puede valer mientras sea descriptivo ya que consideramos que la información más importante acerca del error es la misma que la que viene en la descripción de la *issue*.

2. El encargado de resolver esa *issue* deberá atender el problema y crear de nuevo la rama, en caso de que ya se encuentre eliminada, para solucionar el problema. Una vez solucionado, volverá a avisar a los revisores utilizando el sistema de comentarios para iniciar el proceso de revisión.

#### Ejemplo real al encontrar fallo en otra issue

A continuación describiremos el proceso de creación de una issue anidada al haber descubierto una incidencia durante el proceso de revisión de la *issue* [Interfaz de votación Sí/No](https://github.com/decide-europa-cabina/decide-europa-cabina/issues/5) que se refleja en la *issue* hija [Error en las votaciones con dos respuestas #14](https://github.com/decide-europa-cabina/decide-europa-cabina/issues/14):
1. Creamos la *issue* siguiendo los pasos descritos en el apartado *En caso de incidencia*:
    >Breve descripción: Al crear un votación con dos respuestas diferentes a "Sí", "No", no te deja votar, ya que se selecciona la opción pero no se envía al servidor.
    >Pasos para reproducir la incidencia:
    >* Creo una votación con una pregunta(descripción=¿"Cuántos regalos?", opcion0= "uno", opcion1 = "dos").
    >* Añado un usuario al censo.
    >* Voy a la página de la votación.
    >* Me autentico con ese usuario.
    >* Selecciono una de las dos respuestas. (No puedo enviar mi respuesta).
    >
    >Salida obtenida/Salida esperada: Se espera que se pueda votar, sin embargo, no hay ninguna forma de enviar ese voto.
    >Información adicional: No procede.
2. Le añadimos las etiquetas correspondientes, en este caso: **LOGIC ERROR**, **HIGH** y **ACCEPTED**.
3. Asignamos al responsable de la *issue* padre, en este caso @asvsanchez.
4. En la *issue* padre escribimos un comentario donde se describa el problema y el id de la *issue* donde se tratará:
> Se tratará el siguiente problema que encontramos al crear votaciones con una pregunta con dos respuestas diferentes a "sí" o "no" en la *issue* #14

5. El encargado una vez se ponga a solucionar la incidencia cambiará la etiqueta de **ACCEPTED** a **IN PROGRESS**. Cuando la haya solucionado subirá el cambio en los *commits* necesarios donde el ID que se ponga sea el de la *issue* hija.
6. El encargado crea el checklist para la validación y avisa al revisor que creó la incidencia.
7. El revisor revisa los cambios y notifica el resultado.
8. Si se han solventado los errores, el revisor o el encargado pasa la *issue* de **IN PROGRESS** a **COMPLETE** y la cierra.

### Gestión de incidencias externas
Si un miembro externo al equipo de decide-europa-cabina reporta una incidencia, será Carlos Ortiz Prieto como coordinador del grupo, quien escribirá dicha incidencia en una *issue* y avisará en los comentarios al ***coordinador de issues*** del equipo decide-europa-cabina: **Alejandro Santos Montaño**, para que estudie la incidencia y realice los pasos descritos en el apartado **Proceso de actuación para el coordinador de *issues* de decide-europa-cabina**.

En caso de que el encargado de llevar a cabo la issue tenga alguna **duda** sobre la **resolución** de esta, será Carlos Ortiz Prieto como coordinador el que se encargue de preguntar al equipo que ha creado dicha incidencia.

## Gestión de depuración
Cuando se detecta un error lo primero que hay que hacer es avisar a la persona que creó el código donde supuestamente se está produciendo ese error. Para ello se deben seguir los pasos de **En caso de incidencia** del anterior apartado. Como resumen debemos saber que al reportar un error el mensaje tiene un formato establecido en el que se menciona cómo reproducirlo, la salida que se obtiene y la que se debería obtener, así como, un apartado de información adicional no obligatorio.

Lo que la persona encargada de arreglar el fallo tiene que hacer para reproducirlo es seguir los pasos que le dio la persona que reportó el fallo para hacer esto.

Cuando un miembro del equipo tiene que reproducir un fallo el uso de *logging* o *debugging* depende de su criterio, aunque en nuestro equipo tenemos una mayor inclinación por el *debugging* consideramos que el uso de *logging* puede ser ventajoso en algunos casos.

La persona que arregla el fallo debe proceder a diagnosticar el software mediante la formulación de una serie de hipótesis que nos lleven a realizar experimentos de los cuales anotemos los pasos de lo que estamos haciendo para no perder la traza. Tras este diagnóstico seremos capaces de encontrar el fallo y la causa que lo provoca.

A partir de las hipótesis anteriores se arregla el fallo (el fallo se considera arreglado cuando la salida coincide con lo que se esperaba) y una vez arreglado se comprueba que el cambio no haya provocado que otras partes del proyecto se rompan. Si el cambio ha supuesto tocar la lógica de la aplicación o puede afectar a los tests es necesario volver a ejecutar estos últimos.

Finalmente la persona que ha arreglado el fallo realiza una pequeña etapa de reflexión en la que analiza por qué se ha podido producir ese fallo para evitar volver a cometer uno similar en el futuro.

Una vez hecho todo esto se sube el cambio para que sea revisado por los revisores.

#### Ejemplo real

La incidencia que puede verse en la Figura 4 fue derivada de encontrar un error al mostrar las votaciones sin descripción.

![](https://i.imgur.com/FMGC9om.png)
*Figura 4: Incidencia error descripción*


El encargado de arreglar el fallo fue Alejandro Santos Montaño. 

Como vemos en el mensaje de la incidencia se establece una descripción indicando qué fallo se ha producido, en este caso cuando no había descripción salía un cuadrado azul vacío. Se especifican los pasos que hay que seguir para reproducirla y se indica cual debería ser la salida una vez arreglada.

En ese momento Alejandro Santos se fue a la rama en la cual se había generado el código que había producido esta incidencia, esa rama es AÑADIR_DESCRIPCION_CABINA_#11. Una vez ahí reprodujo la incidencia con los pasos que le había indicado el revisor, los siguió y comprobó que la salida coincidía con la incidencia detectada.

No se usó *logging* o *debugging* en este proceso de depuración porque el fallo era muy pequeño y no era necesario el uso de estos.

Después de diagnosticar la aplicación para ver qué estaba pasando, se sacó una sola hipótesis ya que había una certeza absoluta de que esa era la solución correcta. Esta hipótesis decía que el error era debido a que no se miraba si existía la descripción antes de mostrarla.

Se hizo un experimento añadiendo una condición que decía que solo se mostraba si existía la descripción, se probó qué pasaba cuando hubiera una votación sin descripción y ya no aparecía más el cuadrado azul, esta era la salida esperada por lo que se encontró cual era la causa del error.

Al ser un cambio púramente de interfaz sin que haya afectado a la lógica de la aplicación estaba garantizado que no había otras partes de la aplicación que se hubieran visto afectadas.

El encargado de arreglar el fallo dedujo que al mostrar un campo se debe tener en cuent si ese campo se encuentra vacío para no mostrar nada o se debe poner un texto indicando que no hay nada.

Una vez arreglado el fallo se subió la rama con el fallo arreglado el cual fue revisado por el revisor Alejandro Sánchez Villarín. La revisión fue éxitosa y se incorporó el cambio posteriormente a la rama master.



## Gestión del código fuente

### Política de *commits*

#### ¿Cuándo puedo hacer un *commit*?
Un *commit* se lleva a cabo cada vez que exista un cambio lógico. Se debe diferenciar entre un cambio para resolver un error, el cual será marcado como **SOL**, al principio del título, y un cambio que introduce un incremento que será marcado como **INC**. Existe un caso especial, en el caso de que queramos subir documentación, sin que esté relacionado con ninguna *isssue* en el que pondremos **DOC**.

Se considera un cambio lógico:

* Todos los cambios necesarios para solucionar un error.
* Añadir/Modificar/Borrar la estructura base de una clase.
* Añadir/Modificar/Borrar un método o varios, siempre y cuando estos estén totalmente relacionados y en caso de separarse no ofrezcan ninguna funcionalidad.

#### ¿Cómo hago un *commit*?

Para realizar un *commit*, se debe emplear la siguiente estructura:

* Primera línea (Título):
	* SOL ó INC CABINA
	* Establecer el *issue* al que está asociado el commit.
	* Título que identifica el cambio realizado como máximo entre 80 y 100 caracteres.
* Línea en blanco
* Descripción:
	* Establecer la causa del cambio.
	* Describir el comportamiento del código antes de realizar el cambio.
	* Describir el comportamiento del código después de realizar el cambio.

##### Caso especial

En caso de subir un documento que no esté relacionado con una *issue* solo se pondrá *DOC* junto con el nombre del documento en el título y una breve descripción del mismo en la descripción.

#### Ejemplo hipotético

![](https://i.imgur.com/6N1bWOe.png)
*Figura 5: Ejemplo de error*

SOL CABINA #1 – Arreglo en el mensaje que se imprime por pantalla, se contradecía con la condición.

*Línea en blanco*

Causa: Corrección del mensaje que imprimía por pantalla “menor que cero” cuando el condicional era “num > 0”

Antes del cambio: El mensaje de error indicaba que era “menor que cero”, cuando se cumplía la condición “num > 0” 

Después del cambio: El mensaje de error indica que es “mayor que cero”, si la condición “num > 0” se cumple.

#### Ejemplo real

[Commit](https://github.com/decide-europa-cabina/decide-europa-cabina/commit/8b4920d753e0aa30568e9e0dd4740f869ce9f436) realizado por @CarlosW4E para la *issue* [#17 Listado de votaciones en la aplicación android](https://github.com/decide-europa-cabina/decide-europa-cabina/issues/17) sobre un incremento lógico:

INC CABINA #17 - Listado de votaciones en la aplicación de Android

Causa: Añadir la primera pantalla de la aplicación con todas las votaciones disponibles.
Antes del cambio: solamente había un proyecto base para la aplicación.
Después del cambio: en la aplicación ya se puede ver el listado de las votaciones.

-------------------------------

[Commit](https://github.com/decide-europa-cabina/decide-europa-cabina/commit/c6cf12f93101f48abebf50051ae90100fe824160) realizado por @Clebal para la *issue* [#1 Listado de votaciones en la aplicación android](https://github.com/decide-europa-cabina/decide-europa-cabina/issues/1) sobre una incidencia en una función:

SOL CABINA #1 - Arreglado fallo en función isVotingActived

Causa: En la vista donde se muestra el listado de votaciones no se estaba mostrando bien el botón que te permite entrar a una votación.
Antes del cambio: Se podía acceder a una votación sin empezar
Después del cambio: Se ha definido correctamente la lógica de esa función

--------------------------------

[Commit](https://github.com/decide-europa-cabina/decide-europa-cabina/commit/3ce6b8641d8032074ef0e111a90d7ae110f85500) realizado por @asvsanchez para la *issue* [#1 Listado de votaciones en la aplicación android](https://github.com/decide-europa-cabina/decide-europa-cabina/issues/15) sobre un incremento:

INC CABINA #15 - Implementación del proceso de votación

Causa: ampliar el sistema para que además de listar pueda votar.
Antes del cambio: el bot no implementaba la función para votar.
Después del cambio: el bot implementa la función aunque falta el cifrado para guardar el voto. Además se arreglan errores del comando /question.

-------------------------------
[Commit](https://github.com/decide-europa-cabina/decide-europa-cabina/commit/85f99074d0affb427a1f18673b69f6a36fcf9eb1) realizado por @santosale para la *issue* [#1 Listado de votaciones en la aplicación android](https://github.com/decide-europa-cabina/decide-europa-cabina/issues/13) sobre un incremento:

INC CABINA #13 - Proceso guiado de votación

Causa: Añadir un proceso guiado de votación.
Antes del cambio: No había un proceso guiado de votación.
Después del cambio: El usuario puede realizar la votación de forma guiada si lo desea.

### Estrategia de ramas

En este documento definiremos el “usage model” de la/s herramienta/s que vamos a utilizar y trataremos de responder las preguntas sobre cómo se gestionan las ramas, qué permisos se dan a los usuarios, cómo se hacen los merge, con qué frecuencia, por qué motivos se crean las ramas, cómo se eliminan, entre muchas otras.

Las ramas tienen una importancia clave en nuestra gestión del código fuente dado que nos permite llevar una línea de desarrollo independiente que comparte parte de historia común con la rama padre. 

Nuestra motivación para crear ramas es por motivos **funcionales** dado que crearemos **una rama cada vez que queramos realizar un cambio funcional o de corrección**. Los cambios surgirán de las *issues* que se añadan en el proyecto, de forma que las ramas creadas para realizar los cambios deberán tener su nombre en snake case uppercase de la siguiente forma: **NOMBRE\_DESCRIPTIVO\_#IDISSUE**. Por ejemplo, dada la siguiente *issue* en la Figura 6:

![](https://i.imgur.com/7xWBEvl.png)
*Figura 6: Issue fallo diseño votación*

> **IMPORTANTE**: La incidencia descrita en esta imagen no supone un modelo, para futuras incidencia se deberá seguir el manual denominado: *Proceso de gestión de incidencias*.

1. Crearemos un *branch* de nombre: **FALLO\_DISEÑO\_VOTACIÓN\_#2** 
2. Subimos la rama al repositorio (esto no se tiene por qué dar de forma inmediata, el encargado de resolver la *issue* decidirá cuando realizar este paso, siempre antes del proceso de revisión)
3. Realizaremos los cambios necesarios en esta rama.

Todo ello siguiendo los comandos definidos en el documento [Trabajando con ramas](https://github.com/decide-europa-cabina/decide-europa-cabina/wiki/Trabajar-con-ramas)

### Consideraciones a tener en cuenta

En caso de tener que subir cambios referentes a **documentación** o **archivos de configuración** de servicios como TravisCI, Heroku, etc, que no tengan una *issue* asociada **NO** será necesario realizar una rama.

Una vez se hayan terminado los cambios de una *issue* deberán pasar a la rama master de forma que quede disponible para todos. Es importante remarcar que la **rama master** debe ser totalmente **estable** y **completa** por lo que hay que tener especial cuidado al meter los cambios realizados en una rama. Según lo descrito en el documento *Proceso de gestión de incidencias* será **estable** y **completa** cuando haya acabado el proceso de revisión.

Hay que tener mucho cuidado cuando se produzcan conflictos dado que es un momento delicado en el que git pedirá la intervención manual del desarrollador para saber cómo solucionarlo. En caso de poder, **se ruega que se resuelva entre l@s dos responsables del conflicto**. Luego de esto hacer una comprobación de que todo sigue como se espera.

### Ejemplo real

Creamos la *Issue* [Establecer un proceso guiado de votación #13](https://github.com/decide-europa-cabina/decide-europa-cabina/issues/13) y creamos un *branch* con nombre: **PROCESO_GUIADO_VOTACION_#13**. De forma que queda reflejado de forma descriptiva a que *issue* pertenece y su identificador. Los cambios para incrementar el sistema que se describen en la *issue* se llevan a cabo en la *branch* citada, primero en local y luego se suben al servidor. 

#### Otras ramas creadas a partir de una *issue* son:

* Rama: [CLIENTE_VOTACION_ELECTRON_#1](https://github.com/decide-europa-cabina/decide-europa-cabina/tree/CLIENTE_VOTACION_ELECTRON_%231), Issue:  [Implementar cliente en Electron](https://github.com/decide-europa-cabina/decide-europa-cabina/issues/1)
* Rama: [CLIENTE_VOTACION_ANDROID_#4](https://github.com/decide-europa-cabina/decide-europa-cabina/tree/CLIENTE_VOTACION_ANDROID_%234), Issue:  [Implementar cliente móvil para Android](https://github.com/decide-europa-cabina/decide-europa-cabina/issues/4)
* Rama: [IMPLEMENTACION_INTERFAZ_SI_NO_#5](https://github.com/decide-europa-cabina/decide-europa-cabina/tree/IMPLEMENTACION_INTERFAZ_SI_NO_%235), Issue:  [Interfaz de votación Sí/No](https://github.com/decide-europa-cabina/decide-europa-cabina/issues/5)
* Rama: [AUTOMATIZACION_CONSTRUCCION_PRUEBAS_#7](https://github.com/decide-europa-cabina/decide-europa-cabina/tree/AUTOMATIZACION_CONSTRUCCION_PRUEBAS_%237), Issue:  [Automatización de la construcción y las pruebas en local](https://github.com/decide-europa-cabina/decide-europa-cabina/issues/7)
* Rama: [FALLOS_DOCUMENTOS_MILESTONE_2_#8](https://github.com/decide-europa-cabina/decide-europa-cabina/tree/FALLOS_DOCUMENTOS_MILESTONE_2_%238), Issue:  [Fallos documentos Milestone 2](https://github.com/decide-europa-cabina/decide-europa-cabina/issues/8)
* Rama: [IMPLEMENTACION_INTERFAZ_VARIAS_RESPUESTAS_#9](https://github.com/decide-europa-cabina/decide-europa-cabina/tree/IMPLEMENTACION_INTERFAZ_VARIAS_RESPUESTAS_%239), Issue:  [Interfaz de votación para varias respuestas](https://github.com/decide-europa-cabina/decide-europa-cabina/issues/9) 
* Rama: [DESAUTENTICACION_AUTOMATICA_CABINA_#10](https://github.com/decide-europa-cabina/decide-europa-cabina/tree/DESAUTENTICACION_AUTOMATICA_CABINA_%2310), Issue:  [Desautenticación automática cabina](https://github.com/decide-europa-cabina/decide-europa-cabina/issues/10) 
* Rama: [AÑADIR_DESCRIPCION_CABINA_#11](https://github.com/decide-europa-cabina/decide-europa-cabina/tree/A%C3%91ADIR_DESCRIPCION_CABINA_%2311), Issue:  [Añadir descripción en la cabina de votación](https://github.com/decide-europa-cabina/decide-europa-cabina/issues/11) 
* Rama: [IMPLEMENTACION_ORDENACION_ESTILOS_INTERFAZ_#12](https://github.com/decide-europa-cabina/decide-europa-cabina/tree/IMPLEMENTACION_ORDENACION_ESTILOS_INTERFAZ_%2312), Issue:  [Implementar estilos finales de la interfaz de votación](https://github.com/decide-europa-cabina/decide-europa-cabina/issues/12)
* Rama: [PROCESO_GUIADO_VOTACION_#13](https://github.com/decide-europa-cabina/decide-europa-cabina/tree/PROCESO_GUIADO_VOTACION_%2313), Issue:  [Establecer un proceso guiado de votación](https://github.com/decide-europa-cabina/decide-europa-cabina/issues/13)
* Rama: [CLIENTE_VOTACION_TELEGRAM_#15](https://github.com/decide-europa-cabina/decide-europa-cabina/tree/CLIENTE_VOTACION_TELEGRAM_%2315), Issue:  [Implementar bot en Telegram para la votación](https://github.com/decide-europa-cabina/decide-europa-cabina/issues/15)
* Rama: [VISTA_LISTA_VOTACIONES_19](https://github.com/decide-europa-cabina/decide-europa-cabina/tree/VISTA_LISTA_VOTACIONES_%2319), Issue:  [Vista que lista las votaciones antes de votar](https://github.com/decide-europa-cabina/decide-europa-cabina/issues/19)

## Gestión de la construcción e integración continua

La gestión de la construcción e integración continua es realizada principalmente usando TravisCI, un servicio distribuido para la integración continua usado para **construir** y **probar** el software que tenemos en nuestro repositorio tras cada *commit*. 

En nuestro caso, hemos configurado TravisCI para que realice tres *builds* cada uno de ellos con una versión distinta de Python pero manteniendo la versión de Django (2.0) y PostgreSQL (9.6):

* Python 3.6
* Python 3.5
* Python 3.7.1

Cabe destacar que para usar Python 3.7.1 hemos utilizado una *matrix* para que se ejecute en paralelo a las otras dos pruebas dado que para usar esta versión de Python se requiere utilizar Ubuntu Xenial, lo cual se indica con el parámetro *dist*.

Cada *build* supone un grupo de *jobs* que se encargarán de:

1. Montar el entorno con la versión de Python y PostgreSQL escogida.
2. Desde la carpeta decide dentro del repositorio instalará las dependencias que usa nuestro sistema junto con Django.
3. Tras esto, montará el sistema, en primer lugar utilizará el archivo local_settings.travis.py como local_settings.py copiándolo con otro nombre haciendo uso del comando cp.
4. Una vez esté listo, se creará un usuario y una base de datos, y migrará los datos de la aplicación Decide a la base de datos creada en el entorno.
6. Por último, una vez esté el sistema listo, se ejecutarán todas las pruebas que tenga nuestra aplicación Django.

En caso de que ninguna de estos pasos falle tendremos una *build* o construcción de nuestro sistema terminada. Una vez hecho esto, hemos integrado TravisCI con Heroku, el cual se explica en el apartado **Sobre Heroku**. 

### Integración continua en local

Por otra parte, hemos creado una pequeña herramienta que se encarga de realizar la integración continua en local.

Esta se encuentra en el archivo **ejecutar.py** dentro de la carpeta **decide**. Para ejecutarlo simplemente debemos, estando en el directorio del archivo, ejecutar con el siguiente comando:
> $ python ejecutar.py

Esta herramienta, comprueba si se ha cambiado el requirements.txt, en ese caso, lo vuelve a ejecutar. Además, realiza la migración, pregunta al usuario si desea ejecutar los test y si todo ha ido bien despliega el servidor local.

Para comprobar si el requirements se ha cambiado desde su última ejecución, se guarda en el archivo *decide/checkVersion.txt* el hash del requirements.txt y comprueba si se ha cambiado.

## Gestión de liberaciones, despliegue y entregas

### Liberaciones

El código fuente del proyecto será liberado bajo la licencia GNU AGPLv3, de la que luego hablaremos. Para ello, generamos archivos ***release*** con versiones estables del mismo (siguiendo el proceso explicado en el apartado de **Entregas** de este documento), además antes de esto se ejecutarán pruebas y se subirá la versión a [Heroku](http://decide-europa-cabina.herokuapp.com/). Por otra parte, el repositorio estará siempre actualizado y disponible para su uso.

Todo el código generado será liberado de forma pública y accesible en nuestro [GitHub](https://github.com/decide-europa-cabina/decide-europa-cabina). Además del código, liberaremos toda la documentación disponible, de forma que se facilite lo máximo posible la labor de difusión, para ello utilizaremos los archivos README.md, los documentos de la carpeta *doc* y la Wiki de GitHub.

#### Licencias

La licencia de software, como contrato entre el equipo decide-europa-cabina y el usuario, ha sido **GNU Affero General Public License v3.0 (GNU AGPLv3)**. La razón principal de nuestra elección se debe a que Decide cuenta con la misma licencia y esta nos obliga a que los productos derivados de Decide deban tener licencias similares a la que este tiene.

Con esta licencia protegemos nuestros derechos de forma que hacemos valer los derechos de autor del software y ofrecemos una licencia que permite legalmente copiar, distribuir y/o modificar el software.

Otra de las razones por la que hemos escogido esta licencia es porque permite que el público pueda hacer una versión modificada de la aplicación sin tener que liberar el código fuente, nos interesa esta característica para que otros desarrolladores en un futuro puedan coger y mejorar la aplicación. Además que la persona que realice una versión modificada debe de hacer público el código fuente para que otros puedan usarlo.

Comparando las diferentes alternativas, con las restricciones de que debe ser similar a esta y analizando las ventajas que GNU AGPLv3 nos ofrecía, preferimos el uso de esta licencia.

### Despliegue

Para el despliegue se consideran dos forma de realizarlo: una de ellas en local utilizando Docker y otra de ellas en producción usando Heroku.

El despliegue en producción se lleva a cabo cada vez que se añade algún commit al repositorio remoto. En este momento TravisCI ejecutará los tests y si todo es correcto, desplegará la aplicación en la URL que se menciona en el apartado **Sobre Heroku**.

#### Sobre Docker
Un miembro de decide-europa-cabina puede desplegar en su propio ordenador de manera aislada la última versión del proyecto que se encuentra en el repositorio usando Docker.

Usamos Docker para poder desplegar nuestro software abstrayendolo de nuestro ordenador mediante el uso de *contenedores*, con la idea de que cualquier integrante del grupo no se tenga que preocupar por dependencias, bases de datos... disponiendo del mismo entorno de despliegue que los demás integrantes.

Además, utilizamos Docker Compose para poder trabajar con múltiples contenedores a la vez, pues tenemos un contenedor para la base de datos, otro para decide y otro para el servidor web.

El proceso para el despliegue en Docker, suponiendo que está instalando, en caso contrario siga [estas instrucciones](https://1984.lsi.us.es/wiki-egc/index.php/Gesti%C3%B3n_del_despliegue:_Taller_de_Docker), es el siguiente:

1. Una vez clonado el proyecto del repositorio navegamos a la carpeta docker:
> $ cd docker
2. Ya en esta procedemos a levantar los contenedores utilizando el siguiente comando:
> $ docker-compose up –d
> Lo que hará será seguir las instrucciones marcadas por el docker-compose.yml para generar los contenedores, imágenes y vólumenes necesarios para hacer funcionar el sistema de forma aislada en Docker. El *flag -d* se utiliza para ejecutar en segundo plano Docker. Cuando se quiera parar los contenedores levantados se ejecutará el siguiente comando:
> $ docker-compose down
3. Por último, crearemos un superuser que pueda acceder a la administración del sistema Decide levantado en la dirección http//localhost:8000 :
> $ docker exec -ti decide_web ./manage.py createsuperuser


#### Sobre Heroku

Para el despliegue en producción, hemos utilizado un servicio de *cloud computing* llamado Heroku, que nos permite desplegar nuestro software de manera sencilla en un entorno distribuido de producción sin tener que realizar apenas ninguna configuración. Para configurar Heroku hemos seguido la siguiente [guía](https://1984.lsi.us.es/wiki-egc/index.php/Despliegue_(Heroku))

En decide-europa-cabina hemos añadido Heroku como el último paso de la integración continua, de esta forma, cuando todas las pruebas han sido ejecutadas sin fallos, TravisCI se encarga de desplegar la *build* generada a partir del repositorio en la siguiente dirección alojada en Heroku: http://decide-europa-cabina.herokuapp.com. Para realizar esta integración, hemos necesitado seguir los siguientes pasos:

1. Primer será necesario generar un *token* con el siguiente comando:
> $ travis encrypt $(heroku auth:token) --add deploy.api_key
2. Luego, dentro del .travis.yml añadimos al final las siguientes lineas:
> deploy:
  skip_cleanup: true
  provider: heroku
  api_key:
    secure: HEROKU_API_KEY
  app: decide-europa
  strategy: git
  skip_existing: true
  on:
   branch: master
  repo: decide-europa-cabina/decide-europa-cabina
  condition: $TRAVIS_PYTHON_VERSION = 3.7.1
3. Por último, subiremos el archivo recien modífico al repositorio remoto.


### Entregas

Para la realización de las entregas se han definidos dos procedimientos distintos:

El primero se ha realizado utilizando TravisCI para que automatice el siguiente proceso: cuando se realice un *commit* a la rama master, TravisCI se encagará de generar una *release* cuyo nombre siga el formato **canary-diamesaño-horaminuto**, por ejemplo: canary-02122018-1030 será un commit realizado el día dos de diciembre de 2018 a las 10:30.

El segundo procedimiento se realiza de forma manual, definido exclusivamente cuando se va a lanzar una nueva versión del proyecto. En este caso el coordinador del grupo, Carlos Ortiz Prieto (@CarlosW4E) será el encargado de siguiendo los siguientes pasos crear una nueva versión:

1. Desde la página de [*releases*](https://github.com/decide-europa-cabina/decide-europa-cabina/releases) pulsamos en ***Draft a new release***.
2. Escribir la *tag* siguiendo el siguiente formato: vX.Y.Z, donde la X, Y y Z corresponden con lo explicado en la diapositiva 20 de [este](https://hdvirtual.us.es/discovirt/index.php/s/x4R65cEHdeHrJoj#pdfviewer) PDF.
3. Se escribirá un título en el que se describa lo más destacado de las versión a lanzar y una descripción en la que se detalle mejor todos los cambios, esta descripción debe contener todas las *issues* creadas durante esa entrega con la siguiente forma:
> #ID_ISSUE Título de la issue (ESTADO_DE_LA_ISSUE)


## Mapa de herramientas

![](https://i.imgur.com/sdJK1Cf.png)
*Figura 7: Mapa de herramientas*

Las herramientas que hemos usado para gestionar la configuración son **GitHub**, **TravisCI**, **Heroku** y **Docker**.

Con GitHub se gestiona el código, se establecen las incidencias que se tendrán que resolver y se suben los cambios realizados para compartirlos entre los miembros del equipo. Cuando hay una modificación en GitHub, TravisCI se encarga de la integración continua desplegando finalmente una nueva versión del proyecto en Heroku.

Por otro lado tenemos a Docker que nos permite desplegar la aplicación en un entorno aislado.

Una nueva relación que se podría añadir en la Figura 7 sería entre **TravisCI** y **Docker** de tal forma que TravisCI te desplegará en un contenedor de Docker una imagen de la aplicación automáticamente.

## Ejercicio de propuesta de cambio

Se propondrá un cambio muy simple para ver el uso de los comandos y las herramientas.

Supongamos que estuviera mal que no apareciera la palabra "Example" en el título de una votacion al realizar la votación, entonces el cambio consistirá en añadir la palabra "Example" delante del nombre de la votación y su id en la cabina de votación.

Lo primero que habrá que hacer será crear una incidencia siguiendo los pasos del apartado de la sección **Gestión de incidencias** de este mismo documento.

La incidencia tendrá la siguiente forma:

![](https://i.imgur.com/nLiz4rK.png)
*Figura 8: Incidencia ejercicio propuesto*

Una vez creada esa incidencia, nos situamos en la rama master con el comando```git checkout master``` y actualizamos esta rama con la rama origin/master, para tener disponible los últimos cambios.

A continuación, creamos una nueva rama que la usaremos para realizar todos los cambios. Dicha rama, la llamaremos AÑADIR_EXAMPLE_VOTACION_#1, ya que suponemos que el id de la issue creada es 1.


Para crear la rama ejecutamos el comando```git branch AÑADIR_EXAMPLE_VOTACION_#1```.
A continuación, nos cambiamos a esa rama ```git checkout AÑADIR_EXAMPLE_VOTACION_#1```.

Implementamos los cambios necesarios para resolver la incidencia. En este caso, el archivo que es necesario modificar se llama booth.html el cual tiene la siguiente dirección desde la raíz del repositorio *decide/booth/templates/booth/booth.html* 
El archivo booth.html tras implementar el cambio queda como lo que se puede ver en la Figura 9:

![](https://i.imgur.com/CNnh65I.png)
*Figura 9: Código booth.html modificado*

En este momento se realizan todos los pasos necesarios con el objetivo de hacer el *commit* y subir la rama con el cambio. Estos son:
* En la consola nos vamos al directorio raíz del repositorio
* Añadimos el archivo con ```git add decide/booth/templates/booth/booth.html```.
* Hacemos el *commit* con ```git commit decide/booth/templates/booth/booth.html```.

   El mensaje del *commit* tendrá la siguiente estructura:
   
   SOL CABINA #1 - Añadir Example al título
   
   Causa: Faltaba la palabra Example en el título.
   Antes del cambio: No aparecía la palabra Example en el título.
   Después del cambio: Aparece la palabra Example en el título.

* Subimos la rama al repositorio con ```git push origin AÑADIR_EXAMPLE_CABINA_#1```.

Ahora la rama se ha subido al repositorio, podemos comprobarlo desde el propio GitHub, mirando el listado de las ramas y usando el buscador.

El siguiente paso sería asignar a dos revisores,en este caso los revisores son Alejandro Santos y Carlos Ortiz, una vez comprueben el cambio y avisen al creador de la *issue* que todo funciona bien a través de los comentarios de GitHub, se podrá hacer el merge con la master.

Para hacer el merge de nuestra rama con el master debemos seguir los siguientes pasos:
* Nos dirigimos a la rama master con ```git checkout master```.
* Hacemos el *merge* de la rama local del cambio con la rama local master con ```git merge AÑADIR_EXAMPLE_CABINA_#1 master --no-ff```.
* Subimos la rama local master a la rama origin/master con ```git push origin master```.

Para comprobar que los test de TravisCI se hayan ejecutado correctamente, debemos ir a la sección de *commits* de GitHub, ver el *commit* del merge que hemos hecho y si todo ha ido bien, aparecerá un tick de color verde en el cual podremos ver el símbolo de TravisCI y clicar en un botón llamado *Details*, al pincharle nos mandará a la página de TravisCI donde debe aparecer nuestro cambio marcado en verde indicando que todo ha ido bien. En el caso de que los tests fallasen, nos lo notificarían por correo, además de que tendríamos un tick de color rojo al lado del commit.

Finalmente, tras haber pasado las pruebas de TravisCI, se despliega automáticamente en Heroku y para acceder a la aplicación lo hacemos a través de la siguiente [url](https://decide-europa-cabina.herokuapp.com).

Si accedemos a la url relativa *booth/1/* podríamos ver el cambio. Hay que destacar que este es un ejemplo de cambio que no se ha implementado, por tanto al acceder a dicha URL, no se verá la palabra _"Example"_.

## Conclusiones y trabajo futuro

El ejercicio práctico propuesto por la asignatura de EGC ha resultado necesario para afianzar conocimientos, además, ha supuesto un reto de coordinación con otros grupos y de instrucción en nuevas tecnologías, a la vez que hemos adaptado y mejorado las prácticas a la hora de usar diversas tecnologías.

El temario de este ejercicio supone abordar tecnologías y herramientas muy demandadas en el mundo laboral, permitiendo al alumnado estar preparado para los nuevos retos que se presentarán al acabar el grado.
Nuestra solución y mejoras esperan facilitar el proceso de votación, permitiendo un mejor uso de la intefaz web y creando aplicaciones de escritorio y  Android, además de un bot en Telegram.

En definitiva, consideramos esta práctica como una parte útil y necesaria, aunque algo tarde en la planificación del grado. La coordinación con otros grupos ha resultado tediosa por la condición de aislada de Cabina, siendo el grupo más cercano Voting, el cual no se encontraba disponible para colaborar. A pesar de esto, consideramos se trata de un trabajo recomendable y necesario como parte de nuestra formación.

### Mejoras propuestas

Como trabajo futuro, queda por implementar tanto en la aplicación de Android como en el bot de Telegram, el cifrado ElGamal para poder enviar la votación. 

Por otro lado, consideramos la posibilidad de incluir más de una pregunta en cada una de las votaciones. Esta propuesta contradice mucho de los cambios que hemos llevado a cabo, por eso creemos que puede resultar una mejora interesante ya que habría que tocar bastante código y si existe un módulo de voting se podría hacer integración entre voting y cabina.
