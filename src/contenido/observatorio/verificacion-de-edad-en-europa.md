---
titulo: "El reto europeo de la verificación de edad. ¿Se le pueden poner puertas al campo digital?"
entrada: "Tomás Hidalgo Salvador, colaborador del Seminario Permanente, analiza la propuesta europea de verificación de edad en Internet y, a través de una experiencia práctica, explica cómo la cartera digital puede contribuir a proteger a los menores preservando la privacidad de los ciudadanos."
descripcion: "Tomás Hidalgo Salvador muestra cómo una tienda en línea puede comprobar la mayoría de edad sin conocer el nombre ni la fecha de nacimiento del comprador."
date: 2026-12-21T18:55:00+01:00
tipo: Artículo
autor:
  nombre: Tomás Hidalgo Salvador
  vinculacion: colaborador
  perfil: Internal eIDAS Compliance Auditor · IndraMind CyberSecurity
imagen: /assets/img/observatorio/verificacion-de-edad-en-europa/puerta-18.jpg
imagenSocial:
  ruta: /assets/img/observatorio/verificacion-de-edad-en-europa/puerta-18.jpg
  ancho: 1600
  alto: 900
  alt: "Una persona con un móvil ante una puerta marcada con «18+» en medio de un camino sin vallas."
---

## 1.910 millones de razones para reflexionar

El pasado 17 de diciembre, la Comisión Europea imponía a TikTok una multa de 1.910 millones de euros por infringir el Reglamento de Servicios Digitales (DSA), al desatender los efectos perjudiciales de su diseño adictivo sobre el bienestar físico y mental de sus usuarios, en especial, de los menores y adultos vulnerables. En este caso, la Comisión ha puesto en el punto de mira funcionalidades como el desplazamiento infinito de contenidos, la reproducción automática de vídeos y los algoritmos de recomendación altamente personalizados.

¿Quién no ha accedido alguna vez a una red social con la intención de dedicarle unos minutos y, cuando ha mirado el reloj, ha descubierto que llevaba más de media hora deslizando el dedo por la pantalla de su teléfono móvil? Si a los adultos nos cuesta, en ocasiones, desconectar de estas plataformas, ¿qué podemos esperar de un menor?

Aunque los motivos de esta sanción están relacionados con el propio diseño de la plataforma, la noticia nos lleva a reflexionar sobre uno de los grandes retos a los que nos enfrentamos como sociedad. ¿Cómo proteger a nuestros menores en un entorno digital en el que basta, en muchas ocasiones, con mentir sobre la fecha de nacimiento para acceder a contenidos y servicios destinados a adultos?

<figure>
  <a href="/assets/img/observatorio/verificacion-de-edad-en-europa/puerta-18.jpg">
    <img src="/assets/img/observatorio/verificacion-de-edad-en-europa/puerta-18.jpg" alt="Una persona con un móvil ante una puerta marcada con «18+» en medio de un camino sin vallas." width="1600" height="900" loading="lazy" decoding="async">
  </a>
  <figcaption>El reto de proteger a los menores en un mundo digital sin fronteras. <a href="/assets/img/observatorio/verificacion-de-edad-en-europa/puerta-18.jpg">Ver a tamaño completo</a>.</figcaption>
</figure>

## La difícil tarea de proteger sin identificar

La protección de los menores en el entorno digital se ha convertido en una de las prioridades de la agenda política europea. El Reglamento (UE) 2022/2065, conocido como Reglamento de Servicios Digitales (*Digital Services Act*, DSA), establece en su artículo 28 la obligación de que los prestadores de plataformas en línea accesibles a menores adopten medidas apropiadas y proporcionadas para garantizar un elevado nivel de privacidad, seguridad y protección.

Resulta interesante la lectura del apartado tercero de ese mismo artículo, que establece que el cumplimiento de dichas obligaciones no exigirá a las plataformas tratar datos personales adicionales para determinar si el destinatario del servicio es menor de edad. ¿Cómo podemos entonces determinar si una persona es menor de edad sin recabar más información personal sobre ella?

A este escenario se suma la presentación, en septiembre de 2026, de la propuesta legislativa *EU KIDS Act* (*Keeping Internet Digital Spaces Accountable and Trustworthy*), mediante la cual la Comisión Europea pretende establecer, entre otras medidas, un umbral común de 15 años para la creación autónoma de cuentas en determinadas redes sociales y plataformas de intercambio de vídeos. Una propuesta que ha suscitado cierta polémica por la proporcionalidad de las medidas planteadas y su posible impacto en la privacidad y los derechos fundamentales de los propios menores.

