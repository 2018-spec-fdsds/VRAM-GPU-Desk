# VRAM GPU Desk 2.0

## Novedades de 2.0 — panel Turbo

El panel **Turbo** combina indicadores de uso de VRAM, carga de la GPU y temperatura con minigráficos. Cada ventilador tiene su propio icono y una lectura en RPM.

**Una o dos tarjetas NVIDIA.** Consulta los valores actuales y su evolución mientras ajustas la refrigeración en la misma ventana. Cada tarjeta tiene sus propios indicadores y ajustes. Los datos de la RAM, la CPU y la fuente de alimentación opcional aparecen una sola vez.

**Corriente en los conectores de la fuente.** En fuentes compatibles como la MSI MPG Ai1300TS, el panel muestra la corriente más alta entre los pines o, si no hay datos por pin, la corriente total del conector. A **12 A** aparece una llama naranja. Al superar los **12 A**, la llama y las cifras se vuelven rojas. Esta indicación visual mantiene intactos los límites y las protecciones del equipo.

_Las capturas muestran valores simulados._

![Una tarjeta NVIDIA · Graphite](images/turbo-2.0-graphite.png)

[Una tarjeta NVIDIA · System](images/turbo-2.0-system.png)

![Dos tarjetas NVIDIA · Graphite](images/turbo-2.0-dual.png)

[Windows x64 EXE](downloads/VRAM-GPU-Desk-2.0-Setup-x64.exe) · [ZIP](downloads/VRAM-GPU-Desk-2.0-Installer.zip)

# VRAM GPU Desk 1.29.1

## Novedades de 1.29.1 — duración con fechas reales de procesos Windows

**Corregidos los tiempos de procesos reales.** El analizador acepta ahora el formato de fecha Microsoft/.NET devuelto por el asistente de Windows, además de marcas ISO. Antes, una fecha de creación válida de Windows podía aparecer como **—** en la columna de tiempo.

Se mantienen las reglas: los procesos ya activos al iniciar VRAM se cuentan desde ese inicio; los posteriores, desde su creación. Siguen las horas y minutos, la ordenación numérica y las actualizaciones sin reinicio del contador. Se conservan el formato nativo de identidad y las acciones sobre procesos.

Demostración sintética de la columna corregida, con potencia de la fuente y corrientes de los conectores activadas.

**Comparar instancias de una misma aplicación.** Para las iniciadas durante la sesión actual de VRAM, una duración mayor ayuda a identificar cuál empezó antes. Si ambas ya estaban activas antes de abrir VRAM, los tiempos mostrados son iguales y no permiten conocer su orden real de inicio.

![Graphite — 1.29.1](images/process-runtime-1.29.1-graphite.png)

[System — 1.29.1](images/process-runtime-1.29.1-system.png)

[Windows x64 EXE](downloads/VRAM-GPU-Desk-1.29.1-Setup-x64.exe) · [ZIP](downloads/VRAM-GPU-Desk-1.29.1-Installer.zip)

# VRAM GPU Desk 1.29

## Novedades de 1.29 — tiempo de ejecución en la lista de procesos GPU

**Horas y minutos para cada proceso.** Una columna independiente muestra el tiempo de cada aplicación o proceso de servicio durante esta sesión de VRAM. Los procesos que ya estaban activos se cuentan desde el inicio de VRAM; los posteriores, desde su propia creación.

**Identidad del proceso y ordenación numérica.** Actualizar, filtrar u ordenar no reinicia el contador. Los PID reutilizados se distinguen por la identidad del proceso; un mismo proceso en varias GPU comparte el tiempo. Reiniciar VRAM inicia un nuevo cómputo. Si la fecha de creación falta o es inválida, aparece **—**.

Para los servicios se muestra el tiempo de su proceso, no un temporizador independiente de un servicio reiniciado dentro de un host compartido. Se conservan el controlador unificado de 1.28, la liberación forzada de varias filas y los botones rápidos configurables. El cierre forzado puede perder trabajo sin guardar.

Demostración sintética: columna de tiempo y tarjeta de fuente activada con potencia y corrientes de ambos conectores.

![Graphite — 1.29](images/process-runtime-1.29-graphite.png)

[System — 1.29](images/process-runtime-1.29-system.png)

[Windows x64 EXE](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.29/VRAM-GPU-Desk-1.29-Setup-x64.exe) · [ZIP](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.29/VRAM-GPU-Desk-1.29-Installer.zip)

# VRAM GPU Desk 1.28

## Novedades de 1.28 — controlador unificado y eliminación de duplicados

**Un controlador para los módulos de gestión.** `VRAM-Desk-Control.exe` reúne temperatura, ventiladores, sensores de la fuente y estado local de licencia. Se eliminan cuatro EXE cliente; sus canales independientes pasan al Probe existente. La interfaz Java inicia sin el proceso adicional del empaquetador (`win.norestart=true`).

