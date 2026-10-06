# 1. OVERVIEW

Un videojuego de escritorio en el que el jugador gestiona una pequeña excavación arqueológica mientras utiliza su ordenador para realizar otras actividades.

La actividad realizada fuera del propio juego genera progreso en la excavación. Tras acumular suficiente actividad se produce un hallazgo. Cuando se descubre un objeto nuevo, el jugador debe realizar un "Quick time event" interactivo de limpieza y restauración para recuperarlo. Los objetos descubiertos pasan posteriormente a formar parte de un museo que genera monedas y permite mejorar la excavación, contratar ayudantes y acceder a nuevas zonas.

El juego está diseñado para alternar dos estados:

**actividad pasiva → interacción breve → progreso pasivo**

El jugador no necesita prestar atención constante al juego, pero cada cierto tiempo recibe un motivo para volver a interactuar con él.

## Concepto central

Un pequeño yacimiento arqueológico que progresa mientras tú haces otras cosas, pero que de vez en cuando te llama para que descubras y restaures algo.

## Objetivo general del proyecto

Diseñar y desarrollar un desktop game que utilice la actividad real del usuario como fuente de progreso y que consiga que un sistema idle resulte interactivo mediante pequeños momentos de gameplay.

# 2. PROJECT PILLARS

## 2.1. Acompañar, no interrumpir

El juego debe poder permanecer abierto mientras el usuario estudia, trabaja, navega por Internet o utiliza otros programas.

Las actividades del jugador generan progreso, pero el juego no debe exigir atención constante.

### Aplicación al diseño:

* Ventana pequeña y poco invasiva.
* Progresión en segundo plano.
* Eventos poco frecuentes.
* Notificaciones discretas.

Posibilidad de continuar jugando sin atender inmediatamente a un hallazgo.

## 2.2. Cada hallazgo debe sentirse como un acontecimiento

Encontrar un objeto nuevo debe ser diferente a obtener una recompensa numérica.

El hallazgo de una pieza nueva provoca una interacción específica mediante un pequeño puzzle de restauración.

### Aplicación al diseño:

* Los objetos nuevos activan el puzzle.
* Las piezas repetidas no interrumpen al jugador.
* Los nuevos descubrimientos tienen una presentación visual y sonora diferenciada.
* El jugador debe sentir curiosidad por descubrir qué ha aparecido.

## 2.3. Progreso basado en descubrimiento

La progresión no se basa únicamente en obtener más monedas.

El jugador debe tener motivos para querer:

* descubrir nuevos objetos;
* completar colecciones;
* mejorar objetos repetidos;
* desbloquear nuevas zonas;
* mejorar el museo.

### Aplicación al diseño:

* Colecciones por zona.
* Objetos con diferentes niveles.
* Nuevas áreas arqueológicas.
* Museo visualmente progresivo.

## 2.4. La actividad real del ordenador forma parte del juego

La relación entre el videojuego y el uso normal del ordenador debe ser una de las características principales del proyecto.

El jugador no tiene que realizar una acción repetitiva dentro del juego para progresar.

Su propia actividad cotidiana alimenta la excavación.

### Aplicación al diseño:

* Detección de actividad global del sistema.
* Conversión de dicha actividad en puntos de excavación.
* Las acciones necesarias para progresar no requieren mantener el foco sobre el juego.

## 2.5. Interacciones breves pero significativas

Cuando el jugador presta atención al juego debe poder realizar una acción clara en poco tiempo.

Las interacciones principales tendrán una duración aproximada de 10-30 segundos.

**El objetivo es que el jugador pueda:**

mirar → jugar un pequeño puzzle → recibir una recompensa → continuar con su actividad.

# 3. PROJECT FLOW

## Flujo principal

***

* ┌─────────────────────────┐
* │     Juego en escritorio │
* └────────────┬────────────┘
*              │
*              ▼
* ┌─────────────────────────┐
* │ Detectar actividad      │
* │ del usuario             │
* └────────────┬────────────┘
*              │
*              ▼
* ┌─────────────────────────┐
* │ Aumentar progreso de    │
* │ excavación              │
* └────────────┬────────────┘
*              │
*        ¿Umbral alcanzado?
*           /          \
*         NO            SÍ
*         │             │
*         │             ▼
*         │      ┌───────────────┐
*         │      │ Nuevo hallazgo│
*         │      └───────┬───────┘
*         │              │
*         │       ¿Objeto nuevo?
*         │          /        \
*         │        SÍ          NO
*         │        │            │
*         │        ▼            ▼
*         │ ┌────────────┐ ┌──────────────┐
*         │ │ Restaurar  │ │ Subir nivel  │
*         │ │ objeto     │ │ del objeto   │
*         │ └─────┬──────┘ └──────┬───────┘
*         │       │               │
*         │       └───────┬───────┘
*         │               ▼
*         │      ┌─────────────────┐
*         └─────►│ Añadir al museo │
*                └────────┬────────┘
*                         │
*                         ▼
*                ┌─────────────────┐
*                │ Generar monedas │
*                └────────┬────────┘
*                         │
*                         ▼
*                ┌─────────────────┐
*                │ Comprar mejoras │
*                └────────┬────────┘
*                         │
*               ¿Nueva zona disponible?
*                     /          \
*                   NO            SÍ
*                   │             │
*                   └──────┬──────┘
*                          ▼
*                   Nueva zona de
*                     excavación

