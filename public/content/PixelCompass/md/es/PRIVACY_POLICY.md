# Política de Privacidad de Pixel Compass

**Última actualización:** 25 de diciembre de 2026

¡Te damos la bienvenida a Pixel Compass! Esta Política de Privacidad explica cómo **fertwbr** ("nosotros", "nos" o "nuestro") trata la información cuando utilizas la aplicación Pixel Compass en dispositivos móviles Android (teléfonos, tabletas y dispositivos plegables) y smartwatches **Wear OS** (en conjunto, el "Servicio").

Nuestro compromiso es con tu privacidad. Pixel Compass es **100 % libre de anuncios** y está diseñado como una herramienta utilitaria técnica: procesamos los datos de sensores y de contexto personal de forma local en tu dispositivo siempre que sea posible y minimizamos la transferencia externa de datos.

Esta Política de Privacidad refleja el cumplimiento de las leyes brasileñas de privacidad y protección digital, incluidas la **Lei Geral de Proteção de Dados (LGPD)** y la **Lei nº 15.211/2025 ("ECA Digital")**, que establece protecciones adicionales para menores de edad en entornos digitales.

## 1. Información que Procesamos

Para ofrecer navegación precisa, pronósticos meteorológicos, alertas inteligentes y widgets en la pantalla de inicio, el Servicio procesa las siguientes categorías de información:

### a) Datos de Ubicación (Precisa)

**Finalidad:** Las funciones principales dependen de las coordenadas precisas de tu dispositivo (latitud y longitud) para:

- Mostrar tus coordenadas geográficas y el nombre de ubicación obtenido mediante geocodificación inversa.
- Calcular localmente en tu dispositivo el **Norte Verdadero** (declinación magnética), las posiciones del **Sol y la Luna**, el rumbo de la **Qibla** y los rumbos de **Puntos de Ruta GPS**.
- Obtener condiciones climáticas locales, pronósticos y datos topográficos de elevación.
- Anclar calibraciones manuales de altitud a nivel local para el motor de **Autorreparación de Altitud**.
- Impulsar **Widgets de la Pantalla de Inicio**, **Mosaicos y Complicaciones de Wear OS** y **Alertas Inteligentes de Clima** en segundo plano (cuando estén habilitadas).

**Procesamiento y Uso Compartido:**

- **Procesamiento Local:** La declinación magnética (`GeomagneticField`), las trayectorias celestes, la Qibla, los Puntos de Ruta GPS y los puntos de anclaje de Autorreparación de Altitud se calculan por completo en tu dispositivo.
- **API Externas de Clima y Elevación:** Tus coordenadas se transmiten de forma segura a través de nuestro proxy en **Firebase Cloud Functions** hacia **Google Weather API** y **Google Maps Elevation API** —o hacia **OpenWeatherMap** como respaldo automático en regiones no cubiertas por Google Weather—, estrictamente para devolver datos ambientales a tu dispositivo.

**Activador de Recopilación:**

Se accede a la ubicación mientras la aplicación está abierta en primer plano, o de forma periódica mediante procesos en segundo plano únicamente cuando tienes widgets activos, mosaicos o complicaciones de Wear OS o Alertas Inteligentes de Clima habilitados. Las llamadas a la API de Elevación se restringen estrictamente al uso en primer plano. **Nunca rastreamos, registramos ni almacenamos tu historial de ubicación en servidores externos.**

### b) Datos de Sensores (Solo Locales)

**Tipos:** Magnetómetro (Brújula), Acelerómetro, Acelerómetro Lineal, Sensor de Gravedad, Vector de Rotación y Barómetro (Presión Atmosférica).

**Finalidad:** Necesarios para calcular Acimut, Cabeceo, Balanceo, fusión de sensores para Velocidad, inclinación de Nivel, detección de interferencias magnéticas y altitud barométrica.

**Procesamiento:** Se procesan **100 % de forma local en la memoria del dispositivo**. Los flujos sin procesar de los sensores nunca se graban, se almacenan en servidores externos ni se nos transmiten.

### c) Insights Inteligentes e Integraciones del Sistema (Solo Locales)

**Finalidad:** Para alimentar el widget **At a Glance** y los insights contextuales, la aplicación puede solicitar acceso opcional a funciones del sistema:

