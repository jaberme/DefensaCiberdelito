---
titulo: "¿Lo hizo la IA? La difícil tarea de atribuir un incidente"
entrada: "Un cliente recibe por error las tarifas de todos los demás. El asistente de IA había recomendado adjuntar precisamente esa hoja. ¿Basta la coincidencia para explicar el envío? Un caso ficticio permite poner a prueba las pistas."
descripcion: "José Antonio Álvarez Bermejo analiza cómo distinguir la intervención de una IA, una regla automática y una decisión humana al investigar un incidente."
date: 2026-12-21
autor:
  nombre: José Antonio Álvarez Bermejo
  perfil: Profesor titular de la Universidad de Almería · Miembro del Seminario Permanente
  vinculacion: miembro
imagen: /assets/img/noticias/atribucion-incidentes-ia/huella.jpg
imagenSocial:
  ruta: /assets/img/noticias/atribucion-incidentes-ia/huella.jpg
  ancho: 1672
  alto: 941
  alt: "Una investigadora sigue un hilo que se bifurca en un laberinto con forma de huella dactilar y circuito electrónico."
---

«Oye, que aquí veo lo que les cobráis a los demás».

Son las seis y doce de la mañana. Un cliente acaba de llamar a una cooperativa hortofrutícola de Almería. El correo ha llegado a la persona correcta, a la hora de siempre y desde la dirección habitual. El problema está en el adjunto. En lugar de su tarifa particular, el cliente ha recibido la hoja de cálculo con los precios negociados con todos los compradores.

La cooperativa y la llamada son ficticias. La pregunta que la dirección le haría al equipo que investiga el incidente es muy real. **¿Quién ha enviado esto?**

<figure class="noticia-seguridad__figura">
  <a href="/assets/img/noticias/atribucion-incidentes-ia/huella.jpg">
    <img src="/assets/img/noticias/atribucion-incidentes-ia/huella.jpg" alt="Una investigadora sigue un hilo que se bifurca en un laberinto con forma de huella dactilar y circuito electrónico." width="1672" height="941" decoding="async">
  </a>
  <figcaption>Una misma huella puede admitir varias explicaciones. ¿Qué observación permitiría distinguirlas?</figcaption>
</figure>

La cuenta pertenece a una comercial. El programa de correo registra una consulta al asistente de inteligencia artificial de la empresa. En la respuesta aparece el nombre de la hoja de tarifas completa. El programa leyó esa respuesta segundos antes de enviar el mensaje. Hasta el nombre del archivo coincide, letra por letra.

Con estos datos resulta tentador dar por cerrado el asunto. «La comercial pidió ayuda, la IA eligió mal y alguien pulsó “Enviar”». ¿Dónde está registrado ese último clic? ¿Y en qué momento hemos demostrado que fue la comercial quien hizo la consulta?

## El archivo que habríamos elegido de todas formas

En mi investigación sobre la atribución de incidentes me interesa especialmente un paso que a menudo damos por supuesto. Entre el momento en que un programa recibe una respuesta y aquel en que actúa, **¿qué hace con lo que acaba de leer?**

Volvamos al almacén. La hoja general fue el último archivo que se modificó en la carpeta de tarifas. Supongamos que la cooperativa está probando dos versiones de su programa de correo y todavía desconocemos cuál preparó el mensaje.

En la primera, el programa pide al asistente que proponga un adjunto y usa el nombre que este devuelve. En la segunda, guarda la respuesta en el historial para que el equipo pueda revisarla después, pero sigue aplicando una regla antigua que elige el último archivo modificado en la carpeta.

Las dos versiones consultan al asistente. Las dos leen su respuesta. Las dos envían la hoja equivocada. Hasta aquí, quien solo disponga del historial de la conversación y del correo recibido tiene el mismo problema que nosotros.

