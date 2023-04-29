# Información del proyecto

## Antecedentes
La gestión de datos para un individuo se trata de una cuestión que ha abierto muchos debates.
Hay usuarios que prefieren el uso de hojas de cálculo, con la desventaja de tener que realizar
grandes modificaciones sobre la estructura original cada vez que se desee cambiar cómo
interactúan los datos o la propia estructura de datos. A su vez, otros tantos que escogen una
gestión mediante bases de datos pensadas para usuarios finales, aún con las limitaciones que
impondrá el utilizar una aplicación cerrada para conectarla con aplicaciones de terceros.

## Motivación
La meta de este proyecto es satisfacer esta necesidad, dotando a los usuarios con una interfaz
de usuario sencilla y extensible, basada en tecnologías web. De este modo, se conseguirá una
aplicación multiplataforma, fácilmente expansible, que permita al usuario ajustarla a sus
necesidades específicas, sin aumentar la complejidad más allá de lo necesario.
El cliente simulado que hará uso de esta aplicación será el administrador de una residencia
canina. De este modo, se pondrá a prueba la capacidad de adaptación que tendrá la aplicación
con un caso concreto.

## Objetivos
En base a los puntos anteriormente expuestos, los objetivos de este proyecto será tratar de, la
mejor forma posible, tratar de solventar las dificultades que pueda encontrar un usuario, tanto
inexperto como experto, a la hora de administrar los datos que requiera.
El cliente simulado que hará uso de esta aplicación será el administrador de una residencia
canina. De este modo, se pondrá a prueba la capacidad de adaptación que tendrá la aplicación
con un caso concreto.
1. **Flexibilidad**. La aplicación debe poder ser modificada para cumplir exactamente con las
expectativas del cliente, de modo que la creación de temas deberá ser una prioridad.

2. **Simplicidad**. Una vez que esté en manos del cliente, se espera que la aplicación sea lo
más simple e intuitiva posible, de modo que apenas se requiera formación para obtener
un alto grado de productividad.

3. **Estabilidad**. Basándose en tecnologías altamente probadas, la aplicación no deberá
presentar ningún fallo u otro tipo de error que pueda poner en riesgo el trabajo del
cliente.

4. **Portabilidad**. Se espera que la aplicación pueda ser fácilmente distribuida tanto a
plataformas móviles como a plataformas de escritorio, con las menores modificaciones
posibles al código. Al tener una única base de código, se propiciarán los tres objetivos
listados anteriormente.

# Desarrollo de la práctica

## Especificaciones

Con estos objetivos en cuenta, se propone el uso de la tecnología Electron. De este modo, se
conseguirá hacer una base de código uniforme para todas las plataformas, en JavaScript (o
TypeScript), y de forma similar, una forma estándar de crear interfaces de usuario, provista con
HTML y hojas de estilo CSS.

Electron se basa en una aplicación multiproceso, fomentando el patrón de desarrollo MVC,
descrita por dos procesos principales:

* Main, basado en el framework node.js, actuará como el backend de la
aplicación (ej: Escritura en sistema de archivos, consultas a la BD).

* Renderer, similar a un script de una página web. Permitirá dotar de dinamismo a
la página web, con animaciones, interacciones en tiempo real con el usuario, entre otras
características.

Al igual, Electron permite una fácil exportación a sistemas operativos de escritorio. En el caso de
plataformas móviles, no existe un soporte directo. Aún así, el proyecto Capacitor permite generar
paquetes APK y nativos a iOS, de modo que no existiría ningún impedimento.

Para almacenar datos, inicialmente se plantea la utilización de la base de datos SQLite, dado su
alto nivel de portabilidad y eficiencia.

Como no se espera tratar una cantidad masiva de datos, ni será necesaria la implementación de
concurrencia o acceso por parte de usuarios externos, se ha descartado la utilización de bases
de datos en servidor (como PostreSQL, MangoDB u otras relacionales/no-SQL que deban
administrarse como servicio).

Enlaces relevantes:

Electron: https://www.electronjs.org/
Capacitor: https://github.com/capacitor-community/electron
SQLite: https://sqlite.org/index.html

## Planificación

La gestión del proyecto se realizará desde la plataforma GitHub. Igualmente, el progreso
realizado será registrado en un tablero Kanban, con todas las propuestas y elementos en los que
se esté trabajando actualmente. El sistema de control de versiones será Git.
Cada nueva release será un cambio sustancial al proyecto. Las versiones de pre-lanzamiento
(0.X) serán incrementales, y no se espera que sean completamente funcionales ni libres de
errores.

Las versiones post-lanzamiento serán únicamente mejoras a las características ya existentes en
el proyecto. No se permitirán cambios que requieran refactorizaciones u otro tipo de cambios de
gran envergadura una vez sea lanzada la primera versión estable (1.0).

La idea tras estas políticas de desarrollo es poder distinguir fácilmente para tanto miembros del
equipo, como a los tutores el progreso del proyecto, al igual que permitir independencia a los
miembros del equipo a la hora de trabajar.