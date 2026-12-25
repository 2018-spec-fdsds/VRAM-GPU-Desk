# VRAM GPU Desk 2.0

[English](README.md) · [Русский](README.ru.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [中文](README.zh.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [Tiếng Việt](README.vi.md)

**Supervisión local de memoria y control de temperatura de GPU NVIDIA para Windows x64. Solo NVIDIA; las GPU AMD e Intel no son compatibles.**

## Para qué sirve la aplicación

- **Supervisar y liberar VRAM de NVIDIA en Windows.** Forzar el cierre de aplicaciones para liberar VRAM, también mediante botones rápidos configurables de un clic vinculados a la instancia exacta seleccionada.
- **Gestionar aplicaciones que compiten por la VRAM.** Para varias tareas simultáneas: modelos locales de generación de código, generación de imágenes y vídeo, transcripción y análisis de datos.
- **Control gradual de temperatura y refrigeración.** Regular la temperatura de la GPU de forma flexible mediante los límites de potencia y frecuencia admitidos, y refrigerarla tanto bajo carga como en reposo.
- **Modo de emergencia ante sobrecalentamiento.** Un modo opcional puede forzar el cierre de aplicaciones con alta carga de GPU para reducir la carga. Está DESACTIVADO en cada inicio; el cierre forzado puede causar pérdida de trabajo sin guardar.

## Funciones principales

- El panel **Turbo** combina indicadores de uso de VRAM, carga de la GPU y temperatura con minigráficos. Cada ventilador tiene su propio icono y una lectura en RPM.

- Columna independiente de horas y minutos, con ordenación numérica y sin reiniciar el contador al actualizar.

- Un único proceso de control, sin los antiguos auxiliares duplicados.

- Seleccione una o varias filas con Ctrl/Shift y fuerce su descarga de la memoria con el botón derecho; se eliminan los cuatro botones de acción anteriores bajo la tabla.

- Límite independiente de potencia de carga de GPU, respuesta térmica nativa más rápida y una orden explícita de una sola ejecución para silenciar la alarma actual del MSI MPG Ai1300TS.

- Cinco indicadores en la superposición: VRAM, carga de GPU, temperatura, carga de CPU y uso de RAM del sistema, con COMP centrado sobre los indicadores del equipo.

- Controles horizontales −/+ compactos, unidades integradas y contraste coherente en ambos temas; los umbrales de temperatura configurados más altos aparecen en rojo.

- Intentos continuos de recuperación, registro con marcas de tiempo y etiquetas explícitas para corriente máxima de contacto o total del conector.

- Potencia de fuente y corriente de hasta dos conectores GPU, según el modelo y los sensores disponibles; desactivado por defecto.
- Contraste automático del texto activado por defecto; al desactivarlo puede elegir texto claro u oscuro manualmente.

- Supervisión local de VRAM, carga y temperatura NVIDIA, RAM del sistema y utilización de CPU, con gráficos y barras por núcleo.
- Memoria GPU por proceso, búsqueda, ordenación y exportación CSV en UTF-8.
- Control de temperatura y refrigeración en reposo adaptados a las capacidades de cada GPU.
- Cuatro botones configurables de un clic vinculados a instancias concretas de procesos; la finalización de emergencia opcional está DESACTIVADA en cada inicio.
- Las 10 aplicaciones principales por uso de VRAM registrado durante 30 días.
- 12 idiomas, dos temas, bandeja del sistema e inicio opcional con Windows.
- Dos paneles NVIDIA con ajustes independientes; el control de la segunda GPU es experimental.
- Aviso de pérdida de control y reintento manual; recuperación ACTIVADA para ajustes nuevos, respetando la desactivación guardada.

Versión **2.0** · [Instalador Windows](downloads/VRAM-GPU-Desk-2.0-Setup-x64.exe) · [ZIP del instalador](downloads/VRAM-GPU-Desk-2.0-Installer.zip)


**RAM, CPU y supervisión opcional de fuentes inteligentes/AI**

- RAM: usada/total en GiB, memoria disponible y gráfico de cinco minutos.
- CPU: carga total y barras por núcleo físico; sin temperatura de CPU.
- Fuente inteligente/AI compatible: vatios de salida y corrientes de hasta dos puertos físicos GPU cuando estén disponibles; desactivado por defecto.

Compatibilidad: lectura de sensores MSI MPG Ai1300TS verificada en hardware; Ai1600TS y algunos Corsair HXi/RMi y Thermaltake DPS G/iRGB PLUS disponen de lectores cualificados, aún sin validación física.

## Novedades de 2.0 — panel Turbo

**Una o dos tarjetas NVIDIA.** Consulta los valores actuales y su evolución mientras ajustas la refrigeración en la misma ventana. Cada tarjeta tiene sus propios indicadores y ajustes. Los datos de la RAM, la CPU y la fuente de alimentación opcional aparecen una sola vez.

**Corriente en los conectores de la fuente.** En fuentes compatibles como la MSI MPG Ai1300TS, el panel muestra la corriente más alta entre los pines o, si no hay datos por pin, la corriente total del conector. A **12 A** aparece una llama naranja. Al superar los **12 A**, la llama y las cifras se vuelven rojas. Esta indicación visual mantiene intactos los límites y las protecciones del equipo.

_Las capturas muestran valores simulados._

![Una tarjeta NVIDIA · Graphite](images/dashboard-graphite.png)

[Una tarjeta NVIDIA · System](images/turbo-2.0-system.png)

![Dos tarjetas NVIDIA · Graphite](images/turbo-2.0-dual.png)

## Novedades de 1.29.1 — duración con fechas reales de procesos Windows

**Corregidos los tiempos de procesos reales.** El analizador acepta ahora el formato de fecha Microsoft/.NET devuelto por el asistente de Windows, además de marcas ISO. Antes, una fecha de creación válida de Windows podía aparecer como **—** en la columna de tiempo.

Se mantienen las reglas: los procesos ya activos al iniciar VRAM se cuentan desde ese inicio; los posteriores, desde su creación. Siguen las horas y minutos, la ordenación numérica y las actualizaciones sin reinicio del contador. Se conservan el formato nativo de identidad y las acciones sobre procesos.

Demostración sintética de la columna corregida, con potencia de la fuente y corrientes de los conectores activadas.

**Comparar instancias de una misma aplicación.** Para las iniciadas durante la sesión actual de VRAM, una duración mayor ayuda a identificar cuál empezó antes. Si ambas ya estaban activas antes de abrir VRAM, los tiempos mostrados son iguales y no permiten conocer su orden real de inicio.

![Graphite — 1.29.1](images/process-runtime-1.29.1-graphite.png)

[System — 1.29.1](images/process-runtime-1.29.1-system.png)

## Novedades de 1.29 — tiempo de ejecución en la lista de procesos GPU

**Horas y minutos para cada proceso.** Una columna independiente muestra el tiempo de cada aplicación o proceso de servicio durante esta sesión de VRAM. Los procesos que ya estaban activos se cuentan desde el inicio de VRAM; los posteriores, desde su propia creación.

**Identidad del proceso y ordenación numérica.** Actualizar, filtrar u ordenar no reinicia el contador. Los PID reutilizados se distinguen por la identidad del proceso; un mismo proceso en varias GPU comparte el tiempo. Reiniciar VRAM inicia un nuevo cómputo. Si la fecha de creación falta o es inválida, aparece **—**.

Para los servicios se muestra el tiempo de su proceso, no un temporizador independiente de un servicio reiniciado dentro de un host compartido. Se conservan el controlador unificado de 1.28, la liberación forzada de varias filas y los botones rápidos configurables. El cierre forzado puede perder trabajo sin guardar.

Demostración sintética: columna de tiempo y tarjeta de fuente activada con potencia y corrientes de ambos conectores.

![Graphite — 1.29](images/process-runtime-1.29-graphite.png)

[System — 1.29](images/process-runtime-1.29-system.png)

## Novedades de 1.28 — controlador unificado y eliminación de duplicados

**Un controlador para los módulos de gestión.** `VRAM-Desk-Control.exe` reúne temperatura, ventiladores, sensores de la fuente y estado local de licencia. Se eliminan cuatro EXE cliente; sus canales independientes pasan al Probe existente. La interfaz Java inicia sin el proceso adicional del empaquetador (`win.norestart=true`).

**De 15 a 4 procesos en el sistema instalado.** Con una GPU NVIDIA y todos los módulos se confirmaron interfaz, Probe, ControlTask y Control. El controlador único no significa que toda la aplicación utilice un solo proceso de Windows. Las cuatro tareas anteriores se migran, tras verificarlas, a una tarea Control.

Se conservan las comprobaciones de ruta, hash, identidad del proceso y ACL, y la recuperación del control. Se probaron dos sesiones GPU y fallos de conexión mediante canales aislados y modelos; el control de la segunda GPU sigue siendo experimental. Se mantienen la selección múltiple y las acciones rápidas de 1.27.

Las imágenes muestran la interfaz actual con valores sintéticos. El número real de procesos se comprobó por separado en el sistema instalado.

![Graphite — 1.28](images/control-processes-1.28-graphite.png)

[System — 1.28](images/control-processes-1.28-system.png)

## Novedades de 1.27 — liberar varios procesos desde el menú contextual

**Varias filas, una acción.** Seleccione una o varias filas con Ctrl/Shift y elija «Forzar descarga de la memoria» con el botón derecho. La acción comienza inmediatamente, sin confirmación. Puede perderse el trabajo no guardado.

**Instancias exactas y servicios compatibles.** Se finalizan las instancias de proceso seleccionadas. Los servicios compatibles con proceso propio se detienen mediante el administrador de servicios de Windows; el éxito solo se confirma cuando termina la instancia original. Los procesos protegidos del sistema y los hosts de servicios compartidos permanecen protegidos. Windows y el controlador pueden liberar la VRAM después, por lo que la cifra no tiene que bajar al instante.

**Tabla más compacta y resultados claros.** Se eliminan los cuatro botones de acción anteriores bajo la tabla; los botones rápidos configurables se conservan. La selección se mantiene al actualizar mientras sigan existiendo las mismas instancias. Un contador y los detalles por fila muestran qué acciones han tenido éxito.

Demostración con datos sintéticos; no se finalizaron procesos reales para estas imágenes.

![Graphite: menú contextual](images/process-release-1.27-graphite.png)

[System: menú contextual](images/process-release-1.27-system.png)

## Novedades de 1.26 — límite de potencia y control de temperatura más estable

**Límite de potencia de carga independiente de la temperatura objetivo.** Establezca un límite en vatios antes de la siguiente conexión del control de GPU. **0 = Auto** selecciona el 80 % del límite de potencia actual capturado al conectar, respeta el intervalo de hardware informado por la GPU y conserva un límite ya inferior. Auto utiliza el límite actual capturado, no un perfil fijo de RTX 5090.

**Respuesta térmica nativa más rápida.** El controlador evalúa la temperatura cada **500 ms**, reduce la potencia más deprisa y aplica antes las restricciones de frecuencia compatibles; la recuperación posterior es más lenta. Una lectura desactualizada de la interfaz por sí sola ya no recrea el regulador. La espera RPC está limitada a 3 segundos, el heartbeat de la interfaz se ejecuta cada 4 segundos y el heartbeat nativo caduca a los 20 segundos; al caducar se conservan los límites existentes. Esto no garantiza control indefinido, recuperación de un controlador bloqueado ni protección ante transitorios de la fuente. El control de la segunda GPU sigue siendo experimental.

**Silenciar una vez la alarma actual del MSI MPG Ai1300TS.** Una casilla explícita envía una única orden mediante la función existente **MSIPSU MUTE** de MSI y después se restablece. Requiere la DLL instalada de MSI Center aceptada por la comprobación de hash de la aplicación. No es un silencio permanente; no se ha verificado la reactivación del sonido y un resultado incierto no se reintenta automáticamente. Las protecciones existentes del dispositivo no cambian. No se ha comprobado físicamente que el zumbador quede silenciado.

**Alcance de las pruebas.** En una respuesta escalonada simulada, el modelo alcanzó un mínimo de 400 W a los 10 segundos en vez de 40; es un ejemplo de modelo, no una medición de GPU bajo carga. En la versión 1.26 instalada y en reposo, la lectura confirmó un límite de 460 W a partir del límite capturado de 575 W, conservando el objetivo guardado de 73 °C. Esto confirma la configuración y su lectura, no la eficacia de refrigeración bajo carga real. Las imágenes de interfaz siguientes usan valores sintéticos de demostración.

![Controles de Graphite](images/control-1.26-graphite.png)

[Controles de System](images/control-1.26-system.png)

## Novedades de 1.25 — CPU y RAM en la superposición transparente

**Cinco indicadores en una superposición compacta.** Después de los tres indicadores de GPU, con una pequeña separación, se muestran en porcentaje la utilización de CPU y el uso de RAM física del sistema. **COMP** queda centrado sobre CPU y RAM. El relleno de CPU es verde azulado y el de RAM, verde lima. Se conservan el tamaño y las fuentes de los indicadores de GPU existentes.

**Las mismas lecturas validadas del panel principal.** Los nuevos indicadores reutilizan la telemetría existente de CPU/RAM, sin añadir otro proceso de consulta de hardware. Las lecturas ausentes, inválidas o desactualizadas muestran **—**, en lugar de un cero falso.

**Un solo grupo compartido del equipo con dos GPU.** Con dos tarjetas NVIDIA, COMP aparece una sola vez junto a la superposición de la primera GPU. La segunda conserva su propia superposición de tres indicadores y su posición independiente. El control de la segunda GPU sigue siendo experimental.

Se mantienen el fondo transparente, el contraste automático del texto claro/oscuro, la escala según la altura de pantalla, las posiciones guardadas, el arrastre y el doble clic para abrir la aplicación. Los ejemplos siguientes usan valores sintéticos de demostración.

| Superposición sobre fondo oscuro | Superposición sobre fondo claro |
| --- | --- |
| ![Superposición sobre fondo oscuro](images/overlay-cpu-ram-dark.png) | ![Superposición sobre fondo claro](images/overlay-cpu-ram-light.png) |

[Dos superposiciones de GPU con un único grupo COMP compartido](images/overlay-two-gpus-1.25.png)

## Novedades de 1.24 — inicio del control de GPU

Corregido un problema de ruta de datos protegidos y permisos que podía impedir el inicio del control nativo de GPU desde el Programador de tareas de Windows con un entorno mínimo. Se mantienen las comprobaciones de propietario, acceso y recuperación.

## Novedades de 1.23 — campos numéricos compactos y contraste coherente

**Siete campos numéricos con botones horizontales −/+.** Objetivo de temperatura, umbral de aviso de sobrecalentamiento, objetivo de refrigeración en reposo, porcentaje mínimo de ventiladores, umbral de carga GPU de emergencia, intervalo de actualización y escala del overlay comparten campos compactos con unidades integradas y un fino acento de color. Se conservan la entrada por teclado y los límites dinámicos del modelo, incluidos los límites comunicados por el hardware.

**Entradas coherentes en ambos temas.** Los selectores de idioma, tema y GPU, la búsqueda y el editor de botones rápidos siguen el mismo estilo. System usa fondo blanco y texto oscuro en los campos; Graphite usa fondo oscuro y texto claro. El foco, los estados seleccionado y desactivado y las listas desplegables siguen el tema activo.

**Umbrales configurados más altos, más visibles.** El objetivo de temperatura gradual se muestra en rojo **por encima de 80 °C, desde 81 °C**; el umbral de aviso de sobrecalentamiento, **desde 86 °C**. El color describe el **umbral configurado**, no la temperatura actual de la GPU ni una alarma de temperatura activa. No cambian los algoritmos de control, los valores predeterminados de objetivo/aviso de 78/85 °C ni las preferencias guardadas. Se conservan la recuperación continua, el registro y las etiquetas de corriente máxima de contacto o total del conector de la versión 1.22.

[System — campos claros](images/temperature-fields-light.png) · [Graphite — campos oscuros](images/temperature-fields-dark.png)



## Novedades de 1.22 — recuperación continua, registro y corriente de fuente más clara

**Recuperación continua del control.** Mientras esté activada la recuperación forzada, los intentos comprobados continúan sin límite de cantidad: tras 5, 10, 30 y después cada 60 segundos. La última elección ACTIVADO/DESACTIVADO se conserva durante la parada y el reinicio del controlador. El aviso no modal de pérdida se cierra automáticamente solo cuando la telemetría reciente confirma la recuperación. Se mantienen las comprobaciones de propiedad, cierre del cliente anterior y límites del hardware; esto no proporciona control exclusivo frente a MSI Afterburner u otros reguladores.

**Registro de la aplicación.** Un botón independiente abre los eventos de pérdida, recuperación e intentos de control por GPU, junto con los estados iniciales y cambios de todas las casillas relacionadas con el control. Cada entrada incluye hora UTC y local. La temperatura se registra desde **78 °C**, con los cambios posteriores en grados enteros y el regreso por debajo de 78 °C. El visor muestra hasta 500 eventos de la sesión actual. Los archivos UTF-8 permanecen en `%LOCALAPPDATA%/VRAMDeskJava/logs/application.log`, con rotación a 2 MiB y cinco archivos de respaldo.

**Corriente máxima de contacto o total del conector.** Para cada uno de hasta dos puertos físicos de alimentación GPU de la fuente, la tarjeta muestra el máximo de las corrientes individuales disponibles si se conoce al menos una, incluso con datos incompletos. Si no hay lecturas individuales, muestra la corriente total medida del conector. Las etiquetas distinguen explícitamente **máximo** y **total**. Los sensores desconocidos siguen mostrando —; un cero medido sigue siendo cero. Las ayudas conservan las lecturas individuales y el total disponibles. La corriente de un raíl no sustituye la medición de un conector.

**Actualización desde una instalación antigua 1.9.** Una copia en LocalAppData puede seguir ejecutándose aunque 1.22 esté instalada correctamente en Program Files, mostrando la interfaz antigua sin opciones nuevas. Antes de instalar, salga de la copia antigua mediante el menú de la bandeja; después use el acceso directo actual del menú Inicio y compruebe **v1.22**. Si un acceso directo aún apunta a la carpeta antigua, abra la copia instalada en Program Files y corríjalo. Una ventana antigua abierta no significa que se hayan eliminado las opciones nuevas.


![Registro de la aplicación](images/application-log.png)

## Indicadores de RAM, CPU y fuentes inteligentes/AI

- **RAM del sistema:** memoria física usada/total en GiB, porcentaje de uso, memoria disponible y gráfico de cinco minutos.
- **CPU:** porcentaje total de utilización, número de núcleos físicos e hilos lógicos y una barra de carga por núcleo físico. Solo se muestra la carga de CPU, sin temperatura.
- **Fuentes digitales/inteligentes/AI compatibles por USB:** consultas de solo lectura muestran la potencia de salida medida, cuando se comunica, y las corrientes de hasta dos puertos físicos de alimentación GPU, con seis lecturas de corriente de contactos por puerto cuando existen. Se ha verificado la lectura en **MSI MPG Ai1300TS**. Los valores calculados se identifican por separado; la corriente de un raíl no equivale a la de un conector individual.

La supervisión de la fuente tiene una casilla independiente y está **desactivada por defecto**. Si está desactivada o no se detecta una fuente compatible, su tarjeta se oculta y las demás ocupan el ancho sin dejar un espacio vacío. Tras detectar una fuente, las lecturas temporalmente no disponibles mantienen su tarjeta con guiones.

Con dos GPU NVIDIA, RAM, CPU y fuente son indicadores compartidos que aparecen una sola vez. Una etiqueta «AI» u otro nombre comercial no garantiza compatibilidad: depende del modelo y del protocolo. Consulte [compatibilidad de fuentes](docs/psu-compatibility.md). La imagen utiliza valores sintéticos de demostración, no resultados de mediciones de hardware.

![RAM, CPU e indicadores opcionales de la fuente](images/with-psu-strip.png)

[Sin fuente: otras tarjetas ampliadas](images/without-psu-strip.png)

### ¿Qué fuentes son compatibles?

| Modelos / identidad cualificada | Datos y validación |
| --- | --- |
| MSI MPG Ai1300TS PCIE5 / Ai1600TS PCIE5 | Ai1300TS: sensores verificados en hardware, W medidos y dos puertos con seis corrientes de contactos cada uno. Ai1600TS: lector implementado y protocolo cualificado; sin prueba física. |
| Corsair HX750i, HX850i, HX1000i, HX1200i, HX1500i; RM650i, RM750i, RM850i, RM1000i | W de salida medidos; sin corriente por puerto GPU. Lector implementado y pruebas sintéticas superadas; validación física pendiente. Solo las identidades USB de la lista completa. |
| Thermaltake DPS G / iRGB PLUS | Solo 264A:2329. Salida ≈W calculada con voltaje × corriente de raíles; sin corriente por puerto GPU. Pruebas sintéticas superadas; validación física pendiente. |
| NZXT E500 / E650 / E850 | Lector parcial adicional: sensores de raíles; sin salida total medida ni corrientes físicas de puertos para la tarjeta PSU. Pruebas sintéticas superadas; no es soporte completo de la tarjeta. |

Solo investigación: be quiet! Dark Power Pro 14 IO 1300W/1600W no tiene adaptador en 1.21. Seasonic y ASUS no tienen lector cualificado en 1.21. La etiqueta «AI» no garantiza compatibilidad.

## Novedades de 1.21 — fuente de alimentación opcional y contraste automático

**Diseño opcional.** Si la supervisión está desactivada o no se detecta una fuente compatible, su tarjeta se oculta y las demás aprovechan el ancho disponible, sin dejar un espacio vacío. Una vez detectada la fuente, si las lecturas dejan de estar disponibles temporalmente, su tarjeta permanece con guiones.

**Panel más compacto.** Se ha retirado la tarjeta «Tiempo con VRAM > 50 %» de las vistas de una y dos GPU. Se conservan la clasificación de aplicaciones de 30 días y el historial guardado.

**La supervisión de la fuente está desactivada de forma predeterminada.** Una casilla independiente añade una tarjeta con la potencia de salida disponible y la corriente de hasta dos conectores reales de alimentación de GPU. Los datos ausentes o antiguos muestran —; las corrientes de los raíles no se presentan como corrientes de conectores individuales. El componente protegido de solo lectura se instala con la configuración UAC única de la aplicación y no adquiere el control de la GPU.

**La compatibilidad depende del modelo.** Se verificó la lectura en MSI MPG Ai1300TS. Ai1600TS está cualificada por su protocolo. Algunos Corsair HXi/RMi, Thermaltake DPS G/iRGB PLUS y, adicionalmente, NZXT E superaron pruebas sintéticas; queda pendiente la validación física. Corsair aporta vatios medidos, el total de Thermaltake se marca como calculado y NZXT aporta raíles sin inventar un total. Se investigó be quiet! Dark Power Pro 14 IO; no hay lector cualificado para Seasonic OptiGuard ni ASUS. No se declara compatibilidad universal con seis marcas. Véase [compatibilidad de fuentes](docs/psu-compatibility.md).

**El contraste automático del texto está activado por defecto.** El texto se adapta al fondo; desactive la opción para elegir manualmente texto claro u oscuro. Se conservan la transparencia, indicadores compactos, dos superposiciones NVIDIA independientes, doble clic para abrir la ventana, posiciones y colores/sonidos de temperatura.

Las capturas en grafito utilizan datos sintéticos, incluidos los de la fuente. Se mantienen los ajustes GPU, acciones de procesos, modos de emergencia y preferencias guardadas.


Dos GPU NVIDIA: con datos de la fuente / sin fuente compatible.

![Con datos de la fuente](images/dual-with-psu.png)

![Sin fuente compatible](images/dual-without-psu.png)

## 1.20.1

Haga doble clic en el indicador para abrir la ventana principal.

## 1.20 — Monitor flotante de GPU

Monitor compacto y transparente sobre las ventanas normales de Windows, sin panel de fondo. Una superposición independiente de ≈164 × 114 píxeles físicos por GPU NVIDIA; hasta dos tarjetas. Posición independiente guardada, bloqueo, escala y contraste ajustables. Monitor oculto por defecto; sonido activado por defecto y desactivable por separado. Utiliza la telemetría existente sin control adicional de GPU.

Uso de VRAM y carga de GPU; temperatura: ≤40 verde, 41–75 amarillo, 76–81 naranja, 82–86 rojo, ≥87 parpadeo. Sonido desde 88 °C.

![ Monitor flotante de GPU ](images/floating-monitor-dark.png)



Datos sintéticos de demostración y estados simulados de los reguladores. Ambas opciones de emergencia están DESACTIVADAS en cada inicio. La recuperación está ACTIVADA para ajustes nuevos; se respeta la desactivación guardada.


> **Control de GPU:** El control de los parámetros de temperatura de la GPU requiere una confirmación UAC al instalar el componente de control. Después, activar el control de temperatura y la refrigeración no genera nuevas solicitudes UAC. La supervisión por sí sola no requiere UAC.

> **Control simultáneo de GPU:** El control de los parámetros de temperatura de la GPU puede entrar en conflicto con otros programas que cambien al mismo tiempo la potencia, las frecuencias o la velocidad de los ventiladores, como MSI Afterburner. Utilice un único controlador activo para estos ajustes. La advertencia se refiere a cambios simultáneos, no a la supervisión pasiva.


## Novedades de 1.19: adaptación por dispositivo para NVIDIA RTX 30, 40 y 50

**Límites reales del dispositivo, no una potencia fija.** Cada sesión consulta los límites de potencia de su GPU y guarda el límite inicial como techo de sesión y referencia de restauración, en lugar del valor de fábrica. Adquirir la sesión no escribe inicialmente potencia ni frecuencia. Los cambios de potencia se escalan al **1% del valor inicial de sesión por segundo**, dentro de los límites consultados y del techo de sesión. Los ajustes de frecuencia son relativos a un intervalo compatible validado.

**Solo controles disponibles.** Si el control de frecuencia no está admitido, sigue disponible la regulación compatible solo por potencia. Una temperatura válida permite ese modo aunque la utilización GPU sea desconocida. Se bloquea un objetivo superior al límite térmico de hardware comunicado; los límites ausentes siguen siendo desconocidos. Las funciones incompatibles permanecen visibles como no disponibles. La recuperación de ventiladores es independiente de la del cliente de potencia. BIOS, OEM, controlador y restricciones del portátil pueden variar las capacidades; cada GPU se evalúa por separado.

**Las referencias no son órdenes de control.** La [referencia RTX 30 y posteriores](docs/nvidia-rtx30-plus/README.md) y el [CSV UTF-8](docs/nvidia-rtx30-plus/REFERENCE-GPUS.csv) incluyen **45 grupos de modelos/variantes: 27 de sobremesa y 18 de portátil**. Son grupos documentales, no 45 pruebas de hardware; las potencias publicadas y el TGP no son preajustes ejecutables. La fila RTX 3060 Ti de 200 W corresponde a la especificación de referencia, no a todas las variantes GDDR6X u OEM.

**Área CPU compacta con dos GPU.** El borde inferior de la tarjeta CPU se alinea con el panel contiguo de refrigeración en reposo, por encima de las filas de emergencia y recuperación. La RAM permanece arriba; siguen visibles la carga CPU y las barras de núcleos físicos. La vista de seis tarjetas para una GPU no cambia.

## Novedades de 1.18: utilización de CPU y espacio más claro para dos GPU

**Carga de CPU junto a la RAM del sistema.** La tarjeta CPU muestra utilización total, número de núcleos físicos e hilos lógicos y una barra de utilización instantánea por núcleo físico. Cada barra agrupa los hilos lógicos de su núcleo; el porcentaje global se pondera por procesadores lógicos. Las mediciones integradas de Windows no necesitan UAC adicional, controladores ni otra aplicación de supervisión. Las lecturas ausentes, inválidas o de más de seis segundos muestran **—** y barras de núcleo no disponibles.

**Una GPU: seis tarjetas a 1200×900.** Las cuatro tarjetas GPU, la RAM y la carga de CPU permanecen visibles juntas. **Dos GPU NVIDIA: mínimo 1920×1050.** Cada GPU tiene su bloque 2×2 de cuatro tarjetas, mediciones alineadas y todos sus controles. Separadores verticales finos delimitan las áreas GPU y la columna compartida de la derecha: RAM arriba y una tarjeta CPU más alta debajo. RAM y CPU aparecen una sola vez y no dependen de la selección de GPU. El control de la segunda GPU sigue siendo experimental.

Los tres indicadores de ventilador siguen visibles mediante el ajuste a otra línea cuando falta espacio. La lógica de control de ventiladores no cambia. Se conservan los botones rápidos compactos, la legibilidad de los procesos y todos los ajustes anteriores.

## Novedades de 1.17: RAM del sistema de un vistazo

Una quinta tarjeta **RAM del sistema** muestra memoria física usada/total en GiB, porcentaje de uso, memoria disponible y un gráfico de cinco minutos. El total corresponde a la RAM física utilizable por Windows; es memoria del sistema, separada de la VRAM y del límite de memoria comprometida con el archivo de paginación.

Las lecturas de RAM corresponden a todo el equipo y no dependen de la GPU seleccionada. Con dos paneles NVIDIA, el principal tiene cinco tarjetas y el secundario conserva sus cuatro tarjetas GPU; la RAM aparece una sola vez. Los controles GPU existentes siguen disponibles.

La RAM se actualiza con el intervalo existente y no requiere UAC. Las lecturas ausentes, inválidas o de más de seis segundos muestran **—**, dejando un hueco en el gráfico en lugar de un valor inventado.

## Novedades de 1.16: recuperación más fiable y minimización opcional en la bandeja

**La recuperación del control empieza activada en ajustes nuevos o sin este parámetro.** Se guarda por GPU y respeta una desactivación explícita anterior. La reconexión se dirige a la misma tarjeta, con pausas y finalización confirmada del cliente anterior. No concede control exclusivo frente a MSI Afterburner u otros reguladores.

**Elija cómo minimizar la ventana.** «Minimizar en la bandeja» está activado por defecto. Desactívelo para minimizar normalmente en la barra de tareas de Windows. La elección se guarda; el inicio con Windows sigue siendo independiente.

**Comunicación más fiable y estado más claro.** El plazo de las solicitudes Java pasa a 7 segundos para cubrir la ventana de respuesta de 6 segundos del canal nativo con un margen. El watchdog nativo empieza después de adquirir correctamente la GPU; mantiene su protección de 6 segundos. Los errores y datos antiguos ya no se muestran como recientes: se ocultan las RPM obsoletas y se distinguen los tiempos de espera de los cambios externos confirmados. Un registro local limitado conserva errores y metadatos de respuestas lentas sin secretos de conexión.

## Novedades de 1.15: paneles NVIDIA independientes y recuperación del control

Dos GPU NVIDIA compatibles tienen métricas propias, cuatro gráficos por GPU y ajustes independientes. **El control de la segunda GPU NVIDIA es experimental.** Una NVIDIA junto con AMD/Intel utiliza un panel NVIDIA. El selector GPU filtra la lista compartida de procesos y el historial; no cambia el destino de los reguladores.

**Los cuatro botones rápidos compactos siguen en una fila horizontal.** El menú común `⋮` permite asignar/reasignar, renombrar y borrar cada espacio, incluso si el destino ha desaparecido. El nombre personalizado se cambia sin volver a vincular; el texto se adapta al ancho y la ayuda conserva el nombre completo. Se mantienen las comprobaciones exactas de PID, hora de creación y ruta.

**La pérdida del control muestra una advertencia y un reintento manual. En 1.16 la recuperación está ACTIVADA en ajustes nuevos o sin el parámetro y se guarda por GPU; se respeta la desactivación explícita guardada.** Usa intervalos de 5/10/30/60 segundos, finalización confirmada del cliente anterior y datos recientes de la misma GPU. Las comprobaciones nativas de lease, propiedad, lectura y seguridad siguen siendo obligatorias. No puede bloquear exclusivamente MSI Afterburner u otro regulador. Ambas opciones de emergencia están DESACTIVADAS en cada inicio.

Verificado para 1.15: **2262 comprobaciones UI**, **215 nativas**, **61 de ciclo de vida/I/O de clientes**, **48 de recuperación**, **167 archivos** y **93 clases Java**. Mínimo: una GPU **1200×900**, dos paneles **1600×950**. Se conservan el cierre con consentimiento en el instalador y el inicio final marcado por defecto de 1.14.

![NVIDIA GPU panels — demonstration](images/dual-gpu-graphite.png)

## Novedades de 1.14

**1.12 – Graphite Studio:** La interfaz compacta muestra todos los 17 ajustes y doce acciones principales a 1200×900, con siete columnas, seis filas de procesos, cuatro gráficos y el historial Top 10. Los nombres de procesos usan 14 pt en negrita y alto contraste. Los perfiles nuevos usan Graphite; se conserva una selección explícita guardada de System o Graphite.

**1.13 – histéresis visible:** Se muestra el margen fijo de 4 °C. La explicación dinámica incluye ejemplos como 32→36 °C y 35→39 °C. Este cambio no modifica el algoritmo de refrigeración.

**1.14 – actualización y apertura:** Si sigue abierta la instancia JVM propia y verificada, el instalador pregunta Sí/No/Cancelar antes de cerrarla. Utiliza Windows Restart Manager con flags 0, sin forzar la terminación, y espera el cierre normal de los controladores y la liberación de archivos. No, rechazo, espera agotada o archivos bloqueados impiden actualizar. La instalación silenciosa no cierra aplicaciones automáticamente.

«Abrir VRAM GPU Desk al terminar» está **marcado por defecto** y puede desmarcarse. Un lanzador fijo permite iniciar con token Medium del mismo usuario; si ese contexto no está disponible, abra el acceso directo normal del menú Inicio. Se conserva la elección independiente de inicio con Windows.

Se verificaron 107 comprobaciones RM, 17 del lanzador y nueve casos de integración Pascal, además de los 166 archivos, 88 clases Java y arranques del paquete en rutas Unicode.

## Funciones

- Muestra VRAM física ocupada/libre, uso y temperatura GPU con gráficos históricos compactos.
- Enumera aplicaciones y servicios locales que usan memoria GPU, con búsqueda, ordenación y filtro opcional **más de 0,5 GiB**.
- Muestra las diez aplicaciones principales y «Otras» como porcentajes normalizados de las lecturas de memoria de procesos de los últimos 30 días observados. Suman 100 %; representan lecturas históricas, no un desglose aditivo de VRAM física.
- Exporta CSV UTF-8 a una ruta local elegida.
- Permite guardar la elección entre minimizar en la bandeja y en la barra de tareas de Windows, restaura la ventana existente al ejecutarlo de nuevo y ofrece inicio opcional con Windows.
- Ofrece temas del sistema y grafito oscuro, doce idiomas y actualización de 1–5 segundos, por defecto 2 segundos.
- Control térmico suave opcional mediante límites admitidos de potencia y frecuencia del núcleo. La protección es independiente del refresco de interfaz.
- Refrigeración en reposo, RPM e iconos animados. Los ajustes nuevos solicitan control térmico y refrigeración en reposo activados; se conserva una desactivación manual guardada. Solo muestra control activo tras confirmar la conexión.
- Puede avisar cuando la temperatura permanece estrictamente por encima del umbral elegido de 75–92 °C al menos diez segundos. Los picos breves no generan avisos.
- Opción de emergencia independiente, inicialmente desactivada, para la aplicación seleccionada expresamente. Cerrar/terminar puede perder trabajo sin guardar; se excluyen procesos protegidos o no verificables.


## Cuatro botones de acción rápida

Asigne **Cerrar aplicación** o **Terminar proceso** a uno de los cuatro botones y cambie la asignación mediante el menú `⋮` adyacente. Cada vínculo identifica únicamente la instancia seleccionada por PID, hora de creación y ruta del ejecutable. Cuando termina, no se selecciona automáticamente otro proceso ni un PID reutilizado.

El botón configurado actúa con un clic **sin confirmación adicional**. Puede perderse trabajo sin guardar. Se conservan las comprobaciones nativas de procesos protegidos, críticos o no verificables. La opción de emergencia separada empieza desactivada y mantiene su comportamiento para la aplicación elegida.

![VRAM GPU Desk — tema del sistema](images/dashboard-system.png)

## Emergencia: terminar procesos con alta carga GPU — 1.11

Una opción **separada y desactivada en cada inicio** puede terminar los procesos accesibles con alta carga de la GPU seleccionada cuando la temperatura permanece estrictamente por encima del umbral de sobrecalentamiento durante al menos **diez segundos**. El límite de carga es **20 % por defecto**, ajustable entre **10 y 100 %**; cada proceso debe mantener esa carga al menos **tres segundos**. Se mide su motor GPU más ocupado, **no la cantidad de VRAM**.

**Advertencia: puede terminar tanto aplicaciones necesarias como no deseadas y perder trabajo sin guardar.** Actúa una sola vez y se desactiva después del intento. Para otro intento debe activarse expresamente de nuevo. No puede activarse sin datos de carga de procesos confirmados y un sensor válido; los datos desconocidos o antiguos no autorizan una terminación.

Se vincula una GPU inequívoca y se vuelven a comprobar temperatura e identidad antes de actuar. PID, hora de creación, ruta EXE y el mismo identificador de proceso impiden seleccionar automáticamente un PID reutilizado. Se omiten componentes protegidos de Windows/NVIDIA, procesos críticos o no verificables y la propia herramienta. No termina árboles de procesos, no detiene servicios ni solicita más privilegios. La opción de emergencia existente para una aplicación seleccionada permanece independiente. Es una medida adicional, no una garantía contra daños GPU.

Comprobado en 1.11: 40 pruebas CPU nativas con terminaciones simuladas, 256 comprobaciones Java/catálogos/guardas, 673 comprobaciones de interfaz en 48 casos de doce idiomas y dos temas, lectura de contadores PDH reales, revisión nativa independiente, los 164 archivos y hashes de brokers, instalación/desinstalación aislada y arranque empaquetado con Java incluida en rutas Unicode.

## Objetivos de temperatura e histéresis

Umbrales distintos de parada/reinicio y esperas breves evitan cambios frecuentes ante pequeñas fluctuaciones.

| Ajuste | Comportamiento real | Motivo |
|---|---|---|
| Objetivo en reposo, **32 °C** por defecto, ajustable 28–40 °C | Tras tres segundos a 32 °C o menos en reposo, vuelve al modo AUTO del firmware. Reinicia a 36 °C, objetivo +4 °C. Con objetivo 35 °C, reinicia a 39 °C. | La histéresis de 4 °C evita arranques/paradas repetidos. El firmware AUTO decide si detener totalmente los ventiladores. |
| Reposo/carga | Hasta 10 % de uso GPU permite reposo; desde 15 % aplica la curva de carga. Entre 11–14 % conserva la clasificación anterior. Uso desconocido mantiene la refrigeración. | Evita alternar por pequeñas variaciones. |
| Objetivo térmico suave, 70–88 °C | Potencia y frecuencia cambian gradualmente según la tendencia térmica. La temperatura puede quedar por debajo o superar brevemente el objetivo. | Inercia, sensores y límites del controlador impiden un techo exacto. Es un objetivo de regulación, no un corte de emergencia. |
| Aviso de sobrecalentamiento | Lectura estrictamente superior al umbral al menos diez segundos. | Suprime picos breves. |

La temperatura de reposo **no** es el límite bajo carga sostenida. Ambiente, firmware y controlador afectan la temperatura alcanzable y los ventiladores. No utilice reguladores de ventilación o frecuencia competidores a la vez sobre la misma tarjeta.

## Hardware y requisitos

Para NVIDIA GeForce **RTX 30 / 40 / 50**. Supervisión y controles dependen de GPU y controlador; las funciones no compatibles quedan no disponibles, sin simularlas.

Windows 10/11 x64, .NET Framework 4.8 y controlador NVIDIA compatible. Java viene incluido, sin instalación separada. El usuario Windows conectado debe ser administrador con token de escritorio filtrado normal. El instalador solicita UAC una vez y coloca el componente en una carpeta Program Files fija y protegida; no admite credenciales de otro administrador. Una tarea protegida de Windows inicia el controlador compartido bajo demanda, con un lanzador fijo y comunicación local tipada. El canal instalado está diseñado para iniciar control sin más UAC; si no se autentica, queda no disponible sin intentar otra elevación.

No se restringen versiones ni hashes DLL por listas de autorización. NVML del sistema debe superar firma Windows sin conexión con firmante NVIDIA Corporation verificado, rutas seguras y API necesarias. Actualizar el driver no requiere añadir versión/hash. Puede fallar si faltan datos locales de confianza; la aplicación no descarga certificados ni controladores.

## Instalación y privacidad

1. Descargue el instalador y compare SHA-256 con [SHA256SUMS.txt](SHA256SUMS.txt).
2. Ejecute normalmente desde la cuenta administradora conectada y acepte UAC. Si hay una instancia propia abierta, elija si permite su cierre normal. El instalador espera el cierre de los controladores y archivos libres; No, rechazo, timeout o bloqueos impiden actualizar. La carpeta protegida es fija.
3. Mantenga marcado el lanzamiento al terminar o desmárquelo. Si no existe un contexto Medium adecuado, abra el acceso directo normal del menú Inicio. Seleccione GPU y compruebe el estado confirmado. Los ajustes son locales y se conservan las desactivaciones. Este lanzamiento no activa el inicio con Windows.

Usa interfaces locales Windows/GPU. No incorpora envíos de telemetría, inferencia en la nube, actualizador ni descargas de modelos en ejecución. CSV, historial y ajustes permanecen locales. Esto **no** garantiza aislamiento de red del sistema ni comportamiento de drivers externos, diagnóstico Windows o sincronización.

El instalador no está firmado. Se distribuyen binarios compilados; **el código fuente de la aplicación no se publica en este repositorio**. El bytecode Java no está cifrado ni garantiza resistencia a descompilación. Se conservan licencias del runtime externo.

Las capturas usan datos sintéticos y estado de control simulado. Ilustran la interfaz, no demuestran funcionamiento o rendimiento del hardware.

## Cambios en 1.10

- Cuatro botones configurables vinculados a una instancia para cerrar/terminar con un clic, reasignables, conservando comprobaciones nativas.
- Descripciones pequeñas y gráficos aumentados de 35 a 55 píxeles; conserva el icono de bandeja de alto contraste.
- Instalación única del componente protegido con UAC. Ajustes nuevos de temperatura/reposo activos; conserva desactivaciones manuales guardadas.
- Corrección conservadora de alias: excluye alias confirmados de pantalla indirecta sin renderizado, sin fusionar GPU físicas distintas por nombre o memoria.
- Repara instalaciones incompletas seguras e informa fase, código y HRESULT concretos si falla el componente.
- Conserva temas, doce idiomas, historial local, CSV UTF-8, identidad GPU y políticas de arrendamiento, vigilancia y restauración.

Verificado: 48 casos aislados de interfaz en doce idiomas y dos temas, iconos, valores iniciales, vínculos/ejecución de botones, comprobaciones reales de tokens CLR, rutas Unicode, los 163 archivos y hashes de brokers incluidos, instalación/desinstalación aislada y registro real elevado de tareas temporales con lectura XML/DACL, reversión y limpieza. Las tareas **no se ejecutaron**; el ensayo no llamó tareas de producción.

Las capturas son sintéticas con control simulado.

## Licencia

El uso no comercial es gratuito bajo [PolyForm Noncommercial 1.0.0](LICENSE.md), respetando sus condiciones y avisos obligatorios. El uso comercial requiere un permiso independiente. No es una licencia de código abierto; el código fuente de la aplicación no se publica. Las licencias del runtime de terceros no cambian.


![GPU × 2](images/dual-floating-monitors-dark.png)

[Fondo claro](images/floating-monitor-light.png) · [GPU × 2](images/dual-floating-monitors-light.png)

**1080p → ≈122 × 86 px · 1440p → ≈164 × 114 px · 2160p / 4K → ≈245 × 171 px**

## Apoyar el proyecto

Si VRAM GPU Desk le resulta útil, puede [apoyar voluntariamente su desarrollo](https://github.com/2018-spec-fdsds/multiroute-downloader/blob/main/docs/support.md).

<img src="images/support-usdt-erc20.png" width="160" alt="QR code">

Escanee el código QR con una cartera compatible.
