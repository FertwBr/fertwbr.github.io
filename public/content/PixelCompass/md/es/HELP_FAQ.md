# Pixel Compass — Ayuda y Preguntas Frecuentes

¡Te damos la bienvenida a la guía oficial de Ayuda y Preguntas Frecuentes de **Pixel Compass**! Tanto si utilizas Pixel Compass en un teléfono Android, tableta, dispositivo plegable o smartwatch **Wear OS**, esta guía abarca cada función, herramienta de sensores, opción de personalización y paso de solución de problemas para que obtengas la experiencia más precisa y confiable.

## Primeros Pasos {: data-toc-key="getting_started" }

### 1. ¿Qué permisos necesita Pixel Compass y por qué?

Pixel Compass utiliza la **Ubicación Precisa** para sus funciones ambientales y geográficas principales:

- **Norte Verdadero y Declinación Magnética:** Calcula la declinación magnética local mediante `GeomagneticField` de Android para que tu brújula apunte al Norte Verdadero geográfico en lugar del Norte Magnético.
- **Rumbos Celestes, de la Qibla y de Puntos de Ruta:** Calcula en tiempo real y de forma local en tu dispositivo las direcciones del Sol, la Luna, la Qibla y los puntos de ruta GPS.
- **Clima, Nombre del Lugar y Altitud:** Obtiene condiciones climáticas hiperlocales, pronósticos, nombres de lugares mediante geocodificación inversa y líneas base topográficas de altitud.
- **Widgets en Segundo Plano y Alertas Inteligentes (Ubicación en Segundo Plano Opcional):** Permite que los Widgets de la Pantalla de Inicio, los Mosaicos y Complicaciones de Wear OS y las Alertas Inteligentes de Clima se mantengan actualizados cuando la aplicación está cerrada.

Para los **Insights del Sistema At a Glance** y utilidades opcionales, la aplicación puede solicitar:

- **Notificaciones (Opcional):** Muestra el estado de los sensores en primer plano y las Alertas Inteligentes de Clima.
- **Acceso a Notificaciones (Opcional):** Lee cuentas regresivas en vivo de **Temporizadores** en ejecución y **Alarmas** próximas (en un plazo de 1 hora) en las aplicaciones nativas de reloj de Google, Samsung, OnePlus, Oppo, Huawei, Vivo y otros fabricantes.
- **Calendario (Opcional):** Muestra tu próximo evento de calendario en las próximas 24 horas en el widget At a Glance.
- **Conexión Bluetooth (Opcional):** Detecta auriculares, audífonos y altavoces conectados para mostrar nombres de dispositivos y niveles de batería.
- **Cámara / Linterna (Opcional):** Detecta si dejaste encendida la linterna (en el widget At a Glance) y activa pulsos opcionales del LED en el modo de nivelación **Flip-to-Align**. Pixel Compass **nunca** captura fotos ni videos.

> **Privacidad Primero:** Los flujos de sensores, los eventos de calendario, los temporizadores, las alarmas y los estados de Bluetooth se procesan **100 % de forma local en tu dispositivo** y nunca se suben ni se rastrean. Pixel Compass es **100 % libre de anuncios** en todos los planes.

### 2. Cómo Entender la Pantalla Principal de la Brújula

- **Rosa de los Vientos de 16 Puntos:** Muestra direcciones detalladas (como `NNE`, `SSW`, `WSW`) junto con tu rumbo en vivo en **Grados (360°)** o **Milésimas OTAN (6400)**, con **compensación automática de inclinación** al sostener el teléfono en vertical (inclinación superior a 45°).
- **Arcos Circulares de Datos:** Cuatro arcos personalizables en las esquinas alrededor del dial que pueden mostrar **Altitud**, **Inclinación**, **Latitud**, **Longitud**, **Velocidad** (mediante fusión de sensores Acelerómetro + GPS), **Presión Atmosférica**, **Hora** o permanecer **Vacíos**.
- **Brújula Interactiva y Pulsación Larga:** Toca la brújula para abrir el **Panel de Detalles de la Brújula** (precisión del sensor, alternancia de Norte Verdadero, calibración) o **mantén pulsada la brújula** para alternar el Norte Verdadero al instante.
- **Indicador Inteligente de Estado y Panel de Estado:** Toca el indicador de estado en la barra superior (por ejemplo, *Calibración Necesaria*, *Norte Verdadero*, *Bajo Consumo*, *Estado de Altitud*) para desplegar un **Panel de Estado** interactivo con explicaciones y controles de un toque.
- **Tarjetas Dinámicas de Información y Paginador Contextual:** Una cuadrícula personalizable debajo de la brújula que muestra ubicación en vivo, métricas climáticas, presión, hora e insights inteligentes con rotación automática. Toca cualquier tarjeta para abrir su panel de detalles interactivo.
- **Barra de Acción Flotante Personalizada (FAB):** Arrastra y suelta tus acciones rápidas favoritas —Norte Verdadero, Calibración, Cambio de Tema, Mantener Pantalla Encendida, Háptica Mecánica, Modo de Bajo Consumo— desde **Ajustes > Personalización**, u oculta la FAB por completo para una vista sin distracciones.
- **Modo de Edición Interactivo:** Entra al Modo de Edición desde la barra superior para arrastrar y soltar Tarjetas Dinámicas, tocar elementos individuales (Brújula, Arcos, Tarjetas, Iconos de Estado) para personalizarlos en tiempo real y usar **Deshacer / Rehacer / Restablecer** antes de guardar.
- **Dispositivos Plegables, Tabletas y Pantallas Personalizadas de la App:** Es compatible con **Carril de Navegación**, **Modo de Mesa** y **Modo Libro** en dispositivos plegables, además del interruptor **Reflejar Diseños** en **Ajustes > Experiencia de Usuario**. También puedes ocultar o volver a habilitar las pestañas **Clima** o **Nivel** en cualquier momento desde **Ajustes > Experiencia de Usuario > Pantallas de la App**.