Establecer una edad mínima sobre el papel resulta relativamente sencillo, pero siendo realistas, todos sabemos que la dificultad reside en disponer de mecanismos eficaces que permitan comprobar su cumplimiento.

## ¿Qué solución propone Europa?

Probablemente algunos lectores recuerden la presentación, en julio de 2024, de la denominada *Cartera Digital Beta* por parte del Ministerio para la Transformación Digital y de la Función Pública. Aquella iniciativa, destinada inicialmente a verificar la mayoría de edad de los usuarios que accediesen a contenidos de adultos en Internet, generó una intensa polémica política y social, hasta el punto de ser bautizada popularmente en las redes sociales como el «*pajaporte*».

Más allá de la controversia suscitada y de los numerosos memes que circularon durante aquellos días, pasó desapercibida una de las cuestiones más interesantes de la propuesta desde el punto de vista tecnológico, la posibilidad de acreditar la mayoría de edad de un ciudadano sin revelar su identidad.

Un año después, en 2025, la Comisión Europea publicaba la primera versión de su solución de referencia para la verificación de edad, conocida como *EU Age Verification Blueprint*. Varios países europeos, entre ellos España, serían los primeros en adoptar esta solución para su experimentación e integración en sus respectivas aplicaciones nacionales.

Esta iniciativa aprovecha la arquitectura y los mecanismos de confianza desarrollados para la cartera europea de identidad digital (*European Digital Identity Wallet*, EUDI Wallet), cuyo funcionamiento y principales características ya se abordaron en un artículo anterior publicado en este mismo seminario, bajo el título «[Tu identidad, en tu móvil. ¿Qué cambiará con la nueva cartera digital europea?](/observatorio/identidad-digital-europea/)».

Uno de los pilares tecnológicos sobre los que se sustenta esta iniciativa es el uso de **credenciales electrónicas verificables** (*Verifiable Credentials*), documentos electrónicos que permiten acreditar determinados atributos de una persona mediante mecanismos criptográficos que garantizan su autenticidad e integridad.

En el contexto de la identidad digital europea, es frecuente encontrar también el término *attestation* (atestación), así como la denominación «declaración electrónica de atributos» (*Electronic Attestation of Attributes*, EAA), recogida en el Reglamento eIDAS2.

En este modelo intervienen tres actores principales:

- **Emisor (*Issuer*).** Entidad que comprueba la información y emite la credencial electrónica firmada criptográficamente.
- **Titular (*Holder*).** Ciudadano que recibe y almacena la credencial en su cartera digital y decide cuándo y ante quién presentarla.
- **Verificador (*Verifier*).** Entidad que solicita la acreditación de determinados atributos y comprueba su autenticidad y validez, así como la confianza en el emisor.

Una de las características más interesantes de este modelo reside en la separación de los procesos de emisión y presentación de las credenciales. Esta independencia permite que el verificador compruebe la información presentada sin necesidad de consultar directamente al emisor en cada operación.

Desde la perspectiva de la privacidad, esta arquitectura ofrece una ventaja relevante. El emisor puede desconocer cuándo y dónde se utiliza la credencial, mientras que el verificador únicamente recibe los atributos estrictamente necesarios para la prestación del servicio.

## La privacidad desde el diseño

La Comisión Europea ha puesto a disposición de la comunidad tecnológica una aplicación de demostración, denominada *EU Age Verification*, que permite experimentar con los mecanismos de verificación de edad previstos para su integración en las carteras europeas de identidad digital.

La solución utiliza credenciales electrónicas en formato *mdoc* (ISO/IEC 18013-5), que incorporan atributos booleanos asociados a diferentes umbrales de edad. Así, por ejemplo, el atributo `age_over_18` indica, mediante un valor verdadero o falso, si el titular ha cumplido los 18 años, sin necesidad de incluir información que permita identificarlo directamente.

Cuando un ciudadano accede a un servicio que requiere acreditar su mayoría de edad, el proveedor genera una solicitud de presentación de la credencial. La cartera digital informa al ciudadano de la petición recibida y solicita su autorización para comunicar el atributo requerido.

Una vez autorizada la presentación, el proveedor puede comprobar criptográficamente la autenticidad y vigencia de la credencial, la confianza en su emisor y la posesión de la clave criptográfica asociada a esta.

