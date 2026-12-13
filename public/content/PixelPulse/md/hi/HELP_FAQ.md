# Pixel Pulse — Ayuda y Preguntas Frecuentes {: data-toc-key="top" }

¡Te damos la bienvenida a la guía oficial de Ayuda y Preguntas Frecuentes de **Pixel Pulse**! Tanto si mides decibelios en tiempo real, como si registras la exposición acústica durante 24 horas o supervisas tu presupuesto auditivo en tu teléfono Android y en tu smartwatch **Wear OS**, esta guía cubre cada función, formato de copia de seguridad y paso de solución de problemas.

## Primeros Pasos {: data-toc-key="getting-started" }

### 1. Cómo Entender la Pantalla Principal del Medidor {: data-toc-key="main-screen" }

- **Indicador Expresivo de Decibelios:** Impulsado por **Acoustic Engine v2.1** (`AudioRecord` + FFT personalizada con compensación de ventana de Hann), el indicador cambia de forma dinámica el color y el peso tipográfico en 7 zonas de intensidad (**Débil**, **Silencioso**, **Normal**, **Fuerte**, **Muy Fuerte**, **Dañino**, **Doloroso**).
- **Estadísticas de la Sesión en Vivo:** Muestra lecturas en tiempo real de **MÍN**, **PROM** y **MÁX** en decibelios junto con una forma de onda en desplazamiento en vivo y un cronómetro de tiempo transcurrido.
- **Controles de Estado de Grabación:** Utiliza una máquina de estados limpia (**Iniciar**, **Pausar / Reanudar**, **Detener**, **Reiniciar**) que libera de inmediato el micrófono cada vez que se pausa para ahorrar batería.
- **Grabación Real en Segundo Plano:** Activa **Grabación en Segundo Plano** en **Ajustes > Medidor** (o **Notificaciones**) para seguir grabando incluso cuando minimices la aplicación. Una notificación activa en primer plano con color según los dB te permite **Guardar** o **Detener** directamente desde la bandeja de notificaciones (con diseños expandidos nativos en dispositivos Samsung). También puedes activar **Grabación Automática al Abrir** para comenzar a medir en el instante en que se abra la aplicación.
- **Barra de Acciones y Visualizadores Personalizables:** Los usuarios gratuitos pueden alternar entre los fondos **Legacy** y **Fluid Wave**, mientras que **Pixel Pulse+** desbloquea la física **Dynamic Wave**, **más de 9 temas de color**, **Negro Puro AMOLED** y el **Editor de la Barra de Herramientas del Medidor** mediante arrastrar y soltar.

### 2. ¿Cómo Funciona la Calibración del Micrófono? {: data-toc-key="calibration" }

Cada micrófono de teléfono inteligente y reloj inteligente presenta ligeras diferencias de sensibilidad de hardware y de ganancia automática. La herramienta gratuita de **Calibración** te permite alinear Pixel Pulse con un sonómetro de referencia:

- **Amplio Rango de ±50 dB:** Ajusta el desplazamiento con suavidad mediante el control deslizante o realiza ajustes precisos en pasos exactos de **1,0 dB** con los botones **`-`** y **`+`**.
- **Protección ante Desplazamiento Extremo:** Si aplicas un desplazamiento de **±25 dB o más**, Pixel Pulse muestra un banner adaptativo de advertencia que recuerda que los desplazamientos extremos pueden recortar o distorsionar las lecturas máximas.
- **Nota sobre Engine v2.1:** Si calibraste Pixel Pulse antes de la versión **1.25.0**, se recomienda una calibración rápida nueva debido a la base física actualizada de Acoustic Engine v2.1.

## Historial de Sesiones, Exportaciones y Papelera de Reciclaje {: data-toc-key="session-history" }

### 1. ¿Cómo Guardo, Filtro y Reproduzco Sesiones? {: data-toc-key="manage-sessions" }