***


## Estados principales del juego

**1. Excavación pasiva**

El juego permanece abierto y registra la actividad del usuario.

**2. Hallazgo**

Se alcanza el umbral necesario y el juego genera un descubrimiento.

**3. Restauración**

Si el objeto es nuevo, aparece el puzzle correspondiente.

**4. Museo**

El objeto pasa a formar parte de la colección.

**5. Progresión**

El museo genera monedas que pueden utilizarse para mejorar la excavación.

**6. Nueva zona**

Cuando se cumplen determinados requisitos se desbloquea un nuevo yacimiento con nuevos objetos.

# 4. FEATURES Y SISTEMAS

## 4.1. Detección de actividad del usuario

**Descripción general**

El juego detecta determinadas interacciones realizadas por el usuario en el ordenador aunque la ventana del videojuego no tenga el foco.

Estas interacciones se convierten en Puntos de Actividad (PA).

El sistema representa el trabajo realizado por el equipo arqueológico como consecuencia de la actividad del jugador.

Objetivos

Integrar el juego con la actividad cotidiana del usuario.

Evitar que el jugador tenga que realizar clics repetitivos dentro del juego.

Crear una progresión que continúe mientras el juego está minimizado o en segundo plano.

Reglas

Cada interacción registrada genera inicialmente 1 PA.

El sistema puede registrar principalmente clics de ratón y pulsaciones de teclado.

El juego utiliza estos eventos únicamente como contadores.

No se almacena el contenido introducido por el usuario.

El sistema contará con un límite de eventos por segundo para evitar progresiones descontroladas.

Las acciones pueden producir progreso incluso si el juego no está en primer plano.

El jugador podrá desactivar la detección global desde las opciones.

Propuesta inicial

1.000 PA = 1 intento de hallazgo en la primera zona.

Este valor será modificable durante las pruebas de balance.

4.2. Sistema de excavación

Descripción general

La excavación representa el progreso general de la expedición actual.

Cada vez que el jugador consigue suficientes Puntos de Actividad, el equipo arqueológico encuentra algo.

La excavación funciona de manera continua mientras existan objetivos disponibles en la zona.

Objetivos

Convertir la actividad del usuario en una progresión comprensible.

Crear expectativa ante la posibilidad de encontrar un objeto.

Mantener el juego funcionando sin atención constante.

Reglas

La excavación tiene una barra de progreso.

Al completarse se genera un hallazgo.

El progreso sobrante se conserva para el siguiente hallazgo.

Las mejoras pueden aumentar la cantidad de progreso generado por actividad.

Los ayudantes pueden generar progreso independientemente de la actividad del jugador.

4.3. Sistema de hallazgos

Descripción general

Cada hallazgo genera un objeto procedente de la zona actual.

Los objetos están divididos en diferentes niveles de rareza.

Objetivos

Crear sensación de descubrimiento.

Incentivar la colección.

Generar variedad dentro de una misma zona.

Reglas

Cada objeto pertenece a una colección concreta.

Ejemplo:

Zona: Yacimiento romano

Moneda romana

Fragmento de ánfora

Vasija

Fíbula

Estatua

Mosaico

Inscripción

Etc.

Los primeros descubrimientos priorizarán objetos que todavía no hayan sido encontrados.

Una vez completada una colección, los hallazgos posteriores serán principalmente duplicados.

4.4. Restauración de objetos

Descripción general

Cuando el jugador descubre un objeto por primera vez, debe restaurarlo mediante un pequeño puzzle.

Este sistema constituye la principal interacción directa del juego.

Objetivos

Evitar que el descubrimiento sea solamente una recompensa numérica.

Dar importancia a encontrar objetos nuevos.

Crear una actividad breve que justifique volver al juego.

Reglas

El puzzle tendrá diferentes acciones dependiendo del objeto.

Ejemplo:

1. Limpiar

Mover el cursor por las zonas correctas.

Retirar suciedad.

2. Reconstruir

Girar y encajar fragmentos.

3. Examinar

Seleccionar detalles o símbolos relevantes.

4. Confirmar restauración

Completar el proceso y añadir la pieza al museo.

Duración objetivo

10-30 segundos por restauración.

Recompensa

Al completar el puzzle:

Se registra un nuevo objeto en la colección.

Se añade al museo.

Se obtiene una recompensa monetaria inicial.

El objeto comienza a generar ingresos pasivos.

4.5. Objetos repetidos

Descripción general

Si el jugador encuentra un objeto que ya posee, no se activa el puzzle de restauración.

El duplicado representa una nueva copia del mismo objeto y aumenta su nivel.

Objetivos

Evitar interrumpir constantemente al jugador.

Mantener el valor de los hallazgos después de completar una colección.

Crear progresión a largo plazo.

Reglas

Ejemplo:

Ánfora romana — Nivel 1
+10 monedas/minuto

