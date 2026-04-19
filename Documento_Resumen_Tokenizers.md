# Documento Resumen

**Desafío Empresarial — CochaTech 2026**
**Equipo Tokenizers**

---

## 1. Problema interpretado

El transporte de carga en Bolivia ya tiene un sistema de coordinación que funciona: WhatsApp.

Los transportistas mandan fotos de pesaje, audios reportando estado, ubicaciones, etc. El problema no es la comunicación, es que toda esa información valiosa se entierra entre más mensajes y chats.

El gestor necesita una foto de pesaje de hace dos meses y tiene que scrollear entre varios otros chats y mensajes para encontrarla, y si pierde el teléfono, pierde todo.

Cuando hay un reclamo por demora o daño en la carga, responder toma horas o días.

La información existe, pero está dispersa, desordenada y es difícilmente recuperable en el momento que más se necesita.

Otras soluciones intentan resolver esto sacando al usuario de WhatsApp y llevándolo a una plataforma nueva, pero el transportista no va a cambiar su forma de trabajar, y no debería tener que hacerlo.

---

## 2. Solución propuesta

Una plataforma que se conecta al WhatsApp del dueño de carga o gestor y organiza automáticamente todo lo que sus transportistas envían durante cada despacho. El transportista no descarga nada, no se registra, no cambia cómo trabaja: sigue mandando sus mensajes por WhatsApp como siempre. El cambio ocurre del otro lado.

Del lado del gestor, la plataforma separa los mensajes por despacho y clasifica automáticamente fotos: pesaje, carta de porte, daños, entregas; y transcribe notas de voz detectando su intención: demora, coordinación, confirmación.

Con eso, arma el estado de cada despacho en tiempo real y lo muestra en un dashboard accesible desde celular o computadora. Toda la información queda respaldada en la nube y lista para usarse en cualquier momento y lugar.

---

## 3. Usuario objetivo

La plataforma está diseñada para quien coordina transporte de carga de manera frecuente y con múltiples transportistas distintos.

Para Bolivia, esto incluye tres perfiles concretos:

**Despachantes de aduana** que mueven carga nacionalizada desde frontera hacia el interior del país. Operan en las principales aduanas del país (Desaguadero, Tambo Quemado, Pisiga, Puerto Suárez). Manejan decenas de operaciones por semana, cada una con un transportista distinto contratado por viaje. No tienen flota propia.

**Operadores logísticos medianos** que ofrecen servicio integral a sus clientes (importadores, exportadores, fabricantes). Responden ante el cliente final por toda la cadena, desde origen hasta entrega, y por eso necesitan visibilidad constante de cada operación en curso.

**Comerciantes mayoristas, distribuidores e importadores medianos.** No son empresas de transporte, pero mueven carga regularmente contratando transportistas independientes. Trabajan con los mismos 5 o 10 transportistas rotando, pero siempre por viaje, no por contrato fijo.

El producto no está pensado para empresas con flota propia dedicada (grandes cementeras, cerveceras, mineras o distribuidoras nacionales), que ya tienen sistemas internos de gestión.

El perfil común del usuario es: maneja entre 5 y 50 operaciones activas por semana, coordina desde celular y computadora indistintamente, trabaja fuera de horario de oficina con frecuencia, y pierde tiempo hoy buscando información en chats de WhatsApp cuando la necesita.

---

## 4. Cómo funciona en la práctica

Sigamos un caso real. Adrián administra un centro de acopio de chatarra en Oruro. Hoy lunes tiene que despachar un contenedor con 24 toneladas de cobre hasta Iquique para embarque internacional. Contrata a Juan, un transportista con el que trabaja por primera vez, referido por un amigo. Cerraron el trato por WhatsApp la noche anterior.

### Paso 1: Crear el despacho sin formularios

Adrián le reenvía al sistema el mismo WhatsApp donde acordó el viaje con Juan. La plataforma extrae automáticamente: origen (Oruro), destino (Iquique), transportista (Juan, con su número), carga (24 toneladas de cobre) y fecha estimada. Si algo no quedó claro en el mensaje, el sistema se lo pregunta a Adrián con una notificación para completar.

### Paso 2: Juan trabaja como siempre

Juan no descarga nada, no se registra, ni cambia nada. A las 7:00 manda por WhatsApp la foto de los trabajadores cargando el contenedor. A las 13:00 una nota de voz: "ya estoy yendo a la balanza". A las 13:40 una foto del pesaje y otra del precinto. A las 16:00 un audio: "hay fila en Pisiga, voy a tardar unas tres horas más". A las 21:00 la foto del sello de salida de aduana boliviana. Todo por WhatsApp, como siempre lo ha hecho.

### Paso 3: El sistema trabaja solo del lado de Adrián

Cada mensaje que Juan envía llega al WhatsApp de Adrián y simultáneamente al sistema. La plataforma identifica que es Juan, que está en el despacho Oruro-Iquique, y clasifica cada mensaje: la foto del contenedor cargado queda como "salida de origen", el ticket de pesaje como "documento de pesaje" con el peso extraído, el audio de Pisiga como "reporte de demora", la foto del sello aduanero como "documento de frontera". El estado del despacho cambia automáticamente de "cargando" a "en ruta" a "con demora" a "cruzando frontera".

