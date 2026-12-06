---
titulo: '¿Quién firma nuestra identidad?: el verdadero "escudo cuántico" de la banca'
entrada: "La cartera europea promete sustituir copias del DNI y algunas contraseñas por credenciales verificables. La cuestión decisiva es si bancos, emisores y ciudadanos podrán reconstruir la confianza cuando una prueba criptográfica deje de ser fiable."
descripcion: "Análisis sobre la transición poscuántica de la banca y la verificación de credenciales de la cartera europea de identidad digital."
date: 2026-12-05
tipo: Análisis
autor:
  nombre: José Antonio Álvarez Bermejo
  vinculacion: miembro
  perfil: Profesor Titular de Universidad.
imagen: /assets/img/observatorio/escudo-cuantico/cartera.jpg
---

Almería, primavera de 2027. Marta solicita abrir una cuenta. El banco pide nombre, fecha de nacimiento y número de identidad; la cartera europea de identidad digital (*EUDI Wallet*) muestra quién los solicita y para qué. Marta consiente, se autentica en el teléfono y la cartera devuelve una credencial de identificación, el PID, junto con una prueba para esa sesión.

<figure class="noticia-seguridad__figura">
  <img src="/assets/img/observatorio/escudo-cuantico/cartera.jpg" alt="Una clienta presenta su credencial en el móvil ante una empleada del banco." width="623" height="414" decoding="async">
  <figcaption>En el caso de Marta, mostrar la credencial en pantalla es solo la parte visible. El banco debe verificar quién la emitió y comprobar que Marta controla la clave vinculada a ella. Recreaciones visuales generadas con IA.</figcaption>
</figure>

