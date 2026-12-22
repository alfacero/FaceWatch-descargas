# FaceWatch: manual de uso

Este manual explica qué hace cada parte de FaceWatch y cómo sacarle partido. Para instalarla desde
cero está la [guía de instalación](README.md). Aquí se cuenta además cómo vigilar con un
teléfono **en otro lugar** (otra casa, un local) usando una VPN, y cómo usar los **webhooks** para
que FaceWatch active otras cosas: una cerradura, una alarma, luces.

**Índice:**
[1. Qué es](#1-qué-es-y-cómo-se-organiza) ·
[2. Uso diario](#2-uso-diario) ·
[3. Ver y controlar el teléfono](#3-ver-y-controlar-el-teléfono-desde-la-red) ·
[4. Un teléfono remoto por VPN](#4-un-teléfono-en-otro-lugar-conectado-por-vpn) ·
[5. Webhooks](#5-webhooks-qué-son-y-para-qué-sirven) ·
[6. Ejemplo: cerradura electrónica](#6-ejemplo-una-cerradura-electrónica-con-un-microcontrolador) ·
[7. Ejemplo: alarma de presencia](#7-ejemplo-una-alarma-que-salta-con-presencia) ·
[8. Otras ideas](#8-otras-automatizaciones) ·
[9. Problemas](#9-problemas-frecuentes)

---

## 1. Qué es y cómo se organiza

FaceWatch convierte un teléfono Android en una cámara que **reconoce a las personas registradas**,
sin internet y sin enviar las caras a ningún servicio. Tiene tres partes:

| Parte | Qué hace |
|---|---|
| **Vigilancia** | Analiza la cámara varias veces por segundo: detecta caras, las compara con las personas registradas y comprueba que sean reales (no una foto). |
| **Vídeo en la red** | Sirve el vídeo en directo por MJPEG (navegador) y RTSP (VLC, grabadores, Home Assistant), protegido con un código de acceso. |
| **Avisos** | Cuando pasa algo, lo cuenta por notificación, Telegram (con foto) y **webhook** (un mensaje a otro programa, como Home Assistant). |

Qué puede avisar:
- **Persona reconocida:** alguien registrado, con su nombre, la similitud y la prueba de vida.
- **Cara no reconocida** (opcional): una cara que no es de nadie registrado.
- **Persona sin cara** (opcional): alguien de espaldas, tapado o lejos, detectado por la silueta.
- **Estado del teléfono:** vigilancia parada o reanudada, cámara sin imagen, cargador
  desconectado, calor, cambio de IP y un latido periódico que dice «sigo aquí».

---

## 2. Uso diario

### Pantallas

- **Inicio:** dice si está vigilando y tiene **Iniciar / Detener vigilancia** y el **Modo
  vigilancia** (pantalla negra con brillo mínimo; al tocarla aparecen los botones).
- **Personas:** registrar (hasta 10), dar de baja, exportar e importar un archivo cifrado y la
  sincronización por Wi-Fi entre teléfonos.
- **Avisos:** qué avisar, por dónde (teléfono, Telegram, webhook), el nombre de la cámara, el
  **Historial de reconocimientos** (30 días) y los ajustes avanzados (umbrales, latido, webhook).
- **Ajustes:** vídeo en la red, pantalla de inicio, apariencia, **Estado del sistema** (permisos,
  batería, temperatura, red, último webhook) y **Licencias y condiciones**.

### Registrar bien a una persona

**Personas → Registrar persona:** mirar de frente (3 capturas) y girar la cabeza a un lado (2) y al
otro (2). El giro es parte de la prueba de vida: una foto no cambia de ángulo.

- Regístrala **con el teléfono ya colocado** donde va a vigilar y con esa luz.
- Se rechaza si hay dos caras, si la cara cambia a mitad o si se parece demasiado a alguien ya
  registrado.
- No se guardan fotos: sólo 128 números por persona, cifrados en el teléfono.

### Cómo decide

- Una persona se da por reconocida cuando coincide en **3 de 5 análisis seguidos** (≈1 segundo).
- **Umbral de similitud** (0,45 por defecto): por encima, «es esa persona». Si confunde a
  desconocidos, súbelo; si no reconoce a los tuyos, bájalo o vuelve a registrarlos.
- **Umbral de vida** (0,70 por defecto): una cara real da 0,95–1,00 y una foto en una pantalla
  menos de 0,35.
- Tras avisar de alguien, no vuelve a avisar de esa persona durante el *cooldown* (60 s).
- Para calibrar: **Ajustes → Mostrar caras en el vídeo** dibuja encima de cada cara su similitud
  y su vida. Apunta los valores de los tuyos y de algún desconocido y pon el umbral entre ambos.

> **Límite honesto:** con una cámara normal FaceWatch distingue una cara de una foto impresa o de una
> pantalla, pero no de una máscara buena ni de un vídeo de mucha calidad. Tenlo presente antes de
> que abra una puerta (ver [sección 6](#6-ejemplo-una-cerradura-electrónica-con-un-microcontrolador)).

### Dejarla vigilando semanas

- **Ajustes → Pantalla de inicio → Usar FaceWatch como pantalla de inicio:** tras un corte de luz
  vuelve sola.
- **Permitir que se reabra sola:** tras cada actualización vuelve a vigilar.
- **Optimización de batería: sin restricciones.**
- Enchufada. Si se calienta, baja el ritmo sola; sólo se detiene si Android declara calor
  «crítico».
- Si la cámara deja de dar imagen, la reabre sola y avisa (`device.camera`).

---

## 3. Ver y controlar el teléfono desde la red

En **Ajustes → Vídeo en la red de casa** está la IP del teléfono, el **código de acceso** y
**Copiar un enlace**:

| Para | Dirección |
|---|---|
| Navegador | `http://IP:8080/?token=CÓDIGO` |
| VLC, grabador, Home Assistant | `rtsp://fw:CÓDIGO@IP:8554/live` (activar **Vídeo RTSP**) |

Con el mismo código, en el puerto 8080, el teléfono acepta órdenes (cabecera
`Authorization: Bearer CÓDIGO`):

| Petición | Qué hace |
|---|---|
| `GET /info` | Versión, cámara, si vigila, batería, si carga, alarma sonando |
| `POST /control` `{"cmd":"alarm","seconds":60}` | Hace sonar la alarma del teléfono (1–300 s) |
| `POST /control` `{"cmd":"alarm_stop"}` | La calla |
| `POST /control` `{"cmd":"camera","front":true}` | Cambia a la cámara frontal (`false`, trasera) |
| `POST /control` `{"cmd":"restart_camera"}` | Reabre la cámara sin cortar el vídeo |
| `POST /control` `{"cmd":"update"}` | Busca una versión nueva ahora |
| `GET /torch` · `POST /torch` `{"on":true,"seconds":300}` | Linterna (sólo cámara trasera; 0 = fija) |

Con la vigilancia parada el teléfono no responde.

> El vídeo y las órdenes **no van cifrados**. No abras puertos del router hacia el teléfono: para
> llegar desde fuera usa una VPN (sección 4).

---

## 4. Un teléfono en otro lugar, conectado por VPN

### El problema

Dentro de casa, todo se encuentra solo por la Wi-Fi: el teléfono busca a Home Assistant por su
nombre (`NOMBRE-PC.local`) y Home Assistant sabe la IP del teléfono porque se la manda en cada
aviso. Pero un teléfono **en otro lugar** (una segunda vivienda, un local, el garaje con otra
conexión) está en otra red: ni Home Assistant le llega ni él encuentra a Home Assistant.

La solución es una **VPN**: un túnel cifrado que pone al teléfono remoto «dentro» de la red de casa
con una dirección fija, por ejemplo `10.8.0.4`. Este manual usa **WireGuard**, que es gratuita,
rápida y gasta poca batería.

```
   Otro lugar                     Internet                        Casa
 ┌────────────────┐                                   ┌──────────────────────────────┐
 │ Teléfono       │   túnel WireGuard (UDP 51820)     │ Router ── PC/servidor        │
 │ FaceWatch      │ ════════════════════════════════▶ │          WireGuard 10.8.0.1  │
 │ 10.8.0.4       │                                   │          Home Assistant      │
 └────────────────┘                                   └──────────────────────────────┘
   webhook  ──▶ 10.8.0.1:8123   (avisos, latido)
   ◀── vídeo, /info, linterna, alarma  (HA pide a 10.8.0.4)
```

### Qué hace falta

1. **Un servidor WireGuard en casa**, encendido siempre. Puede ser:
   - el mismo PC de Home Assistant (WireGuard para Windows, o el paquete `wireguard` en Linux);
   - el **router**, si lo trae (OpenWrt, Fritz!Box, UniFi, MikroTik y muchos otros);
   - el complemento WireGuard de Home Assistant OS.
2. **Un puerto UDP abierto** en el router hacia ese servidor (por defecto `51820`).
3. **Un nombre fijo para tu casa**: la IP pública de casa suele cambiar, así que conviene un DNS
   dinámico (DuckDNS, No-IP, Cloudflare…) del tipo `micasa.duckdns.org`.
4. En el teléfono remoto, la app **WireGuard** (Google Play o F-Droid).

> Si tu proveedor de internet usa **CG-NAT** (no tienes IP pública propia), no podrás abrir el
> puerto. Entonces usa una VPN que no lo necesite, como **Tailscale** (FaceWatch acepta sus
> direcciones `100.x.x.x` sin más) o pide a tu proveedor una IP pública.

### Paso 1: el servidor

Genera un par de claves para el servidor y otro para cada teléfono (`wg genkey | tee priv | wg pubkey
> pub`, o el botón «Generar» de la app WireGuard). En el servidor:

```ini
[Interface]
Address    = 10.8.0.1/24
ListenPort = 51820
PrivateKey = <clave privada del servidor>

# Teléfono de la segunda vivienda
[Peer]
PublicKey  = <clave pública del teléfono>
AllowedIPs = 10.8.0.4/32
```

Cada teléfono nuevo es otro bloque `[Peer]` con la siguiente dirección (`10.8.0.5/32`…).
Reinicia el servicio WireGuard tras añadirlo.

Si Home Assistant corre en el mismo PC, permite en su cortafuegos las conexiones al puerto `8123`
que llegan por el túnel.

### Paso 2: el teléfono remoto

En la app WireGuard, crea un túnel:

```ini
[Interface]
Address    = 10.8.0.4/32
PrivateKey = <clave privada del teléfono>

[Peer]
PublicKey           = <clave pública del servidor>
Endpoint            = micasa.duckdns.org:51820
AllowedIPs          = 10.8.0.0/24
PersistentKeepalive = 25
```

- `AllowedIPs = 10.8.0.0/24` hace que **sólo** el tráfico hacia casa vaya por el túnel. Telegram y
  las actualizaciones siguen saliendo directas, sin cargar tu conexión de casa.
- `PersistentKeepalive = 25` mantiene el túnel abierto: es siempre el teléfono quien llama, así
  que Home Assistant puede llegarle aunque el teléfono esté detrás de otro router.
- En Android: **Ajustes → Redes → VPN → WireGuard → VPN siempre activa**. Y en WireGuard,
  batería **sin restricciones**, igual que FaceWatch.

Comprueba desde el PC de casa que responde: `ping 10.8.0.4`.

### Paso 3: FaceWatch en el teléfono remoto

En **Avisos → Ajustes avanzados → Webhook**:

| Campo | Valor |
|---|---|
| URL | `http://NOMBRE-PC.local:8123/api/webhook/<id>` |
| Dirección de respaldo por la VPN | `10.8.0.1` |

Así el **mismo** ajuste vale dentro y fuera de casa:
- en la Wi-Fi de casa, el teléfono encuentra `NOMBRE-PC.local` por mDNS y va directo;
- en otro lugar nadie responde a ese nombre, así que usa la dirección de respaldo y va por la VPN.

Pulsa **Probar webhook**: debe dar 200. En el registro del teléfono se ve por dónde fue
(`→ 10.8.0.1 (respaldo)`).

No hace falta decirle a Home Assistant la IP del teléfono: cada aviso lleva en `device.ip` la
dirección **por la que llegó** (aquí, `10.8.0.4`), y si cambia, el teléfono manda `device.network`
al momento y la repite en cada latido.

### Paso 4: Home Assistant

1. Un `input_text` que guarde la IP del teléfono, con la de la VPN como valor inicial:

   ```yaml
   input_text:
     facewatch_ip_campo:
       name: "FaceWatch IP campo"
       initial: "10.8.0.4"
   ```

2. Una automatización que la actualice con cada aviso:

   ```yaml
   - alias: "FaceWatch: IP del teléfono del campo"
     triggers:
       - trigger: webhook
         webhook_id: "facewatch_xxxxxxxx"     # el mismo id que en la URL del webhook
         allowed_methods: [POST]
         local_only: true
     conditions:
       - "{{ trigger.json.device.name == 'Campo' }}"   # el «Nombre de la cámara» del teléfono
       - "{{ trigger.json.device.ip is defined and trigger.json.device.ip != states('input_text.facewatch_ip_campo') }}"
     actions:
       - action: input_text.set_value
         target: {entity_id: input_text.facewatch_ip_campo}
         data: {value: "{{ trigger.json.device.ip }}"}
   ```

3. La cámara (integración **Generic Camera** o go2rtc) con
   `rtsp://fw:CÓDIGO@{{ states('input_text.facewatch_ip_campo') }}:8554/live`, transporte **TCP**.
   Las órdenes (`rest_command`, alarma, linterna) usan la misma plantilla. Hay un ejemplo completo
   en la [sección 7](#7-ejemplo-una-alarma-que-salta-con-presencia).

4. Un aviso si el teléfono deja de dar señales (por ejemplo, se fue la luz allí):

   ```yaml
   - alias: "FaceWatch campo: sin latido"
     triggers:
       - trigger: webhook
         webhook_id: "facewatch_xxxxxxxx"
         allowed_methods: [POST]
         local_only: true
     conditions: "{{ trigger.json.device.name == 'Campo' }}"
     mode: restart          # cada aviso reinicia la espera
     actions:
       - delay: "00:15:00"  # 3 latidos de 5 min sin noticias
       - action: notify.notify
         data: {message: "El teléfono del campo no da señales desde hace 15 minutos."}
   ```

### Lo que cambia con un teléfono remoto

- **Personas:** la sincronización por Wi-Fi sólo funciona dentro de la misma Wi-Fi. Para llevar las
  personas al teléfono remoto usa **Personas → Archivo cifrado** (un `.fwp` con contraseña).
- **Vídeo:** a 1280 px son unos 2 Mbps de subida desde el lugar remoto. Lo normal es que go2rtc o
  Home Assistant sólo lo pidan cuando alguien mira o graba; para mirar a menudo, comprueba que la
  conexión de allí lo aguanta.
- **Telegram** no necesita la VPN: si el túnel se cae, los avisos con foto siguen llegando.
- **Si el túnel se cae**, los webhooks se reintentan (hasta 5 veces, con esperas crecientes) y los
  latidos vuelven a llegar en cuanto se recupera.
- **Teléfonos Xiaomi, Oppo, Huawei y similares** con el sistema del fabricante suelen cerrar la VPN
  al bloquear la pantalla. Si no hay más remedio, dales «Autoencendido» y batería «Sin
  restricciones» a FaceWatch **y** a WireGuard.

---

## 5. Webhooks: qué son y para qué sirven

### La idea

Un **webhook** es un mensaje que FaceWatch envía a otro programa **en el momento en que pasa algo**.
Técnicamente es una petición HTTP `POST` con un JSON a la dirección que tú elijas.

Telegram te avisa a **ti**. El webhook avisa a una **máquina**, que puede **hacer** algo:
encender luces, abrir una cerradura, disparar una sirena, grabar un clip, apuntar en una hoja de
cálculo… FaceWatch no necesita saber nada de esos aparatos: sólo cuenta lo que vio, y el receptor
decide qué hacer.

Receptores habituales:
- **Home Assistant** (disparador «Webhook» de una automatización). Es lo más práctico: desde ahí
  se controla casi cualquier aparato.
- **Node-RED** o **n8n** (flujos visuales).
- **Un microcontrolador** (ESP32, ESP8266, Raspberry Pi Pico W) con un pequeño servidor web.
- Un programa propio en cualquier lenguaje.

FaceWatch tiene **una sola** dirección de webhook. Si quieres que el aviso llegue a varios sitios,
mándalo a Home Assistant (o Node-RED) y reparte desde ahí.

### Qué eventos manda

| `type` | Cuándo |
|---|---|
| `person.recognized` | Una persona registrada, con nombre, similitud y prueba de vida |
| `face.unknown` | Una cara que no es de nadie registrado (si está activado) |
| `person.detected` | Una persona sin cara reconocible (si está activado) |
| `device.monitoring_started` / `device.monitoring_stopped` | La vigilancia empezó o se paró (`reason`: `user`, `thermal`, `reboot`, `app_updated`…) |
| `device.heartbeat` | Latido: «sigo vigilando» (cada 5 min por defecto) |
| `device.camera` | La cámara se quedó sin imagen (`stalled`) o volvió (`recovered`) |
| `device.power` | Cargador conectado o desconectado |
| `device.thermal` | Cambió el estado térmico (`moderate`, `severe`…) |
| `device.network` | Cambió la IP del teléfono |
| `device.test` | El botón «Probar webhook» |

### Cómo es un aviso

```json
{
  "schema": "facewatch.event.v1",
  "event_id": "3f1c2a9e-7d4b-4c1e-9a55-0b8e6f2d1c77",
  "type": "person.recognized",
  "occurred_at": "2026-12-14T14:32:05.120-03:00",
  "device": {"id": "c0a8f1e2", "name": "Entrada", "app_version": "0.2.30298", "ip": "192.168.1.44"},
  "person": {"id": "7b0e…", "label": "Ana", "tags": []},
  "match": {
    "similarity": 0.78, "margin": 0.21, "threshold": 0.45,
    "liveness": 0.94, "liveness_checked": true, "frames_confirmed": 3,
    "model_id": "…"
  },
  "record_clip": false
}
```

- `face.unknown` y `person.detected` no llevan `person` ni `match`, sino
  `"presence": {"score": 0.72, "liveness": null, "liveness_checked": false}`.
- Los `device.*` llevan `reason` y un bloque `status` (vigilando, tiempo encendido, fps,
  temperatura, batería, personas cargadas…).
- `liveness_checked: false` significa que **no se comprobó** que la cara fuera real. Cualquier
  automatización delicada debe exigir `true`.

Cabeceras:

| Cabecera | Para qué |
|---|---|
| `X-FaceWatch-Event` | El tipo, para filtrar sin leer el cuerpo |
| `X-FaceWatch-Delivery` | El `event_id`: si llega dos veces (un reintento), el receptor lo ignora |
| `X-FaceWatch-Timestamp` | Segundos desde 1970 en que se envió |
| `X-FaceWatch-Signature` | `sha256=` + HMAC-SHA256 en hexadecimal de `"<timestamp>.<cuerpo>"` con el secreto |

### Seguridad del webhook

- **Secreto para firmar** (Avisos → Ajustes avanzados → «Generar secreto»): con él, el receptor
  puede comprobar que el mensaje viene de tu teléfono y no lo ha cambiado nadie. La clave HMAC es
  el texto del secreto tal cual (los 64 caracteres hexadecimales en UTF-8, no los bytes que
  representan).
- El receptor debe **rechazar** firmas que no coincidan, marcas de tiempo con más de 5 minutos de
  diferencia y `event_id` ya vistos. Así nadie puede repetir un aviso viejo.
- `http://` sólo se acepta hacia la red local o la VPN (10.x, 172.16–172.31, 192.168.x, 100.64–100.127 de Tailscale,
  `*.local`, `*.lan`, `*.home.arpa` o un nombre sin puntos). Hacia internet hace falta `https://`.
- FaceWatch no sigue redirecciones: un receptor no puede desviar los datos a otro sitio.
- Entrega: hasta 5 intentos con esperas crecientes, también tras reiniciar el teléfono. Un 2xx es
  éxito; un 4xx (salvo 408 y 429) es un error de configuración y no se reintenta.
- **Home Assistant no comprueba la firma.** Allí la protección es que el id del webhook es largo y
  secreto y que `local_only: true` sólo acepta llamadas desde la red local o la VPN.

---

## 6. Ejemplo: una cerradura electrónica con un microcontrolador

**Objetivo:** cuando FaceWatch reconoce a alguien de la familia en la puerta, un ESP32 activa un relé
que abre una cerradura eléctrica (un pestillo o *cerradero* eléctrico de 12 V).

> **⚠️ Antes de nada.** El reconocimiento facial puede equivocarse, y la prueba de vida no detiene
> una máscara buena ni un vídeo de calidad. Una cerradura que se abre **sólo** con la cara es más
> cómoda que segura. Recomendaciones:
> - úsala para una puerta interior, el garaje o un portal con otra cerradura detrás, **no** como
>   única protección de la casa;
> - exige `liveness_checked: true`, vida alta (≥ 0,90) y similitud por encima de tu umbral con
>   margen;
> - limita las horas y a las personas que pueden abrir;
> - pon un **pulsador o llave mecánica** para abrir siempre, y elige un pestillo que quede
>   **cerrado** si se va la luz (*fail-secure*);
> - el teléfono, mejor **dentro**, mirando a través de un cristal o una mirilla, para que no puedan
>   tapar o manipular la cámara.

### Material

- ESP32 (cualquier placa DevKit) con alimentación de 5 V.
- Módulo de relé de 1 canal (o un MOSFET si el pestillo es de corriente continua), y un diodo en
  paralelo con la bobina del pestillo.
- Pestillo eléctrico de 12 V y su fuente.

```
 ESP32 GPIO 26 ──▶ IN  módulo relé    COM ──── +12 V fuente
 ESP32 GND     ──▶ GND               NO  ──── pestillo (+)
 ESP32 5V      ──▶ VCC                         pestillo (−) ──── GND 12 V
```

### Opción A (recomendada): FaceWatch → Home Assistant → ESP32 con ESPHome

Home Assistant recibe el aviso, aplica las condiciones y manda al ESP32 que abra. Así también ves
quién abrió en el historial, puedes desactivarlo con un interruptor y el resto de avisos siguen
llegando a Home Assistant.

**1. El ESP32 con ESPHome** (`cerradura.yaml`):

```yaml
esphome:
  name: cerradura

esp32:
  board: esp32dev

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password

api:
  encryption:
    key: !secret api_key      # la conexión con Home Assistant va cifrada

ota:
  - platform: esphome
    password: !secret ota_password

switch:
  - platform: gpio
    id: rele
    name: "Abrir puerta"
    pin: GPIO26
    restore_mode: ALWAYS_OFF  # al arrancar, siempre cerrada
    on_turn_on:
      - delay: 3s             # abre 3 segundos y vuelve a cerrar sola
      - switch.turn_off: rele
```

**2. En Home Assistant**, un interruptor para activar o no la apertura facial, y la automatización:

```yaml
input_boolean:
  apertura_facial:
    name: "Abrir la puerta con la cara"
```

```yaml
- alias: "Puerta: abrir a la familia"
  mode: single                # ignora los avisos que lleguen mientras se abre
  triggers:
    - trigger: webhook
      webhook_id: "facewatch_xxxxxxxx"
      allowed_methods: [POST]
      local_only: true
  conditions:
    - condition: state
      entity_id: input_boolean.apertura_facial
      state: "on"
    - condition: time
      after: "07:00:00"
      before: "23:00:00"
    - condition: template
      value_template: >-
        {% set j = trigger.json %}
        {{ j.type == 'person.recognized'
           and j.device.name == 'Entrada'
           and j.person.label in ['Ana', 'Luis', 'Marta']
           and j.match.liveness_checked
           and j.match.liveness >= 0.90
           and j.match.similarity >= 0.55 }}
  actions:
    - action: switch.turn_on
      target: {entity_id: switch.cerradura_abrir_puerta}
    - action: notify.notify
      data:
        message: "Puerta abierta para {{ trigger.json.person.label }} (similitud {{ trigger.json.match.similarity }})."
```

Puedes tener varias automatizaciones con el **mismo** `webhook_id`: Home Assistant las dispara
todas, y cada una filtra lo suyo.

### Opción B: FaceWatch → ESP32 directamente (sin Home Assistant)

Si no tienes Home Assistant, el ESP32 puede recibir el webhook él mismo. En FaceWatch pon como URL
`http://cerradura.local/facewatch` (o la IP fija del ESP32, reservada en el router) y **genera un
secreto**: aquí la firma es lo único que impide que cualquiera en tu Wi-Fi abra la puerta.

Como sólo hay una URL de webhook, en este montaje los avisos van únicamente a la cerradura
(Telegram sigue funcionando aparte).

Código para Arduino IDE (placa ESP32, biblioteca **ArduinoJson 7**):

```cpp
#include <WiFi.h>
#include <WebServer.h>
#include <ESPmDNS.h>
#include <ArduinoJson.h>
#include <mbedtls/md.h>
#include <time.h>

const char* WIFI_SSID   = "MiWiFi";
const char* WIFI_PASS   = "clave-wifi";
const char* SECRETO     = "pega-aqui-el-secreto-de-FaceWatch";   // los 64 caracteres
const char* PERMITIDOS[] = {"Ana", "Luis", "Marta"};
const int   PIN_RELE    = 26;
const unsigned long APERTURA_MS = 3000;

WebServer server(80);
String ultimosIds[8];   // event_id ya usados (contra repeticiones)
int    siguienteId = 0;

String hmacHex(const String& mensaje) {
  uint8_t out[32];
  mbedtls_md_context_t ctx;
  mbedtls_md_init(&ctx);
  mbedtls_md_setup(&ctx, mbedtls_md_info_from_type(MBEDTLS_MD_SHA256), 1);
  mbedtls_md_hmac_starts(&ctx, (const uint8_t*)SECRETO, strlen(SECRETO));
  mbedtls_md_hmac_update(&ctx, (const uint8_t*)mensaje.c_str(), mensaje.length());
  mbedtls_md_hmac_finish(&ctx, out);
  mbedtls_md_free(&ctx);
  char hex[65];
  for (int i = 0; i < 32; i++) sprintf(hex + i * 2, "%02x", out[i]);
  return String(hex);
}

bool igualesSinFiltrarTiempo(const String& a, const String& b) {
  if (a.length() != b.length()) return false;
  uint8_t d = 0;
  for (size_t i = 0; i < a.length(); i++) d |= a[i] ^ b[i];
  return d == 0;
}

bool yaVisto(const String& id) {
  for (auto& s : ultimosIds) if (s == id) return true;
  ultimosIds[siguienteId] = id;
  siguienteId = (siguienteId + 1) % 8;
  return false;
}

bool permitido(const char* nombre) {
  for (auto p : PERMITIDOS) if (strcmp(p, nombre) == 0) return true;
  return false;
}

void abrir() {
  digitalWrite(PIN_RELE, HIGH);
  delay(APERTURA_MS);
  digitalWrite(PIN_RELE, LOW);
}

void recibir() {
  String cuerpo = server.arg("plain");
  String ts     = server.header("X-FaceWatch-Timestamp");
  String firma  = server.header("X-FaceWatch-Signature");

  // 1. Firma: el mensaje viene de FaceWatch y nadie lo cambió.
  if (!igualesSinFiltrarTiempo(firma, "sha256=" + hmacHex(ts + "." + cuerpo))) {
    server.send(401, "text/plain", "firma incorrecta"); return;
  }
  // 2. Hora: no es un mensaje viejo repetido (máx. 5 min de diferencia).
  long ahora = time(nullptr);
  if (ahora < 1700000000 || labs(ahora - ts.toInt()) > 300) {
    server.send(401, "text/plain", "hora fuera de rango"); return;
  }
  JsonDocument j;
  if (deserializeJson(j, cuerpo)) { server.send(400, "text/plain", "json"); return; }

  // 3. Un mismo aviso no abre dos veces.
  if (yaVisto(j["event_id"].as<String>())) { server.send(200, "text/plain", "repetido"); return; }

  // 4. Las condiciones para abrir.
  bool abre = j["type"] == "person.recognized"
           && permitido(j["person"]["label"] | "")
           && (j["match"]["liveness_checked"] | false)
           && (j["match"]["liveness"] | 0.0) >= 0.90
           && (j["match"]["similarity"] | 0.0) >= 0.55;

  // Responder antes de abrir, para que FaceWatch no espere ni reintente.
  server.send(200, "text/plain", abre ? "abierto" : "ignorado");
  if (abre) abrir();
}

void setup() {
  pinMode(PIN_RELE, OUTPUT);
  digitalWrite(PIN_RELE, LOW);
  WiFi.begin(WIFI_SSID, WIFI_PASS);
  while (WiFi.status() != WL_CONNECTED) delay(250);
  configTime(0, 0, "pool.ntp.org");          // hora real para comprobar la marca de tiempo
  MDNS.begin("cerradura");                   // responde a cerradura.local
  const char* cabeceras[] = {"X-FaceWatch-Timestamp", "X-FaceWatch-Signature"};
  server.collectHeaders(cabeceras, 2);
  server.on("/facewatch", HTTP_POST, recibir);
  server.begin();
}

void loop() { server.handleClient(); }
```

Para probarlo, **sin** conectar todavía el pestillo: en FaceWatch, «Probar webhook» debe dar 200
(el ESP32 responde «ignorado», porque es un `device.test`). Si da 401, el secreto no coincide o el
ESP32 aún no tiene la hora.

---

## 7. Ejemplo: una alarma que salta con presencia

**Objetivo:** cuando no hay nadie en casa («alarma armada»), si FaceWatch ve una **cara
desconocida** o a una **persona sin cara**, que suene una sirena, que el teléfono pite y encienda
la linterna, que se grabe un clip y que te llegue un aviso. Si quien entra es alguien de la
familia, la alarma se desarma sola.

### En FaceWatch

**Avisos → Qué avisar:** activa «Persona reconocida», «Cara no reconocida» y «Persona sin cara».
El mínimo entre avisos de cada tipo (120 s por defecto) evita una avalancha.

### En Home Assistant

```yaml
input_boolean:
  alarma_armada:
    name: "Alarma armada"

rest_command:
  facewatch_entrada_alarma:
    url: "http://{{ states('input_text.facewatch_ip_entrada') }}:8080/control"
    method: post
    headers:
      Authorization: !secret facewatch_entrada_bearer      # "Bearer CÓDIGO"
      Content-Type: application/json
    payload: '{"cmd": "alarm", "seconds": {{ segundos | default(120) }}}'
  facewatch_entrada_alarma_parar:
    url: "http://{{ states('input_text.facewatch_ip_entrada') }}:8080/control"
    method: post
    headers:
      Authorization: !secret facewatch_entrada_bearer
      Content-Type: application/json
    payload: '{"cmd": "alarm_stop"}'
  facewatch_entrada_linterna:
    url: "http://{{ states('input_text.facewatch_ip_entrada') }}:8080/torch"
    method: post
    headers:
      Authorization: !secret facewatch_entrada_bearer
      Content-Type: application/json
    payload: '{"on": true, "seconds": 300}'
```

La sirena puede ser cualquier cosa que Home Assistant controle: un enchufe inteligente, una sirena
Zigbee o Z-Wave, u otro ESP32 con un relé y un zumbador (como en la sección 6). Aquí se llama
`switch.sirena`.

```yaml
- alias: "Alarma: intruso"
  mode: single
  triggers:
    - trigger: webhook
      webhook_id: "facewatch_xxxxxxxx"
      allowed_methods: [POST]
      local_only: true
  conditions:
    - condition: state
      entity_id: input_boolean.alarma_armada
      state: "on"
    - "{{ trigger.json.type in ['face.unknown', 'person.detected'] }}"
  actions:
    - action: switch.turn_on
      target: {entity_id: switch.sirena}
    - action: rest_command.facewatch_entrada_alarma
      data: {segundos: 120}
    - action: rest_command.facewatch_entrada_linterna
    - action: camera.record          # la carpeta debe estar en allowlist_external_dirs
      target: {entity_id: camera.facewatch_entrada}
      data:
        filename: "/config/media/alarma_{{ now().strftime('%Y%m%d_%H%M%S') }}.mp4"
        duration: 30
    - action: notify.notify
      data:
        title: "🚨 Alarma"
        message: >-
          {{ 'Cara desconocida' if trigger.json.type == 'face.unknown' else 'Persona' }}
          en {{ trigger.json.device.name }} a las {{ now().strftime('%H:%M') }}.
    - delay: "00:02:00"
    - action: switch.turn_off
      target: {entity_id: switch.sirena}

- alias: "Alarma: desarmar al llegar la familia"
  triggers:
    - trigger: webhook
      webhook_id: "facewatch_xxxxxxxx"
      allowed_methods: [POST]
      local_only: true
  conditions:
    - condition: state
      entity_id: input_boolean.alarma_armada
      state: "on"
    - "{{ trigger.json.type == 'person.recognized' and trigger.json.match.liveness_checked and trigger.json.match.liveness >= 0.90 }}"
  actions:
    - action: input_boolean.turn_off
      target: {entity_id: input_boolean.alarma_armada}
    - action: switch.turn_off
      target: {entity_id: switch.sirena}
    - action: rest_command.facewatch_entrada_alarma_parar
    - action: notify.notify
      data: {message: "Alarma desarmada: ha llegado {{ trigger.json.person.label }}."}
```

Ideas para completarla:
- **Armarla sola** cuando todos los móviles de la familia salen de casa (zona *home* de la app de
  Home Assistant) y desarmarla al volver.
- Dar unos segundos de margen antes de la sirena (un `delay` de 20 s con una condición que la
  cancele si mientras tanto se reconoce a alguien de la familia).
- Avisar si la cámara deja de vigilar con la alarma armada (`device.monitoring_stopped` o
  `device.camera` con `stalled`): alguien podría haberla tapado o desenchufado.

> Igual que con la cerradura: FaceWatch es una ayuda, **no** sustituye a una alarma certificada
> con central receptora.

---

## 8. Otras automatizaciones

| Evento | Idea |
|---|---|
| `person.recognized` | Encender la luz del recibidor de noche; poner la música o la calefacción de quien llega; aviso «los niños han llegado del colegio» |
| `person.recognized` con una persona concreta | Avisar a alguien cuando llega un familiar mayor o la persona que cuida a los niños |
| `face.unknown` en la puerta | Hacer sonar el timbre en el móvil y mostrar la cámara en la tele o en una tablet |
| `person.detected` de noche | Encender los focos del jardín 5 minutos |
| `device.power` (`power_disconnected`) | Aviso: se ha ido la luz o han desenchufado el teléfono |
| `device.thermal` (`severe`) | Encender un ventilador con un enchufe inteligente; avisar para mover el teléfono del sol |
| `device.heartbeat` que no llega | Avisar de que el teléfono dejó de vigilar (ejemplo en la sección 4) |
| Cualquier aviso de personas | Apuntarlo en una hoja de cálculo o un registro (n8n, Node-RED) |

---

## 9. Problemas frecuentes

**«Probar webhook» falla:**
- *No encuentra `NOMBRE.local`:* el ordenador no responde a mDNS en esa red. En Windows, la red
  debe ser «Privada», no «Pública», o el cortafuegos debe dejar pasar UDP 5353. Si no, pon la IP o
  rellena la dirección de respaldo.
- *HTTP 404:* el id del webhook no coincide con el de la automatización.
- *HTTP 401 en un receptor propio:* el secreto no coincide, o el reloj del receptor está mal.
- *Sin conexión:* el receptor está apagado, en otra red, o un cortafuegos lo bloquea.

**El teléfono remoto no llega a casa:**
1. ¿La app WireGuard muestra el túnel activo y con datos recibidos recientes («Último saludo»)?
2. ¿El DNS dinámico apunta a la IP pública actual de casa?
3. ¿El puerto UDP 51820 está abierto en el router hacia el servidor WireGuard?
4. ¿El teléfono tiene «VPN siempre activa» y WireGuard sin restricciones de batería?

**Home Assistant no ve el vídeo del teléfono remoto, pero los avisos llegan:** mira el `input_text`
de su IP en Herramientas para desarrolladores → Estados: debe ser la de la VPN (`10.8.0.x`). Desde
el PC, `ping` a esa dirección. FaceWatch debe estar vigilando: sin vigilancia no sirve vídeo.

**Se dispara la cerradura o la alarma cuando no debe:** sube el umbral de similitud o el de vida,
vuelve a registrar a la persona con la luz del lugar, y revisa con «Mostrar caras en el vídeo» los
valores reales que salen en esa puerta.

**Dejó de vigilar:** Ajustes → Estado del sistema muestra el motivo de la última parada y qué
permiso falta.