- **Guardado y Reproducción:** Pausa o detén una grabación y toca **Guardar** (o toca **Guardar** directamente desde la notificación de grabación en segundo plano). Abre cualquier sesión para examinar su forma de onda interactiva —diseñada con submuestreo de preservación de picos para un desplazamiento fluido a 60 fps incluso en grabaciones de varias horas— y reprodúcela con **Velocidad Automática** (escala automáticamente la reproducción a unos 15 segundos) o con velocidades manuales.
- **Búsqueda, Filtros Múltiples y Metadatos:** Busca grabaciones por nombre, ordena por fecha o título y combina filtros (**Origen del Teléfono**, **Origen del Reloj**, **Monitoreo en Vivo**, **Favoritos**) en el panel de filtros. Toca **Metadatos** en cualquier sesión para revisar el dispositivo de grabación, el desplazamiento de calibración, la ponderación de frecuencia y la velocidad de actualización empleadas.
- **Selección Múltiple:** Mantén pulsada cualquier sesión para seleccionar varias grabaciones, marcarlas como favoritas o eliminarlas (con **Seleccionar Todo** abarcando toda tu base de datos filtrada).

### 2. ¿Cómo Exporto Mis Datos? {: data-toc-key="exporting" }

Abre cualquier sesión guardada y toca **Exportar**:

- **Copiar como Texto Plano (Gratis):** Copia al portapapeles un resumen textual limpio con la duración y las estadísticas Mín/Prom/Máx.
- **Exportaciones de Imagen Compartibles `[Plus+]`:** Genera resúmenes visuales de alta resolución (**Imagen con Estadísticas** o **Solo Gráfico**) con un cuadro de vista previa instantánea para guardar en tu galería o compartir directamente.
- **Exportar como CSV `[Plus+]`:** Exporta el historial completo de decibelios con marcas de tiempo a una hoja de cálculo `.csv` para Excel, Google Sheets o análisis académico o de ingeniería.

### 3. Papelera de Reciclaje y Eliminar por Período {: data-toc-key="recycle-bin" }

Pixel Pulse utiliza **eliminación lógica** tanto en el teléfono como en Wear OS para que las eliminaciones accidentales siempre puedan recuperarse:

- **Papelera de Reciclaje:** Las sesiones y los registros de exposición eliminados pasan a **Ajustes > Administración de Datos > Papelera de Reciclaje** (separados en las pestañas **Sesiones** y **Exposición** con desplazamiento infinito respaldado por SQL). Restaura elementos de forma individual o masiva, o bórralos de forma permanente en cualquier momento.
- **Retención de Eliminación Automática:** Configura la limpieza automática de la papelera (**7, 14, 30, 45 días** o **Nunca**) en los ajustes de la Papelera de Reciclaje —sincronizada automáticamente entre el teléfono y el reloj—.
- **Eliminar por Período:** Elimina de forma lógica y selectiva los registros de exposición de un **Solo Día** (incluidos rangos horarios específicos) o de un **Rango de Fechas** personalizado. Pixel Pulse muestra una vista previa del recuento estimado de registros y del impacto en el almacenamiento antes de exigir una medida de seguridad de **deslizar para confirmar**.

## Complemento para Wear OS {: data-toc-key="wear-os" }

La aplicación **Pixel Pulse** para Wear OS ofrece una experiencia independiente en el reloj inteligente, funciona por sí sola en tu muñeca y se sincroniza sin interrupciones con tu teléfono.

### 1. Grabación Independiente y Medidor {: data-toc-key="wear-recording" }

Graba sesiones manuales o ejecuta el monitoreo continuo en segundo plano durante 24 horas directamente en el reloj, incluso cuando el teléfono esté fuera de alcance. Elige entre los fondos circulares OLED **Legacy**, **Fluid Wave** y **Dynamic Wave** `[Plus+]`.

### 2. Sincronización V2 Sin Interrupciones {: data-toc-key="wear-sync" }

Cuando el reloj se vuelve a conectar al teléfono, Pixel Pulse ejecuta un **Protocolo de Inventario V2** sobre la **Capa de Datos Wearable de Android (`ChannelClient`)** para comparar marcas de tiempo de la base de datos y transmitir únicamente las sesiones faltantes o los cambios de exposición —lo que evita duplicados y mantiene ambos dispositivos alineados—. También puedes iniciar en cualquier momento una **Resincronización Total de Datos** desde Ajustes.

### 3. Nociones Básicas de Navegación {: data-toc-key="wear-nav" }

Desliza horizontalmente por la aplicación del reloj para moverte entre **Medidor Principal**, **Historial de Sesiones**, **Panel de Exposición** `[Plus+]` y **Ajustes**. Desliza hacia arriba desde el medidor para ver la **Pantalla de Información** (etiquetas rápidas de estado, desplazamiento de calibración e interruptores inteligentes).

