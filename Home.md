# Grupo Huéznar - EGC 2020/2021

Este es el repositorio del proyecto decide-full-hueznar compuesto por los siguientes modulos:

* [Cabina](https://github.com/EGC-Hueznar/decide/wiki/Censo)

Interfaz para votar. Este subsistema se encarga de mostrar la interfaz de voto de una votación en concreto, perimtiendo al votante votar de la forma más sencilla posible.

* [Censo](https://github.com/EGC-Hueznar/decide/wiki/Censo)

Una parte impmortante de una votación es el censo, que es el grupo de personas que pueden votar en una votación. Gestoniar el censo es una tarea importante a la hora de definir una votación y de controlar quién ha votado y quién no.

El censo está relacionado con la autenticación, pero no es lo mismo, el censo es la autorización para votar en una votación en concreto, es decir, puede estar autorizado a entrar en el sistema a través de la autenticación, pero puede que no tengas autorización para votar en una determinada votación.

* [Visualización](https://github.com/EGC-Hueznar/decide/wiki/Visualizaci%C3%B3n)

Este subsistema es el encargado de coger los datos obtenidos tras el post procesado y pintarlos de una manera gráfica y entendible, generando gráficas y tablas.

También se encargará de generar los diferentes informes necesarios de estos resultados, ya sea en formato web, pdf, texto planto, etc.

* [Votaciones](https://github.com/EGC-Hueznar/decide/wiki/Votaciones)

Una votación puede definir una o varias preguntas, con diferente número de opciones y diferentes configuraciones. Puede ser voto simple, ordenación de una lista de opciones, elección múltiple, etc.

## Organización

### Política de issues

Cada equipo tendrá un proyecto asignado en el repositorio para gestionar sus issues con el nombre del módulo.

Las Issues de cada módulo tendrán siempre la siguiente estrcutura `XX-YYY zzz`, donde:
* XX es el código del módulo al que se adscribe la rama creada
    * CA para Cabina
    * CE para Censo
    * VI para visualización
    * VO para votaciones
* YYY será el número de la Issue que se referencia con dicha rama.
* zzz será una breve descripción de la funcionalidad a implementar.

Por ejemplo: "CE-001 Issue de prueba" es la issue nº 1 del módulo de censo.

Para la coordinación de peticiones de cambio entre los distintos equipos, se creará una columna llamada "Pediente de aceptación" para estas. El equipo que necesite el cambio creará la issue en el proyecto del equipo que gestione dicho módulo, el cual tendrá que aceptar o denegar ese cambio. En caso de denegarlo, tendrá que justificar el por qué en un comentario en la issue.

### Política de ramas
Para una organización útil y efectiva se utilizará la metodología de GitFlow para la gestión de las distintas ramas del proyecto.

Como existen cuatro módulos, escalaremos GitFlow de tal forma que existirán 4 ramas secundarias, 1 por cada módulo (nombradas con el nombre del mismo) que serán las principales de cada módulo, y 1 rama `master` que será la principal del proyecto.

Las ramas develop tendrán el nombre `XX/develop`, donde:
* XX es el código del módulo al que se adscribe la rama creada
    * CA para Cabina
    * CE para Censo
    * VI para visualización
    * VO para votaciones

Por ejemplo: `ce/develop` es la rama develop del módulo censo.

El resto de ramas secundarias de cada módulo tendrán siempre la siguiente estructura `TTT/XX-YYY`, donde:
* TTT es el tipo de rama creada
    * feature
    * hotfix
* XX es el código del módulo al que se adscribe la rama creada
    * CA para Cabina
    * CE para Censo
    * VI para visualización
    * VO para votaciones
* YYY será el número de la Issue que se referencia con dicha rama.

Por ejemplo: `feature/CE-001` es la rama asociada a la issue con código CE-001.