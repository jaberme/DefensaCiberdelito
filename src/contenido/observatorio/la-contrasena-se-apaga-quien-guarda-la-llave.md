---
titulo: "La contraseña se apaga, ¿quién guarda la llave?"
entrada: "Las passkeys y la identidad digital refuerzan la protección del ciudadano y transforman la investigación forense. El reto del acceso legítimo exige capacidad técnica, autorización judicial y garantías que preserven la criptografía."
descripcion: "José Antonio Álvarez Bermejo analiza el paso de las contraseñas a las passkeys y sus consecuencias para la investigación forense, la identidad digital y el acceso legítimo."
date: 2026-12-05
tipo: Artículo
autor:
  nombre: José Antonio Álvarez Bermejo
  vinculacion: miembro
  perfil: Profesor Titular de Universidad.
imagen: /assets/img/observatorio/contrasena-llave/tecla-evidencia.jpg
---

<figure class="noticia-seguridad__figura">
  <img src="/assets/img/observatorio/contrasena-llave/tecla-evidencia.jpg" alt="Tecla Ñ dentro de una bolsa de pruebas, junto a una etiqueta con el punto de código U+00D1 y los bytes C3 91 de su representación en UTF-8." width="1600" height="679" decoding="async">
  <figcaption>Una Ñ custodiada como indicio: punto de código U+00D1, bytes C3 91 en UTF-8. Imagen aportada por el autor.</figcaption>
</figure>

**Las contraseñas del futuro no se adivinan: se demuestran con una clave privada que no se entrega al servicio.** Ese avance protege la identidad de todos, también la del delincuente. Y obliga al Estado a decidir cómo interviene, con qué garantías y sin romper la criptografía que sostiene la economía digital.

## Una ñ en una bolsa de pruebas

Una tecla, un punto de código, tres secuencias de bytes distintas: eso es la Ñ de la imagen para quien investiga. Unicode registra la mayúscula como U+00D1. UTF-8 la guarda como `C3 91`, Windows-1252 como `D1` y UTF-16LE como `D1 00`. La minúscula «ñ» es otro punto de código, U+00F1, y en UTF-8 se representa como `C3 B1`.

Un hash no compara letras, compara bytes. La palabra «otoño» produce `6f746fc3b16f` en UTF-8 y `6f746ff16f` en Windows-1252, y cada secuencia genera un resumen distinto. Lo mismo ocurre con una «á» precompuesta (NFC) frente a una «a» seguida de tilde combinante (NFD).