### 4. Uso del Medidor Principal en Wear OS {: data-toc-key="wear-meter" }

- **Controles con Transformación:** Toca **Iniciar**, **Pausar / Reanudar** o **Detener** con botones expresivos de transformación y un indicador animado de temporizador en pausa.
- **Modo Inmersivo:** Durante la grabación, toca el centro de la pantalla para ocultar los controles y ampliar la lectura en vivo de decibelios y las estadísticas Mín/Prom/Máx.

### 5. Análisis de Exposición, Mosaicos, Complicaciones y Widgets Glance de Wear OS 7+ {: data-toc-key="wear-history" }

- **Exposición e Historial en la Muñeca:** Explora las sesiones guardadas (con reproducción en el reloj, cambio de nombre, favorito, eliminación y sincronización manual), revisa las **Pantallas Completas de Detalles de Salud Acústica** (Calidad del Sueño, Fatiga Acústica, Patrones de Hábitos, Tendencias de 90 Días) y administra la **Papelera de Reciclaje en la Muñeca** y **Eliminar por Período** directamente desde el reloj.
- **Widgets Glance de Wear OS 7+:** En Wear OS 7+, ancla widgets modernos Material 3 Glance para **dB Actuales**, **Últimas 24 h** y **Presupuesto Semanal de Ruido**.
- **Mosaicos y Complicaciones en Vivo:** Agrega los Mosaicos **dB Actuales** (con activación instantánea de **Comprobación Rápida**), **Últimas 24 h** y **Presupuesto de Ruido**, además de las Complicaciones para esfera de reloj **Nivel de dB** y **Presupuesto de Ruido**.
- **Detección Fuera de la Muñeca y Toma de Control Emergente del Micrófono:** Utiliza el sensor de baja latencia de detección fuera de la muñeca del reloj para entrar de forma automática en **Modo de Espera** cuando te quitas el reloj, y puede asumir sin interrupciones el monitoreo continuo si el micrófono del teléfono queda bloqueado por una llamada.

### 6. Pixel Pulse+ y Ajustes en Wear OS {: data-toc-key="wear-settings" }

Tu compra única de **Pixel Pulse+** en el teléfono desbloquea automáticamente Wear OS sin costo adicional mediante un JWT sin conexión firmado criptográficamente. Abre **Ajustes > Experiencia de Usuario** en el reloj para girar la **Tarjeta de Licencia 3D**, iniciar manualmente una sincronización de Plus o restaurar una copia de seguridad local de 30 días de los ajustes de Plus directamente en tu muñeca.

## Pixel Pulse+: Salud Acústica, Monitoreo y Alertas {: data-toc-key="plus-features" }

La pestaña **Exposición** convierte a Pixel Pulse en un asesor proactivo de salud auditiva alineado con la **OMS** y **ITU-T H.870** en el teléfono y en Wear OS.

### 1. Motor de Salud Acústica y Análisis de Exposición {: data-toc-key="exposure-analysis" }

Todos los promedios emplean **promedio acústico logarítmico** real y **Promedios Ponderados en el Tiempo (TWA)** ponderados según tu intervalo de monitoreo, y exigen un mínimo del **70 % de confianza diaria en los datos** antes de emitir alertas de recuperación o fatiga para que los períodos en pausa nunca generen falsas alarmas.

- **Presupuesto Semanal de Ruido (OMS e ITU-T H.870):** Registra tu dosis sonora semanal acumulada frente al estándar de escucha segura **ITU-T H.870** (80 dB durante 40 horas/semana) con un analizador de agotamiento de dosis de 48 horas y un gráfico de historial de presupuesto de 4 semanas.
- **Pantallas Interactivas de Detalles (Historial de 90 Días):** Toca cualquier tarjeta del panel para abrir gráficos completos explorables con desplazamiento táctil y pulsaciones hápticas:
    - **Análisis Diario, Semanal y Mensual:** Línea de tiempo horaria de 24 h, promedios de 7 días, **Picos Semanales** y progreso de 4 semanas.
    - **Calidad del Sueño:** Evalúa el ruido del dormitorio frente al **objetivo de 30 dB de la OMS**, con seguimiento de niveles promedio, picos e **Interrupciones Repentinas por Ruido**.
    - **Recuperación Auditiva (Fatiga Acústica):** Registra tu **"Batería Auditiva"** y las horas silenciosas de recuperación en un gráfico de Bézier de 7 días.
    - **Patrones de Hábitos:** Visualiza un **Mapa de Calor Diario** seleccionable al tacto (Mañana, Tarde, Noche), la división entre **Días Laborables y Fin de Semana** y una **Puntuación de Consistencia** de 0 a 100.
    - **Distribución de Ruido y Calendario de Tendencias de 90 Días:** Gráfico de anillo con el tiempo invertido en cada zona de ruido junto con una cuadrícula de calendario interactiva de 90 días.