## Rastreadores de la Brújula, Navegación Celeste y por Puntos de Ruta {: data-toc-key="compass_trackers" }

Pixel Compass proyecta indicadores direccionales en vivo directamente sobre el perímetro de la brújula. Configúralos desde la pestaña **Rastreadores** en el Editor de la Brújula o en **Ajustes > Brújula > Rastreadores e Indicadores** (tanto en el teléfono como en Wear OS).

- **Rastreadores del Sol y la Luna (Gratis):** Proyecta el acimut y la elevación solar y lunar en tiempo real alrededor del dial, con iconos vectoriales dinámicos que reflejan la **Fase Lunar** actual y el estado crepuscular.
- **Dirección de la Qibla (Gratis):** Calcula el rumbo exacto en Círculo Máximo hacia La Meca. Está **habilitada de forma automática por defecto** para usuarios en regiones elegibles (según SIM o configuración regional), y **cualquier persona en cualquier lugar del mundo puede activarla o desactivarla en cualquier momento** directamente desde la pestaña Rastreadores o los Ajustes de la Brújula, sin necesidad de ningún modo especial.
- **Indicador de Dirección del Viento (Plus):** Agrega una veleta en vivo directamente sobre tu rosa de los vientos para mostrar la dirección desde donde sopla el viento.
- **Navegación por Puntos de Ruta GPS (Plus):** Introduce cualquier **Latitud y Longitud** de destino para proyectar en el dial un rumbo en vivo en Círculo Máximo hacia tu destino.
    - **En el Teléfono:** Utiliza un campo segmentado de entrada GPS compatible con **DD** (Grados Decimales), **DDM** (Grados y Minutos Decimales) y **DMS** (Grados, Minutos y Segundos), además de un botón de **Portapapeles Inteligente** que analiza de forma automática las coordenadas pegadas.
    - **En Wear OS:** Utiliza **RemoteInput** nativo (teclado o dictado por voz) con validación instantánea de formato.
    - *Nota:* El seguimiento de puntos de ruta proporciona un rumbo geográfico en línea recta y no calcula rutas por carretera ni obstáculos del terreno.
- **Agrupación Periférica Inteligente:** Cuando varios iconos de rastreadores se superponen entre sí o con las letras cardinales (`N`, `E`, `S`, `W`), Pixel Compass los agrupa y desplaza automáticamente a lo largo de trazos limpios de repulsión para que cada icono siga siendo legible.
- **Prioridad de Diseño de la Brújula:** Elige entre **Equilibrado**, **Enfatizar Datos (Arcos)** o **Enfatizar Brújula** para escalar de forma dinámica la rosa de los vientos, los arcos y los iconos periféricos tanto en el teléfono como en Wear OS.

## Pantalla Dedicada de Clima y Editor de Diseño {: data-toc-key="weather" }

La versión 2.0.0 incorpora una pestaña dedicada y personalizable de **Clima** tanto en el **Teléfono** como en **Wear OS**, impulsada por un motor ambiental de varios niveles.

### 1. Bloques Modulares de Clima (15 Tipos)

