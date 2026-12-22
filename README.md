# FaceWatch: guía de instalación

FaceWatch convierte un teléfono Android viejo en una cámara de vigilancia que **reconoce a las
personas de tu casa** y te avisa por Telegram, por Home Assistant o en el propio teléfono. Todo el
reconocimiento ocurre dentro del teléfono, sin internet ni servicios en la nube.

> Esta página explica cómo instalarla y usarla. No hace falta el código fuente.
> Para más detalle (un teléfono en otro lugar por VPN, y automatizar cerraduras o alarmas con
> webhooks) está el **[manual de uso](MANUAL.md)**.

## Antes de instalar

**Necesitas:**
- Un teléfono con **Android 10 o más nuevo**, con cámara y que pueda quedarse **enchufado** y fijo
  donde quieras vigilar. Lo mejor es uno dedicado sólo a esto.
- Wi-Fi en ese lugar.
- Opcional: una cuenta de Telegram, para recibir los avisos con foto estés donde estés.

**Mejor evitar** los teléfonos Xiaomi, Redmi, POCO, Oppo, Vivo, Realme o Huawei con el sistema
del fabricante (MIUI, ColorOS…): cierran las apps en segundo plano, les quitan permisos al
actualizar y muestran avisos de seguridad falsos. Funcionan, pero hay que vigilarlos más.
Samsung, Motorola, Google Pixel o cualquier teléfono con LineageOS dan menos problemas.

**Privacidad y ley.** Reconocer caras es tratar **datos biométricos**. Tú decides a quién registras
y dónde pones la cámara, y eres responsable de cumplir la ley de tu país: normalmente hay que avisar
a quien entra en la zona vigilada (un cartel) y pedir permiso a las personas que registras. Lo que
hace FaceWatch con los datos:
- Las caras registradas se guardan como números (no como fotos), **cifradas y sólo en el teléfono**.
- El historial de reconocimientos se borra a los 30 días.
- Nada sale del teléfono salvo hacia lo que tú configures: Telegram (con la foto del momento, si
  lo eliges), tu Home Assistant, tus otros teléfonos con FaceWatch, y el vídeo para quien tenga su
  código de acceso **dentro de tu red**.
- No envía estadísticas de uso a nadie.

FaceWatch se ofrece **tal cual, sin garantía**. No sustituye a una alarma o a un sistema de
seguridad profesional: puede no reconocer a alguien o confundir a dos personas.

## 1. Instalar