**De 15 a 4 procesos en el sistema instalado.** Con una GPU NVIDIA y todos los módulos se confirmaron interfaz, Probe, ControlTask y Control. El controlador único no significa que toda la aplicación utilice un solo proceso de Windows. Las cuatro tareas anteriores se migran, tras verificarlas, a una tarea Control.

Se conservan las comprobaciones de ruta, hash, identidad del proceso y ACL, y la recuperación del control. Se probaron dos sesiones GPU y fallos de conexión mediante canales aislados y modelos; el control de la segunda GPU sigue siendo experimental. Se mantienen la selección múltiple y las acciones rápidas de 1.27.

Las imágenes muestran la interfaz actual con valores sintéticos. El número real de procesos se comprobó por separado en el sistema instalado.

![Graphite — 1.28](images/control-processes-1.28-graphite.png)

[System — 1.28](images/control-processes-1.28-system.png)

[Windows x64 EXE](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.28/VRAM-GPU-Desk-1.28-Setup-x64.exe) · [ZIP](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.28/VRAM-GPU-Desk-1.28-Installer.zip)

# VRAM GPU Desk 1.27

## Novedades de 1.27 — liberar varios procesos desde el menú contextual

**Varias filas, una acción.** Seleccione una o varias filas con Ctrl/Shift y elija «Forzar descarga de la memoria» con el botón derecho. La acción comienza inmediatamente, sin confirmación. Puede perderse el trabajo no guardado.

**Instancias exactas y servicios compatibles.** Se finalizan las instancias de proceso seleccionadas. Los servicios compatibles con proceso propio se detienen mediante el administrador de servicios de Windows; el éxito solo se confirma cuando termina la instancia original. Los procesos protegidos del sistema y los hosts de servicios compartidos permanecen protegidos. Windows y el controlador pueden liberar la VRAM después, por lo que la cifra no tiene que bajar al instante.

**Tabla más compacta y resultados claros.** Se eliminan los cuatro botones de acción anteriores bajo la tabla; los botones rápidos configurables se conservan. La selección se mantiene al actualizar mientras sigan existiendo las mismas instancias. Un contador y los detalles por fila muestran qué acciones han tenido éxito.

Demostración con datos sintéticos; no se finalizaron procesos reales para estas imágenes.

![Graphite: menú contextual](images/process-release-1.27-graphite.png)

[System: menú contextual](images/process-release-1.27-system.png)

