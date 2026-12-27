# C-Host · Guía de uso

[Deutsch](README.md) · [English](README.en.md) · **Español** · [Italiano](README.it.md)

**Firmware 0.2.186** · [SilentServer](https://silentserver.eu/chost/)

C-Host abre la sala de Carrera HYBRID y registra los tiempos por vuelta. Conduces el coche desde la aplicación de Carrera y diriges la carrera desde el navegador de un móvil, una tableta o un ordenador.

[Configuración](#configuración) · [Primera carrera](#primera-carrera) · [Formatos y clasificación](#formatos-y-clasificación) · [Pista y sectores](#pista-y-sectores) · [Coches y paradas en boxes](#coches-y-paradas-en-boxes) · [Durante la carrera](#durante-la-carrera) · [Cronometraje y carreras en línea](#cronometraje-y-carreras-en-línea) · [Resultados y actualizaciones](#resultados-y-actualizaciones) · [Ayuda](#ayuda)

## Configuración

**¿Ya tienes C-Host configurado?** Conéctate a la misma red que el dispositivo. Abre en el navegador la dirección que apareció durante la configuración y guárdala en favoritos. Arriba verás la versión del firmware y el selector de idioma.

1. Para la primera instalación, conecta un ESP32 compatible (por ejemplo, un ESP32-C5 con 8 MB de memoria flash) al ordenador con un cable USB de datos. Abre el [instalador](https://silentserver.eu/chost/) en un navegador compatible con Web Serial, como Chrome o Edge. Inicia sesión en SilentServer y acepta las condiciones de uso.
2. Para un dispositivo nuevo, elige la configuración inicial (**Neu einrichten** en alemán). Autoriza el acceso al puerto USB, comprueba el dispositivo detectado y sigue las instrucciones. Mantén C-Host conectado hasta que el instalador confirme el arranque.
3. Elige la red de casa o del club, introduce la contraseña de Wi-Fi y abre la dirección indicada. Conecta los móviles a la misma red local.
4. Para proteger el panel de control, abre **Wi-Fi** y selecciona **Gestionar la contraseña del host**. En **Datos del club** puedes dar a la sala local un nombre fácil de reconocer.

Si ninguna red guardada está disponible, C-Host crea una red de configuración. En un entorno de confianza, conéctate a `Carrera-Host-…` y abre `http://192.168.4.1`. Configura la conexión Wi-Fi y vuelve a la red elegida.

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
| **Carrera · salidas individuales** | Cada piloto empieza tras confirmar que está listo y conectar su coche. Recibe su propio resultado. |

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

- **Conducción** · En **Ajustes de conducción**, configura el modo de conducción, las ayudas y el consumo. Con **Permitir ajustes de conducción individuales**, los pilotos pueden configurar el coche en la aplicación. Un perfil cargado se aplica al pulsar **Guardar**. Si cambias los ajustes de conducción y los guardas, los pilotos se desconectan. Pueden volver a entrar de inmediato.
- **Rivales automáticos** · Antes de autorizar la salida, abre **NPC** en el C-Host que creó la sala. Selecciona un móvil conectado, un coche libre y un rival. Repite el proceso con los demás coches. El móvil controla a los rivales y debe seguir conectado. [La cantidad depende del móvil](https://carrera-toys.com/pages/hybrid-overview). Puedes guardar las asignaciones en un perfil.
- **Boxes** · Los rivales automáticos necesitan un carril de boxes, firmware compatible en el coche y desgaste de neumáticos o consumo de combustible activado. La [aplicación de Carrera](https://carrera-toys.com/pages/hybrid-app) gestiona las paradas y las bloquea con bandera amarilla. La dirección externa puede configurar el consumo, pero no ordenar una parada individual.

Si eres el único piloto humano y quedas eliminado, mantén el móvil conectado. Un coche que haya tomado la salida con un identificador válido puede figurar con cero vueltas en una carrera por tiempo. Si la aplicación no comunica que ha terminado, C-Host espera. Prueba este caso con tu móvil antes del evento.

## Durante la carrera

Pulsa **Bandera amarilla** en **Monitor de carrera**. El reloj sigue corriendo. Con **Retirar la bandera amarilla**, la carrera se reanuda de inmediato o tras el semáforo de relanzamiento. Configura el semáforo en **Ajustes de carrera** antes de la carrera.

En **Audio** puedes probar la voz, los avisos y los tonos. Pulsa **Activar sonido** en el dispositivo que vaya a reproducirlos. Si el navegador bloquea el audio, pulsa **Permitir sonido**. Una prueba de sonido por sí sola no activa los avisos en directo.

## Cronometraje y carreras en línea

- **Cronometraje local** · En **Modo autónomo**, C-Host registra las vueltas y calcula los resultados.
- **Bluetooth** · El modo **Bucle de cronometraje Bluetooth** envía los pasos por meta y por sectores a un sistema compatible. La aplicación de Carrera funciona en entrenamiento de 999 vueltas. En **Bluetooth** encontrarás el nombre del dispositivo.
- **Cronometraje externo** · Elige **Cronometraje externo** y conecta el sistema autorizado con la dirección indicada. Para iniciar y controlar carreras necesitas permiso de dirección de carrera. [Guía para desarrolladores](https://github.com/DasSam441/Chost-Dev-Paket/blob/main/README.es.md)
- **Varias sedes** · En **Multijugador en línea**, pulsa **Crear sala** y después **Copiar invitación**. Envía la invitación completa en privado a quien dirige la otra sede. Esa persona debe pegarla en su C-Host y pulsar **Conectar**. Cada móvil sigue conectado al host local. El RaceCode solo sirve en la red local. El host que creó la sala en línea dirige y registra la carrera.

Antes de cambiar de modo, termina la sesión, vacía la sala, desconecta los hosts en línea y espera a que se guarden los datos.

## Resultados y actualizaciones

Abre una sesión terminada en **Sesiones** para consultar vueltas, mejores tiempos y penalizaciones. Elige **Descargar CSV** para analizar los datos. **Guardar como PDF** abre el diálogo de impresión del navegador. Elige PDF como destino. Tras la confirmación, **Eliminar copia local** elimina el archivo de C-Host. La copia ya archivada en NanoTimer se conserva.

Pulsa **Actualización** cuando el host esté libre. Déjalo encendido durante la instalación y el reinicio. Después comprueba la versión del firmware en la cabecera. Para el mantenimiento por USB, abre el [instalador](https://silentserver.eu/chost/).

## Ayuda

| Problema | Qué comprobar |
| --- | --- |
| No se abre la página del host | Consulta la dirección IP actual en la gestión por USB y ábrela desde la misma red. |
| La aplicación no encuentra la sala | ¿Está abierta? ¿Pueden comunicarse los dispositivos de la red Wi-Fi? Comprueba el permiso de red local de la aplicación y prueba el RaceCode. |
| La salida sigue en espera | Revisa la autorización de salida, la confirmación de cada piloto y la conexión de todos los coches, incluidos los rivales automáticos. |
| NPC aparece desactivado | Elige una carrera con salida autorizada antes de unirte. Conecta un móvil con un coche libre. |
| El host sigue guardando datos | Espera a que se active el botón y pulsa de nuevo Iniciar. Las pulsaciones bloqueadas no se guardan. |
| Has olvidado la contraseña del host | Conecta C-Host por USB y confirma el restablecimiento de la contraseña del host en la gestión del dispositivo. |