<figure>
  <a href="/assets/img/observatorio/verificacion-de-edad-en-europa/emision-y-presentacion.webp">
    <img src="/assets/img/observatorio/verificacion-de-edad-en-europa/emision-y-presentacion.webp" alt="El emisor comprueba la edad y entrega las credenciales a la cartera. Con autorización del titular, la web recibe una prueba de mayoría de edad sin conocer su nombre ni su fecha de nacimiento." width="2800" height="1840" loading="lazy" decoding="async">
  </a>
  <figcaption>Proceso simplificado de emisión y presentación de credenciales electrónicas para la verificación de edad. Elaboración propia. <a href="/assets/img/observatorio/verificacion-de-edad-en-europa/emision-y-presentacion.webp">Ver a tamaño completo</a>.</figcaption>
</figure>

Hasta aquí quedaría resuelto el problema de la minimización de datos personales. Sin embargo, todavía queda otra cuestión de privacidad por resolver. ¿Qué ocurriría si utilizásemos siempre la misma credencial electrónica para acreditar nuestra mayoría de edad?

Si bien la credencial presentada carece de información que permitiese identificarnos directamente, determinados elementos criptográficos que la conforman, como la clave pública asociada a la credencial o la propia firma electrónica del emisor, podrían convertirse en identificadores persistentes. Dos proveedores de servicios —en connivencia— que intercambiasen dicha información podrían llegar a determinar que detrás de dos visitas a webs diferentes se encuentra el mismo usuario.

Para mitigar este riesgo, la especificación europea para la verificación de edad contempla la utilización de credenciales de un solo uso, y recomienda su emisión en lotes de 30, vinculadas a claves criptográficas diferentes. Cada vez que el ciudadano utiliza una de estas credenciales, la aplicación consume una unidad del lote disponible. Cuando sea necesario, podrá obtener un nuevo conjunto de credenciales.

De esta forma se abordan dos principios fundamentales de la privacidad en los sistemas modernos de identidad digital.

- **Divulgación selectiva de atributos (*selective disclosure*).** Permite comunicar exclusivamente aquellos atributos necesarios para una determinada operación.
- **No vinculación (*unlinkability*).** Persigue impedir que diferentes presentaciones de credenciales puedan correlacionarse mediante sus elementos técnicos y atribuirse a un mismo ciudadano.

Naturalmente, estos mecanismos no eliminan otras técnicas de seguimiento utilizadas en Internet, como las cookies, la identificación mediante cuentas de usuario o la generación de huellas digitales de los dispositivos (*device fingerprinting*).

## La verificación de edad en la práctica

Hasta aquí, la teoría. Pero ¿qué información recibe realmente el proveedor de un servicio en Internet cuando un ciudadano acredita su mayoría de edad mediante una cartera digital?

Para dar respuesta a esta pregunta, se han realizado diversas pruebas de interoperabilidad entre la aplicación europea de demostración *EU Age Verification* y un verificador de credenciales electrónicas, una solución de código abierto que implementa los estándares y protocolos definidos para el ecosistema europeo de identidad digital (EUDI Wallet).

Para las pruebas se ha simulado la compra de una botella de vino en una tienda virtual que solicita al comprador acreditar su mayoría de edad antes de completar el pedido.

<figure>
  <a href="/assets/img/observatorio/verificacion-de-edad-en-europa/tienda.webp">
    <img src="/assets/img/observatorio/verificacion-de-edad-en-europa/tienda.webp" alt="La tienda de vinos solicita únicamente el atributo age_over_18 y ofrece verificarlo con la cartera digital antes de continuar con la compra." width="1956" height="1228" loading="lazy" decoding="async">
  </a>
  <figcaption>Tienda online donde se solicita verificar la edad antes de mostrar el carrito. <a href="/assets/img/observatorio/verificacion-de-edad-en-europa/tienda.webp">Ver a tamaño completo</a>.</figcaption>
</figure>

En la prueba realizada, la comunicación entre el navegador y la cartera digital se estableció mediante Digital Credentials API, una tecnología que permite a las páginas web solicitar credenciales digitales almacenadas en el dispositivo del usuario, previa autorización de este. Una vez autorizada la presentación por parte del ciudadano, la cartera digital genera una respuesta que contiene dos elementos criptográficos principales:

- **Una clave pública de encapsulación**, que permite al destinatario obtener la clave necesaria para descifrar la información recibida.
- **Un bloque de información cifrada**, que contiene la presentación de la credencial electrónica junto con las evidencias criptográficas necesarias para verificar su autenticidad.

