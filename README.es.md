<p align="center"><img src="assets/icon-512.png" width="128" alt="Icono de G8 Control"></p>

# G8 Control

[English](README.md) · **Español**

App Android ligera y **no oficial** para configurar el mando **GameSir G8+ (G8 Galileo+)** desde una tablet Android por **Bluetooth LE**. Es una alternativa a la app oficial de GameSir que solo se ocupa de la configuración del mando: sin cuentas, sin publicidad, sin analíticas y **sin acceso a internet** (la app ni siquiera pide el permiso de internet). Está en **inglés, español y chino simplificado (简体中文)**, según el idioma del sistema.

Este repositorio contiene la **app compilada** (sección *Releases*). El código fuente no se publica por ahora.

> ⚠️ Proyecto no oficial, sin relación con GameSir. Úsalo bajo tu responsabilidad. Lee el **[aviso legal](AVISO-LEGAL.md)** antes de instalarla.

## Descarga

| Versión | Archivo | SHA‑256 |
|---|---|---|
| **0.1.0** | `G8Control-0.1.0.apk` (en *Releases*) | `6e18b53d3a98d0f22c82ecabfd93c465cc7ac04ebdde61228363934cd2ca28a1` |

Comprueba el archivo antes de instalarlo: `sha256sum G8Control-0.1.0.apk`. Qué cambia en cada versión: [registro de cambios](CHANGELOG.es.md).

**Requisitos:** Android 12 o posterior con Bluetooth LE, y un GameSir G8+ **emparejado con la tablet en modo Android** (aparece como `GameSir-G8+`). No hace falta root, Shizuku ni cuenta. Probada en una Lenovo Legion Y700 Gen5 (TB323FU) con el firmware 2.12 del mando (protocolo GCM 1.0).

## Qué se puede configurar

| Área | Funciones |
|---|---|
| Mando | Información (firmware, hardware, versión de Bluetooth, fecha de fabricación, versión GCM) y las dos baterías |
| Sticks | Zonas muertas inicial y final de cada stick; bloqueo diagonal de la cruceta, stick izquierdo ↔ cruceta, modo original de cada stick |
| Gatillos | Zonas muertas de inicio y final de cada gatillo; Hair Trigger |
| Botones | Distribución ABXY; remapeo de las paletas traseras L4 y R4; las macros grabadas desde el mando se muestran y se pueden quitar |
| Vibración | Nivel de los motores de los agarres; prueba de 1 a 5 segundos y prueba en vivo apretando LT o RT |
| Respaldos | Respaldo JSON de todos los ajustes leídos; «Valores de fábrica» por sección; «Restaurar respaldo» a una referencia guardada antes de que G8 Control cambiara nada |
| Prueba | Vista en directo, a pantalla completa, de los sticks (con sus zonas muertas), los gatillos, los botones y la cruceta, tal como los recibe Android; se sale manteniendo Home 2 s |
| Ayuda | Combinaciones de botones del propio mando (encender, modos, turbo, M, restablecer), dibujadas y animadas, y una guía de la app |
| Tablet (opcional) | Usar la tablet con el mando puesto: Vista + un botón abre notificaciones, ajustes rápidos, Recientes, Inicio, Atrás o «Rodea para buscar», y un asa en pantalla da las mismas acciones |

Cada cambio se escribe en el mando, se espera su confirmación y **se vuelve a leer para comprobarlo**. Los ajustes se guardan en el propio mando y valen en todos sus modos; G8 Control solo los cambia con el mando en modo Android, el único en el que se ha comprobado cada cambio.

**Qué no hace:** actualizar el firmware, el modo G‑Touch, cambiar el modo de conexión, la vibración de los gatillos (el G8+ no tiene motores en los gatillos), otros mandos.

## Uso

1. Empareja el mando en los ajustes de Bluetooth de Android con el mando en **modo Android**.
2. Abre G8 Control y concede el permiso **Dispositivos cercanos**. La app no busca dispositivos ni usa tu ubicación: solo habla con el `GameSir-G8+` emparejado.
3. G8 Control se conecta sola y lee todos los ajustes. Guarda un respaldo antes de permitir ningún cambio.
4. Si la app de GameSir está abierta, detenla antes (Ajustes → Aplicaciones → GameSir → Forzar detención): las dos apps recibirían las respuestas del mando.

### Usar la tablet con el mando (opcional)

En las apps a pantalla completa, el marco del mando dificulta deslizar desde el borde. G8 Control trae un **servicio de accesibilidad opcional** que lo resuelve:

| Mantén Vista y pulsa | Acción |
|---|---|
| Y | Notificaciones |
| X | Ajustes rápidos |
| LB | Recientes |
| A | Inicio |
| B | Atrás |
| RB | Mostrar u ocultar el asa en pantalla |
| R3 | «Rodea para buscar» (con la navegación por gestos) |

- **Activarlo:** Mando → «Usar la tablet con el mando» → «Activar en Accesibilidad». Como la app no viene de una tienda, Android puede pedir antes «Permitir ajustes restringidos» en la ficha de la app (⋮).
- **Modos:** funciona en modo Android y con el dongle. En los modos DS4, Pro Controller y Xbox también, mientras la conexión Bluetooth LE del G8+ esté conectada; si a la vez usas otro mando de esos tipos, desactiva esa opción en la tarjeta.
- Vista llega siempre al juego: solo se retiene el segundo botón.
- **Privacidad:** el servicio solo lee los botones del G8+. No lee la pantalla ni el contenido de otras apps, no guarda nada y no usa internet. Si no lo activas, no hace nada.

Los respaldos y el registro de tráfico se guardan en el almacenamiento de la app en tu dispositivo (`Android/data/dev.g8control/files/`). No incluyen la dirección Bluetooth del mando ni su ID de chip.

## Licencia

- **Documentación:** [CC BY‑SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.es): puedes compartirla y adaptarla, también con fines comerciales, citando la fuente y manteniendo la misma licencia.
- **App (APK):** uso libre y redistribución sin modificar; no se permiten versiones modificadas ni su venta.

Detalles: [LICENCIA](LICENCIA.md).

## Aviso

GameSir es una marca de Guangzhou Xiaoji Technology. Lenovo y Legion son marcas de Lenovo. Se mencionan solo para identificar el hardware compatible. Consulta el [aviso legal](AVISO-LEGAL.md) completo.