### Paso 4: Adrián revisa cuando quiere, desde donde sea

Adrián está en el centro de acopio recibiendo chatarra toda la tarde y no tocó su WhatsApp en varias horas. Sale a cenar y en su casa abre la app en el celular y en cinco segundos ve el estado de sus despachos activos. Ve que Juan tuvo demora en Pisiga pero ya cruzó la frontera. Sin scrollear ningún chat, sin llamar a nadie.

### Paso 5: Auditoría interna del dueño

En junio, el dueño del centro de acopio pide a Adrián un reporte completo de todos los despachos del primer trimestre: pesajes, transportistas, tiempos de entrega. Adrián entra al sistema, filtra por tipo de carga y fecha, y exporta todo en unos minutos. Cada despacho tiene sus fotos de pesaje, precintos, sellos aduaneros y comunicaciones asociadas. Antes, armar ese reporte era un trabajo de varios días revisando chats de WhatsApp uno por uno.

---

## 5. Diferenciación

Lo usual en este mercado es construir una plataforma donde transportistas y dueños de carga deben registrarse, crear perfiles, y trasladar su operación diaria a un nuevo entorno digital. El supuesto es que, si la plataforma es lo suficientemente buena, la gente va a cambiar su forma de trabajar. La realidad es que la mayoría no lo hace, y las soluciones terminan siendo ignoradas o usadas a medias.

Si bien DeltaX construyó un fuerte marketplace que conecta transportistas con generadores de carga, nosotros resolvemos un problema distinto: gestionar la comunicación y la información con el transportista que el gestor ya consiguió por cualquier vía: sindicato, contacto, recomendación, marketplace o trato directo.

Así, la solución se construye alrededor del comportamiento real.

De eso se derivan tres diferencias concretas:

**Fricción cero para el transportista.** No descarga app, no se registra, ni aprende nada nuevo. Sigue usando WhatsApp exactamente como lo ha hecho siempre.

**Valor inmediato para el dueño de carga o gestor.** La plataforma es útil desde el primer despacho y con un solo transportista. No depende de tener una red grande de usuarios para funcionar, como sí ocurre con los marketplaces de carga.

**Captura y estructura información que con el tiempo se pierde.** Las fotos de pesaje, los audios de reportes y los sellos aduaneros ya existen en los chats de WhatsApp; el problema es que se entierran entre miles de mensajes. La solución no genera datos nuevos, rescata los que ya hay y los organiza por despacho, por tipo y por momento, con IA que entiende qué es cada mensaje.

El enfoque es distinto: otras soluciones quieren que el mercado se adapte a la tecnología. Nosotros adaptamos la tecnología al mercado.

---

## 6. Viabilidad

**Viabilidad cultural y de adopción.** Ya se usa WhatsApp como herramienta principal de coordinación laboral en este sector. La solución respeta los intereses distintos de cada parte: el transportista no tiene que cambiar su forma de trabajo, el gestor gana control operativo, y el dueño de carga gana visibilidad sin tener que perseguir a nadie.

**Viabilidad técnica.** Todas las piezas necesarias ya existen y son accesibles: la API de WhatsApp Business permite la ingesta legal de mensajes, y modelos de IA abiertos que clasifican imágenes y transcriben audio en español sin costo por inferencia (Gemma 3 y Whisper, ejecutados localmente) se combinan con servicios en la nube de tier gratuito (Supabase y Cloudflare R2) para arrancar sin inversión inicial. No se necesita construir nada desde cero ni depender de tecnología experimental.

**Viabilidad operativa.** El mercado existe y está identificado: despachantes de aduana, operadores logísticos medianos, comerciantes mayoristas e importadores son perfiles concretos y accesibles. No requieren educación de mercado — ya saben que tienen el problema, solo no saben que hay solución. El piloto puede arrancar con dos o tres clientes reales para validar antes de escalar.

**Viabilidad económica.** El valor que entrega esta solución es directo: reemplaza búsquedas manuales en chats de WhatsApp por consultas organizadas de segundos, y convierte conversaciones dispersas en información lista para usarse en cualquier momento. El modelo es B2B con suscripción por usuario y no depende de comisiones sobre transacciones.

**Viabilidad frente al contexto boliviano.** A diferencia de soluciones diseñadas para mercados con alta formalización y conectividad estable, esta propuesta se apoya en lo que ya funciona localmente: WhatsApp (uso masivo), trabajo por contactos (que seguimos respetando), y conectividad intermitente del transportista (que no nos afecta porque él usa WhatsApp, que ya tolera eso).

---

## Bonus: Si tuviéramos una semana más

**Alertas proactivas.** El sistema detectaría cuando algo requiere atención: un viaje que lleva horas sin actualizaciones, un transportista que reportó una demora inusual, o una foto de pesaje cuyo peso no coincide con lo esperado. Le avisa al gestor antes de que se entere por el cliente final.

**Validación con usuarios reales.** Una semana nos permitiría sentarnos con dos o tres despachantes o gestores reales y validar el prototipo con ellos. Ver qué usan, qué no usan, qué les resulta confuso, y qué les falta. Obteniendo feedback que vale más que cualquier funcionalidad adicional que pudiéramos planear por nosotros mismos.