- **Rutinas Diarias Personalizadas:** Configura tus horarios exactos de **Ventana de Sueño**, **Ventana de Trabajo/Estudio** y **Días Laborables** (sincronizados entre el teléfono y el reloj) para desbloquear información sobre **Estrés Laboral** y **Ruido Antes de Dormir**.

### 2. Modos de Monitoreo, Intervalos y Sesiones en Vivo {: data-toc-key="monitoring-modes" }

- **Modos de Monitoreo Multidispositivo:** Elige entre **Automático** (delega de forma inteligente el monitoreo entre el teléfono y el reloj mediante la detección fuera de la muñeca y un respaldo de 5 minutos ante datos desactualizados), **Solo Teléfono**, **Solo Reloj** o **Ambos**.
- **Intervalos Personalizados de Monitoreo (5–60 min):** Ajusta con qué frecuencia el monitoreo en segundo plano toma muestras de tu entorno (predeterminado: 15 minutos) para equilibrar precisión y duración de la batería.
- **Sesiones en Vivo:** Supervisa de forma continua eventos específicos (conciertos, vuelos, turnos de trabajo) con frecuencias de actualización seleccionables (**Tiempo real 1 s**, **Receptivo 15 s** o **Equilibrado 1 min**), notificaciones en vivo con color dinámico según los dB (con compatibilidad con la **Now Bar** de Samsung) y un gráfico de resumen tras la sesión.

### 3. Alertas Proactivas de Ruido y Alertas Inteligentes de Salud con Caducidad Automática {: data-toc-key="noise-alerts" }

- **Alertas Proactivas de Ruido:** Define un **Límite de Ruido** (dB) y una **Duración de Alerta** personalizados (acotados dinámicamente a tu intervalo de monitoreo para evitar configuraciones imposibles). Todas las alertas activadas quedan registradas con su contexto completo.
- **Alertas Inteligentes de Salud (Basadas en Rutinas):** Los procesos en segundo plano (`RoutineInsightWorker`) evalúan tus rutinas diarias y envían avisos contextuales con tiempos de espera estrictos por categoría y enlaces directos al gráfico de detalles correspondiente.
- **Notificaciones con Caducidad Automática:** Para mantener limpia la bandeja de notificaciones, las alertas se descartan automáticamente cuando dejan de ser oportunas: tras **1 hora** en alertas de exposición ambiental, **2 horas** en alertas de peligro, **8 horas** en datos de rutina diaria y **16 horas** en resúmenes de tendencias a largo plazo.

### 4. Controles Avanzados `[Plus+]` y Copia de Seguridad Local de 30 Días de Ajustes de Plus {: data-toc-key="advanced-settings" }

- **Ponderación de Frecuencia (`dBC` / `dBZ`):** Cambia desde la opción gratuita **dBA** (audición humana) a **dBC** (ruido de baja frecuencia o con predominio de graves) o **dBZ** (respuesta plana, sin ponderación).
- **Velocidad de Actualización Ajustable:** Desbloquea las velocidades de actualización **Lenta** y **Rápida** del medidor junto con la velocidad estándar **Normal**.
- **Háptica Ambiental e Intensidad Personalizada:** Percibe la intensidad del sonido en tiempo real mediante vibración continua y personaliza la fuerza háptica (**Ligera**, **Media**, **Fuerte**).
- **Personalización Profunda:** Desbloquea el **Editor de la Barra de Herramientas del Medidor**, **más de 9 Temas de Color**, **Negro Puro AMOLED** y el visualizador **Dynamic Wave**.
- **Copia de Seguridad Local de 30 Días de Ajustes:** Si el acceso a Plus se interrumpe en algún momento (por ejemplo, tras un reembolso o un cambio de pago), Pixel Pulse guarda automáticamente una **copia de seguridad estrictamente local** de tus preferencias de Plus en el dispositivo. Al recuperar el acceso a Plus mientras la aplicación siga instalada, dispones de **30 días** para restaurar o descartar esos ajustes desde el banner de Ajustes o el panel de restauración (tanto en el teléfono como en Wear OS).

