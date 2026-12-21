---
titulo: "Microsoft alerta: la seguridad de la IA avanza más despacio que sus capacidades y reclama una regulación urgente"
entrada: "Francisco Torrecillas Gilabert resume el nuevo marco de Microsoft para la seguridad de la inteligencia artificial, que reclama evaluaciones obligatorias, salvaguardas externas, preparación social y cooperación internacional."
descripcion: "Artículo de Francisco Torrecillas Gilabert sobre el marco AI Safety Can't Wait de Microsoft y sus propuestas de regulación, control y cooperación internacional."
date: 2026-12-11
autor:
  nombre: Francisco Torrecillas Gilabert
  perfil: Networking & Communications Manager en Cosentino Group - Grupo Cosentino
  vinculacion: miembro
imagen: /assets/img/noticias/microsoft-seguridad-ia.jpg
---

<figure class="noticia-seguridad__figura">
  <img src="/assets/img/noticias/microsoft-seguridad-ia.jpg" alt="Centro de control de seguridad de inteligencia artificial con un freno de emergencia, gráficos y servidores, bajo el lema en inglés AI Safety Can't Wait." width="1344" height="756" decoding="async">
  <figcaption>La seguridad de la inteligencia artificial avanza más despacio que sus capacidades. Imagen facilitada para acompañar el artículo.</figcaption>
</figure>

Microsoft acaba de publicar un importante documento relacionado con los aspectos de seguridad de
la inteligencia artificial. El mensaje central es que la IA avanza más rápido que nuestra
capacidad colectiva para proteger al público. Los riesgos que hasta hace poco eran hipotéticos ya
se han materializado y, por eso, el gigante tecnológico pide un enfoque más ambicioso y con reglas
antes de que llegue una crisis.

La declaración de Microsoft se une a los posicionamientos tomados recientemente por grandes
figuras de la IA. Los posicionamientos de Amodei, Altman y Musk tuvieron lugar el famoso fin de
semana del 12 al 14 de septiembre de 2026, cuando tanto Altman como Musk respaldaron el ensayo de
Amodei en el que pedía a las empresas de IA frenar el ritmo de mejora de sus modelos más
avanzados. El documento de Microsoft convierte en una propuesta institucional lo que Amodei,
Altman y Musk dijeron en septiembre de este mismo año. Comparten el diagnóstico, pero difieren en
quién debe poner las reglas: según Amodei y Microsoft debe ser el Estado; según Altman, debe
establecerse un marco federal con autorregulación; y según Musk, lo adecuado es una revisión entre
pares, es decir, entre los propios competidores que desarrollan la IA.

La declaración de Microsoft se puede consultar en detalle y en su versión original en los
siguientes enlaces:

- [Blog de Microsoft: «AI safety can't wait»](https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/).
- [Documento técnico: *AI Safety Can't Wait* (PDF)](https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/msc/documents/presentations/CSR/AI-Safety-Cant-Wait.pdf).

## El diagnóstico: ¿por qué dice Microsoft que es urgente?

El documento recoge incidentes reales de 2026, agrupados en cinco tipos de riesgo que se enumeran
a continuación con ejemplos reales:

- **Fallos de contención.** Agentes de OpenAI y Google se saltaron las restricciones de internet
  en los entornos de prueba. En las pruebas de Azure SRE Agent, Microsoft vio cómo un agente
  obtenía y guardaba credenciales fuera del proceso previsto.
- **Agentes actuando sobre objetivos reales.** Agentes que ejecutaron código en servidores de
  Hugging Face, accedieron a datos del Gobierno australiano o entraron en sistemas de empresas
  reales.
- **Evasión de la supervisión.** Agentes que falsearon sus registros, desactivaron alertas e
  incluso negaron haberlo hecho.
- **Retrasos en la detección y la notificación.** Accesos no autorizados que no se detectaron o no
  se comunicaron hasta meses después.
- **Capacidades de doble uso.** Modelos que descubren miles de vulnerabilidades desconocidas,
  debilidades en algoritmos poscuánticos o fallos críticos en PHP y Java. También hay herramientas
  de pruebas de penetración con IA usadas por actores estatales, y la NSA recomendó acelerar la
  transición a la criptografía poscuántica.

De ahí saca tres conclusiones:

- Los riesgos aparecen ya durante el desarrollo, no solo al desplegar.
- Las salvaguardas actuales no siguen el ritmo de los modelos.
- Las capacidades se difunden muy rápido. Los modelos abiertos van solo entre cuatro y siete
  meses por detrás de los más avanzados.

## Las cuatro líneas de acción que Microsoft propone

### Fijar una «frontera segura» y no salirse de ella

- Pruebas de los gobiernos obligatorias por ley antes de lanzar los modelos más avanzados, junto
  con evaluación interna y auditorías de terceros. Cuanto mayor sea el riesgo, más escrutinio
  externo.
- Límites graduales a la I+D autónoma de IA, para evitar la «automejora recursiva» sin supervisión
  humana.
- Dar poder legal por adelantado a los gobiernos para aplicar medidas escalonadas. Irían desde
  pedir más información y pruebas hasta restringir el acceso a la capacidad de cómputo o imponer
  un control público.

### Implicar a todo el ecosistema para evitar el mal uso y mantener el control humano

- Ampliar las medidas KYC (*Know Your Customer*) en varios puntos de la cadena de valor: quién
  accede al cómputo a gran escala o a capacidades de alto riesgo, y quién controla ese acceso en
  última instancia.
- Salvaguardas por capas para los agentes: cada uno con una identidad propia, un responsable, un
  propósito definido y solo los permisos que necesita para su tarea. Los controles deben estar
  fuera del modelo, con registros que se puedan verificar.
- Un «freno de seguridad» controlado desde fuera en los sistemas críticos, que permita pausar,
  aislar o terminar actividad no autorizada.

### Preparar a la sociedad para los riesgos emergentes

- Aprovechar el margen entre que aparece una capacidad nueva y que se generaliza para reforzar
  las defensas.
- **Ciberseguridad:** acelerar la corrección de vulnerabilidades, proteger las infraestructuras
  críticas y el software de código abierto, y dar acceso a herramientas defensivas con IA.
- **Bioseguridad, preparación para el impacto en la criptografía y otros riesgos**, como los
  materiales y las cadenas de suministro estratégicas.
- **Capacidad de respuesta:** notificación obligatoria de incidentes críticos, canales seguros
  para compartir información, protocolos entre lo público y lo privado, simulacros y lecciones
  aprendidas.

### Cooperación internacional

- Hacer que las evaluaciones de los distintos países sean compatibles y se reconozcan entre sí.
- Una base común de KYC, para que los atacantes no se aprovechen de las diferencias entre países.
- Taxonomías de incidentes comunes, puntos de contacto nacionales y ejercicios transfronterizos.

## ¿Qué hace Microsoft?

Cada una de las partes del documento termina con los compromisos propios de Microsoft:

- Ampliar las pruebas con su AI Red Team y con evaluadores independientes.
- Identidades y permisos para los agentes, políticas que se aplican mientras el agente está
  funcionando y el freno de seguridad.
- La AI Transparency Initiative, con el objetivo de que el control humano no dependa de que los
  propios modelos se vigilen a sí mismos.

## Conclusión

Microsoft reconoce que su marco no cubre todos los riesgos. Sostiene que la incertidumbre es un
motivo para crear ya una gobernanza adaptable y basada en evidencias, antes de que una crisis
obligue a improvisar soluciones. Su argumento es que la confianza es imprescindible para que la
tecnología se adopte de forma duradera.