- **Incluidos en la Versión Gratuita:** **Condiciones Actuales** (con Sensación Térmica y barra de Rango de Temperatura), **Viento** (velocidad, ráfagas, dirección, escala Beaufort, minibrujula interactiva), **Precipitación**, **Índice UV** (con orientación sobre el tiempo seguro de exposición solar), **Intensidad Solar**, **Humedad** (con análisis de confort térmico), **Nubosidad**, **Visibilidad**, **Punto de Rocío**, **Hora**, **Presión Atmosférica** y **Ubicación** (coordenadas, altitud, hemisferio, estación).
- **Desbloqueados con Pixel Compass+:**
    - Bloques de **Pronóstico por Horas** (próximas 24 horas) y **Pronóstico Diario** (perspectiva de 7 a 10 días).
    - **Bloque del Sol y la Luna** con un **Gráfico de Trayectoria del Sol y la Luna** interactivo y adaptado al hemisferio (adapta automáticamente las trayectorias de izquierda a derecha o de derecha a izquierda para los hemisferios Norte y Sur, con cúpula nocturna de fase lunar y cuenta regresiva en vivo).
    - **Gráficos Interactivos de Pronóstico** dentro de los bloques de clima y los paneles de detalles: toca y arrastra con pulsaciones hápticas sobre cualquier gráfico para consultar los valores exactos de cada hora.
    - **Fondos Animados Inmersivos y Ampliados:** Cielos dinámicos con colinas volumétricas, flora estacional, nubes, física de inclinación de la lluvia, acumulación de nieve, niebla, rayos, noches estrelladas, auroras y Easter Eggs estacionales (como un muñeco de nieve derritiéndose, barcos con faroles nocturnos, aviones y lluvias de meteoros).
    - **Transparencia de Cristal Esmerilado y Diseños Horizontales Actuales:** Desenfoque de cristal esmerilado en tiempo real detrás de las tarjetas y disposiciones tipográficas horizontales ampliadas.

### 2. Cómo Personalizar tu Diseño de Clima

- **En el Teléfono (Editor de Cuadrícula Tipo Mampostería 2D):** Mantén pulsado cualquier bloque de clima para entrar al Modo de Edición. Arrastra y suelta bloques para reordenarlos, tira del controlador inferior derecho para cambiar su tamaño en **5 formatos** (**Pequeño**, **Ancho**, **Alto**, **Grande**, **Extra Grande**), agrega o quita bloques, cambia los **Estilos de Iconos de Clima** (**Legacy**, **Vibrante**, **Inmersivo**) y alterna la transparencia de las tarjetas (**Sólido**, **Cristal Esmerilado**, **Automático**). Los diseños gratuito y Plus se guardan en perfiles independientes, y los dispositivos plegables pueden reflejar diseños compactos o ampliados o personalizarlos por separado.
- **En Wear OS (Editor en el Reloj):** Mantén pulsado un bloque o toca el **Edit EdgeButton** en la parte inferior de la pantalla de Clima para arrastrar y soltar el orden de los bloques, agregar o quitar métricas, deshacer o rehacer, o restablecer el diseño del reloj directamente desde tu muñeca.

## Uso de la Herramienta de Nivel {: data-toc-key="level" }

La Herramienta de Nivel se conecta directamente al **Sensor de Gravedad** dedicado de tu dispositivo con filtrado de paso bajo y **shaders líquidos nativos AGSL** (Android 13+) para una alineación de superficies a 60 fps sin vibraciones parásitas.

### 1. Modo Plano vs. Modo Lineal

- **Modo Plano (Diana):** Coloca el dispositivo boca arriba sobre una superficie para nivelar en dos ejes (Cabeceo y Balanceo). La burbuja fluida se estira de forma dinámica y se acomoda en una retícula central cambiante, rodeada de métricas curvas en arco.
- **Modo Lineal (Vertical/Horizontal):** Sostén el teléfono en vertical o en horizontal contra una pared, estante o marco de fotos para nivelar a lo largo de un solo borde. Si el dispositivo se inclina alejándose de la pared a lo largo del eje Z, la burbuja se atenúa y se encoge para avisarte de la imprecisión de profundidad.

### 2. Controles Pro de Nivel y Flip-to-Align