## Copias de Seguridad Manuales y Automatizadas (`.ppbk` V1 vs. V2) {: data-toc-key="manual-backup" }

Pixel Pulse incluye un sistema de copia de seguridad cifrado y centrado en la privacidad con el formato **`.ppbk` (Pixel Pulse Backup)** para que puedas archivar tu historial o migrar sin contratiempos a un dispositivo nuevo.

### 1. ¿Qué Contiene un Archivo `.ppbk`? {: data-toc-key="ppbk-format" }

A diferencia de las exportaciones en texto plano o CSV, un archivo `.ppbk` conserva tu registro acústico completo:

- **Sesiones Grabadas:** Todas las sesiones guardadas, marcas de tiempo, estadísticas, favoritos y formas de onda.
- **Historial de Exposición y Alertas:** Registros de exposición a largo plazo en segundo plano y registros de alertas activadas.
- **Metadatos:** Dispositivo de origen (teléfono o reloj), versión de esquema y encabezados de integridad.

### 2. Versión de Copia de Seguridad 1 (Anterior) vs. Versión 2 (Actual) y Migración {: data-toc-key="backup-v1-v2" }

Pixel Pulse evolucionó su motor `.ppbk` para admitir historiales de varios años de forma fiable y sin límites de memoria:

- **Formato de Copia de Seguridad V1 (Anterior — v1.18.0 a v1.22.3):** Cifrado mediante **AES-256-GCM** y cargaba los datos en memoria para historiales de sesiones más reducidos.
- **Formato de Copia de Seguridad V2 (Actual — v1.22.4+):** Rediseñado en torno a una arquitectura de **JSON en flujo** protegida por **cifrado nativo en C++ AES-256-CBC** (`c++_static`). V2 se ejecuta dentro de procesos en segundo plano seguros en memoria con progreso en vivo en la Barra Superior y estimaciones de tiempo restante, incluye el historial de alertas de exposición, gestiona años de datos sin fallos por falta de memoria y genera un resumen detallado al finalizar (rango de fechas, tamaño del archivo, duración, duplicados omitidos y elementos dañados ignorados).
- **Migración Automática y Compatibilidad con Versiones Anteriores:** No necesitas convertir copias de seguridad antiguas de forma manual. Cuando eliges un archivo anterior **V1 `.ppbk`** durante la Restauración (o durante la configuración inicial), Pixel Pulse detecta automáticamente su encabezado, lo descifra y migra todas las sesiones y entradas de exposición de forma limpia al esquema actual de la base de datos —con aplicación automática de deduplicación por marca de tiempo única y marcas de eliminación lógica—. Todas las copias de seguridad nuevas, manuales y programadas, se escriben siempre en el formato moderno **V2**.

### 3. Restauración Inteligente (Fusión No Destructiva) {: data-toc-key="smart-restore" }

Restaurar un archivo `.ppbk` **nunca sobrescribe ni elimina** los datos existentes en tu dispositivo:

- **Detección de Duplicados:** Comprueba marcas de tiempo únicas en las sesiones y entradas de exposición para que los registros ya presentes se omitan de forma segura.
- **Fusión Entre Dispositivos:** Combina de forma segura copias de seguridad de varios teléfonos o relojes en una única línea de tiempo unificada sin crear duplicados.

### 4. Seguridad, Cifrado y Programaciones Automatizadas {: data-toc-key="backup-security" }

- **Cifrado Nativo en C++:** Los archivos `.ppbk` no pueden leerse en un editor de texto e incluyen encabezados mágicos y comprobaciones de integridad antes del descifrado.
- **Copias de Seguridad Locales Automatizadas:** Programa copias de seguridad automáticas **Diarias**, **Semanales** o **Mensuales** en **Ajustes > Copia de Seguridad y Sincronización**. Las copias de seguridad automatizadas se guardan localmente en una carpeta compatible con la Copia de Seguridad / Drive de Google integrada en Android bajo tu propia cuenta de Google —nunca en servidores de **fertwbr**—.