- **Calendario:** Muestra tu próximo evento en las próximas 24 horas.
- **Escucha de Notificaciones:** Lee cuentas regresivas activas de temporizadores en ejecución y alarmas próximas en aplicaciones de reloj compatibles.
- **Bluetooth:** Detecta periféricos conectados (auriculares, altavoces) y muestra sus niveles de batería.
- **Estado de la Batería:** Muestra estimaciones de tiempo de carga, advertencias de batería baja y el estado del Ahorro de Batería.
- **Cámara (Linterna):** Detecta si la linterna está activa (para el widget At a Glance) y emite pulsos con el LED de la cámara durante el modo opcional de nivel **Flip-to-Align**.

**Procesamiento:** Todos los datos de Insights Inteligentes se procesan **de forma estrictamente local en tu dispositivo** y se descartan de la memoria de inmediato tras mostrarse. Nunca almacenamos, registramos ni transmitimos tus eventos de calendario, notificaciones ni nombres de dispositivos Bluetooth a servidores externos. El permiso de Cámara se utiliza exclusivamente para controlar o comprobar la linterna LED; **nunca se capturan fotos ni videos**.

### d) Infraestructura de Backend, Autenticación Anónima e Integridad de la Aplicación

**Finalidad:** El acceso a internet se emplea para intermediar solicitudes de API de forma segura, verificar compras, obtener vistas previas dinámicas de fondos de pantalla para widgets y metadatos de políticas legales, y proteger el Servicio frente a manipulaciones no autorizadas.

**Tecnologías Utilizadas:**

- **Firebase Cloud Functions:** Intermedia las solicitudes de clima, elevación, verificación de compras y comentarios voluntarios para proteger las claves de API de terceros.
- **Firebase Anonymous Authentication:** Genera automáticamente un ID de Usuario (UID) aleatorio y anónimo por instalación sin requerir cuenta, nombre ni dirección de correo electrónico. Este UID anónimo se utiliza estrictamente para autenticar solicitudes en Cloud Functions y aplicar límites de frecuencia.
- **Google Play Integrity API y Firebase App Check:** Comprueba que la aplicación sea una instalación oficial y sin modificar que se ejecuta en un entorno de confianza.
- **Comprobación del Reloj del Sistema:** Cuando ocurre un error de seguridad o de certificado TLS, la aplicación puede comprobar la configuración local del sistema Android `AUTO_TIME` únicamente para mostrar un mensaje útil de solución de problemas si la fecha o la hora del dispositivo están desincronizadas.

### e) Compras en la Aplicación, Derechos de Acceso y Sincronización con Wear OS

**Finalidad:** Administra el acceso a **Pixel Compass+** (Suscripción Mensual, Compra Vitalicia o Licencia Legada) en tu teléfono y en tu reloj Wear OS vinculado.

- **Facturación de Google Play:** Todos los detalles de pago y mensajes transaccionales dentro de la aplicación son procesados exclusivamente por Google Play. Nunca vemos ni almacenamos la información de tu tarjeta de crédito ni datos bancarios.
- **Verificación de Compra en el Servidor (Cloud Firestore):** Para prevenir fraudes, los tokens de compra se verifican frente a la Google Play Developer API mediante Firebase Cloud Functions. Los registros mínimos y no personales de derechos de acceso (`isPlus`, marcas de tiempo de vencimiento o validez) se almacenan en **Cloud Firestore** vinculados únicamente a tu UID anónimo de Firebase.
- **Token Sin Conexión y Sincronización con Wear OS:** Tras la verificación, el backend emite un JSON Web Token (JWT) firmado criptográficamente (RS256) almacenado en caché local en Jetpack DataStore. Este token habilita el acceso a Plus sin conexión y se sincroniza con tu reloj Wear OS vinculado a través de **Google Play Services Wearable Data Layer** (y se envía opcionalmente con las solicitudes de clima o elevación de Wear OS para que el reloj reciba el enrutamiento de API del nivel Plus).

### f) Comentarios Opcionales, Registros de Diagnóstico y Archivos Adjuntos

Pixel Compass ofrece un sistema **voluntario** de comentarios dentro de la aplicación y en nuestro sitio web para informes de errores, consultas de reembolso y sugerencias de funciones.