- **Flip-to-Align (Nivelación Sensorial Sin Vista — Teléfono):** Coloca el teléfono boca abajo o mide fuera de tu campo de visión. Pixel Compass te guía hacia `0,0°` mediante **pitidos de audio con paneo estéreo** (se aceleran a medida que te acercas al nivel y reproducen un acorde al alinearse), **háptica de precisión** y **pulsos opcionales de la linterna LED**. Desliza para mostrar el **Control Deslizante de Volumen** flotante y ajustar o silenciar el audio al instante. *(Evita activar la asistencia con linterna si eres sensible a las luces intermitentes.)*
- **Cero Personalizado (Tara):** Toca **Calibrar** sobre una superficie de referencia ligeramente inclinada para establecer ese ángulo como tu nueva línea base relativa de `0,0°`.
- **Mantener Medición:** Congela el ángulo actual en pantalla y bloquea temporalmente la orientación de la pantalla para que puedas leer las mediciones en espacios reducidos.
- **Pantalla Completa Inmersiva y Mantener Pantalla Encendida:** Oculta las barras de navegación para lograr un lienzo sin distracciones que respeta los recortes de cámara, y mantiene la pantalla encendida durante proyectos prolongados.
- **Tutoriales 3D bajo Demanda:** Mantén pulsado cualquier botón de control principal de Nivel (Mantener, Háptica, Mantener Pantalla Encendida, Voltear, Calibrar) para ver un panel interactivo de tutorial en 3D.
- **Nivel en Wear OS:** Alterna automáticamente con fundido cruzado entre los modos **Burbuja Plana** y **Onda Líquida Lineal** en el reloj. **Toca una vez** para mantener o congelar el ángulo, **toca dos veces** para fijar un cero personalizado, o toca la pantalla para abrir la superposición de acciones rápidas.

## Pixel Compass en Wear OS {: data-toc-key="wearos" }

La aplicación de Wear OS funciona como una **experiencia independiente en el reloj** utilizando los sensores nativos de tu smartwatch, mientras sincroniza sin interrupciones tu licencia de Pixel Compass+ desde tu teléfono vinculado.

- **Experiencia Nativa Completa de Clima y Brújula:** Desliza entre las pantallas **Brújula**, **Nivel**, **Clima** e **Información** —o bien oculta las pantallas que no uses desde **Ajustes > Experiencia de Usuario > Pantallas de la App**.
- **Widgets Glance de Wear OS 7+, Mosaicos y Complicaciones en Vivo:**
    - En **Wear OS 7+**, los modernos **Widgets Glance** para Brújula y Altitud reemplazan automáticamente a los Mosaicos heredados.
    - En versiones anteriores de Wear OS, agrega los Mosaicos **Brújula** y **Altitud** al carrusel del reloj para obtener lecturas instantáneas.
    - Agrega las Complicaciones **Brújula en Vivo** y **Altitud en Vivo** a la esfera del reloj, con la opción **Ocultar Unidades** para esferas minimalistas y pausa automática de consumo cero cuando la pantalla se apaga o entra en Modo Ambiente.
- **Temas, Estilos y Controles en la Muñeca:** Elige entre **más de 9 Temas de Color** (incluidos **Negro Puro AMOLED** y **Visión Nocturna / Luz Roja** gratuita), formas de brújula (**Predeterminada**, **Moderna**, **Solar**, **Cookie**), **Indicador Rojo de Norte**, **Inversión de Brújula (180°)** para quienes llevan el reloj en la muñeca derecha, **4 Arcos en las Esquinas** personalizables y **Modo de Visualización de Hora**.
- **Ciclo de Vida Inteligente de Batería y Sensores:** Los sensores se detienen automáticamente al deslizar fuera de la brújula o del nivel, y los **Ajustes de Energía** permiten forzar el Bajo Consumo de forma continua, anular el Ahorro de Batería del sistema o **Forzar AMOLED Negro Puro** en el reloj.
- **Pixel Compass+ en tu Muñeca:** Las licencias activas Plus, Vitalicia o Legada se sincronizan automáticamente desde tu teléfono a través de Google Play Services (Wearable Data Layer) mediante un JWT criptográfico verificable sin conexión, lo que desbloquea gráficos de pronóstico en el reloj, bloques ampliados de clima, Alertas Inteligentes de Clima, rastreadores de Viento y Punto de Ruta en el dial y una Tarjeta de Licencia 3D giratoria en **Ajustes > Experiencia de Usuario**.

## Pixel Compass+ y Widgets {: data-toc-key="plus" }

### 1. ¿Qué es Pixel Compass+ y por qué la aplicación es 100 % libre de anuncios?

**Pixel Compass es 100 % libre de anuncios en todas sus ediciones, incluida la versión gratuita.** Actualizar a **Pixel Compass+** desbloquea personalización avanzada, pronósticos meteorológicos completos, widgets en la pantalla de inicio y herramientas premium para Wear OS, a la vez que cubre directamente los costos continuos de las API de terceros de Clima y Altitud para que la aplicación principal siga siendo gratuita y libre de anuncios.

### 2. Planes y Licencias (Plus, Vitalicia y Legada)