1. En el teléfono, abre
   **[github.com/alfacero/FaceWatch-descargas/releases/latest](https://github.com/alfacero/FaceWatch-descargas/releases/latest)**
   y descarga el archivo `.apk`.
2. Ábrelo. Android preguntará si permites **instalar apps desconocidas** desde el navegador: acepta.
3. **Play Protect** puede avisar de que la app «no es segura» o «no se reconoce». Es porque no se
   distribuye por Google Play. Elige «Más detalles» → «Instalar de todas formas».

## 2. Primer arranque

1. Abre FaceWatch y pulsa **Iniciar vigilancia**.
2. Acepta los permisos: **cámara**, **notificaciones** y, en Android 17 o más nuevo,
   **dispositivos cercanos / red local** (sin él no funcionan el vídeo en la red ni la
   sincronización).
3. En **Ajustes → Optimización de batería**, permite que FaceWatch funcione sin restricciones. Si
   no, Android puede detenerla al cabo de unas horas.

La pantalla principal muestra arriba si está vigilando. **Ajustes → Estado del sistema** revisa
permisos, temperatura, batería y red, y dice qué falta.

## 3. Registrar personas

**Personas → Registrar persona** (hasta 10):
1. Mira de frente a la cámara (3 capturas).
2. Gira la cabeza hacia un lado (2) y luego hacia el otro (2).

Consejos:
- Regístralas con la misma cámara y la misma luz del lugar donde va a vigilar.
- Mientras registras, la vigilancia se pausa y vuelve sola al terminar.
- Para compartir las personas con otro teléfono: **Personas → Sincronización por Wi-Fi** (la misma
  contraseña en los dos) o **Personas → Archivo cifrado**.

## 4. Recibir avisos

En **Avisos** eliges **qué** avisar (persona reconocida, cara desconocida, persona sin cara) y
**por dónde**:

**Telegram (recomendado):**
1. En Telegram, habla con **@BotFather**, escribe `/newbot` y sigue los pasos. Te dará un **token**
   (algo como `123456789:ABC…`).
2. En Telegram, abre el chat con tu bot nuevo y envíale cualquier mensaje (por ejemplo «hola»).
3. En FaceWatch, **Avisos → Telegram**: pega el token y pulsa **Vincular con mi chat**. Si te dice
   que le escribas al bot, hazlo y vuelve a pulsarlo.
4. Pulsa **Enviar prueba a Telegram**.

La foto del momento pasa por los servidores de Telegram. Si no lo quieres, desactiva «Enviar la
foto del momento» y sólo llegará el texto.

**En el propio teléfono:** «Notificar en este teléfono». En la pantalla bloqueada no muestra el
nombre.

**Home Assistant (opcional):** ver más abajo.

## 5. Dejarla vigilando

- **Ajustes → Pantalla de inicio → Usar FaceWatch como pantalla de inicio.** Así, si el teléfono se
  reinicia (un corte de luz), FaceWatch se abre sola y sigue vigilando.
- En esa misma sección, **Permitir que se reabra sola**: después de cada actualización vuelve a
  vigilar sin que la toques.
- **Modo vigilancia** pone la pantalla negra con el brillo al mínimo. Tócala para ver los botones.
- Déjalo **enchufado**. Si el teléfono se calienta demasiado, FaceWatch baja el ritmo sola.

## Actualizaciones

FaceWatch busca una versión nueva cada hora y la instala sola. La primera vez Android pide permiso
para que FaceWatch pueda **instalar apps**: acéptalo. Con algunos fabricantes (Xiaomi y similares)
hay que tocar «Instalar» a mano cada vez.

**No desinstales la app para actualizarla:** al desinstalar se borran las personas registradas y
los ajustes.

## Ver la cámara desde otro equipo de casa

En **Ajustes → Vídeo en la red de casa** está la dirección del teléfono y **Copiar un enlace…**:
- en un navegador: `http://IP:8080/?token=CÓDIGO`;
- en VLC o un grabador (NVR): `rtsp://fw:CÓDIGO@IP:8554/live` (activar antes **Vídeo RTSP**).

El enlace lleva el **código de acceso**: no lo compartas. Sólo funciona dentro de tu red; el vídeo
no está cifrado, así que no abras puertos del router hacia el teléfono. Para verlo desde fuera, usa
una VPN (WireGuard, Tailscale…) o Home Assistant.

## Home Assistant (opcional)

- **Vídeo:** integración **Generic Camera**, con *Stream source* = el enlace RTSP, *Still image URL*
  = el enlace de la captura, y transporte RTSP **TCP**.
- **Avisos:** crea una automatización con disparador **Webhook** y pon su dirección en FaceWatch,
  **Avisos → Ajustes avanzados → Webhook**. Mejor con el **nombre** del ordenador de Home Assistant
  en vez de su IP: `http://NOMBRE-DEL-PC.local:8123/api/webhook/<id>`. El teléfono lo busca solo en
  la Wi-Fi aunque cambie la IP. Pulsa **Probar webhook**.
- Cada aviso trae la IP actual del teléfono (`device.ip`), por si quieres que Home Assistant la siga.

## Si algo no va

- **Dejó de vigilar:** abre FaceWatch y mira **Ajustes → Estado del sistema**; casi siempre es la
  optimización de batería o un permiso.
- **No llegan los avisos de Telegram:** «Enviar prueba a Telegram». Si falla, vuelve a vincular.
- **No reconoce a alguien:** vuelve a registrarlo con la luz del lugar. El umbral se ajusta en
  **Avisos → Ajustes avanzados**.
- **No se ve el vídeo:** el teléfono y el otro equipo deben estar en la misma Wi-Fi, y FaceWatch
  vigilando.

## Licencias

FaceWatch usa modelos y bibliotecas de terceros (MediaPipe, ONNX Runtime, SQLCipher y otros). Sus
licencias completas están en la app: **Ajustes → Licencias y condiciones**.