<figure class="noticia-seguridad__figura">
  <a href="/assets/img/noticias/atribucion-incidentes-ia/adjunto.jpg">
    <img src="/assets/img/noticias/atribucion-incidentes-ia/adjunto.jpg" alt="Dos hilos rojos unen un sobre que contiene una hoja de cálculo con un procesador y un archivador. Al fondo se ven los invernaderos de la costa de Almería." width="1672" height="941" loading="lazy" decoding="async">
  </a>
  <figcaption>El asistente recomienda la hoja general. La regla de la carpeta también la selecciona. El destinatario recibe exactamente el mismo documento por cualquiera de las dos vías.</figcaption>
</figure>

### ¿Qué pasaría si cambiase la recomendación?

Hagamos una prueba con datos ficticios, sin enviar ningún correo. Dejamos la carpeta tal y como estaba. La hoja general sigue siendo la más reciente. Solo cambia lo que devuelve el asistente. Abre cada supuesto para comparar las dos versiones.

<div class="prueba-adjunto">
  <details open>
    <summary>El asistente propone la hoja general</summary>
    <p><strong>Ambas versiones adjuntan la hoja general.</strong> Es lo que observamos al principio. La coincidencia impide distinguir qué regla eligió el archivo.</p>
  </details>
  <details>
    <summary>El asistente propone la tarifa individual</summary>
    <p><strong>La primera adjunta la tarifa individual. La segunda sigue adjuntando la hoja general.</strong> Ahora las dos explicaciones predicen resultados distintos. La recomendación influye en la primera versión.</p>
  </details>
  <details>
    <summary>La consulta termina sin recomendar ningún archivo</summary>
    <p>Supongamos que la primera versión tiene una regla de reserva. Si la respuesta llega vacía, recurre al archivo más reciente. <strong>Las dos vuelven a adjuntar la hoja general.</strong> La primera utilizó la sugerencia original, aunque podía llegar al mismo resultado sin ella.</p>
  </details>
</div>

Conviene detenerse en el último supuesto. Una cosa es averiguar si el programa **utilizó** la sugerencia. Otra es comprobar si la **necesitaba** para elegir ese archivo. Podemos contestar que sí a la primera pregunta y que no a la segunda.

La distinción tiene una consecuencia muy práctica. Si la cooperativa desactiva el asistente y deja que el programa siga eligiendo el archivo más reciente, ¿qué impedirá que mañana vuelva a salir la tarifa general?

## La versión que estaba funcionando a las seis

Imaginemos ahora que, después de la llamada, el proveedor corrige la aplicación. Cuando llegamos a examinarla, ya exige que el código del cliente coincida con el de la tarifa. Por muchas veces que repitamos la prueba, el envío equivocado parece imposible.