- **Suscripción Plus:** Suscripción mensual flexible administrada a través de Google Play. Cancela en cualquier momento desde los ajustes de tu Cuenta de Google en Google Play.
- **Compra Vitalicia:** Compra única que desbloquea el conjunto de funciones de Pixel Compass+ sin pagos recurrentes.
- **Licencia Legada:** Los primeros colaboradores que adquirieron la actualización de pago único **antes de la versión 1.7.2** conservan automáticamente el acceso vitalicio al conjunto de funciones de Pixel Compass+.
- *Nota:* Actualmente, las suscripciones Plus y las licencias Vitalicia y Legada incluyen el mismo conjunto principal de funciones de Plus (en el futuro podrán incorporarse complementos separados o niveles de forma independiente).

### 3. Copia de Seguridad Local de Ajustes (Ventana de Restauración de 30 Días)

Si tu suscripción a Pixel Compass+ caduca, la aplicación guarda de forma automática una **copia de seguridad local** de tus personalizaciones de Plus (cuadrículas de clima personalizadas, transparencia de tarjetas, estilos y preferencias) directamente en tu dispositivo.

- La copia de seguridad se almacena **de forma estrictamente local en tu dispositivo** (nunca se sube a servidores en la nube).
- Si reactivas Plus mientras la aplicación sigue instalada, dispones de **30 días** para restaurar o descartar los ajustes guardados desde el banner de Ajustes o en **Ajustes > Experiencia de Usuario**.
- Desinstalar la aplicación o borrar el almacenamiento de la aplicación elimina de forma permanente esta copia de seguridad local.

### 4. Widgets de la Pantalla de Inicio y Centro del Sistema At a Glance (Teléfono)

1. **Agregar un Widget:** Mantén pulsada la pantalla de inicio, elige **Widgets** y selecciona **Pixel Compass** o **At a Glance**.
2. **Widgets Clásicos y de Reloj:** Configura **Brújula** (Dial Giratorio o Norte Fijo Arriba), **Altitud**, **Ubicación**, **Clima** o el **Conjunto Nativo de Widgets de Reloj** eficiente en batería (esferas Analógica y Digital) en las formas **Clásico**, **Moderno**, **Cookie**, **Píldora** y **Arco**, además de fondos de pantalla de vista previa en la nube descargables.
3. **Centro del Sistema At a Glance:** Muestra el clima en vivo y los insights inteligentes junto con integraciones locales opcionales del sistema —**eventos del Calendario**, **Temporizadores en Vivo** (compatibilidad entre fabricantes), **Alarmas Próximas**, **batería de periféricos Bluetooth**, **alerta de Linterna** e **insights de Batería** experimentales opcionales—, con detección automática del **contraste de luminancia del fondo de pantalla** para que el texto se mantenga nítido sobre cualquier fondo.
4. **Buenas Prácticas para Actualizaciones Confiables:** Configura Pixel Compass en **Sin restricciones** dentro de los Ajustes de Batería de Android, otorga el permiso de ubicación **Permitir todo el tiempo** si usas actualizaciones de widgets en segundo plano y activa los permisos opcionales de las integraciones del sistema que habilites.

## Insights Inteligentes y Alertas de Clima {: data-toc-key="smart_alerts" }

### 1. Insight Engine 7.0 (Tarjetas Dinámicas, Pantalla de Clima y Widgets)

En lugar de mostrar únicamente cifras sin procesar, **Insight Engine 7.0** cruza las condiciones actuales con los pronósticos horarios y de varios días para ofrecer recomendaciones prácticas y sin duplicados adaptadas a tu superficie de visualización:

- **Seguridad y Alertas:** Riesgo de tormenta eléctrica, lluvia o nieve intensa, riesgo de hidroplaneo, niebla densa, radiación UV extrema, hielo negro, congelación de tuberías, escarcha en el parabrisas, descensos rápidos de temperatura (mayor o igual a 8 °C) y cambios bruscos del viento.
- **Salud:** Estrés térmico extremo por bulbo húmedo, advertencias de congelación por sensación térmica, caídas rápidas de la presión barométrica (alerta de migraña), recordatorios de hidratación, alertas de noche tropical o sueño seco y protección para piel seca.
- **Confort:** Efecto Horno, Efecto Sauna, Frío Cortante, Humedad Penetrante, Aire Limpio, riesgo de encrespamiento del cabello, electricidad estática, recomendaciones de ropa y consejos de ventilación mediante ventanas.
- **Actividad y Observación:** Momento óptimo para lavar el auto (comprueba los próximos 3 días por si llueve), clima para pícnic, playa, esquí o correr, secado de ropa al aire libre, Hora Dorada, cielos despejados y vibrantes, deslumbramiento solar y noches de fase lunar despejada.
- **Filtrar Categorías:** Elige exactamente qué categorías aparecen en **Ajustes > Tarjetas Dinámicas** (o **Alertas Inteligentes** en Wear OS).