Al enviar comentarios, puedes optar por incluir:

- Tu dirección de correo electrónico de contacto (utilizada para enviar una confirmación automática y responder a tu ticket)
- Descripción por escrito y categoría del comentario
- Capturas de pantalla o archivos adjuntos opcionales (hasta 7 MB en total)
- Registro operativo opcional de depuración (`app_debug_log.txt`, almacenado localmente y limitado de forma estricta a 512 KB)
- Diagnósticos técnicos opcionales no sensibles (modelo del dispositivo, versión de Android, versión de la aplicación y configuración regional)

Ejemplo de información de diagnóstico:

> Device: Google Pixel  
> Android Version: 16 (API 36)  
> App Version: 2.0.0  
> Locale: en_US

Los envíos de comentarios se enrutan a través de Firebase Cloud Functions y se despachan mediante **Resend** exclusivamente para entregar tu informe a nuestra bandeja de soporte y enviarte un correo electrónico automático de confirmación. Puedes revisar o quitar cualquier archivo adjunto o dato de diagnóstico antes de enviar.

## 2. Permisos

Algunos permisos son necesarios para el funcionamiento principal, mientras que otros son totalmente opcionales:

- **Ubicación Precisa:** Necesaria para Norte Verdadero, rumbos celestes, de la Qibla o de Puntos de Ruta, Clima y Elevación.
- **Ubicación en Segundo Plano (Opcional):** Se utiliza solo si habilitas las actualizaciones en segundo plano para los Widgets de la Pantalla de Inicio o las Alertas Inteligentes de Clima.
- **Internet:** Necesaria para Clima, Elevación, Verificación de Compra, Integridad de la Aplicación y Comentarios.
- **Servicio en Primer Plano:** Mantiene confiables los sensores activos de brújula y nivel y las actualizaciones en segundo plano mientras están en ejecución.
- **Notificaciones (Opcional):** Muestra el estado del servicio en primer plano y las Alertas Inteligentes de Clima.
- **Calendario (Opcional):** Muestra los próximos eventos en el widget At a Glance.
- **Acceso a Notificaciones (Opcional):** Muestra cuentas regresivas en vivo de temporizadores y alarmas en el widget At a Glance.
- **Conexión Bluetooth (Opcional):** Muestra el estado de batería de periféricos conectados en el widget At a Glance.
- **Cámara (Opcional):** Se utiliza exclusivamente para leer o alternar la linterna LED (nunca captura imágenes ni video).

## 3. Proveedores de Servicios de Terceros y Divulgación

Nosotros **no** vendemos, alquilamos ni comercializamos tu información personal, y **no** incluimos SDK publicitarios ni redes publicitarias de terceros.

Los datos técnicos específicos se comparten únicamente con los siguientes proveedores de infraestructura para operar el Servicio:

- **Google Cloud y Firebase (Functions, Anonymous Auth, Firestore, App Check):** Intermediación segura de backend, autenticación anónima de sesión, almacenamiento anónimo de derechos de acceso y verificación contra abusos.
- **Google Weather API y Google Maps Elevation API:** Reciben coordenadas únicamente para devolver datos de clima y elevación.
- **OpenWeatherMap:** Recibe coordenadas únicamente como respaldo automático en regiones no compatibles con Google Weather.
- **Google Play Services (Billing, Play Integrity, Wearable Data Layer):** Procesa pagos, verifica la integridad de la aplicación y sincroniza tokens de derechos de acceso entre el teléfono y Wear OS.
- **Resend:** Entrega correos electrónicos voluntarios de soporte o comentarios y respuestas automáticas de tickets.
- **Requisitos Legales:** Podemos divulgar información si es necesario para cumplir con la ley aplicable o solicitudes gubernamentales válidas.

## 4. Seguridad de los Datos, Conservación y Eliminación

**Seguridad:**

Todas las comunicaciones de red utilizan **cifrado HTTPS/TLS**, protegido por Firebase App Check y Play Integrity. Los datos de sensores y los Insights Inteligentes locales se procesan en memoria y se descartan de inmediato.

**Almacenamiento Local y Conservación:**