[Windows x64 EXE](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.27/VRAM-GPU-Desk-1.27-Setup-x64.exe) · [ZIP](https://github.com/2018-spec-fdsds/VRAM-GPU-Desk/releases/download/v1.27/VRAM-GPU-Desk-1.27-Installer.zip)

# VRAM GPU Desk 1.26

## Novedades de 1.26 — límite de potencia y control de temperatura más estable

**Límite de potencia de carga independiente de la temperatura objetivo.** Establezca un límite en vatios antes de la siguiente conexión del control de GPU. **0 = Auto** selecciona el 80 % del límite de potencia actual capturado al conectar, respeta el intervalo de hardware informado por la GPU y conserva un límite ya inferior. Auto utiliza el límite actual capturado, no un perfil fijo de RTX 5090.

**Respuesta térmica nativa más rápida.** El controlador evalúa la temperatura cada **500 ms**, reduce la potencia más deprisa y aplica antes las restricciones de frecuencia compatibles; la recuperación posterior es más lenta. Una lectura desactualizada de la interfaz por sí sola ya no recrea el regulador. La espera RPC está limitada a 3 segundos, el heartbeat de la interfaz se ejecuta cada 4 segundos y el heartbeat nativo caduca a los 20 segundos; al caducar se conservan los límites existentes. Esto no garantiza control indefinido, recuperación de un controlador bloqueado ni protección ante transitorios de la fuente. El control de la segunda GPU sigue siendo experimental.

**Silenciar una vez la alarma actual del MSI MPG Ai1300TS.** Una casilla explícita envía una única orden mediante la función existente **MSIPSU MUTE** de MSI y después se restablece. Requiere la DLL instalada de MSI Center aceptada por la comprobación de hash de la aplicación. No es un silencio permanente; no se ha verificado la reactivación del sonido y un resultado incierto no se reintenta automáticamente. Las protecciones existentes del dispositivo no cambian. No se ha comprobado físicamente que el zumbador quede silenciado.

**Alcance de las pruebas.** En una respuesta escalonada simulada, el modelo alcanzó un mínimo de 400 W a los 10 segundos en vez de 40; es un ejemplo de modelo, no una medición de GPU bajo carga. En la versión 1.26 instalada y en reposo, la lectura confirmó un límite de 460 W a partir del límite capturado de 575 W, conservando el objetivo guardado de 73 °C. Esto confirma la configuración y su lectura, no la eficacia de refrigeración bajo carga real. Las imágenes de interfaz siguientes usan valores sintéticos de demostración.

EXE para Windows x64 (`VRAM-GPU-Desk-1.26-Setup-x64.exe`) · ZIP del instalador (`VRAM-GPU-Desk-1.26-Installer.zip`)

![Controles de Graphite](images/control-1.26-graphite.png)

[Controles de System](images/control-1.26-system.png)

# VRAM GPU Desk 1.25

## Novedades de 1.25 — CPU y RAM en la superposición transparente

**Cinco indicadores en una superposición compacta.** Después de los tres indicadores de GPU, con una pequeña separación, se muestran en porcentaje la utilización de CPU y el uso de RAM física del sistema. **COMP** queda centrado sobre CPU y RAM. El relleno de CPU es verde azulado y el de RAM, verde lima. Se conservan el tamaño y las fuentes de los indicadores de GPU existentes.

**Las mismas lecturas validadas del panel principal.** Los nuevos indicadores reutilizan la telemetría existente de CPU/RAM, sin añadir otro proceso de consulta de hardware. Las lecturas ausentes, inválidas o desactualizadas muestran **—**, en lugar de un cero falso.

**Un solo grupo compartido del equipo con dos GPU.** Con dos tarjetas NVIDIA, COMP aparece una sola vez junto a la superposición de la primera GPU. La segunda conserva su propia superposición de tres indicadores y su posición independiente. El control de la segunda GPU sigue siendo experimental.

Se mantienen el fondo transparente, el contraste automático del texto claro/oscuro, la escala según la altura de pantalla, las posiciones guardadas, el arrastre y el doble clic para abrir la aplicación. Los ejemplos siguientes usan valores sintéticos de demostración.


| Superposición sobre fondo oscuro | Superposición sobre fondo claro |
| --- | --- |
| ![Superposición sobre fondo oscuro](images/overlay-cpu-ram-dark.png) | ![Superposición sobre fondo claro](images/overlay-cpu-ram-light.png) |

[Dos superposiciones de GPU con un único grupo COMP compartido](images/overlay-two-gpus-1.25.png)

# VRAM GPU Desk 1.24

## Novedades de 1.24 — inicio del control de GPU

Corregido un problema de ruta de datos protegidos y permisos que podía impedir el inicio del control nativo de GPU desde el Programador de tareas de Windows con un entorno mínimo. Se mantienen las comprobaciones de propietario, acceso y recuperación.


# VRAM GPU Desk 1.23

## Novedades de 1.23 — campos numéricos compactos y contraste coherente

**Siete campos numéricos con botones horizontales −/+.** Objetivo de temperatura, umbral de aviso de sobrecalentamiento, objetivo de refrigeración en reposo, porcentaje mínimo de ventiladores, umbral de carga GPU de emergencia, intervalo de actualización y escala del overlay comparten campos compactos con unidades integradas y un fino acento de color. Se conservan la entrada por teclado y los límites dinámicos del modelo, incluidos los límites comunicados por el hardware.

**Entradas coherentes en ambos temas.** Los selectores de idioma, tema y GPU, la búsqueda y el editor de botones rápidos siguen el mismo estilo. System usa fondo blanco y texto oscuro en los campos; Graphite usa fondo oscuro y texto claro. El foco, los estados seleccionado y desactivado y las listas desplegables siguen el tema activo.

**Umbrales configurados más altos, más visibles.** El objetivo de temperatura gradual se muestra en rojo **por encima de 80 °C, desde 81 °C**; el umbral de aviso de sobrecalentamiento, **desde 86 °C**. El color describe el **umbral configurado**, no la temperatura actual de la GPU ni una alarma de temperatura activa. No cambian los algoritmos de control, los valores predeterminados de objetivo/aviso de 78/85 °C ni las preferencias guardadas. Se conservan la recuperación continua, el registro y las etiquetas de corriente máxima de contacto o total del conector de la versión 1.22.

[System — campos claros](images/temperature-fields-light.png) · [Graphite — campos oscuros](images/temperature-fields-dark.png)

Windows x64 EXE — `VRAM-GPU-Desk-1.23-Setup-x64.exe` · Installer ZIP — `VRAM-GPU-Desk-1.23-Installer.zip`

# VRAM GPU Desk 1.22

## Novedades de 1.22 — recuperación continua, registro y corriente de fuente más clara

**Recuperación continua del control.** Mientras esté activada la recuperación forzada, los intentos comprobados continúan sin límite de cantidad: tras 5, 10, 30 y después cada 60 segundos. La última elección ACTIVADO/DESACTIVADO se conserva durante la parada y el reinicio del controlador. El aviso no modal de pérdida se cierra automáticamente solo cuando la telemetría reciente confirma la recuperación. Se mantienen las comprobaciones de propiedad, cierre del cliente anterior y límites del hardware; esto no proporciona control exclusivo frente a MSI Afterburner u otros reguladores.

**Registro de la aplicación.** Un botón independiente abre los eventos de pérdida, recuperación e intentos de control por GPU, junto con los estados iniciales y cambios de todas las casillas relacionadas con el control. Cada entrada incluye hora UTC y local. La temperatura se registra desde **78 °C**, con los cambios posteriores en grados enteros y el regreso por debajo de 78 °C. El visor muestra hasta 500 eventos de la sesión actual. Los archivos UTF-8 permanecen en `%LOCALAPPDATA%/VRAMDeskJava/logs/application.log`, con rotación a 2 MiB y cinco archivos de respaldo.

**Corriente máxima de contacto o total del conector.** Para cada uno de hasta dos puertos físicos de alimentación GPU de la fuente, la tarjeta muestra el máximo de las corrientes individuales disponibles si se conoce al menos una, incluso con datos incompletos. Si no hay lecturas individuales, muestra la corriente total medida del conector. Las etiquetas distinguen explícitamente **máximo** y **total**. Los sensores desconocidos siguen mostrando —; un cero medido sigue siendo cero. Las ayudas conservan las lecturas individuales y el total disponibles. La corriente de un raíl no sustituye la medición de un conector.

**Actualización desde una instalación antigua 1.9.** Una copia en LocalAppData puede seguir ejecutándose aunque 1.22 esté instalada correctamente en Program Files, mostrando la interfaz antigua sin opciones nuevas. Antes de instalar, salga de la copia antigua mediante el menú de la bandeja; después use el acceso directo actual del menú Inicio y compruebe **v1.22**. Si un acceso directo aún apunta a la carpeta antigua, abra la copia instalada en Program Files y corríjalo. Una ventana antigua abierta no significa que se hayan eliminado las opciones nuevas.

Windows x64 EXE — `VRAM-GPU-Desk-1.22-Setup-x64.exe` · Installer ZIP — `VRAM-GPU-Desk-1.22-Installer.zip`

# VRAM GPU Desk 1.21

## Novedades de 1.21 — fuente de alimentación opcional y contraste automático

**Diseño opcional.** Si la supervisión está desactivada o no se detecta una fuente compatible, su tarjeta se oculta y las demás aprovechan el ancho disponible, sin dejar un espacio vacío. Una vez detectada la fuente, si las lecturas dejan de estar disponibles temporalmente, su tarjeta permanece con guiones.

**Panel más compacto.** Se ha retirado la tarjeta «Tiempo con VRAM > 50 %» de las vistas de una y dos GPU. Se conservan la clasificación de aplicaciones de 30 días y el historial guardado.

**La supervisión de la fuente está desactivada de forma predeterminada.** Una casilla independiente añade una tarjeta con la potencia de salida disponible y la corriente de hasta dos conectores reales de alimentación de GPU. Los datos ausentes o antiguos muestran —; las corrientes de los raíles no se presentan como corrientes de conectores individuales. El componente protegido de solo lectura se instala con la configuración UAC única de la aplicación y no adquiere el control de la GPU.

**La compatibilidad depende del modelo.** Se verificó la lectura en MSI MPG Ai1300TS. Ai1600TS está cualificada por su protocolo. Algunos Corsair HXi/RMi, Thermaltake DPS G/iRGB PLUS y, adicionalmente, NZXT E superaron pruebas sintéticas; queda pendiente la validación física. Corsair aporta vatios medidos, el total de Thermaltake se marca como calculado y NZXT aporta raíles sin inventar un total. Se investigó be quiet! Dark Power Pro 14 IO; no hay lector cualificado para Seasonic OptiGuard ni ASUS. No se declara compatibilidad universal con seis marcas. Véase [compatibilidad de fuentes](docs/psu-compatibility.md).

**El contraste automático del texto está activado por defecto.** El texto se adapta al fondo; desactive la opción para elegir manualmente texto claro u oscuro. Se conservan la transparencia, indicadores compactos, dos superposiciones NVIDIA independientes, doble clic para abrir la ventana, posiciones y colores/sonidos de temperatura.

Las capturas en grafito utilizan datos sintéticos, incluidos los de la fuente. Se mantienen los ajustes GPU, acciones de procesos, modos de emergencia y preferencias guardadas.

Windows x64 EXE — `VRAM-GPU-Desk-1.21-Setup-x64.exe` · Installer ZIP — `VRAM-GPU-Desk-1.21-Installer.zip`
