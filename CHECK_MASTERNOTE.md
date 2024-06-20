```bash
#!/bin/bash

# Url list
URLS=("https://proxecto-daw-23-24-api-hnhiv3le2a-od.a.run.app/api/v1" "https://proxecto-daw-23-24-frontend-hnhiv3le2a-od.a.run.app" "https://proxecto-daw-23-24-discord-client-hnhiv3le2a-od.a.run.app" "https://rep1-masternote.alwaysdata.net/backend/api/v1" "https://rep1-masternote.alwaysdata.net/" "100.67.182.114:8080/api/v1" "100.67.182.114:8081")

# Colors
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m' # No color

# Check url function
check_url() {
    URL=$1
    echo -e "${YELLOW}Checking URL: $URL${NC}"
    RESPONSE=$(curl -s -o /dev/null -w "%{http_code}" $URL)
    if [ "$RESPONSE" -eq 200 ]; then
        echo -e "${GREEN}URL $URL OK (HTTP 200)${NC}"
    else
        echo -e "${RED}URL $URL ERROR (HTTP $RESPONSE)${NC}"
    fi
}

# loop
for URL in "${URLS[@]}"; do
    check_url $URL
done
```

Presentación: [Canva](https://www.canva.com/design/DAGIgjKy45w/U1EEzaB7fPz0ebpGDWUnjQ/edit?utm_content=DAGIgjKy45w&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

Prototipos: [Figma](https://www.figma.com/file/XlZOYGJrZ836MshdTVzDhA/MasterNote-Web-App-Prototype?type=design&node-id=1%3A8&mode=design&t=KnnYLBzUuzHGFlal-1)

Notas:
Guion presentación proyecto DAW
Muy buenos días, soy Christian, he elaborado esta pequeña presentación para la defensa del proyecto.

[Se muestra el índice de contenido]
Esta es una vista a la guia de contenido que se abordará durante los próximos minutos.

[Se muestra la diapositiva “Sobre el autor”] En el desarrollo web, suelo desenvolverme tanto en la parte Frontend como Backend, tengo un gran interés por seguir aprendiendo conceptos nuevos, y suelo poner en práctica mis habilidades desarrollando proyectos personales, buscando ofrecer soluciones que mejoren la experiencia de usuario e impulsen una capacidad creatividad.

[Se muestra la diapositiva “El proyecto”]
Quiero presentaros a [nombre del proyecto]. Nombre elegido debido a su cercanía con el propósito del software.

[Se muestra la diapositiva “Objetivos”]
El principal objetivo de este proyecto es mejorar la experiencia de aprendizaje y la organización personal. La aplicación permite a los usuarios crear, editar y compartir notas de manera sencilla, fomentando la colaboración y el intercambio de conocimientos dentro de una comunidad. Todo esto sin sacrificar la accesibilidad ni la experiencia de usuario.

[Se muestra la diapositiva “Motivación”]
La idea de desarrollar esta aplicación surgió de la experiencia personal como estudiante. Me encontré con la necesidad de buscar una herramienta que facilitara la gestión eficiente de grandes volúmenes de información. Esto me llevó a concebir una solución que no solo fuera fácil de usar, sino que también promoviera la colaboración entre usuarios. 

[Se muestra la diapositiva “Viabilidad”]
Para evaluar la viabilidad económica del proyecto, se realizó un análisis y estudio exhaustivo de productos similares en el mercado.

[Se muestra la diapositiva “Competencia”]
Empezamos con EverNote, aplicación de notas con funcionalidades avanzadas, sincronización entre dispositivos, dispone de una gran base de usuarios, complementa herramientas de terceros, pero suele tener una interfaz compleja para usuarios nuevos.

OneNote es una aplicación integrada en Office 365 del ecosistema de Microsoft, tiene una interfaz complicada de entender y existe una dependencia a Microsoft para obtener funcionalidades avanzadas.

Por otra parte, Notion es una plataforma de productividad, dispone de listas de tareas, bases de datos, también dispone de integración con herramientas de terceros, sin embargo, sus precios de subscripción pueden considerarse altos y su curva de aprendizaje es elevada.

Finalmente tenemos a Keep, desarrollada por Google, tiene una interfaz simple y amigable, comparte cierta integración con los servicios de Google y es limitada en funcionalidades.

Las necesidades encontradas y que el proyecto espera cubrir son las siguientes:

[Se muestra la diapositiva “Propuesta de valor”]
Mejorar la organización y gestión de información personal y educativa.

Facilitar la colaboración y el intercambio de conocimientos entre usuarios.

Proporcionar una herramienta sencilla, intuitiva y accesible para la toma de notas.

[Se muestra la diapositiva “¿Es viable?”]
Hablemos de su viabilidad.

El primer año sumando el salario bruto, los costes de los servidores, infraestructura, nombre de dominio, entre otros se llega a un total de 18.500 euros en costes totales.

La estructura de ingresos viene fijada directamente por el modelo de negocio: Fremium  Se estima captar a 3.000 usuarios el primer año, de los cuales el 10% optará por las características premium. El precio de la subscripción anual está fijada en 50 euros, por lo que esto nos da un cálculo de 15.000 euros de ingresos el primer año.

La previsión a largo plazo es que, con el crecimiento de la base de usuarios y el incremento de los ingresos por subscripción, el proyecto comience a generar beneficios netos en los próximos años.  [Se muestra la diapositiva “Metodología”]
Durante el desarrollo del proyecto ha sido muy importante organizarse de la mejor manera. He adoptado una metodología que usábamos en el equipo de desarrollo en la empresa. Kanban funciona muy bien en un equipo e incluso de manera individual, mantiene sus beneficios para la organización, productividad y transparencia.   [Se muestra la diapositiva con una imagen del tablero Kanban de GitHub]
GitHub permite crear un tablero en el apartado “Proyectos” del repositorio.
 Inicialmente tiene estas columnas y permite deslizar las tarjetas por cada uno de los procesos por el cual transcurre la tarea.  Me ha servido para organizar mejor los tiempos de entrega, reportar los problemas y asignarles una prioridad. Este tablero es público y puede ser consultado por cualquier persona.

[Se muestra la diapositiva “Fases y planificación”]
El proyecto se ha dividido en varias fases claves:
-  Estudio preliminar. Duración dos semanas. Se han investigado aplicaciones similares y analizado los requisitos de software.
- Análisis. Duración 1 semana. Se identificaron las funcionalidades y se definieron objetivos.
- Diseño. Duración 1 semana. Se diseñó la interfaz de usuario y la definición de la arquitectura.
- Codificación y pruebas. Duración 3 semanas. Desarrollo de la API, y los clientes. Creación de pruebas automatizadas.
- Evaluación. Duración 1 semana. Revisión final del proyecto, corrección de errores.
- Y la última fase Implantación. Se preparó el despliegue en la nube y la verificación de que todos los servicios estuvieran conectados.

[Se muestra la diapositiva “Innovaciones”]
Las innovaciones tecnológicas aplicadas al proyecto.
 [Se muestra la diapositiva “API REST”]
La API está desarrollada completamente usando Laravel, el primer Framework web que aprendí en la empresa. Laravel puede usarse para una infinidad de cosas, no se limita a un entorno monolítico; tuve la oportunidad de desarrollar diferentes soluciones para diferentes clientes. La API cumple con un amplio número de estándares. Entre los más importantes son PSR-12. PSR-12 es un intento por estandarizar el estilo de código de PHP establecido por PHP-FIG, y me queda por comentar la Internacionalización, también conocida como i18n. Esto significa que se pueden acceder a los recursos que brinda la API aplicando traducciones según sea el lenguaje aceptado por el cliente.

El propósito de desarrollar una API es romper la barrera de la web tradicional, permitiendo que las funcionalidades del proyecto se utilicen en diferentes entornos y dispositivos, ya sea en aplicaciones móviles, integración con procesos automatizados, o servicios en la nube.
 [Se muestra la diapositiva “Aplicación web”]
JavaScript ha sido el primer lenguaje de programación que aprendí, desde entonces no se cesado con el aprendizaje del mismo. La estandarización también se ha aplicado al cliente web. La aplicación web está desarrollada siguiendo el estándar ECMAScript 11 lanzado en el 2020 y también con diferentes directivas de W3C.
Descubrí React a inicios de este año académico y pude ver las grandes cosas que se pueden hacer, sobre todo, con el rendimiento que ofrece al usuario, que es algo clave en este proyecto. 
Tailwind por ejemplo, es un framework CSS que he utilizado en algunas tareas del curso y lo interesante es que sigue un patrón de diseño “Mobile First”, donde primero se desarrolla la interfaz para dispositivos móviles y luego es fácilmente escalable a pantallas más grandes.
 [Se muestra la diapositiva “Cliente Discord”] Finalmente el último servicio desarrollado es el cliente Discord. Llevo unos cuantos años experimentando con la API de Discord y decidí emplearlo en el proyecto debido a sus características comunitarias. Puede permitir lanzar a MasterNote a nuevas comunidades de usuarios.  [Se muestra el diagrama de arquitectura de los servicios] En este diagrama, se expone de forma general como está desplegado actualmente el proyecto.  Estas no son las únicas ramas, pero de forma general, cuando se hace cualquier Pull Request o commit sobre main se activan los workflows y se ejecutan las pruebas programadas en cada servicio. En la rama deploy se tiene la integración con Google Cloud. Tuve la oportunidad de desplegar una aplicación bastante compleja mediante este sistema en la empresa, se usaban diferentes repositorios y tecnologías como Angular y .NET. Parte del uso de Google Cloud viene inspirado en esa forma de trabajo.  Los contenedores en la nube son compilados mediante ese commit en deploy y se tienen los servicios complementarios como la base de datos y el servidor de correos en otro Hosting.

[Se muestra la diapositiva “Resultados”]
Veremos la aplicación en funcionamiento.
[Aquí se prueba la aplicación y es mostrada al jurado]

[Se muestra la diapositiva “El futuro del proyecto”]
Este proyecto ha sido diseñado para ser fácilmente escalable. Se ha intentado documentar cada tecnología y su uso en el software con la intención de facilitar la contribución del mismo. Los siguientes prototipos pueden dar una idea de las ampliaciones futuras. [Ahora se debe mostrar los prototipos de las futuras mejoras]

[Se muestra la diapositiva “Conclusión”]
La realización de este proyecto me ha permitido profundizar en el desarrollo de aplicaciones web, aprender a gestionar proyectos de manera efectiva y entender la importancia de crear soluciones que realmente respondan a las necesidades de los usuarios.  Muchas gracias por su atención. Estoy disponible para responder cualquier pregunta u observación sobre el proyecto.