Ánfora romana — Nivel 2
+15 monedas/minuto

Ánfora romana — Nivel 3
+22 monedas/minuto

Cada nuevo duplicado aumenta el nivel del objeto.

El coste de cada siguiente nivel aumenta progresivamente.

4.6. Museo

Descripción general

El museo es el espacio en el que se almacenan y muestran los objetos encontrados.

Representa visualmente el progreso del jugador y constituye la principal fuente de ingresos.

Objetivos

Dar un propósito a los descubrimientos.

Mostrar visualmente la evolución del jugador.

Generar monedas de manera pasiva.

Crear una sensación de colección permanente.

Reglas

Cada objeto restaurado se añade al museo.

Los objetos pueden mostrar:

nombre;

época;

zona de origen;

rareza;

nivel;

generación de monedas.

Inicialmente, el museo tendrá una única sala.

Posteriormente podrán desbloquearse nuevas salas.

4.7. Economía

Descripción general

Las monedas representan los ingresos generados por la actividad del museo.

Se utilizan para mejorar la capacidad de excavación y desbloquear contenido.

Objetivos

Crear una progresión a largo plazo.

Permitir que el jugador transforme los descubrimientos en mejoras.

Crear diferencias claras entre las primeras horas y las posteriores.

Fuentes de monedas

Objetos expuestos.

Subida de nivel de objetos.

Bonificaciones por completar colecciones.

Posibles exposiciones especiales.

Gastos principales

Potencia de excavación.

Ayudantes.

Nuevas zonas.

Mejoras del museo.

Mejoras de restauración.

4.8. Mejoras de excavación

Descripción general

El jugador puede invertir las monedas obtenidas para acelerar su progresión.

Mejoras iniciales

Potencia de excavación

Aumenta los PA generados por cada interacción.

Ejemplo:

Nivel 1: 1 PA
Nivel 2: 2 PA
Nivel 3: 4 PA
Nivel 4: 7 PA

Herramientas

Reduce progresivamente el número de PA necesarios para generar un hallazgo.

Equipo arqueológico

Aumenta las posibilidades de encontrar objetos raros.

4.9. Ayudantes

Descripción general

El jugador puede contratar arqueólogos que continúan trabajando aunque el usuario no esté interactuando activamente con el ordenador.

Objetivos

Crear progresión pasiva.

Reducir la dependencia de la actividad del jugador.

Permitir que el museo y la excavación evolucionen cuando el usuario se ausenta.

Reglas

Cada ayudante proporciona una cantidad determinada de PA por segundo.

Ejemplo:

Ayudante I: +0,5 PA/s
Ayudante II: +2 PA/s
Ayudante III: +5 PA/s

El coste de contratar y mejorar ayudantes aumenta progresivamente.

4.10. Nuevas zonas arqueológicas

Descripción general

El jugador puede desbloquear nuevas localizaciones con diferentes colecciones y objetos.

Objetivos

Aumentar la variedad.

Introducir nuevas colecciones.

Crear objetivos de progresión a medio y largo plazo.

Propuesta de scope inicial

Zona 1 — Yacimiento local

Objetos sencillos y comunes.

Zona 2 — Ruinas romanas

Objetos de mayor rareza y mayor generación económica.

Zona 3 — Templo enterrado

Objetos raros y puzzles de restauración ligeramente más complejos.

Para la primera versión jugable será suficiente implementar completamente las dos primeras zonas.

4.11. Rareza de objetos

Descripción general

Los objetos tendrán diferentes niveles de rareza.

Propuesta

Común

Poco común

Raro

Muy raro

Reliquia

La rareza afecta principalmente a:

probabilidad de aparición;

recompensa inicial;

ingresos generados;

valor visual dentro del museo.

Los objetos raros pueden tener puzzles de restauración ligeramente diferentes.

4.12. Notificaciones y eventos

Descripción general

El juego debe informar al usuario cuando existe algo relevante sin exigir que vuelva inmediatamente.

Eventos posibles

“Se ha encontrado algo.”

“Tu museo ha generado 350 monedas.”

“La excavación está a punto de descubrir una pieza.”

“Nueva zona disponible.”

Objetivos

Mantener al jugador informado sin convertir el juego en una fuente constante de interrupciones.

4.13. Guardado

Descripción general

El progreso del jugador se guarda automáticamente.

Datos guardados

monedas;

objetos descubiertos;

niveles de objetos;

zonas desbloqueadas;

ayudantes;

mejoras;

progreso actual de excavación;

configuración.

El juego deberá guardar automáticamente después de acciones importantes y periódicamente.

4.14. Configuración de actividad y privacidad

Descripción general

Debido a que el juego detecta actividad fuera de su ventana, el jugador tendrá control sobre este sistema.

Opciones

Activar/desactivar detección global.

Activar únicamente ratón.

Activar únicamente teclado.

Ajustar sensibilidad.

Pausar temporalmente la actividad.

Limitar la actividad máxima por segundo.

Regla importante

El juego no debe almacenar qué ha escrito el usuario ni el contenido de las aplicaciones utilizadas.

Solo se utilizarán los eventos necesarios para calcular el progreso.