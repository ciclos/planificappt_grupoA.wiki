Para garantizar que PlanificAppt cubre las necesidades fijadas y destaque entre otras aplicaciones, se han comparado diversas herramientas de gestión de tareas ya existentes. El objetivo es encontrar patrones de diseño e interacción que ya funcionan bien y detectar barreras o carencias de las mismas para ofrecer una alternativa más ágil, directa e intuitiva.

# Notion
Notion ofrece un entorno de trabajo "todo en uno" que permite combinar notas, bases de datos, documentos, tableros... todo en un único lugar.

## Puntos fuertes e inspiración
* Múltiples opciones de vista: permite ver los datos mediante tableros, calendarios, listas o tablas, dejando que el usuario elija según le resulte más cómodo y se adapte a su forma de trabajar.
* Categorías: tiene un sistema de propiedades y tipos de datos que facilita la organización de la información por contextos y materias.
* Diseño limpio: su interfaz es minimalista y fácil de leer, evita distracciones durante la creación y consulta de contenidos, siendo muy personalizable dentro de esta limpieza visual.

## Posibles mejoras
* Sobreconfiguración: a pesar de haber muchas plantillas disponibles, para crear una página se empieza con un lienzo en blanco, lo que requiere mucho tiempo para configurar las bases de datos y vistas desde cero. En nuestra app, ofreceremos un entorno estructurado y listo para usar con la mínima configuración necesaria.
* Estimación temporal: Notion no permite calcular el esfuerzo y tiempo necesario para las tareas a realizar; se puede configurar una propiedad añadiéndole código para que haga el cálculo por ti, pero ya requiere tener cierto nivel de programación para ello. Nuestra aplicación estimará el tiempo de ejecución basándose en la experiencia del usuario y de sus compañeros, facilitando así la división de tareas complejas y la planificación realista en el calendario.


# Google Calendar
Google Calendar es probablemente la herramienta por referencia gracias a que está sincronizada con Google y resulta muy fácil de usar, permitiendo programar eventos y gestionar el tiempo de una manera simple y rápida.

## Puntos fuertes e inspiración
* Visualización clara: permite ver el tiempo disponible mediante vistas por día, semana o mes, ayudando al usuario a situar sus tareas en el tiempo de forma intuitiva.
* Accesibilidad: hace que la planificación diaria resulte fácil, rápida e intuitiva por su facilidad para añadir eventos rápidamente, además de poder integrarse con otras herramientas.
* Organización: permite estructurar el día mediante bloques de tiempo fijos, evitando la sobrecarga de tareas en un mismo día.

## Posibles mejoras
* Tareas vs. Eventos: su diseño está orientado a citas y reuniones con hora fija, pero no gestiona el flujo de trabajo de tareas complejas que requieran subtareas o entregas. Nuestra aplicación combinará estos bloques de tiempo con un sistema de gestión de tareas real.
* Falta de estimación: en Google Calendar el usuario debe decidir cuánto va a durar un bloque de tiempo sin ningún tipo de orientación. Para nuestros usuarios objetivos, esto suele derivar en estimaciones muy poco realistas, por lo que PlanificAppt sugerirá un tiempo estimado de realización basado en datos recopilados previamente, permitiendo ajustar la duración de cada bloque en el calendario con precisión.


# Structured (unorderly GmbH)
Structured es una aplicación de planificación diaria centrada en la representación visual del tiempo mediante una línea temporal. Une en un solo lugar los eventos del calendario y las listas de tareas pendientes, permitiendo al usuario asignar una hora y duración exactas a cada tarea.

## Puntos fuertes e inspiración
* Línea del tiempo: presenta las tareas del día en una línea vertical que se va rellenando visualmente conforme avanza el día. Ayuda a ser consciente del tiempo real disponible.
* Huecos libres: muestra de forma explícita el espacio entre tareas, lo que ayuda al usuario a no sobrecargarse y a planificar descansos realistas.
* Diseño minimalista: usa colores por categorías, iconos sencillos y tipografía clara que permite organizar el día de forma clara y sin abrumar visualmente.

## Posibles mejoras
* Falta de estimación del tiempo: obliga al usuario a definir la duración de cada tarea, dependiendo del cálculo subjetivo del usuario. Nuestra app sugerirá estimaciones basadas en la experiencia previa, evitando calcular mal los tiempos.
* Limitación de gestión de subtareas: Structured está pensada para el día a día, de manera individual y por rutinas, pero no permite gestionar entregas ni tareas complejas con diferentes etapas o colaborar con otros usuarios. En PlanificAppt aportaremos un enfoque más centrado en proyectos y asignaturas.
* Pago: muchas funcionalidades de Structured están limitadas a la versión de pago. Nosotros buscamos ofrecer una experiencia completa e intuitiva sin barreras.


# Todoist
Todoist es una aplicación de gestión de tareas enfocada en la organización rápida mediante el lenguaje natural y niveles de prioridad. 

## Puntos fuertes e inspiración
* Añadir tareas rápidamente: permite añadir elementos con un lenguaje natural y muy rápido (por ejemplo, escribir "entregar práctica de DWEC el lunes a las 23:59 #Estudios p1").
* Organización por prioridad y proyecto: tiene un sistema de niveles de prioridad (P1 - P4) y una clasificación por proyectos que ayuda a mantener estructurado el trabajo.
* Gamificación: incluye elementos como las rachas de productividad y estadísticas que motivan al usuario a mantener sus hábitos de organización a diario.

## Posibles mejoras
* Falta de estimación del tiempo: permite poner fechas y horas límite pero no mide el esfuerzo ni la duración de cada tarea. Nuestra aplicación incluirá un cálculo predictivo de ambos ámbitos para no acumular trabajos pesados en un mismo día.
* Una única vista: la vista de Todoist es una lista vertical que, aunque permite ver "Hoy" o "Próximo", no ofrece una vista de calendario de bloques en su versión gratuita. Nuestra app une su forma de captar tareas con una representación gráfica en calendario.