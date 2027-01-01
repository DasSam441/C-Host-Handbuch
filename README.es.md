# C-Host · Guía de uso

[Deutsch](README.md) · [English](README.en.md) · **Español** · [Italiano](README.it.md)

**Firmware 0.2.190** · [SilentServer](https://silentserver.eu/chost/)

C-Host abre la sala de Carrera HYBRID y registra los tiempos por vuelta. Conduces el coche desde la aplicación de Carrera y diriges la carrera desde el navegador de un móvil, una tableta o un ordenador.

[Configuración](#configuración) · [Primera carrera](#primera-carrera) · [Formatos y clasificación](#formatos-y-clasificación) · [Pista y sectores](#pista-y-sectores) · [Coches y paradas en boxes](#coches-y-paradas-en-boxes) · [Durante la carrera](#durante-la-carrera) · [Cronometraje y carreras en línea](#cronometraje-y-carreras-en-línea) · [Resultados y actualizaciones](#resultados-y-actualizaciones) · [Ayuda](#ayuda)

## Configuración

**¿Ya tienes C-Host configurado?** Conéctate a la misma red que el dispositivo. Abre en el navegador la dirección que apareció durante la configuración y guárdala en favoritos. Arriba verás la versión del firmware y el selector de idioma.

1. Para la primera instalación, conecta un ESP32 compatible (por ejemplo, un ESP32-C5 con 8 MB de memoria flash) al ordenador con un cable USB de datos. Abre el [instalador](https://silentserver.eu/chost/) en un navegador compatible con Web Serial, como Chrome o Edge. Inicia sesión en SilentServer y acepta las condiciones de uso.
2. Para un dispositivo nuevo, elige la configuración inicial (**Neu einrichten** en alemán). Autoriza el acceso al puerto USB, comprueba el dispositivo detectado y sigue las instrucciones. Mantén C-Host conectado hasta que el instalador confirme el arranque.
3. Elige la red de casa o del club, introduce la contraseña de Wi-Fi y abre la dirección indicada. Conecta los móviles a la misma red local.
4. Para proteger el panel de control, abre **Wi-Fi** y selecciona **Gestionar la contraseña del host**. En **Datos del club** puedes dar a la sala local un nombre fácil de reconocer.

Si ninguna red guardada está disponible, C-Host crea una red de configuración. En un entorno de confianza, conéctate a `Carrera-Host-…` y abre `http://192.168.4.1`.

Elige tu red Wi-Fi o escribe el **Nombre de la red** a mano. Si la búsqueda falla o no encuentra redes, el host la repite una vez automáticamente. Pulsa **Volver a buscar** para actualizar la lista. Si eliges otra red, se borra la contraseña del formulario.

Para una red protegida, introduce la **Contraseña de la red Wi-Fi**. Para una red abierta, marca **Red abierta sin contraseña**. Esta opción se marca automáticamente al elegir una red abierta de la lista. La contraseña del host es independiente. Pulsa **Conectar** y vuelve a la red elegida cuando se confirme la conexión.

Durante la configuración por USB o mediante la red de configuración, el anfitrión solo guarda el acceso si logra conectarse y obtiene una dirección IPv4 válida. Si pasan ocho segundos desde la conexión sin recibir la dirección, la solicita una vez más. La comprobación dura hasta 30 segundos en total. Si falla, las redes guardadas se conservan.

Si la lista de redes wifi tiene menos de 30 segundos, el C-Host prueba primero el canal con la señal más fuerte para la red elegida. Esto ayuda si varios puntos de acceso comparten el mismo nombre de red, como en una red de malla. El anfitrión puede conectarse a otro punto de acceso. Mientras la conexión siga estable, no busca continuamente una señal más fuerte.

Si pierde la dirección IPv4 y sigue conectado a la red wifi, vuelve a solicitarla una sola vez al cabo de ocho segundos. Si sigue sin dirección a los 20 segundos, intenta volver a conectarse a una red guardada.

Si IPv6 estaba activo, C-Host vuelve a solicitarlo automáticamente al reconectarse a la red wifi. Puedes seguir utilizando la dirección IPv4 local. La disponibilidad de una dirección IPv6 global depende de la red. Una vez conectados los dos hosts, consulta **Multijugador en línea → Diagnóstico de hosts → Ruta de red** para ver si utilizan IPv4 o IPv6.

## Primera carrera

Para probar una carrera de tres vueltas necesitas C-Host, la aplicación y al menos un coche listo para correr.

1. Deja la sala vacía por ahora. En **Modo de funcionamiento**, elige **Modo autónomo**. Al cambiar de modo se reinicia C-Host.
2. Abre **Pista**, elige **Pista modular**, introduce el código del circuito y pulsa **Guardar**. Si tienes una sola línea de meta sobre una alfombra, elige **Pista libre** con una marca por vuelta.
3. En **Ajustes de carrera**, elige **Carrera con salida autorizada** y **Carrera por vueltas**. Selecciona tres vueltas y guarda los cambios.
4. Pulsa **Abrir sala** si la sala está cerrada. En la aplicación de Carrera, únete a la carrera seleccionando la sala o introduciendo el **RaceCode** que muestra C-Host. Cada piloto elige su coche y confirma que está listo.
5. Comprueba los pilotos y coches en **Dirección de carrera**. Para ajustar la parrilla, usa ↑ y ↓ en **Monitor de carrera**. Luego pulsa **Autorizar la salida** en la dirección de carrera. Todos los coches participantes deben estar listos.
6. Sigue la carrera en **Monitor de carrera**. Al terminar, abre **Sesiones** para ver los resultados.

> **Importante** · **Cerrar sala** desconecta a los pilotos. Termina la sesión antes de vaciar la sala para cambiar los ajustes.

## Formatos y clasificación

| Procedimiento de salida | Cuándo usarlo |
| --- | --- |
| **Entrenamiento · salida libre** | Los pilotos empiezan de forma independiente. Cuenta la vuelta válida más rápida, incluida la penalización de esa vuelta. |
| **Carrera con salida autorizada** | Todos salen a la vez. Elige un número de vueltas o una duración en minutos enteros. También puedes añadir rivales controlados por la aplicación. |
| **Carrera · Salida automática cuando todos estén listos** | Para carreras por vueltas o por tiempo con salida conjunta sin autorización manual. |
| **Carrera · salidas individuales** | Cada piloto empieza tras confirmar que está listo y conectar su coche. Recibe su propio resultado. |

Con la sala vacía, elige la salida automática en **Ajustes de carrera → Procedimiento de salida** y guarda los cambios. Espera a que entren todos los pilotos previstos antes de indicar que estás listo. La formación de la parrilla comienza cuando todos los presentes están listos. Basta con un piloto. Quien sale de la sala deja de contar. Tanto en pista modular como en pista libre, todos los coches deben confirmar que están listos. El reloj arranca con la luz verde o, si el semáforo está desactivado, con la última confirmación.

En una carrera cuenta primero el número de vueltas válidas. La vuelta rápida por sí sola no determina el ganador. El primer paso por meta puede marcar el inicio del cronometraje. Comprueba las vueltas contabilizadas en el monitor.

En una carrera por tiempo puede contar la vuelta iniciada antes de que se agote el tiempo. Espera a que los coches comuniquen su llegada a meta. Si la dirección de carrera externa da por terminada la sesión de inmediato, las vueltas que se reciban después ya no cuentan.

**Ejemplo de Gran Premio** · Organiza Q1, Q2 y Q3 como mangas independientes. Elige **Carrera por tiempo** de uno o dos minutos para cada manga. Utiliza el cronometraje externo para clasificar a los coches por su mejor vuelta válida en cada manga y gestionar las eliminaciones. Ajusta la lista de participantes antes de cada salida. En la final vuelven todos. Ordena la parrilla en el monitor antes de autorizar la salida. C-Host aún no automatiza la clasificación por eliminatorias ni permite importar la parrilla.

## Pista y sectores

Introduce los tramos en el sentido de la marcha. `3db3da` significa tres curvas a la derecha, una recta, tres curvas a la derecha y la línea de salida y meta. La cifra anterior a una letra indica cuántas veces se repite el tramo. También puedes introducir números de módulo separados por comas o elegir **Añadir un tramo**.

| Código | Número | Tramo |
| --- | ---: | --- |
| `a` | 1 | Salida/meta |
| `b` | 2 | Recta |
| `c` | 3 | Curva a la izquierda de 60° |
| `d` | 4 | Curva a la derecha de 60° |
| `e` | 5 | Horquilla a la izquierda (180°) |
| `f` | 6 | Horquilla a la derecha (180°) |
| `g` | 14 | Entrada a boxes |
| `h` | 8 | Curva larga a la izquierda de 30° |
| `i` | 9 | Curva larga a la derecha de 30° |
| `j` | 10 | Chicane |
| `k` | 12 | Curva corta a la izquierda de 30° |
| `l` | 13 | Curva corta a la derecha de 30° |
| `m` | 15 | Salida de boxes |
| `n` | 17 | Tramo de limpieza |

El carril de boxes corresponde a `gm` o `14,15`. Comprueba la vista previa. Para medir un tiempo parcial, toca el tramo en el plano y guarda la pista con sus puntos de cronometraje. La línea de salida y meta se incluye automáticamente.

En pista libre, cuenta todas las marcas, incluida la meta. El uso de varias marcas y la distancia mínima son experimentales. Un tiempo mínimo de cero desactiva el filtro. Si un coche cruza demasiado pronto, el cronómetro sigue hasta el siguiente paso válido.

## Coches y paradas en boxes

- **Conducción** · En **Ajustes de conducción**, configura el modo de conducción, las ayudas y el consumo. Con **Permitir ajustes de conducción individuales**, los pilotos pueden configurar el coche en la aplicación. Un perfil cargado se aplica al pulsar **Guardar**. Si cambias los ajustes de conducción y los guardas, los pilotos se desconectan. Pueden volver a entrar de inmediato. Para una competición con ajustes comunes, desactiva **Permitir ajustes de conducción individuales** y guarda las ayudas requeridas. La opción viene desactivada. La dirección de carrera externa autorizada puede cambiarla con la sala vacía o programar el cambio para cuando el host quede libre. El ajuste se conserva al reiniciar.
- **Rivales automáticos** · Antes de autorizar la salida, abre **NPC** en el C-Host que creó la sala. Selecciona un móvil conectado, un coche libre y un rival. Repite el proceso con los demás coches. El móvil controla a los rivales y debe seguir conectado. [La cantidad depende del móvil](https://carrera-toys.com/pages/hybrid-overview). Puedes guardar las asignaciones en un perfil.
- **Boxes** · Los rivales automáticos necesitan un carril de boxes, firmware compatible en el coche y desgaste de neumáticos o consumo de combustible activado. La [aplicación de Carrera](https://carrera-toys.com/pages/hybrid-app) gestiona las paradas y las bloquea con bandera amarilla. La dirección externa puede configurar el consumo, pero no ordenar una parada individual.

Si eres el único piloto humano y quedas eliminado, mantén el móvil conectado. Un coche que haya tomado la salida con un identificador válido puede figurar con cero vueltas en una carrera por tiempo. Si la aplicación no comunica que ha terminado, C-Host espera. Prueba este caso con tu móvil antes del evento.

## Durante la carrera

Pulsa **Bandera amarilla** en **Monitor de carrera**. El reloj sigue corriendo. Con **Retirar la bandera amarilla**, la carrera se reanuda de inmediato o tras el semáforo de relanzamiento. Configura el semáforo en **Ajustes de carrera** antes de la carrera.

Pulsa la fila de un piloto en **Monitor de carrera** para abrir la **Cabina** debajo de la tabla. Verás la posición, la diferencia entre la última vuelta y la mejor del piloto, el tiempo de carrera, la vuelta y las diferencias con los coches de delante y de detrás. En entrenamiento se comparan las mejores vueltas. Un guion indica que falta el dato. Cambia el tamaño con **Compacto** o **Ampliar**. Pulsa otro piloto para cambiar o la misma fila, × o Esc para cerrar.

En **Audio** puedes probar la voz, los avisos y los tonos. Pulsa **Activar sonido** en el dispositivo que vaya a reproducirlos. Si el navegador bloquea el audio, pulsa **Permitir sonido**. Una prueba de sonido por sí sola no activa los avisos en directo.

Abre una de las seis secciones de **Audio**. En **Perfiles de audio**, elige **Predeterminado**, **Entrenamiento** o **Carrera con NPC**. Puedes cambiar de perfil y editar cada uno por separado. **Guardar** conserva todos los cambios y la selección en este navegador. Tus ajustes anteriores están en **Predeterminado**.

- En **Voz y volumen**, ajusta la velocidad de voz con el control deslizante o con − y + entre 0,50× y 1,50× en pasos de 0,01. Las voces disponibles dependen del navegador.
- En **Avisos de carrera y semáforo de salida**, activa por separado el inicio, la mitad, la última vuelta o minuto, el final, el podio y las banderas amarilla y verde. La bandera verde se anuncia cuando se reanuda la carrera. El podio anuncia una sola vez los tres primeros puestos oficiales. El sonido de salida se ajusta aparte.
- En **Tiempos de vuelta y mejores vueltas**, elige cada vuelta, mejores tiempos personales, mejores tiempos de carrera o tus mejores tiempos junto con los récords de carrera de todos los pilotos. Los NPC cuentan para la vuelta rápida.
- En **Posiciones y diferencias**, configura por separado la posición, la distancia al coche de delante y la ventaja sobre el de detrás. Desactiva cada aviso o elige cada vuelta o cada 5, 10, 15, 20, 25 o 30 vueltas. En carreras por vueltas o por tiempo con salida conjunta se comparan los tiempos al cruzar la meta en la misma vuelta. El aviso de ventaja puede llegar después. Los cambios de posición y los doblajes confirmados se activan por separado.
- Para los tiempos de vuelta, cambios de posición, doblajes y eventos de **Sanciones y avisos de pista**, ajusta el sonido y la voz por separado para coches propios y ajenos. Los propios son los de los pilotos humanos de este host. Los NPC siempre cuentan como ajenos. Activa la voz y abre el texto del aviso para elegir el nombre del piloto o del vehículo.

### Semáforo wifi

Con **WLAN-Startampel** puedes conectar un semáforo C5 con confirmación de recepción. Los tiempos indicados miden la respuesta por wifi. No indican cuándo se ve el cambio de color.

**Construye tu propio semáforo** · [Comandos y respuestas UDP](https://github.com/DasSam441/Chost-Dev-Paket/blob/main/README.es.md) · [Ejemplo para ESP32](https://github.com/DasSam441/Chost-Dev-Paket/blob/main/ChostAmpel/ChostAmpel.ino)

Conecta el C-Host y el C5 Ampel a la misma red doméstica de confianza. Abre `/track-light` en el C-Host. Introduce la dirección del C-Host que aparece en esa página en **WLAN → C-Host · Startampel** del C5 Ampel. Guarda la dirección IPv4 del C5 Ampel en el C-Host. Ambos dispositivos conservan los ajustes. Si el router cambia una dirección, actualízala en el otro dispositivo. Para desactivar la conexión, guarda el campo vacío.

Con la sala vacía, abre **Cronometraje → WLAN-Startampel** y pulsa **Rot → Gelb → Grün testen** para probar el rojo, el amarillo y el verde. La prueba termina en verde. Pulsa **Aus** para apagar la luz. Las luces asignadas siguen el perfil del semáforo C5. Si hay varias, la confirmación corresponde al primer destino aceptado. El C-Host da la salida.

**Schnelltest · 100 ms** envía una sola secuencia de rojo, amarillo y verde a intervalos de 100 ms tras conectar. Cada color se envía sin esperar la respuesta anterior. Un guion indica que la confirmación seguía pendiente al cambiar de color. La prueba no cambia los tiempos de carrera.

### Unidifusión wifi para varios receptores

Con la sala vacía, abre **Cronometraje → Unidifusión wifi** (`/unicast`) para guardar hasta cuatro destinos. En cada fila indica una dirección IPv4 de la misma subred wifi privada, el puerto UDP del receptor (`5017` por defecto) y un perfil. Borra la dirección IP y guarda los cambios para desactivar esa fila.

- **Solo semáforo** envía el color, la fase de salida y el estado de la bandera amarilla. Puedes distinguir la luz amarilla de salida de la bandera amarilla.
- **Pantalla con semáforo y datos de carrera** también envía el estado de la carrera, nombres de pilotos, vehículos, tiempos de vuelta y eventos en directo. Usa una red de confianza. Los datos no están cifrados.

Cada combinación de dirección y puerto debe ser única, incluido el semáforo de salida dedicado. Para probar sus colores y recibir confirmaciones sigue usando `/track-light`. Los nuevos destinos reciben los cambios y actualizaciones periódicas del estado incluso con el navegador cerrado. Los contadores muestran los paquetes aceptados por el sistema de red y los errores de envío. No confirman la recepción.

## Cronometraje y carreras en línea

- **Cronometraje local** · En **Modo autónomo**, C-Host registra las vueltas y calcula los resultados.
- **Bluetooth** · El modo **Bucle de cronometraje Bluetooth** envía los pasos por meta y por sectores a un sistema compatible. Por defecto, la aplicación de Carrera funciona en entrenamiento de 999 vueltas. En **Bluetooth** encontrarás el nombre del dispositivo.
- **Cronometraje externo** · Elige **Cronometraje externo** y conecta el sistema autorizado con la dirección indicada. Para iniciar y controlar carreras necesitas permiso de dirección de carrera. [Guía para desarrolladores](https://github.com/DasSam441/Chost-Dev-Paket/blob/main/README.es.md)
- **Varias sedes** · En **Multijugador en línea**, pulsa **Crear sala** y después **Copiar invitación**. Envía la invitación completa en privado a quien dirige la otra sede. Esa persona debe pegarla en su C-Host y pulsar **Conectar**. Cada móvil sigue conectado al host local. El RaceCode solo sirve en la red local. El host que creó la sala en línea dirige y registra la carrera.

Antes de cambiar de modo, termina la sesión, vacía la sala, desconecta los hosts en línea y espera a que se guarden los datos.

### SmartRace en la red wifi local

Experimental. Aún falta comprobar si la aplicación SmartRace envía el formato de carrera a tiempo para la sala automática. Comprueba la recepción antes de la primera carrera.

1. Selecciona **Bucle de cronometraje Bluetooth** y abre **Cronometraje → SmartRace**. Activa SmartRace con la sala vacía. En Conexión de SmartRace elige Mini Race Challenge y reinicia la aplicación. Si hace falta, cambia el nombre Bluetooth del host a «MRC chost». Asigna los coches a los mandos.
2. Muestra la dirección privada del host y cópiala en la [interfaz de datos de SmartRace](https://www.smartrace.de/anleitung/datenschnittstelle/). Activa Evento. Necesitas SmartRace Champions Club y la misma red wifi local. Comparte la dirección solo con tu dispositivo SmartRace. Vuelve a copiarla si cambia la IP del host.
3. Abre una vez la sala vacía en el host. Elige **Sala automática desde SmartRace** y **Activar la sala automática**. Confirma el formato en SmartRace. Espera antes de pulsar START. Los pilotos verán la sala correspondiente en Carrera HYBRID cuando llegue el formato.
4. Comprueba el número de pilotos. Pueden entrar más aunque el primero ya esté listo. Pulsa START en SmartRace cuando estén todos los pilotos previstos y el host indique que están listos y que hay conexión Bluetooth. La cuenta atrás cierra la entrada. El host da la salida con la luz verde. SmartRace puede iniciar el semáforo independientemente del host.
5. Una pausa activa la bandera amarilla. El reloj de Carrera sigue corriendo. Si ya había una bandera amarilla local, sigue activa al reanudar. Cuando termine la prueba y salgan los pilotos, el host esperará automáticamente la siguiente. Para entrenar libremente, elige **Desactivar la sala automática**. Al confirmar se desconectan todos los pilotos. Reiniciar, cerrar la sala o perder la conexión wifi desactiva el modo automático. **Desactivar SmartRace** invalida la dirección.

**Si el formato llega tarde**, termina el intento en SmartRace. Una cuenta atrás prematura bloquea la salida aunque los pilotos estén listos durante el semáforo. Desactiva la sala automática, selecciona las vueltas, la duración en segundos o la clasificación y pulsa **Preparar prueba**. La selección manual es válida durante 15 minutos para una sola prueba. SmartRace debe enviar el formato correcto antes de la luz verde.

**Comprobar la recepción de SmartRace** muestra los ocho últimos avisos desde la activación o el reinicio. Prueba con la sala abierta y vacía y el modo automático desactivado. Inicia y termina una carrera solo en SmartRace. Comprueba que el formato (event.start) llegue al confirmar, antes de la cuenta atrás (starting). «Solo recibido» es correcto en esta prueba. Comprueba el Bluetooth por separado con un paso por meta durante el entrenamiento.

Si aparece un aviso de Bluetooth, comprueba la conexión con el lector de cronometraje. Si se pierde la salida o la señal de salida llega con más de cinco segundos de retraso, cierra la prueba y vuelve a prepararla. Comprueba la hora en ambos dispositivos.

En entrenamiento y clasificación cuenta la mejor vuelta válida con su penalización. El primer paso establece la referencia. Las posiciones cambian a partir de la primera vuelta válida. SmartRace calcula los resultados a partir de los pasos Bluetooth. Las demoras, penalizaciones e interrupciones pueden producir resultados distintos. No se han configurado puntos de control adicionales de SmartRace.

## Resultados y actualizaciones

Abre una sesión terminada en **Sesiones** para consultar vueltas, mejores tiempos y penalizaciones. Elige **Descargar CSV** para analizar los datos. **Guardar como PDF** abre el diálogo de impresión del navegador. Elige PDF como destino. Tras la confirmación, **Eliminar copia local** elimina el archivo de C-Host. La copia ya archivada en NanoTimer se conserva.

Puede haber una actualización disponible aunque la cabecera ya muestre **0.2.190**. La versión revisada 0.2.190 (secuencia interna 392) incluye la corrección de IPv6. Si actualizas desde la primera 0.2.190, el número de versión que aparece en pantalla no cambia. Para comprobar la corrección, abre la ruta `/firmware` en tu C-Host. En la versión revisada 0.2.190, el campo `sequence` muestra el valor `392`.

Pulsa **Actualización** cuando el host esté libre. Déjalo encendido durante la instalación y el reinicio. Después comprueba la versión del firmware en la cabecera. Para el mantenimiento por USB, abre el [instalador](https://silentserver.eu/chost/).

## Ayuda

| Problema | Qué comprobar |
| --- | --- |
| No se abre la página del host | Consulta la dirección IP actual en la gestión por USB. Desde la misma red, escribe `http://` seguido de la dirección en el navegador. Si solo falla el nombre con `.local`, puedes usar la IP directamente. En una red de malla, comprueba que los dispositivos de distintos puntos de acceso puedan comunicarse. |
| La aplicación no encuentra la sala | ¿Está abierta? ¿Pueden comunicarse los dispositivos de la red Wi-Fi? Comprueba el permiso de red local de la aplicación y prueba el RaceCode. |
| La salida sigue en espera | Comprueba que todos los pilotos estén listos y todos los coches estén conectados. En «Carrera con salida autorizada», la dirección de carrera también debe autorizar la salida. |
| NPC aparece desactivado | Elige una carrera con salida autorizada antes de unirte. Conecta un móvil con un coche libre. |
| El host sigue guardando datos | Espera a que se active el botón y pulsa de nuevo Iniciar. Las pulsaciones bloqueadas no se guardan. |
| Has olvidado la contraseña del host | Conecta C-Host por USB y confirma el restablecimiento de la contraseña del host en la gestión del dispositivo. |