### 2. Alertas Inteligentes de Clima (Notificaciones Push — Plus)

Disponibles tanto en el **Teléfono** como en **Wear OS**, las Alertas Inteligentes de Clima supervisan condiciones meteorológicas adversas, transiciones de precipitación (inicio, cese, lluvia o nieve prolongada), riesgos para la salud y **eventos Astronómicos** (60 minutos antes del amanecer o del atardecer).

- **Notificaciones Autodestructivas:** Las alertas sensibles al tiempo caducan y se descartan solas una vez que comienza el evento meteorológico para que nunca veas notificaciones desactualizadas.
- **Tiempos de Espera Inteligentes por Categoría:** Evita la saturación de notificaciones durante tormentas de varios días y garantiza al mismo tiempo que los avisos críticos nunca queden ocultos por alertas de menor prioridad.
- **Enlaces Directos:** Tocar una notificación de clima abre exactamente la tarjeta o vista detallada correspondiente.

## Altitud y Calibración {: data-toc-key="altitude" }

### 1. ¿Cómo se calcula la altitud?

Pixel Compass utiliza un motor de altitud multifuente diseñado para ofrecer precisión y compatibilidad de hardware:

- **Barómetro (Principal):** Emplea el sensor de presión atmosférica de tu dispositivo con cálculos de **Presión a Nivel del Mar (P0)** para seguir cambios de elevación suaves en tiempo real.
- **API de Elevación de Google (Línea Base):** Consulta de forma periódica la elevación topográfica del terreno mientras la aplicación está en primer plano para establecer una línea base precisa para el barómetro.
- **Respaldo Híbrido por GPS (Sin Necesidad de Barómetro):** Si tu teléfono o reloj no cuenta con un barómetro físico, Pixel Compass sigue la elevación de forma automática mediante una línea base matemática de desplazamiento por GPS capturada al calibrar, sin fallos ni pantallas rotas.

### 2. Calibración Manual, Niveles de Confianza y Autorreparación

- **Automática vs. Actualización Inteligente:** La mayoría de las veces, la altitud se calibra automáticamente cuando recorres distancias considerables. Puedes activar una actualización manual en **Ajustes > Altitud** (la aplicación te indicará si tu referencia ya está optimizada para ahorrar batería).
- **Calibración Manual (Metros o Pies):** Si conoces tu elevación exacta (por una señal de inicio de sendero o un mapa topográfico), introdúcela de forma manual en **Ajustes > Altitud** para anular las comprobaciones automáticas.
- **Niveles de Confianza (Deriva Barométrica):** Dado que los frentes meteorológicos alteran la presión atmosférica con el tiempo, Pixel Compass controla la antigüedad de la calibración y muestra un indicador de confianza **Alta**, **Media** o **Baja** con avisos de deriva.
- **Autorreparación de Altitud:** Cuando calibras tu altitud de forma manual, Pixel Compass fija esas coordenadas a nivel local. Si te alejas y luego regresas a menos de **50 metros** de ese punto de anclaje, la **Autorreparación** actualiza en silencio tu línea base de presión barométrica para eliminar la deriva automáticamente.

### 3. Cómo Calibrar la Brújula (Magnetómetro) y Resolver Interferencias Magnéticas

Si la aguja está bloqueada, presenta deriva o resulta imprecisa:

1. Retira cualquier **funda magnética del teléfono, accesorio MagSafe o correa magnética del reloj**, y aléjate de escritorios metálicos, autos, altavoces o cables eléctricos.
2. Toca **Calibrar** en la pantalla de la Brújula y mueve el dispositivo describiendo un **ocho (∞)** lento mientras lo giras en los tres ejes.
3. **Detección en Vivo de Interferencias Magnéticas:** Pixel Compass mide la intensidad bruta del campo magnético en microteslas (`µT`). Si la interferencia supera los **85 µT**, aparece un banner de advertencia en vivo de **Interferencia Magnética** con indicaciones paso a paso.

## Modos de Energía, Formatos Regionales y Visualización de Hora {: data-toc-key="power_units" }