- **Cachés de Clima e Imágenes:** Las respuestas climáticas se almacenan temporalmente en caché en archivos locales dedicados (`weather_cache`), y las imágenes remotas de vista previa se limitan a una caché local en disco de 8 MB para minimizar el uso de almacenamiento y de red.
- **Preferencias y Tokens:** Los ajustes (temas, unidades, diseños, Norte Verdadero) y tu JWT sin conexión de Plus se almacenan localmente mediante Jetpack DataStore.
- **Copia de Seguridad Local de la Configuración de Plus (Ventana de 30 Días):** Cuando caduca una suscripción de Plus, Pixel Compass puede guardar una copia de seguridad local de tus preferencias de Plus en tu dispositivo. Al reactivar Plus, esta copia de seguridad permanece disponible para su restauración durante **30 días** antes de caducar automáticamente. Nunca se sube a nuestros servidores y se elimina de forma permanente si desinstalas la aplicación o borras el almacenamiento.

**Eliminación:**

- **Datos en el Dispositivo:** Desinstalar Pixel Compass o borrar el almacenamiento de la aplicación en los Ajustes de Android elimina de inmediato todas las preferencias locales, cachés, registros y copias de seguridad, y restablece el UID anónimo de Firebase del dispositivo.
- **Datos en el Servidor:** Dado que Pixel Compass no utiliza cuentas personales de usuario, las marcas de derechos de acceso en el servidor dentro de Cloud Firestore están vinculadas exclusivamente a UID anónimos aleatorios y no pueden asociarse con tu identidad personal. Si enviaste correos electrónicos voluntarios de soporte o comentarios y deseas que se elimine esa correspondencia, contáctanos en **support@fertwbr.com**.
- **Restauración de Compras:** Borrar los datos de la aplicación elimina tu token sin conexión local de Plus. Para restaurar el acceso tras reinstalar, toca **Restaurar Compras** en Ajustes (y sincroniza con tu teléfono en el caso de Wear OS).

## 5. Aviso de Navegación y Seguridad

Pixel Compass se basa en sensores de consumo habituales en dispositivos móviles y portátiles.

- **No Apto para Navegación Crítica:** No confíes en esta aplicación para navegación aérea, marítima o terrestre crítica para la seguridad.
- **Interferencias Magnéticas:** Mantén siempre el dispositivo alejado de imanes, estructuras metálicas y fundas o correas magnéticas al tomar lecturas con la brújula.

## 6. Privacidad de Menores

El Servicio no está dirigido a niños menores de **13** años. Cuando es accesible para usuarios adolescentes de entre **13 y 17** años, Pixel Compass sigue estrictamente los principios de **minimización de datos y privacidad desde el diseño** en cumplimiento de la **LGPD** y el **ECA Digital (Lei nº 15.211/2025)**:

- Contiene **cero anuncios** y no utiliza identificadores publicitarios.
- No realiza elaboración de perfiles conductuales ni seguimiento entre aplicaciones.
- No recopila datos personales innecesarios más allá de lo que es técnicamente necesario para la funcionalidad principal de sensores y clima.

Si eres padre, madre o tutor legal y crees que un menor ha enviado información personal de forma voluntaria a través de nuestros canales de soporte, contáctanos en **support@fertwbr.com** para que podamos eliminarla de inmediato.

## 7. Ausencia de Seguimiento Conductual, Publicidad o Elaboración de Perfiles

Pixel Compass es una **herramienta utilitaria técnica basada en sensores** y no incluye:

- Elaboración de perfiles mediante análisis conductual
- Publicidad dirigida ni redes publicitarias
- Seguimiento entre aplicaciones o entre servicios
- Sistemas de manipulación de la participación

## 8. Cambios en Esta Política de Privacidad

Podemos actualizar esta Política de Privacidad de forma periódica. Te notificaremos sobre cambios importantes actualizando la fecha de "Última actualización" en la parte superior de este documento y mostrando un aviso de actualización de política dentro de la aplicación.

## 9. Contáctanos

Si tienes preguntas o solicitudes de privacidad relacionadas con Pixel Compass, contáctanos a través de:

- **Correo electrónico:** [support@fertwbr.com](mailto:support@fertwbr.com)
- **Comentarios en la Aplicación:** **Ajustes > Acerca de y Ayuda > Enviar Comentarios**
- **Sitio web:** [https://apps.fertwbr.com](https://apps.fertwbr.com)