Este mecanismo, conocido como HPKE (*Hybrid Public Key Encryption*), permite proteger la confidencialidad de la información intercambiada, de manera que únicamente el destinatario legítimo disponga de los medios necesarios para descifrarla.

<figure>
  <a href="/assets/img/observatorio/verificacion-de-edad-en-europa/intercambio.webp">
    <img src="/assets/img/observatorio/verificacion-de-edad-en-europa/intercambio.webp" alt="La tienda inicia la sesión. La cartera cifra la prueba de edad y el verificador la descifra, comprueba su validez y confirma a la tienda que el comprador es mayor de edad." width="3200" height="1712" loading="lazy" decoding="async">
  </a>
  <figcaption>Intercambio criptográfico entre la cartera digital, el verificador de credenciales y el comercio electrónico durante una operación de verificación de mayoría de edad. <a href="/assets/img/observatorio/verificacion-de-edad-en-europa/intercambio.webp">Ver a tamaño completo</a>.</figcaption>
</figure>

Una vez descifrada la respuesta, se verificaron satisfactoriamente la autenticidad e integridad de la credencial mediante mecanismos de firma electrónica y certificados digitales X.509. El siguiente fragmento JSON, extraído directamente del resultado de la operación, muestra los atributos comunicados por la cartera digital.

```json
{
  "id": "proof_of_age",
  "format": "mso_mdoc",
  "docType": "eu.europa.ec.av.1",
  "claims": {
    "age_over_18": true
  }
}
```

Para aquellos lectores menos familiarizados con estas estructuras de datos, lo verdaderamente relevante se encuentra en el atributo `age_over_18`, cuyo valor confirma que el titular ha cumplido los 18 años. Ni nombre, ni apellidos, ni número de documento de identidad, ni fecha de nacimiento.

Resulta ilustrativo comprobar cómo toda una infraestructura tecnológica, sustentada en criptografía de clave pública, certificados electrónicos, estándares internacionales y protocolos de interoperabilidad, permite reducir la información personal necesaria para acreditar la mayoría de edad a un único bit de información.

<figure>
  <a href="/assets/img/observatorio/verificacion-de-edad-en-europa/autorizacion.webp">
    <img src="/assets/img/observatorio/verificacion-de-edad-en-europa/autorizacion.webp" alt="Dos pantallas de EU Age Verification muestran diez credenciales disponibles y la solicitud de permiso para compartir únicamente la confirmación de mayoría de edad." width="2400" height="2020" loading="lazy" decoding="async">
  </a>
  <figcaption>Captura de pantalla de la aplicación EU Age Verification. <a href="/assets/img/observatorio/verificacion-de-edad-en-europa/autorizacion.webp">Ver a tamaño completo</a>.</figcaption>
</figure>

## La cartera digital española

Uno de los aspectos que ha caracterizado el desarrollo de la cartera digital española durante estos últimos meses ha sido su escasa visibilidad pública. Una circunstancia que diversos profesionales del sector han puesto de manifiesto y que contrasta con la política de comunicación y apertura adoptada por otros Estados miembros, que han puesto a disposición de la comunidad tecnológica documentación técnica, especificaciones nacionales, repositorios de código y entornos de experimentación.

Para las organizaciones que desarrollan su actividad en el ámbito de la identidad digital y los servicios electrónicos de confianza, disponer con tiempo de esta información resulta relevante para preparar la integración de sus sistemas, realizar pruebas de interoperabilidad y anticipar los cambios que supondrá la incorporación de las carteras digitales a sus servicios.

En este contexto, adquirió especial relevancia la presentación realizada por la delegación española durante el *EUDI Wallets Launchpad 2026*, celebrado los días 29 y 30 de octubre en Bruselas, un encuentro organizado por la Comisión Europea en el que diferentes Estados miembros mostraron los avances realizados en el desarrollo de sus respectivas carteras digitales.

En representación de España, la Agencia Estatal de Administración Digital (AEAD) realizó una demostración de las funcionalidades implementadas en la cartera digital española, entre las que se encontraban la obtención de la credencial de identificación personal (PID) mediante la lectura del DNI electrónico, la firma electrónica cualificada de documentos PDF, la autenticación en la pasarela Cl@ve y la verificación de edad en una tienda virtual para comprar tomates (por cierto, juraría que eran tomates RAF de Almería).