La entrada [Recuperación forense de contraseñas para LEAs españolas](https://elquijotedigital.com/2026/12/05/recuperacion-forense-de-contrasenas-para-leas-espanolas-hashcat-unicode-y-caracteres-no-ascii/), publicada en El Quijote Digital, documenta el problema con detalle. Su tesis es incómoda: muchos fracasos al recuperar una contraseña no se deben al ataque elegido, sino a la codificación. El hash NT de Windows es `MD4(UTF-16LE(contraseña))`, y un núcleo optimizado de hashcat puede descartar en silencio candidatos con caracteres no ASCII.

La consecuencia forense es grave. Un laboratorio puede declarar «agotado» un espacio de búsqueda sin haber probado nunca la contraseña correcta. Es un falso negativo con apariencia de rigor.

Esa ñ embolsada como indicio resume una época que termina. Durante décadas, la identidad digital fue un secreto memorizado, y recuperarlo era cuestión de método, diccionario y potencia de cálculo. Los modelos que llegan cambian las tres cosas.

## La contraseña recomendada ya no se parece a la que aprendimos a romper

La norma de referencia mundial ha enterrado la contraseña de ocho caracteres con mayúscula, número y símbolo. La revisión 4 de la [NIST SP 800-63B](https://pages.nist.gov/800-63-4/sp800-63b/authenticators), en vigor desde agosto de 2025, cambia las reglas del juego:

- **Longitud antes que complejidad.** Mínimo de 15 caracteres cuando la contraseña es el único factor, y soporte recomendado de al menos 64.
- **Sin reglas de composición ni caducidad periódica.** Solo se fuerza el cambio cuando hay indicios de compromiso.
- **Unicode admitido.** Cada punto de código cuenta como un carácter, y se recomienda normalizar a NFC antes de calcular el hash.
- **Gestores de contraseñas permitidos.** El verificador debe aceptar el autorrelleno y debería permitir pegar.
- **Almacenamiento resistente al ataque offline.** Sal, función de derivación con el coste más alto posible y, de forma recomendada, una clave secreta adicional custodiada en un HSM, TEE o TPM.
- **Intentos limitados.** No más de 100 fallos consecutivos por cuenta.

Cada una de esas líneas es una buena noticia para el ciudadano y un problema nuevo para el laboratorio forense.

**Las frases de paso desbordan las máscaras.** Quince o veinte caracteres en castellano, con espacios, tildes y eñes, no caben en un ataque por patrón clásico. El problema de codificación que describe la entrada de El Quijote Digital deja de ser un caso raro y pasa a ser el caso normal.

**La normalización es una recomendación, no una obligación.** Cada aplicación decide si normaliza y cómo. El investigador tiene que reconstruir esa tubería exacta, servicio a servicio, antes de lanzar un solo candidato.

**Las contraseñas generadas por un gestor no tienen patrón humano.** No hay diccionario, fecha de nacimiento ni nombre de mascota que las acerque. El objetivo se desplaza a la clave maestra del gestor y al dispositivo que la custodia.

**Las funciones de derivación costosas encarecen cada intento.** bcrypt, yescrypt o Argon2 están diseñadas para que probar un candidato cueste tiempo y memoria. Por eso la entrada insiste en calcular el espacio de búsqueda antes de ejecutar, y en reservar la fuerza bruta para espacios acotados.

**La clave secreta en hardware corta el ataque offline.** Si el verificador mezcla el hash con un secreto guardado en un HSM, una base de datos volcada no basta. Sin ese módulo, no hay nada que atacar.

El resultado es una paradoja conocida en cualquier unidad tecnológica. Cuanto mejor aplica una organización los estándares, menos probable es que una recuperación forense de contraseñas llegue a término en plazos procesales útiles.

## Cuando ya no hay secreto que adivinar

Una [passkey](https://fidoalliance.org/passkeys/) elimina el objeto mismo de la recuperación forense de contraseñas: el servicio verifica una firma con una clave pública, en lugar de comprobar una contraseña contra su hash. La clave privada permanece bajo el control del autenticador o del proveedor que la sincroniza y no se entrega al servicio. La clave pública no permite deducir la privada ni autenticarse por sí sola.

El NIST clasifica este mecanismo, basado en WebAuthn y FIDO2, como resistente al phishing porque la respuesta queda ligada al dominio auténtico del servicio. Ninguna contraseña, por larga que sea, alcanza esa categoría.

La adopción ya no es experimental. La FIDO Alliance estimó [5.000 millones de passkeys en uso](https://fidoalliance.org/fido-alliance-reports-accelerating-global-passkey-adoption-on-world-passkey-day-2026/) en mayo de 2026 y [7.000 millones](https://fidoalliance.org/7-billion-passkeys-and-counting-the-next-chapter-of-passwordless-authentication/) en octubre. Su [Passkey Index de octubre de 2026](https://fidoalliance.org/wp-content/uploads/2026/10/Passkey-Index-October-2026.pdf) añade tres datos:

- El 90 % de las cuentas activas de los servicios analizados ya puede usar passkeys.
- El 36 % de los inicios de sesión correctos se hace con una passkey, frente al 26 % de 2025.
- Dos tercios de los participantes prevén ofrecer cuentas sin contraseña en los próximos doce meses.

Para quien investiga, el secreto cambia de lugar. Sale del servidor y de la memoria del usuario y pasa al autenticador: puede estar protegido por el hardware del teléfono, del portátil o de una llave física, o gestionado por un proveedor de passkeys. La verificación del usuario puede hacerse mediante biometría o un PIN local, con límites de intentos según el mecanismo utilizado.

El NIST distingue dos familias. Las claves no exportables, exigidas en el nivel más alto de garantía, viven y mueren en el dispositivo. Las sincronizables se replican a través de un proveedor en la nube, que pasa a ser un punto de interés para un requerimiento judicial. Eso no garantiza que el proveedor pueda entregar la clave privada: depende del cifrado y de los mecanismos de recuperación del sistema.

La pregunta operativa deja de ser «¿cuál es la contraseña?». Ahora es «¿quién controla el dispositivo, quién custodia la copia sincronizada y con qué garantías puede accederse a ellos?».

El delincuente también se adapta. El [informe DBIR 2026 de Verizon](https://www.verizon.com/about/news/breach-industry-wide-dbir-finds) recoge que la explotación de vulnerabilidades, con un 31 % de las brechas, supera por primera vez en 19 ediciones a las credenciales robadas como puerta de entrada. Cuando la llave no se puede adivinar ni robar, se ataca la cerradura.

## El mapa del reto para las Fuerzas y Cuerpos de Seguridad

Cada modelo de autenticación mueve el secreto a un lugar distinto, y con él se mueve la vía de investigación. La tabla ordena los modelos del más antiguo al más reciente.

| Modelo | Dónde reside el secreto | Qué pierde el investigador | Qué vía le queda |
| --- | --- | --- | --- |
| Contraseña corta con reglas de composición | Memoria del usuario y hash en el servidor | Poco: diccionario, reglas y máscaras siguen siendo útiles | Recuperación offline con la codificación correcta |
| Frase de paso larga con Unicode | Memoria del usuario y hash con sal y derivación costosa | Máscaras y fuerza bruta; aparece el falso negativo por codificación | Candidatos propios del caso, diccionario en español, variantes NFC y NFD |
| Contraseña aleatoria en un gestor | Bóveda cifrada del gestor | Cualquier patrón humano | Clave maestra, dispositivo desbloqueado, proveedor del gestor |
| Hash protegido con clave en HSM | Servidor y módulo hardware | El ataque offline sobre la base de datos volcada | Requerimiento al titular del sistema |
| Passkey sincronizada | Autenticador y copia cifrada en el proveedor | El hash de contraseña como objetivo de recuperación | Dispositivo intervenido y datos que el proveedor pueda entregar legal y técnicamente |
| Passkey ligada al dispositivo o llave física | Elemento seguro no exportable | Toda vía remota sobre la credencial | El dispositivo físico y los datos que conserve el servicio |
| Cartera de identidad digital | Dispositivo certificado y emisores de atributos | El cruce de datos, cuando la divulgación es selectiva | Requerimiento a la parte usuaria registrada y al emisor |

La lectura de arriba abajo muestra una tendencia clara. La investigación pasa de ser un problema de cálculo, que un laboratorio resuelve solo, a ser un problema de acceso, que exige un tercero y un título jurídico.

Eso cambia el perfil profesional que necesitan las unidades. Hace falta menos potencia de GPU y más ingeniería inversa de hardware, más análisis de memoria y más cooperación judicial internacional.

## Hacia dónde camina la identidad digital

<figure class="noticia-seguridad__figura">
  <a href="/assets/img/observatorio/contrasena-llave/hitos-identidad-criptografia-acceso.png" aria-label="Ver el gráfico a tamaño completo">
    <img src="/assets/img/observatorio/contrasena-llave/hitos-identidad-criptografia-acceso.png" alt="Cronología de 2024 a 2035 con hitos de acceso legítimo, identidad y autenticación, y criptografía postcuántica; destaca la coincidencia de plazos a finales de 2026." width="1344" height="776" loading="lazy" decoding="async">
  </a>
  <figcaption>Tres calendarios se cruzan a finales de 2026: identidad digital, criptografía y acceso legítimo. Gráfico aportado por el autor. <a href="/assets/img/observatorio/contrasena-llave/hitos-identidad-criptografia-acceso.png">Ver a tamaño completo</a>.</figcaption>
</figure>

La identidad digital deja de ser algo que se sabe y pasa a ser algo que se demuestra. Tres movimientos, ya en marcha y con fechas, marcan el rumbo de la próxima década.

El plazo de la cartera europea, el inicio de la transición postcuántica y la entrada en aplicación del reglamento de prueba electrónica coinciden en el segundo semestre de 2026.

**De enseñar el documento a probar un atributo.** El Reglamento (UE) 2024/1183 obliga a cada Estado miembro a ofrecer una cartera europea de identidad digital antes del [24 de diciembre de 2026](https://www.eadtrust.eu/en/blog/december-2026-deadline-eudi-wallet/). Los sectores privados obligados deberán aceptarla un año después. En España, el [proyecto de real decreto](https://digital.gob.es/ministerio/participacion-proyectos-normativos/informacion-publica) que ordena ese ecosistema pasó por audiencia pública en octubre de 2026.

La cartera permite la divulgación selectiva: acreditar que se es mayor de edad sin entregar nombre ni fecha de nacimiento. La [Recomendación (UE) 2026/1035](https://www.unibocconi.it/en/news/protecting-minors-while-preserving-privacy) prevé que el servicio reciba solo un verdadero o falso, y cita las pruebas de conocimiento cero como medio para impedir el rastreo. El diseño actual, basado en credenciales de un solo uso emitidas por lotes, aún queda lejos de las credenciales anónimas que [proponen los criptógrafos](https://hpi.de/lehmann/eudi.html).

**De la criptografía clásica a la postcuántica.** Las firmas que sostienen passkeys, certificados y carteras tendrán que migrar. La [hoja de ruta coordinada de la UE](https://digital-strategy.ec.europa.eu/en/news/eu-reinforces-its-cybersecurity-post-quantum-cryptography) pide iniciar la transición antes de que acabe 2026 y proteger las infraestructuras críticas, como muy tarde, a finales de 2030. Es un asunto relacionado con el [análisis sobre criptoanálisis asistido por IA de este Observatorio](/observatorio/criptoanalisis-ia-minimax/).

**De la identidad de personas a la identidad de agentes.** La FIDO Alliance ha anunciado [trabajos de estandarización](https://www.businesswire.com/news/home/20260506926067/en/) para las interacciones de agentes de IA y para las credenciales digitales. Europol, en su [IOCTA 2026](https://eucrim.eu/news/iocta-2026/), prevé que sistemas autónomos de IA automaticen partes del proceso delictivo. Habrá que autenticar a quien actúa en nuestro nombre, y distinguirlo de quien lo finge.

De ahí salen tres pronósticos razonables para 2035, que son una apuesta del autor y no un dato:

1. **La contraseña sobrevive como reliquia.** Quedará en sistemas heredados y como último recurso de recuperación, que es justo donde resulta más débil.
2. **La identidad vive en hardware certificado.** El teléfono, o un elemento seguro equivalente, custodia claves que prueban atributos sin revelar datos.
3. **El punto débil se traslada al alta y a la recuperación.** Quien no pueda robar la llave intentará convencer al emisor de que le entregue otra, con ingeniería social y suplantación sintética.

## El dilema del acceso legítimo

La criptografía que protege la identidad del ciudadano protege igual la del delincuente, porque las matemáticas no distinguen entre ambos. Ese es el nudo del debate, y los dos lados tienen argumentos sólidos.

**La necesidad del Estado es real.** Según la [Comisión Europea](https://home-affairs.ec.europa.eu/news/commission-presents-roadmap-effective-and-lawful-access-data-law-enforcement-2025-06-24_en), el 85 % de las investigaciones penales depende hoy de pruebas electrónicas. En torno al 70 % de las plataformas de mensajería populares [ya cifra de extremo a extremo](https://home-affairs.ec.europa.eu/policies/internal-security/lawful-access-data/encryption_en). Europol tituló su informe [IOCTA 2026](https://eucrim.eu/news/iocta-2026/) con tres palabras: cifrado, proxies e inteligencia artificial.

**La respuesta europea está en construcción.** La hoja de ruta de junio de 2025 anunció para 2026 una hoja de ruta tecnológica sobre cifrado y, a partir de 2030, nuevas capacidades de descifrado para Europol. El 11 de diciembre de 2026, el Consejo tiene en su [orden del día](https://data.consilium.europa.eu/doc/document/CM-5144-2026-INIT/en/pdf) la presentación del estado de los trabajos del grupo de expertos.

**La presión política aumenta.** Un [documento de la delegación sueca](https://data.consilium.europa.eu/doc/document/WK-7985-2026-INIT/en/pdf) de abril de 2026 pide obligar a los proveedores a entregar contenido «en formato legible» con autorización judicial. El mismo texto llama al cifrado de extremo a extremo piedra angular de la ciberseguridad y pide no introducir vulnerabilidades. No explica cómo lograr las dos cosas a la vez.

**El límite jurídico ya está trazado.** En [Podchasov contra Rusia](https://merlin.obs.coe.int/article/9985), de febrero de 2024, el Tribunal Europeo de Derechos Humanos apreció por unanimidad una violación del artículo 8 del Convenio. Razonó que descifrar comunicaciones de extremo a extremo exige debilitar el cifrado de todos los usuarios, sin poder limitarlo a los investigados. El Tribunal recordó también que la confidencialidad no es absoluta y puede ceder ante la prevención del delito.

**El conflicto ya ha llegado a los tribunales nacionales.** En el Reino Unido, el Investigatory Powers Tribunal [confirmó en noviembre de 2026](https://www.theregister.com/security/2026/11/20/spy-court-blasts-uk-secrecy-forces-government-to-admit-apple-backdoor-demand/5311292) que el Gobierno notificó a Apple una orden secreta de capacidad técnica. Apple había retirado allí su cifrado avanzado de iCloud en febrero de 2025. La vista sobre el fondo se espera para 2027.

**España dispone de la vía selectiva desde 2015.** La Ley de Enjuiciamiento Criminal regula el registro de dispositivos y, en su [artículo 588 septies a](https://www.boe.es/buscar/act.php?id=BOE-A-1882-6036#a588septiesa), el registro remoto de equipos mediante credenciales o software. Exige autorización judicial y se limita a un catálogo cerrado: organizaciones criminales, terrorismo, delitos contra menores, delitos contra la Constitución, traición y defensa nacional, y delitos cometidos por medios informáticos.

La [Circular 5/2019 de la Fiscalía General del Estado](https://boe.es/boe/dias/2019/03/22/pdfs/BOE-A-2019-4244.pdf) precisa dos límites. La medida dura un mes, prorrogable hasta un máximo de tres. Y el deber de facilitar contraseñas alcanza a quien conozca el sistema, pero no al investigado ni a sus parientes más próximos.

En el ámbito de la Seguridad Nacional rige un cauce distinto. La Ley Orgánica 2/2002 somete las medidas del Centro Nacional de Inteligencia que afectan al secreto de las comunicaciones a la autorización previa de un magistrado del Tribunal Supremo.

A España no le falta, por tanto, un título jurídico para intervenir. Le falta, cada vez más, capacidad técnica para ejecutarlo frente a un elemento seguro bien diseñado.

## Una intervención del Estado que no rompa la criptografía

<figure class="noticia-seguridad__figura">
  <a href="/assets/img/observatorio/contrasena-llave/acceso-selectivo-sistemico.png" aria-label="Ver el gráfico a tamaño completo">
    <img src="/assets/img/observatorio/contrasena-llave/acceso-selectivo-sistemico.png" alt="Comparación entre acceso selectivo mediante análisis forense, registro remoto, requerimientos e infiltración, y medidas sistémicas como escaneo, custodia de claves y puertas traseras; incluye el límite del TEDH en Podchasov contra Rusia." width="1344" height="812" loading="lazy" decoding="async">
  </a>
  <figcaption>Vías de acceso a datos cifrados: alcance selectivo, medidas sistémicas y límite fijado por el TEDH. Gráfico aportado por el autor. <a href="/assets/img/observatorio/contrasena-llave/acceso-selectivo-sistemico.png">Ver a tamaño completo</a>.</figcaption>
</figure>

La salida viable es el acceso selectivo: un caso, un juez, un objetivo. El acceso sistémico, que crea una capacidad sobre todos los usuarios, choca con la doctrina del Tribunal Europeo de Derechos Humanos y con la propia lógica de la ciberseguridad.

La diferencia está en el alcance de la intervención: acceder a un dispositivo concreto exige una justificación individualizada; modificar un servicio para hacer accesibles las comunicaciones de todos sus usuarios plantea un riesgo sistémico.

Seis principios permiten diseñar esa intervención. Los cuatro primeros se apoyan en normas y casos existentes. Los dos últimos son propuestas para el debate.

1. **Actuar sobre el extremo, no sobre el algoritmo.** El dispositivo intervenido y el registro remoto dan acceso a la información ya descifrada o antes de cifrarse, como recoge la Circular 5/2019. El cifrado del resto de la población queda intacto.
2. **Pedir al proveedor lo que sí conserva.** Una orden judicial puede permitir obtener metadatos y copias que el proveedor conserve y pueda entregar. La entrega de claves sincronizadas depende, además, de que el proveedor tenga capacidad técnica para acceder a ellas; una orden no elimina el cifrado de extremo a extremo. Desde el [18 de agosto de 2026](https://home-affairs.ec.europa.eu/policies/internal-security/cybercrime/e-evidence_en), el Reglamento (UE) 2023/1543 permite dirigir órdenes europeas de entrega a proveedores de otro Estado miembro.
3. **Atacar la infraestructura del delincuente.** El desmantelamiento de [EncroChat](https://www.eurojust.europa.eu/news/dismantling-encrypted-criminal-encrochat-communications-6-500-arrests-900-eur-seized) condujo a 6.558 detenciones y a cerca de 900 millones de euros intervenidos, tras analizar más de 115 millones de mensajes. Se actuó contra un servicio criminal, no contra el cifrado de uso general.
4. **Invertir en capacidad forense propia.** La hoja de ruta europea quiere convertir a Europol en centro de excelencia en forense digital y la Comisión destaca la formación en cifrado desarrollada con ECTEG y CEPOL. Ingeniería inversa de hardware, análisis de memoria y recuperación de contraseñas bien hecha siguen siendo decisivas.
5. **Gestionar las vulnerabilidades con reglas.** Si el Estado emplea fallos de seguridad para ejecutar un registro remoto, necesita un procedimiento que decida cuándo se usan y cuándo se comunican al fabricante. Retener un fallo protege una investigación y expone a todos los demás usuarios.
6. **Dejar rastro de cada acceso.** Registro inalterable, auditoría independiente y notificación posterior al afectado convierten una capacidad excepcional en una capacidad controlada.

La entrada de El Quijote Digital aporta a este marco una exigencia de método. Registrar versiones y comandos, verificar cada hallazgo recalculando el resumen con los bytes exactos y custodiar los resultados como evidencia sensible. Sin reproducibilidad, el acceso legítimo no llega a ser prueba.

Queda una pregunta abierta para la investigación. ¿Puede diseñarse una credencial anónima ante el comercio y atribuible ante el juez? Los seudónimos con reidentificación bajo orden judicial son una línea prometedora. Arrastran el riesgo de toda llave maestra: alguien tiene que custodiarla.

## Proteger hoy la identidad digital

La mejor defensa actual combina claves que no se pueden adivinar con una recuperación de cuenta que no se pueda engañar. Estas medidas están al alcance de cualquiera.

**Para ciudadanos:**

- Activar passkeys en los servicios que las ofrezcan y registrar un segundo dispositivo o una llave física.
- Usar un gestor de contraseñas, protegido con una frase maestra larga y única.
- Donde siga habiendo contraseña, elegir frases de quince caracteres o más y no reutilizarlas.
- Revisar los métodos de recuperación de cada cuenta importante. Un SMS o una pregunta de seguridad pueden anular la mejor clave.
- Mantener actualizados el teléfono y el ordenador, porque custodian la identidad.

**Para organizaciones:**

- Aplicar la SP 800-63B-4: longitud, listas de contraseñas comprometidas, sin caducidad periódica ni reglas de composición.
- Admitir Unicode, normalizar a NFC y documentar esa decisión. Ayuda al usuario y, llegado el caso, al perito.
- Almacenar con derivación costosa y una clave adicional en hardware.
- Exigir autenticación resistente al phishing en los accesos privilegiados.
- Inventariar la criptografía en uso y planificar la migración postcuántica.
- Prepararse para aceptar la cartera europea y para atender órdenes europeas de entrega de prueba electrónica.

## La llave y el juez

La ñ de la bolsa de pruebas pertenece a un mundo en el que el Estado, con método y paciencia, podía acabar encontrando la contraseña. Ese mundo se cierra, y conviene que se cierre: cada contraseña adivinable era también una puerta para el delincuente.

El mundo que llega no tiene contraseñas que adivinar. Tiene llaves guardadas en hardware, atributos que se prueban sin revelarse y agentes que actúan en nuestro nombre. En él, la capacidad de investigar no dependerá de romper la criptografía, sino de tres cosas: un título judicial preciso, una capacidad técnica propia y un control que deje rastro.

La pregunta del titular tiene respuesta. La llave la guarda el ciudadano. Al Estado le corresponde demostrar, caso por caso y ante un juez, por qué necesita que se abra la puerta.

## Fuentes

- Álvarez Bermejo, J. A., [Recuperación forense de contraseñas para LEAs españolas: hashcat, Unicode y caracteres no ASCII](https://elquijotedigital.com/2026/12/05/recuperacion-forense-de-contrasenas-para-leas-espanolas-hashcat-unicode-y-caracteres-no-ascii/), El Quijote Digital, 5 de diciembre de 2026.
- NIST, [SP 800-63B-4, Digital Identity Guidelines: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b/authenticators), 2025.
- FIDO Alliance, [World Passkey Day 2026](https://fidoalliance.org/fido-alliance-reports-accelerating-global-passkey-adoption-on-world-passkey-day-2026/), [7 billion passkeys and counting](https://fidoalliance.org/7-billion-passkeys-and-counting-the-next-chapter-of-passwordless-authentication/) y [Passkey Index, octubre de 2026](https://fidoalliance.org/wp-content/uploads/2026/10/Passkey-Index-October-2026.pdf).
- Verizon, [2026 Data Breach Investigations Report: nota de prensa](https://www.verizon.com/about/news/breach-industry-wide-dbir-finds), 19 de mayo de 2026.
- Comisión Europea, [Roadmap for effective and lawful access to data for law enforcement](https://home-affairs.ec.europa.eu/news/commission-presents-roadmap-effective-and-lawful-access-data-law-enforcement-2025-06-24_en), 24 de junio de 2025, y página sobre [cifrado](https://home-affairs.ec.europa.eu/policies/internal-security/lawful-access-data/encryption_en).
- Comisión Europea, [e-evidence](https://home-affairs.ec.europa.eu/policies/internal-security/cybercrime/e-evidence_en) y [hoja de ruta de criptografía postcuántica](https://digital-strategy.ec.europa.eu/en/news/eu-reinforces-its-cybersecurity-post-quantum-cryptography), 23 de junio de 2025.
- Consejo de la UE, [non-paper sobre acceso legítimo a datos, WK 7985/2026](https://data.consilium.europa.eu/doc/document/WK-7985-2026-INIT/en/pdf), y [orden del día CM 5144/26](https://data.consilium.europa.eu/doc/document/CM-5144-2026-INIT/en/pdf).
- Europol, IOCTA 2026, reseñado en [eucrim](https://eucrim.eu/news/iocta-2026/), y Eurojust, [resultados de EncroChat](https://www.eurojust.europa.eu/news/dismantling-encrypted-criminal-encrochat-communications-6-500-arrests-900-eur-seized), 27 de junio de 2023.
- TEDH, Podchasov c. Rusia, 13 de febrero de 2024, reseñado en [IRIS Merlin](https://merlin.obs.coe.int/article/9985).
- The Register, [resolución del Investigatory Powers Tribunal sobre Apple](https://www.theregister.com/security/2026/11/20/spy-court-blasts-uk-secrecy-forces-government-to-admit-apple-backdoor-demand/5311292), 20 de noviembre de 2026.
- Fiscalía General del Estado, [Circular 5/2019 sobre registro de dispositivos y equipos informáticos](https://boe.es/boe/dias/2019/03/22/pdfs/BOE-A-2019-4244.pdf), y [artículo 588 septies a LECrim](https://www.boe.es/buscar/act.php?id=BOE-A-1882-6036#a588septiesa).
- Cartera europea: [EADTrust, plazo de diciembre de 2026](https://www.eadtrust.eu/en/blog/december-2026-deadline-eudi-wallet/), [Ministerio para la Transformación Digital, audiencia pública](https://digital.gob.es/ministerio/participacion-proyectos-normativos/informacion-publica), [Università Bocconi, verificación de edad](https://www.unibocconi.it/en/news/protecting-minors-while-preserving-privacy) y [Hasso-Plattner-Institut, credenciales anónimas](https://hpi.de/lehmann/eudi.html).

La imagen de portada ha sido aportada por el autor.