- **Sistema Adaptativo de Energía:** Equilibra de forma automática la precisión y la duración de la batería en cuatro modos: **Normal**, **Bajo Consumo**, **Sin Conexión** y **Sin Conexión y Bajo Consumo**. En **Ajustes > Energía**, puedes forzar de forma manual el Bajo Consumo, anular el Ahorro de Batería del sistema, desactivar animaciones o **Forzar AMOLED Negro Puro**.
- **Formatos Regionales Inteligentes:** Configura automáticamente **Temperatura (°C / °F)**, **Distancia y Velocidad (Métrico / Imperial, km/h, mph, Nudos, escala Beaufort)**, **Presión (hPa, inHg, mbar, mmHg, atm)**, **reloj de 12/24 horas**, **Hemisferio** y **Estación Astronómica** a partir de tu SIM o configuración regional, o bien desactiva el interruptor principal para sobrescribir cada unidad por separado.
- **Modo de Visualización de Hora (Teléfono y Wear OS):** Ubicado en **Ajustes > Visualización y Unidades**, te permite elegir si los gráficos de clima y las marcas de tiempo muestran la **Hora Local del Dispositivo** o la **Hora Basada en la Ubicación** (formateada automáticamente en la zona horaria IANA de la ubicación consultada).

## Funciones Experimentales {: data-toc-key="experimental_features" }

Las **Funciones Experimentales** son un modo opcional de participación diseñado para usuarios avanzados y probadores que desean acceso anticipado a próximas herramientas, prototipos y utilidades de diagnóstico antes de que pasen a ser funciones estándar.

- **Cómo Activarlas:** Abre **Ajustes > Acerca de y Ayuda** y **mantén pulsada la versión de la aplicación** para mostrar el interruptor oculto de Funciones Experimentales (así como el `versionCode` detallado de la compilación, útil al reportar errores).
- **Qué Desbloquean:**
    - **Funciones en Fase Inicial:** Te permite probar capacidades en desarrollo marcadas con la insignia **Beta / Experimental**, como **Insights de Batería** en el widget At a Glance (que muestra estimaciones de carga, avisos de batería baja y estado del Ahorro de Batería).
    - **Diagnósticos de Widgets:** Desbloquea el **Panel de Depuración de Widgets** dentro de los Ajustes de Widgets para que puedas inspeccionar ID activos de widgets, configuraciones y estados de sincronización.
    - **Interruptores de Vista Previa:** En ocasiones expone opciones próximas de personalización o comportamiento mientras aún se están perfeccionando.
- **Conviene Saber:** Dado que las funciones experimentales siguen en desarrollo activo, pueden cambiar, comportarse de forma distinta según el fabricante de Android o eliminarse en futuras actualizaciones. Puedes desactivar las Funciones Experimentales en cualquier momento sin afectar tus ajustes principales.

## Solución de Problemas y Preguntas Frecuentes {: data-toc-key="troubleshooting" }

### Errores de Verificación de la Aplicación y Seguridad

- **"Fecha y Hora Incorrectas" (`CLOCK_SKEW`):**
    - Los certificados HTTPS seguros y los tokens de autenticación de Firebase requieren un reloj preciso. Si la fecha o la hora de tu teléfono o smartwatch están desincronizadas, fallarán las verificaciones de clima, altitud y compra.
    - **Solución:** Toca **Ajustes de Fecha y Hora** en la pantalla de error (o abre **Ajustes > Sistema > Fecha y hora** en tu dispositivo o reloj), activa **Fecha y hora automáticas** (y **Zona horaria automática**) y vuelve a abrir la aplicación.
- **"Versión No Oficial Detectada" / Error de Verificación de la Aplicación (`UNAUTHENTICATED`, `FAILED_PRECONDITION` o error de Play Integrity):**
    - Pixel Compass utiliza **Google Play Integrity** y **Firebase App Check** para proteger los servicios de backend de clima, altitud y facturación frente a APK modificados o pirateados.
    - **Solución:** Asegúrate de haber instalado Pixel Compass directamente desde **Google Play** oficial, de que Google Play Services esté actualizado y de que la fecha y la hora del dispositivo estén configuradas de forma automática. Si te encuentras legítimamente sin conexión, Pixel Compass **no** te bloqueará: los sensores sin conexión y las funciones Plus ya verificadas siguen siendo utilizables sin internet.

### Sincronización de Pixel Compass+ y Wear OS

- **Mis funciones Plus no aparecen en Wear OS (o la sincronización indica "Dispositivo Inalcanzable"):**
    - Asegúrate de que Pixel Compass esté instalado **tanto** en tu teléfono Android **como** en tu reloj Wear OS vinculado, y de que el reloj esté conectado de forma activa mediante Bluetooth o Wi-Fi.
    - Abre Pixel Compass en tu teléfono para que verifique tu licencia de Google Play y actualice tu token sin conexión firmado; luego abre **Ajustes > Experiencia de Usuario** en el reloj y toca **Sincronizar**.