<figure>
  <a href="/assets/img/observatorio/verificacion-de-edad-en-europa/cartera-espanola.webp">
    <img src="/assets/img/observatorio/verificacion-de-edad-en-europa/cartera-espanola.webp" alt="La cartera española separa la identificación personal de la credencial de edad, que permite acreditar los umbrales de 13, 15, 16 y 18 años." width="2160" height="1823" loading="lazy" decoding="async">
  </a>
  <figcaption>Capturas de la demostración de la AEAD en el EUDI Wallets Launchpad 2026. <a href="/assets/img/observatorio/verificacion-de-edad-en-europa/cartera-espanola.webp">Ver a tamaño completo</a>.</figcaption>
</figure>

Uno de los aspectos más interesantes de la demostración, en relación con la protección de los menores en Internet, fue la emisión de una credencial independiente denominada *Age Verification*, que permitía acreditar el cumplimiento de cuatro umbrales de edad (13, 15, 16 y 18 años). Su obtención se integraba en el mismo proceso de emisión de la credencial de identificación personal (PID). La presencia del umbral de 15 años resulta interesante si tenemos en cuenta la propuesta legislativa EU KIDS Act, antes comentada.

A escasos días del 24 de diciembre, fecha prevista para que los Estados miembros pongan a disposición de sus ciudadanos al menos una cartera europea de identidad digital, sigue siendo una incógnita cuándo podrán los ciudadanos españoles disponer de la suya y, con ella, de un mecanismo que permita acreditar su edad en Internet sin necesidad de revelar su identidad.

## Entre la protección y la privacidad

Llegados a este punto, probablemente algún lector se pregunte si todo este despliegue tecnológico servirá realmente para impedir que los menores accedan a determinados contenidos en Internet. Aunque el teléfono móvil, hábitat natural de la futura cartera europea de identidad digital, se ha convertido en un dispositivo de uso personal y prácticamente intransferible, nada impide que su titular lo ceda voluntariamente a un tercero o autorice una operación en su nombre.

¿Qué ocurre si un menor utiliza el teléfono móvil de uno de sus progenitores? ¿Y si un adulto autoriza voluntariamente una verificación de edad en su nombre? ¿Acabaremos asistiendo al nacimiento de un mercado negro de verificaciones de edad?

Lo cierto es que, para eludir determinados mecanismos de verificación de identidad, no parece necesario, al menos de momento, recurrir a un trasplante de ojos como el protagonizado por Tom Cruise en *Minority Report* (2002).

<figure>
  <a href="/assets/img/observatorio/verificacion-de-edad-en-europa/biometria.jpg">
    <img src="/assets/img/observatorio/verificacion-de-edad-en-europa/biometria.jpg" alt="Una persona se aparta la venda de un ojo ante un escáner de reconocimiento ocular." width="1600" height="888" loading="lazy" decoding="async">
  </a>
  <figcaption>Identidad, biometría y privacidad. Ilustración inspirada en <em>Minority Report</em> (Steven Spielberg, 2002). <a href="/assets/img/observatorio/verificacion-de-edad-en-europa/biometria.jpg">Ver a tamaño completo</a>.</figcaption>
</figure>

La vinculación criptográfica de las credenciales al dispositivo y los mecanismos de autenticación local, como la huella dactilar o el reconocimiento facial, contribuyen a mitigar estos riesgos. Sin embargo, existe una diferencia sustancial entre acreditar que una credencial electrónica ha sido presentada legítimamente y garantizar que quien disfruta del servicio es realmente su titular.

Existe, además, otra dimensión del problema. Durante los últimos años, Europa ha desarrollado un importante marco regulatorio en materia de protección de datos, servicios digitales, inteligencia artificial, ciberseguridad e identidad digital. Cabe preguntarse hasta qué punto será capaz de trasladar ese modelo regulatorio a una realidad tecnológica dominada por grandes corporaciones tecnológicas estadounidenses y chinas. ¿Dispondrá Europa de la capacidad tecnológica, económica y política necesaria para hacer valer su modelo de protección de los ciudadanos frente a estos grandes actores?

En cualquier caso, disponer de los instrumentos tecnológicos necesarios para verificar la edad de los ciudadanos es solo una parte del desafío. Probablemente, la mayor dificultad resida en conseguir que tanto las grandes plataformas tecnológicas como los millones de sitios web que conforman Internet incorporen efectivamente estos mecanismos allí donde resulte necesario.

Sería un error depositar en la tecnología toda la responsabilidad de proteger a los menores en Internet. La educación digital, el acompañamiento familiar y la responsabilidad de las propias plataformas seguirán desempeñando un papel fundamental.