¿Hemos desmentido al cliente? Tenemos su correo delante. La prueba describe el comportamiento de la aplicación actual. Queda por averiguar qué versión y qué configuración estaban activas cuando salió el mensaje. El [Instituto Nacional de Estándares y Tecnología de Estados Unidos (NIST)](https://www.nist.gov/publications/digital-investigation-techniques-nist-scientific-foundation-review) advierte de que, al cambiar el software, también puede cambiar el significado de los rastros digitales que deja.

Incluso con la versión correcta, el reloj puede jugarnos una mala pasada. Si el programa solo acepta una copia guardada durante unos minutos, detenerlo para inspeccionarla puede hacer que caduque. Al reanudar la prueba, el sistema ya ha perdido una opción que quizá tenía a las seis. El informe debería explicar cuánto tiempo añadió la inspección y qué consecuencias pudo tener esa demora.

## Cuando la cuenta pertenece a otra persona

En los Juegos Olímpicos de Invierno de Pyeongchang de 2018, el programa malicioso conocido como *Olympic Destroyer* afectó a los sistemas que daban soporte a la ceremonia inaugural. El [escrito de acusación de la justicia estadounidense, en sus apartados 56 y 57](https://www.justice.gov/d9/press-releases/attachments/2020/10/19/2020_10_19_unsealed_indictment_0.pdf#page=33), describe cómo los atacantes habrían utilizado las credenciales de un arquitecto de red de una empresa proveedora para entrar en el entorno informático de los Juegos.

Pensemos por un instante en ese trabajador. Si la investigación se hubiera detenido en el nombre de usuario, ¿a quién habrían señalado las primeras sospechas?

<figure class="noticia-seguridad__figura">
  <a href="/assets/img/noticias/atribucion-incidentes-ia/pyeongchang.jpg">
    <img src="/assets/img/noticias/atribucion-incidentes-ia/pyeongchang.jpg" alt="En una ladera nevada frente a un estadio iluminado, un rastro de pisadas se divide y una de las ramas se convierte en un circuito." width="1672" height="941" loading="lazy" decoding="async">
  </a>
  <figcaption>Representación simbólica de las pistas engañosas en el caso <em>Olympic Destroyer</em>.</figcaption>
</figure>

En octubre de 2020, el [Gobierno británico atribuyó públicamente la operación a una unidad del servicio de inteligencia militar ruso](https://www.gov.uk/government/news/uk-exposes-series-of-russian-cyber-attacks-against-olympic-and-paralympic-games) y señaló que sus integrantes habían intentado hacerse pasar por atacantes norcoreanos y chinos. En esas mismas fechas, [Estados Unidos anunció cargos contra seis oficiales](https://www.justice.gov/usao-wdpa/pr/six-russian-gru-officers-charged-connection-worldwide-deployment-destructive-malware) por varias operaciones, entre ellas la de los Juegos. Una acusación deja pendiente que se pruebe la responsabilidad individual.

En este caso hubo, según las autoridades británicas, un esfuerzo deliberado por desviar la atribución. En la cooperativa basta con que dos procedimientos coincidan al escoger una hoja de cálculo. La dificultad de interpretar las pistas existe incluso cuando nadie intenta engañarnos.

## Las preguntas que haría antes de firmar el informe

Si tuviera que reconstruir el envío, empezaría por el buzón del destinatario y recorrería el camino en sentido inverso.

1. **¿Qué recibió el cliente?** Conservaría el mensaje original con sus cabeceras y compararía el contenido del adjunto con las versiones disponibles. Dos hojas distintas pueden llamarse igual.
2. **¿Qué programa incorporó el archivo?** Buscaría el registro que vincula la selección del documento con ese mensaje concreto. Si a esa hora se prepararon cien correos, la consulta más cercana en el tiempo podría pertenecer al siguiente cliente.
3. **¿Qué dato decidió la selección?** Comprobaría qué devolvió el asistente, qué valor usó la aplicación para abrir el archivo y qué otras reglas estaban activas. Una copia de la conversación solo cubre parte del recorrido.
4. **¿Qué se autorizó y quién pudo hacerlo?** Averiguaría si una persona revisó ese adjunto, si aprobó el lote completo o si el envío estaba programado desde la semana anterior. Importa también qué mostraba la pantalla cuando se pidió la aprobación.

Este último detalle me parece esencial. Si la pantalla solo decía «Enviar las tarifas de hoy», el registro de un clic en «Aceptar» difícilmente demuestra que alguien vio la hoja general y decidió compartirla con ese cliente.

Con las pistas iniciales, esto es lo que estaría dispuesto a firmar.

> La aplicación leyó una respuesta del asistente que mencionaba el archivo recibido por el cliente. Ese mismo archivo era el más reciente de la carpeta. Los registros disponibles no permiten determinar qué criterio decidió la selección ni si alguien revisó el adjunto antes del envío.

¿Qué me haría cambiar esa conclusión? Por ejemplo, encontrar en el servidor una copia del registro de esa operación que vincule el identificador del mensaje con la versión del programa, la regla aplicada y el documento seleccionado. Eso resolvería cómo se eligió el archivo. Seguiría pendiente averiguar quién controlaba la sesión y qué pudo ver antes de autorizar el envío.

Mientras se aclara la autoría, la cooperativa puede suspender el envío automático de tarifas, comprobar quién más recibió la hoja y exigir que cada documento se corresponda con su destinatario antes de salir.

Y cuando el cliente vuelva a llamar, habrá una pregunta para la que ya deberíamos tener respuesta. **¿Qué hemos cambiado para que mañana usted reciba solo su tarifa?**

---

*El ejemplo de la cooperativa es ficticio. Las tres ilustraciones se han creado con inteligencia artificial para este artículo.*