La escena describe el flujo previsto, no un servicio español consolidado. A 5 de diciembre de 2026, España tramitaba el real decreto de gobernanza de su cartera y la Comisión hablaba de lanzamientos al final de 2026 y despliegues en 2027; sus 4.207 pruebas de octubre no fueron una certificación formal ([Ministerio para la Transformación Digital](https://digital.gob.es/ministerio/participacion-proyectos-normativos/informacion-publica/2026-09-30), [Launchpad 2026](https://ec.europa.eu/digital-building-blocks/sites/spaces/EUDIGITALIDENTITYWALLET/pages/1003978864/Launchpad+2026+readies+the+EUDI+ecosystem+for+launch)). El plazo para ofrecer una cartera vence el 24 de diciembre de 2026; la aceptación bancaria obligatoria, en los supuestos de eIDAS, llega a finales de 2027.

En la operación hay tres afirmaciones. El emisor acredita que los atributos de Marta proceden de una fuente auténtica y vincula la credencial a una clave de su cartera. Marta demuestra que controla esa clave al firmar un reto del banco. Y el banco comprueba firma, vigencia, revocación, vínculo con el dispositivo y cadena de confianza antes de decidir, bajo su responsabilidad, si cumple la diligencia debida. De ahí la pregunta precisa: **si dentro de unos años alguien pudiera falsificar la firma digital con la que una autoridad respalda una credencial, ¿cómo podría un banco seguir confiando en el documento que un ciudadano presenta desde su cartera de identidad digital?**

## 2030 no es una profecía

La [Recomendación (UE) 2024/1101](https://eur-lex.europa.eu/eli/reco/2024/1101/oj/spa), que no es vinculante, pidió a los Estados una estrategia poscuántica coordinada. La hoja de ruta del Grupo de Cooperación NIS, versión 1.1 de junio de 2025, recomienda iniciar la transición antes de terminar 2026, migrar los casos de alto riesgo antes del 31 de diciembre de 2030 y los de riesgo medio, y, cuando sea viable, bajo, antes de 2035 ([Comisión Europea](https://digital-strategy.ec.europa.eu/en/library/coordinated-implementation-roadmap-transition-post-quantum-cryptography)). España lo convirtió en planificación nacional: gobernanza e inventario inicial antes del 31 de mayo de 2027 y los mismos horizontes de 2030 y 2035 ([CCN, 19 de noviembre de 2026](https://www.ccn-cert.cni.es/es/seguridad-al-dia/actualidad-ccn/13212-el-centro-criptologico-nacional-publica-la-hoja-de-ruta-de-la-transicion-a-la-criptografia-postcuantica-en-espana.html)). Son objetivos de gestión del riesgo, no la fecha prevista de llegada de una máquina capaz de romper RSA o las curvas elípticas. No hay respaldo primario para presentar 2030 como el año en que la IA y la tecnología poscuántica estarán "a pleno rendimiento": la segunda es ya una defensa, no la amenaza.

<figure class="noticia-seguridad__figura">
  <img src="/assets/img/observatorio/escudo-cuantico/laboratorio.jpg" alt="Una investigadora examina las etapas de refrigeración de un criostato." width="623" height="414" loading="lazy" decoding="async">
  <figcaption>El criostato de un laboratorio cuántico ilustra la distancia entre un prototipo y una máquina capaz de comprometer las firmas bancarias. El horizonte de 2030 marca un objetivo de migración.</figcaption>
</figure>

Tampoco existe todavía una "ley cuántica" vigente. El *Quantum Act* es la propuesta COM(2026) 965, presentada por la Comisión el 25 de noviembre de 2026 y pendiente del Parlamento y del Consejo. Su 2030 es un objetivo de liderazgo industrial; sus eventuales requisitos poscuánticos se centran, entre otras cosas, en ciertas compras públicas, no en ordenar hoy a toda la banca que sustituya cada sistema ([Comisión Europea](https://digital-strategy.ec.europa.eu/en/faqs/quantum-act-explained)).

Las cifras bancarias proceden de una encuesta, no de un censo. Entre 85 bancos del EEE consultados por la EBA en agosto y septiembre de 2026, el 8 % tenía una hoja de ruta operativa, el 9 % aprobada, el 33 % en borrador, el 45 % en fase conceptual y el 5 % ninguna; el 66 % pretendía migrar sus casos críticos antes de 2030 ([EBA, otoño de 2026](https://www.eba.europa.eu/publications-and-media/publications/risk-assessment-report-autumn-2026)). Es evidencia de inmadurez y dependencia de proveedores, no un mandato. [DORA](https://eur-lex.europa.eu/eli/reg_del/2024/1774/oj/spa) sí obliga a la banca a mantener políticas criptográficas basadas en riesgo y a prever cambios tecnológicos, pero no prescribe una suite poscuántica ni el plazo de 2030. EBA, BCE y Banco de España añaden análisis y expectativas supervisoras; no una nueva obligación general.

## Tres ataques, tres papeles para la IA

El primero ya está aquí: *phishing*, una llamada con voz clonada o una web falsa consigue la contraseña, el código de un solo uso o la aprobación de la víctima. La IA abarata la personalización, el *vishing* y los *deepfakes*; ENISA encontró el *phishing* en alrededor del 60 % de los vectores iniciales analizados y observa IA como herramienta de automatización ([ENISA, *Threat Landscape 2025*, revisión de 2026](https://www.enisa.europa.eu/publications/enisa-threat-landscape-2025)). No hace falta computación cuántica, y cambiar RSA no lo resuelve.

<figure class="noticia-seguridad__figura">
  <img src="/assets/img/observatorio/escudo-cuantico/llamada.jpg" alt="Una mujer escucha con gesto de duda una llamada en casa." width="623" height="414" loading="lazy" decoding="async">
  <figcaption>Una voz familiar puede inducir a aprobar una operación fraudulenta incluso cuando la firma y el cifrado funcionan correctamente.</figcaption>
</figure>

El segundo es "capturar ahora, descifrar después": archivar hoy comunicaciones cifradas para atacar mañana el intercambio de claves. Afecta retrospectivamente a la confidencialidad. La IA puede seleccionar objetivos o buscar errores de implementación, pero no proporciona la capacidad matemática que tendría el algoritmo de Shor en un ordenador cuántico criptográficamente relevante.

El tercero es falsificar firmas. Si esa máquina recuperase una clave privada RSA o ECC de un emisor, el atacante podría fabricar una credencial con los datos de Marta y vincularla a una clave propia. La prueba del dispositivo pasaría: acreditaría control de la clave del atacante, no autenticidad del emisor. La IA puede ayudar a robar claves o descubrir fallos, pero no deriva por sí sola una clave privada a partir de RSA o ECC. Una CRQC debe ser universal, tolerante a fallos y capaz de ejecutar muchísimas operaciones sobre suficientes cúbits lógicos corregidos; no basta con anunciar muchos cúbits físicos. [NIST](https://www.nist.gov/quantum-information-science/quantum-computing-explained) contempla máquinas con millones de cúbits físicos para Shor a escala útil, pero no pone fecha. A septiembre de 2026, el [Banco de España](https://www.bde.es/f/webbe/Secciones/Publicaciones/InformesBoletinesRevistas/InformesEstabilidadFinanciera/26/IEF_2026_2_Rec2.pdf) no conocía evidencia de esa capacidad.

Importan tres relojes concretos. En España, una prueba de diligencia debida se conserva diez años desde que termina la relación bancaria ([Ley 10/2010, artículo 25](https://www.boe.es/buscar/act.php?id=BOE-A-2010-6737#a25)); una migración criptográfica completa puede tardar diez años o más, según el [NIST IR 8547 final, octubre de 2026](https://csrc.nist.gov/pubs/ir/8547/final); y la firma de aquella prueba debe conservar valor durante todo su plazo probatorio. Si el tiempo durante el que un dato debe seguir secreto más el tiempo de migración alcanza el horizonte plausible de la CRQC, ya se llega tarde. Para firmas hay que guardar además el estado de validación y revocación y renovar o resellar la evidencia antes de que envejezca el algoritmo.

La defensa general es criptografía **poscuántica**: matemáticas ejecutadas en equipos convencionales. NIST normalizó ML-KEM para establecer claves y ML-DSA y SLH-DSA para firmar en 2024. No es distribución cuántica de claves (QKD), que usa fotones y enlaces especiales, solo distribuye claves entre extremos y aún necesita autenticación; puede servir en nichos, pero no sustituye firmas, carteras ni la migración de Internet ([NIST](https://www.nist.gov/cybersecurity-and-privacy/what-post-quantum-cryptography)).

## La cartera es una cadena, no una llave

Si se compromete **la clave del dispositivo de Marta**, el daño suele limitarse a su cartera: no permite cambiar los atributos firmados. Se revocan la unidad y el PID, se generan claves nuevas y se reexpide la credencial. Una vulnerabilidad común del elemento seguro podría ampliar el grupo afectado.

Si se compromete **la firma del emisor**, su clave o su algoritmo, quedan bajo sospecha todas las credenciales firmadas con ella. Hay que detener la emisión, fechar el incidente, retirar la clave de las listas de confianza, rotarla y reexpedir. Las pruebas históricas necesitan sellos de tiempo y material de validación archivado para separar lo comprobado antes del compromiso de lo falsificado después.

<figure class="noticia-seguridad__figura">
  <img src="/assets/img/observatorio/escudo-cuantico/emisor.jpg" alt="Un técnico revisa el equipo de un bastidor en una sala de servidores." width="623" height="414" loading="lazy" decoding="async">
  <figcaption>Una misma clave del emisor puede respaldar miles de credenciales. Si se compromete, cambiar el teléfono de un titular deja pendiente la recuperación de todos los demás.</figcaption>
</figure>

Si se manipula **la infraestructura de confianza**, el banco podría aceptar a un emisor impostor aunque cartera y credencial funcionasen como fueron diseñadas. La recuperación exige bloquear la lista corrupta, volver a una copia firmada conocida, distribuir nuevas raíces por un canal independiente y revalidar operaciones. Es un activo sistémico, no un directorio administrativo.

El marco ya especifica mucho. eIDAS exige garantía alta, control del usuario, revocación, soporte y alternativas; hace responsable al banco de validar lo que recibe ([Reglamento 2024/1183](https://eur-lex.europa.eu/eli/reg/2024/1183/oj/spa)). El [Reglamento de Ejecución 2024/2977](https://eur-lex.europa.eu/eli/reg_impl/2024/2977/oj/spa) exige políticas de estado, publicación respetuosa con la privacidad y aviso al titular en 24 horas tras revocar el PID. El [ARF 3.0.0, de 21 de julio de 2026](https://eudi.dev/latest/) concreta claves no exportables, vinculación al dispositivo, prueba de posesión, listas de confianza y reexpedición.

Pero especificar no es desplegar. Los pilotos han probado revocación e interoperabilidad; no acreditan una operación española general. Y las reglas vinculantes de julio de 2026 aún prescriben ECDSA para atestaciones de instancia y clave, pruebas de posesión asociadas y listas de estado ([Reglamento 2026/1731, SA-1](https://eur-lex.europa.eu/eli/reg_impl/2026/1731/oj/spa/pdf#page=25)): la cadena no es todavía poscuántica de extremo a extremo. Sin conexión puede comprobarse una firma con raíces y estados almacenados, pero no conocerse una revocación posterior. Las listas deben distribuirse sin permitir al emisor rastrear cada presentación. Para abrir una cuenta, el banco debería exigir estado reciente en línea.

## De Marta a un riesgo nacional

Una clave robada puede abrir una cuenta mula a nombre de Marta: perjuicio económico, exposición de datos y bloqueo mientras demuestra la suplantación. Para saltar a escala nacional deben coincidir un emisor o raíz común comprometidos; verificadores que aún acepten el algoritmo vulnerable; revocación tardía, omitida o *offline*; capacidad para fabricar credenciales válidas en masa; y concentración en un mismo proveedor, HSM, biblioteca o servicio de listas.

Entonces aparecerían fraude transfronterizo, dudas sobre registros aceptados e interrupciones. El [Banco de España](https://www.bde.es/f/webbe/Secciones/Publicaciones/InformesBoletinesRevistas/InformesEstabilidadFinanciera/26/IEF_2026_2_Rec2.pdf) traza la secuencia compromiso criptográfico–disrupción–pérdida de confianza–tensión de liquidez–riesgo sistémico.

La defensa, suspender una cartera o revocar miles de PID, también perjudica a titulares legítimos. eIDAS prevé suspensión, información y restablecimiento, y prohíbe discriminar a quien no use la cartera; no fija, sin embargo, un plazo europeo uniforme para una reexpedición masiva. Bancos y administraciones necesitan de antemano identificación presencial u otro eID, prioridad para operaciones esenciales y un procedimiento de impugnación. Trasladar el riesgo al ciudadano convertiría la medida de seguridad en otra crisis.

<figure class="noticia-seguridad__figura">
  <img src="/assets/img/observatorio/escudo-cuantico/sucursal.jpg" alt="En una sucursal, una empleada comprueba un documento físico mientras otros clientes esperan." width="623" height="414" loading="lazy" decoding="async">
  <figcaption>Tras una revocación masiva, poder identificarse en ventanilla permite seguir operando mientras se reexpiden las credenciales.</figcaption>
</figure>

## Decidir ahora sin adivinar la fecha

Hay dos futuros plausibles. En el rápido, la corrección de errores y el criptoanálisis avanzan antes de lo esperado mientras las instituciones migran despacio: habrá que adelantar hitos, desplegar combinaciones híbridas clásica-poscuántica para datos longevos, acortar credenciales vulnerables y activar compras urgentes. En el lento, la CRQC tarda décadas: conviene sustituir por ciclos de vida, ensayar sin encerrar el sistema en un algoritmo reciente y evitar renovar hardware sin necesidad. Dependen de nueva evidencia la retirada total de los algoritmos clásicos, los parámetros finales y el uso excepcional de QKD.

En ambos futuros el orden de trabajo puede comprobarse:

1. **Bancos y emisores** inventarían algoritmo, certificado, HSM, protocolo, dato, responsable, proveedor y caducidad; auditores contrastarían el registro con código, tráfico y certificados observados.
2. **Responsables del dato** priorizarían primero comunicaciones con secreto de larga vida y pruebas que deban seguir verificándose; cada activo tendría fechas explícitas de confidencialidad y validez probatoria.
3. **Bancos y proveedores** ensayarían ML-KEM y firmas poscuánticas, inicialmente en modo híbrido, midiendo interoperabilidad, latencia, memoria, capacidad de HSM y resistencia a degradaciones hacia algoritmos antiguos. El éxito es completar la operación de extremo a extremo dentro del nivel de servicio.
4. **Emisor, proveedor de cartera y bancos** simularían el compromiso de una clave emisora. Medirían propagación de la revocación, reexpedición masiva y recuperación del ciudadano, incluida la conducta segura sin conexión.
5. **CCN, Gobierno, EBA, BCE y Banco de España** fijarían métricas, requisitos de compra y ejercicios sectoriales sobre dependencias compartidas. "Algoritmo instalado" no basta: deben probarse cobertura, ausencia de degradación, continuidad y recuperación independiente.

<figure class="noticia-seguridad__figura">
  <img src="/assets/img/observatorio/escudo-cuantico/ensayo.jpg" alt="Dos especialistas prueban teléfonos en un banco de ensayos." width="623" height="414" loading="lazy" decoding="async">
  <figcaption>Un ensayo de recuperación termina cuando la credencial anterior se rechaza y el titular consigue operar con la nueva.</figcaption>
</figure>

Marta termina la apertura. El banco necesita verificar que un emisor autorizado afirmó esos atributos sin alteración; que quien presenta la credencial controla ahora la clave ligada a ella; y que emisor, cartera, algoritmo y estado siguen siendo confiables. El emisor responde por atributos, firma y revocación; el proveedor de cartera, por la unidad y la custodia de la clave; el Estado y los registradores, por las listas; el banco, por validar y decidir. Si la cadena falla, Marta debe poder bloquear, ser avisada, impugnar, obtener otra credencial y seguir operando por una vía alternativa. Ese sistema verificable y recuperable, no una contraseña blindada ni un dispositivo milagroso, es el único "escudo cuántico" digno de ese nombre.