Quizá sea imposible ponerle puertas al campo. Pero merece la pena reflexionar sobre qué puertas se pretenden construir, quién tendrá las llaves y qué información habrá que entregar cada vez que se quiera atravesarlas. Tan preocupante resulta que un menor pueda acceder libremente a determinados contenidos como que, al amparo de su protección, se acabe construyendo una Internet en la que la identificación sistemática de sus usuarios termine por menoscabar el derecho a la privacidad de los ciudadanos.

Y si de protección de menores y privacidad hablamos, la controvertida propuesta europea conocida como *Chat Control 2.0*, que tras más de cuatro años de tramitación sigue sin alcanzar el consenso necesario para su aprobación, bien merece un artículo aparte. Pero esa es otra historia.

## Fuentes y documentación

- Comisión Europea, [«La Comisión impone a TikTok una multa de 1.910 millones de euros por infringir el Reglamento de Servicios Digitales»](https://spain.representation.ec.europa.eu/noticias-eventos/noticias-0/la-comision-impone-tiktok-una-multa-de-1-910-millones-de-euros-por-infringir-el-reglamento-de-2026-12-17_es), 17 de diciembre de 2026.
- [Reglamento (UE) 2022/2065](https://eur-lex.europa.eu/eli/reg/2022/2065/oj/spa), de Servicios Digitales (*Digital Services Act*, DSA), 19 de octubre de 2022.
- Comisión Europea, [«Proposal for EU KIDS Act — EU Keeping Internet Digital Spaces Accountable and Trustworthy»](https://digital-strategy.ec.europa.eu/en/library/proposal-eu-kids-act-eu-keeping-internet-digital-spaces-accountable-and-trustworthy), 17 de septiembre de 2026.
- [Reglamento (UE) 2024/1183](https://eur-lex.europa.eu/eli/reg/2024/1183/oj/spa), por el que se establece el marco europeo de identidad digital (eIDAS2), 11 de abril de 2024.
- Ministerio para la Transformación Digital y de la Función Pública, [presentación de Cartera Digital Beta y del sistema de verificación de la mayoría de edad en el acceso a contenidos para adultos](https://www.lamoncloa.gob.es/serviciosdeprensa/notasprensa/transformacion-digital-y-funcion-publica/Paginas/2024/010724-cartera-digital-beta.aspx), 1 de julio de 2024.
- Comisión Europea, [«Commission makes available an age-verification blueprint»](https://digital-strategy.ec.europa.eu/en/news/commission-makes-available-age-verification-blueprint), 14 de julio de 2025.
- Comisión Europea, [*EU Age Verification Blueprint*](https://ageverification.dev/), arquitectura, especificaciones técnicas e implementación de referencia de la solución europea de verificación de edad.
- World Wide Web Consortium (W3C), [*Digital Credentials API*](https://www.w3.org/TR/digital-credentials/).
- [ISO/IEC 18013-5:2021](https://www.iso.org/standard/69084.html), estándar internacional para el permiso de conducción móvil (mDL) en el que se basa el formato de credenciales electrónicas *mdoc*.
- R. Barnes y otros, [«Hybrid Public Key Encryption»](https://www.rfc-editor.org/rfc/rfc9180.html), RFC 9180, febrero de 2022.
- J. Inza, [«Launchpad 2026: la Cartera española de Identidad Digital Europea, un año después»](https://inza.blog/2026/12/11/launchpad-2026-la-cartera-espanola-de-identidad-digital-europea-un-ano-despues/), *Todo es electrónico*, 11 de diciembre de 2026.
- Parlamento Europeo, [«Combating child sexual abuse online»](https://oeil.europarl.europa.eu/oeil/en/procedure-file?reference=2022%2F0155(COD)), seguimiento de la tramitación de la propuesta de Reglamento europeo para prevenir y combatir el abuso sexual de menores en línea (*Chat Control 2.0*), expediente legislativo 2022/0155(COD).
- [EUDIPLO](https://eudiplo.dev/), plataforma de código abierto para la emisión y verificación de credenciales electrónicas en el ecosistema EUDI Wallet.
- [eIDAS2.CLICK](https://playground.eidas2.click/), laboratorio experimental de identidad digital para la demostración y evaluación de casos de uso del ecosistema europeo EUDI Wallet.

Las figuras son de elaboración propia. Las capturas de pantalla y los fragmentos de código JSON proceden de las pruebas de interoperabilidad realizadas en el entorno experimental eIDAS2.CLICK con la aplicación de demostración *EU Age Verification*.