- **Reinstalé la aplicación o borré el almacenamiento y perdí mi estado Plus:**
    - Abre **Ajustes > Experiencia de Usuario** en tu teléfono y toca **Restaurar Compras** mientras hayas iniciado sesión con la cuenta de Google utilizada para realizar la compra. Una vez restaurado en el teléfono, se sincronizará automáticamente de vuelta con tu reloj.

### Compatibilidad de Hardware y Reembolsos

- **¿Por qué Google Play indica que mi dispositivo no es compatible? (Requisito de Magnetómetro en v1.19+)**
    - A partir de la versión **1.19.0**, Pixel Compass exige estrictamente un **magnetómetro físico (sensor de brújula)** para que los usuarios sin hardware de brújula no instalen por error una aplicación de brújula que no puede funcionar.
    - **¿Puedo seguir usando la v1.18.3?** Si ya tienes instalada la v1.18.3 en un dispositivo sin magnetómetro, las funciones que no dependen de la brújula (como Nivel y Clima) siguen funcionando hasta que esa versión quede finalmente obsoleta, aunque no recibirá actualizaciones más recientes.
    - **Reembolso para usuarios Plus en dispositivos incompatibles:** Contáctanos en **support@fertwbr.com** con tu **ID de Pedido** de Google Play (por ejemplo, `GPA.xxxx-xxxx-xxxx-xxxxx`) y con gusto te ayudaremos con un reembolso manual incluso si el período estándar de reembolso de Google Play ya venció.

### Sensores, Widgets y Proveedores de Clima

- **Mi brújula está bloqueada o apunta en la dirección equivocada:**
    - Comprueba si hay **accesorios MagSafe, cierres magnéticos, fundas metálicas o correas de reloj**, y luego realiza la calibración en forma de ocho lejos de dispositivos electrónicos. En Wear OS, comprueba que **Ajustes > Brújula > Invertir Brújula (180°)** coincida con la muñeca y la orientación de la corona que utilices.
- **Mis Widgets de la Pantalla de Inicio dejaron de actualizarse:**
    - Configura Pixel Compass en **Sin restricciones** dentro de los Ajustes de Batería de Android, comprueba que el permiso de ubicación esté configurado en **Permitir todo el tiempo** para las actualizaciones en segundo plano y revisa el panel de estado **Estado e Integraciones** en los Ajustes de Widgets.
- **¿Cómo funciona la contingencia entre Google Weather y OpenWeatherMap?**
    - Pixel Compass utiliza **Google Weather** como proveedor principal. Si tu país o coordenadas actuales no son compatibles con Google Weather, la aplicación cambia automáticamente a **OpenWeatherMap One Call 3.0** para que los pronósticos sigan activos; verás indicado el proveedor activo en el pie de página.
    - Las pequeñas diferencias en las métricas disponibles entre proveedores son normales; los campos faltantes se ocultan de forma limpia en lugar de mostrar datos erróneos.
- **Sigo viendo "Ubicación No Soportada" (y soy suscriptor Plus):**
    - Si ni Google Weather ni OpenWeatherMap cubren tus coordenadas, puedes ocultar la pestaña Clima en **Ajustes > Experiencia de Usuario > Pantallas de la App** o escribirnos a **support@fertwbr.com** con tus coordenadas para que podamos investigarlo. Si el clima fue el motivo principal de tu suscripción, contáctanos con tu **ID de Pedido** para recibir asistencia con el reembolso.

## Soporte y Comentarios {: data-toc-key="support" }

- **Comentarios Dentro de la Aplicación (Recomendado):** Abre **Ajustes > Acerca de y Ayuda > Enviar Comentarios**. Incluye guardado automático de borradores, categorías específicas (Error, Cierre Inesperado, Rendimiento, Widgets y Wearables, Reembolso, Idea de Función), hasta **7 MB** en capturas de pantalla o archivos adjuntos y registros operativos de diagnóstico opcionales (limitados a 512 KB). Si la verificación de la aplicación bloquea el formulario en la nube, aparece automáticamente un botón alternativo de correo electrónico.
- **Portal Web y Comentarios:** [https://apps.fertwbr.com](https://apps.fertwbr.com)
- **Correo de Soporte:** [support@fertwbr.com](mailto:support@fertwbr.com)

## Aspectos Legales y Privacidad {: data-toc-key="privacy" }

No vendemos tus datos, no mostramos anuncios ni rastreamos tu historial de ubicación. Consulta nuestros documentos legales completos en cualquier momento:

- **Política de Privacidad:** [https://apps.fertwbr.com/pixelcompass/privacy](https://apps.fertwbr.com/pixelcompass/privacy)
- **Términos de Uso:** [https://apps.fertwbr.com/pixelcompass/terms](https://apps.fertwbr.com/pixelcompass/terms)

¡Gracias por elegir **Pixel Compass**!