### 5. Cómo Hacer una Copia de Seguridad o Restaurar {: data-toc-key="using-backup" }

- **Copia de Seguridad Manual:** Ve a **Ajustes > Copia de Seguridad y Sincronización > Hacer Copia Ahora** (se ejecuta en segundo plano con progreso en la Barra Superior) y guarda el archivo `.ppbk` en tu dispositivo, tarjeta SD o Google Drive.
- **Restaurar en Cualquier Momento:** Ve a **Ajustes > Copia de Seguridad y Sincronización > Restaurar**, toca directamente cualquier archivo `.ppbk` en tu gestor de archivos o aplicación de correo electrónico, o utiliza el paso específico **Restaurar Copia de Seguridad** integrado en el flujo de configuración inicial en un teléfono nuevo.

## Privacidad y Tratamiento de Datos {: data-toc-key="data-privacy" }

Pixel Pulse es **100 % libre de anuncios** y está diseñado para que tu vida acústica se mantenga privada:

### 1. Medición en Tiempo Real y Sesiones Guardadas {: data-toc-key="privacy-sessions" }

- **Cero Grabación de Audio:** Los búferes sin procesar del micrófono se convierten en valores de decibelios en la memoria en tiempo real y se descartan de inmediato. **Nunca se graba ni se almacena voz o audio.**
- **Base de Datos 100 % Local:** Las sesiones guardadas, los registros de exposición, las rutinas y los elementos de la Papelera de Reciclaje permanecen estrictamente dentro de la base de datos privada Room de tu dispositivo.

### 2. Monitoreo en Segundo Plano y Panel de Privacidad {: data-toc-key="privacy-exposure" }

Cuando está activado, el monitoreo en segundo plano toma muestras periódicas del sonido ambiental durante unos segundos en el intervalo que elijas (5–60 min) y almacena únicamente una **marca de tiempo** y un **valor de decibelios**. Puedes verificar la actividad del micrófono en cualquier momento desde el **Panel de Privacidad** de Android.

### 3. Aclaración sobre la Sincronización en Wear OS y los Servicios en la Nube {: data-toc-key="sync-data-privacy" }

- **Datos Acústicos (Solo Entre Dispositivos):** Las sesiones, el historial de exposición y las rutinas se sincronizan estrictamente entre tu reloj y tu teléfono a través de la **API de la Capa de Datos Wearable de Android** —**nunca** se suben a servidores de **fertwbr**—.
- **Backend Mínimo Exclusivamente para Seguridad y Soporte:** Pixel Pulse utiliza **Firebase Cloud Functions**, **Anonymous Auth**, **Cloud Firestore** (que almacena únicamente una marca anónima de licencia vinculada a un UID aleatorio), **Play Integrity / App Check** y **Resend** exclusivamente para la verificación de compras, la protección contra manipulaciones y los comentarios voluntarios de los usuarios.

## Funciones Experimentales {: data-toc-key="experimental-features" }

Los usuarios avanzados y probadores pueden desbloquear las **Funciones Experimentales** al abrir **Ajustes > Acerca de y Ayuda** y **mantener pulsada la versión de la aplicación**. Esto muestra interruptores de interfaz o funciones en fase inicial y herramientas de diagnóstico antes de que pasen a los lanzamientos estándar. Puedes desactivar las Funciones Experimentales en cualquier momento sin afectar tus datos guardados.

## Solución de Problemas y Preguntas Frecuentes {: data-toc-key="troubleshooting" }

### ¿Por Qué Dice "Micrófono en Uso por Otra Aplicación"? {: data-toc-key="mic-blocked" }

Android permite que solo una aplicación capture el micrófono a la vez (por ejemplo, durante llamadas telefónicas, notas de voz de WhatsApp o grabación de video):

- **Grabación Manual:** Pixel Pulse muestra un estado claro de bloqueo (en lugar de lecturas planas en cero) y pausa con seguridad tu sesión sin perder datos.
- **Monitoreo Continuo y en Vivo (Reanudación Automática y Toma de Control por el Reloj):** Pixel Pulse vigila de forma pasiva que termine la aplicación en conflicto, comprueba la disponibilidad con espera exponencial acotada (15 s, 30 s, 60 s) y **reanuda automáticamente** en el momento en que el micrófono queda libre. En el modo multidispositivo **Automático**, tu reloj **Wear OS** vinculado incluso puede interceptar el bloqueo y asumir el monitoreo hasta que el micrófono de tu teléfono vuelva a estar disponible.

### El Monitoreo en Segundo Plano se Detiene Tras Reiniciar o se Cierra. {: data-toc-key="background-stop" }

- **Desactiva la Optimización de Batería:** Configura Pixel Pulse como **Sin restricciones** en los Ajustes de Batería de Android (la aplicación muestra un banner si la optimización de batería está activa).
- **Reinicio y Supervisor de Estado:** Tras reiniciar el dispositivo o actualizar la aplicación, Pixel Pulse muestra de inmediato una notificación de un toque para reanudar el monitoreo y ejecuta comprobaciones de estado cada 30 minutos para recuperar automáticamente los servicios detenidos.

### Mis Lecturas Parecen Imprecisas. {: data-toc-key="readings-inaccurate" }

Apunta el micrófono principal de tu dispositivo hacia la fuente de sonido, mantenlo descubierto sin fundas gruesas ni dedos y utiliza la **Calibración del Micrófono** (hasta ±50 dB) frente a un medidor de referencia. Si no has recalibrado desde la versión **1.25.0**, ejecuta una calibración rápida para ajustarlo a Acoustic Engine v2.1.

### Errores de Verificación de la Aplicación y Seguridad (`CLOCK_SKEW` / Versión No Oficial) {: data-toc-key="verification-errors" }

- **"Fecha y Hora Incorrectas" (`CLOCK_SKEW`):** Los certificados HTTPS seguros y la verificación de Firebase requieren un reloj preciso. Toca **Ajustes de Fecha y Hora** en la pantalla de error (o abre **Ajustes > Sistema > Fecha y hora** en Android/Wear), activa **Fecha y hora automáticas** y **Zona horaria automática**, y vuelve a abrir Pixel Pulse.
- **"Versión No Oficial Detectada" / Error de Verificación:** Asegúrate de que Pixel Pulse se haya instalado directamente desde la **Google Play Store** oficial, de que Google Play Services esté actualizado y de que la fecha, la hora y la zona horaria automáticas estén activadas. Los usuarios legítimos sin conexión **nunca** quedan bloqueados: las licencias verificadas de Pixel Pulse+ permanecen desbloqueadas sin conexión mediante tokens JWT RS256 firmados.

### Restaurar Pixel Pulse+ y la Sincronización de Plus en Wear OS {: data-toc-key="restore-plus" }

- **En el Teléfono:** Abre **Ajustes > Pixel Pulse+** y toca **Restaurar Compras** mientras hayas iniciado sesión con la cuenta de Google utilizada para la compra. El panel de restauración muestra diagnósticos específicos si ocurre un error de red o de verificación.
- **En Wear OS:** Asegúrate de que el reloj esté conectado a tu teléfono mediante Bluetooth o Wi-Fi, abre Pixel Pulse en tu teléfono, luego abre **Ajustes > Experiencia de Usuario** en el reloj y toca el **Sync EdgeButton**.

## Soporte y Comentarios {: data-toc-key="support" }

- **Comentarios Dentro de la Aplicación (Recomendado):** Abre **Ajustes > Acerca de y Ayuda > Enviar Comentarios**. Admite guardado automático de borradores, categorías ampliadas (Error, Cierre Inesperado, Rendimiento, Widgets y Wearables, Reembolso, Solicitud de Función), hasta **7 MB** en capturas de pantalla o archivos adjuntos y registros operativos de diagnóstico adjuntos automáticamente (limitados a 512 KB). Si la verificación bloquea el formulario en la nube, aparece automáticamente un botón alternativo de correo electrónico.
- **Portal Web y Comentarios:** [https://apps.fertwbr.com](https://apps.fertwbr.com)
- **Correo de Soporte:** [support@fertwbr.com](mailto:support@fertwbr.com)

## Aspectos Legales y Privacidad {: data-toc-key="privacy" }

Revisa nuestras políticas legales completas en cualquier momento:

- **Política de Privacidad:** [https://apps.fertwbr.com/pixelpulse/privacy](https://apps.fertwbr.com/pixelpulse/privacy)
- **Términos de Uso:** [https://apps.fertwbr.com/pixelpulse/terms](https://apps.fertwbr.com/pixelpulse/terms)

¡Gracias por elegir **Pixel Pulse**!