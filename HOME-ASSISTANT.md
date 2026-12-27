# FaceWatch en Home Assistant: guía paso a paso

Con esta guía tendrás **todos tus teléfonos con FaceWatch en un solo panel** de Home Assistant: el
vídeo, la batería, la linterna, la alarma y los clips. El complemento se instala **una vez**. Después,
cada teléfono se añade respondiendo **«Sí»** a una pregunta.

![Panel FaceWatch con dos teléfonos de ejemplo: uno vigilando y otro apagado](img/complemento-panel.jpg)

*Ejemplo con dos teléfonos: «Cocina» está vigilando y «Salon» está apagado.*

1. [Antes de empezar](#1-antes-de-empezar)
2. [Instalar el complemento](#2-instalar-el-complemento)
3. [Añadir el primer teléfono](#3-añadir-el-primer-teléfono)
4. [Añadir más teléfonos](#4-añadir-más-teléfonos)
5. [Añadir un teléfono que está en otro lugar](#5-añadir-un-teléfono-que-está-en-otro-lugar)
6. [Ajustar cada teléfono](#6-ajustar-cada-teléfono)
7. [Usar el panel](#7-usar-el-panel)
8. [Grabar clips](#8-grabar-clips)
9. [Recibir avisos en Home Assistant](#9-recibir-avisos-en-home-assistant)
10. [Cambiar o quitar un teléfono](#10-cambiar-o-quitar-un-teléfono)
11. [Si algo falla](#11-si-algo-falla)
12. [Seguridad](#12-seguridad)
13. [Actualizar o desinstalar el complemento](#13-actualizar-o-desinstalar-el-complemento)

---

## 1. Antes de empezar

Necesitas:

- **Home Assistant funcionando**, en la misma red Wi-Fi que los teléfonos y en su puerto normal, el
  **8123**. El complemento se ha probado con la versión 2026.12.2.
- **FaceWatch instalado** en cada teléfono, versión **0.2.34343 o posterior**
  ([guía de instalación](README.md)).

No hace falta escribir direcciones, códigos ni configuración.

---

## 2. Instalar el complemento

Se hace una sola vez. Elige **una** de las dos formas.

### Forma A: copiando la carpeta

1. Descarga
   [facewatch-home-assistant.zip](https://github.com/alfacero/FaceWatch-descargas/releases/latest/download/facewatch-home-assistant.zip)
   y descomprímelo. Dentro hay una carpeta llamada `custom_components`.
2. Cópiala en la **carpeta de configuración** de Home Assistant, la que tiene el archivo
   `configuration.yaml`. Si ya hay una carpeta `custom_components`, júntalas: no borres lo que haya.
   - **Home Assistant OS:** instala el complemento **Samba share** y verás la carpeta `config` desde tu PC.
   - **Docker:** es la carpeta de tu PC que Home Assistant usa como `/config`.

Tiene que quedar así:

```
config
├── configuration.yaml
└── custom_components
    └── facewatch
        ├── manifest.json
        └── …
```

### Forma B: con una orden

En **Home Assistant OS**, abre el complemento **Terminal & SSH** y pega:

```
cd /config && wget -O /tmp/fw.zip https://github.com/alfacero/FaceWatch-descargas/releases/latest/download/facewatch-home-assistant.zip && unzip -o /tmp/fw.zip
```

En **Docker**, pega esto en el PC (cambia `homeassistant` si tu contenedor se llama de otra forma):

```
docker exec homeassistant sh -c "cd /config && wget -O /tmp/fw.zip https://github.com/alfacero/FaceWatch-descargas/releases/latest/download/facewatch-home-assistant.zip && unzip -o /tmp/fw.zip"
```

### Activarlo

1. **Reinicia Home Assistant:** Configuración → Sistema → botón de encendido, arriba a la derecha → Reiniciar.
2. Ve a **Configuración → Dispositivos y servicios → Añadir integración**.
3. Escribe **FaceWatch**, elígelo y pulsa **Enviar**.

**Todavía no verás ningún panel.** Es normal: aparece al añadir el primer teléfono.

---

## 3. Añadir el primer teléfono

1. Conecta el teléfono a la **misma Wi-Fi** que Home Assistant.
2. Abre FaceWatch y espera unos segundos en la pantalla principal. Sale esta pregunta:

   > **Encontré tu Home Assistant**
   > ¿Añadir esta cámara al panel FaceWatch de «Casa»?

3. Comprueba que el nombre es el de tu Home Assistant y pulsa **Sí**.
4. Pulsa **Iniciar vigilancia**.

En la barra izquierda de Home Assistant aparece **FaceWatch**. Si no lo ves, recarga la página.

**¿No sale la pregunta, o dijiste «No»?** En el teléfono: **Ajustes → Home Assistant → Buscar Home
Assistant**.

---

## 4. Añadir más teléfonos

**Repite sólo el paso 3** en cada teléfono. En Home Assistant no hay que tocar nada: cada uno aparece
con su propio bloque en el mismo panel. Caben hasta 32.

**Consejo:** ponle nombre a cada uno (paso 6) antes de añadir el siguiente. Un teléfono recién
instalado se llama «Cámara», y con varios iguales no sabrás cuál es cuál.

---

## 5. Añadir un teléfono que está en otro lugar

Un teléfono en otra casa no puede encontrar tu Home Assistant por la Wi-Fi. Necesita una **VPN**, que
es un túnel privado hasta tu red.

1. Prepara la VPN en el teléfono: [manual, sección 5](MANUAL.md#5-un-teléfono-en-otro-lugar-conectado-por-vpn).
   Haz los pasos 1 y 2; el resto lo hace el complemento.
2. En FaceWatch: **Ajustes → Home Assistant**.
3. En **Teléfono fuera de casa**, escribe la dirección de Home Assistant **dentro de la VPN** (por
   ejemplo, `10.8.0.1`).
4. Pulsa **Buscar Home Assistant** y responde **Sí**.

---

## 6. Ajustar cada teléfono

Estos ajustes se hacen **en el teléfono**, en **Ajustes** de FaceWatch. Cada teléfono tiene los suyos.

| Qué quieres | Dónde está |
|---|---|
| **Ponerle nombre** (Entrada, Garaje…) | Avisos → Nombre de la cámara |
| **Elegir qué avisa:** personas conocidas, caras desconocidas, alguien de espaldas | Avisos |
| **Usar la cámara delantera o la trasera** | Cámara |
| **Enderezar la imagen** | Cámara → Orientación automática |
| **Recibir avisos en Telegram** | Telegram |
| **Que Android no lo cierre** | Avanzado → Optimización de batería |

**El nombre se cambia en dos sitios.** El del teléfono es el que sale en los avisos. Si el teléfono ya
estaba en el panel, cámbialo también allí ([paso 10](#10-cambiar-o-quitar-un-teléfono)).

**Las personas se registran en cada teléfono,** en **Personas**. Home Assistant no reconoce caras: lo
hace el teléfono.

---

## 7. Usar el panel

Cada teléfono tiene un bloque con la imagen y sus botones. El botón **Datos** abre esta información, y la
flecha de arriba vuelve al panel:

| Dato | Qué significa |
|---|---|
| Vigilando | «Sí»: está funcionando. «No»: está parado, apagado o fuera de la red |
| Batería / Cargando | Cuánta carga tiene y si está enchufado |
| Temperatura | La de la batería del teléfono |
| Calor | Lo que dice Android: normal, templado, caliente… |
| Rendimiento | 100 % = a tope. Si baja, FaceWatch se está frenando para no calentarse |
| Imágenes por segundo | Lo fluido que puede ir el vídeo ahora mismo |
| Cámara delantera | «Sí»: usa la de la pantalla. «No»: usa la trasera |
| Versión | La versión de FaceWatch que tiene |

| Botón | Qué hace |
|---|---|
| Datos | Abre la página con los datos del teléfono |
| Linterna | La enciende o la apaga |
| Zoom | Acerca la imagen para mirar un momento, sin cortar el vídeo. Vuelve solo a 1× a los 2 minutos. Mientras tanto sólo vigila lo que se ve. Necesita la app con zoom |
| Sonido ambiente | Enciende o apaga el micrófono. Se oye en el vídeo del panel. Al recargar la página, toca en cualquier sitio: el navegador no deja sonar nada antes |
| Trasera / Delantera | Cambia de cámara |
| Alarma | Hace sonar el teléfono 30 segundos; otro toque lo calla |
| Actualizar | Busca una versión nueva. No sirve en la versión de Google Play |
| Reiniciar cámara | Cierra y abre la cámara si se quedó sin imagen |

- Debajo de Linterna, Sonido ambiente y Alarma se ve si están encendidos o apagados.
- La linterna sólo funciona con la cámara **trasera**.
- El sonido necesita el permiso del micrófono, que el teléfono pide al iniciar la vigilancia. Si dijiste
  que no: **Ajustes → Vídeo en la red de casa → Sonido ambiente**. Los clips se graban sin sonido.
- **La vigilancia sólo se puede iniciar en el teléfono.** Android no deja encender la cámara a distancia.

---

## 8. Grabar clips

1. En el bloque del teléfono, pulsa **Datos** y enciende **Grabar clips**. Viene apagado.
2. Cada vez que ese teléfono avise de una persona, Home Assistant graba **30 segundos**.
3. Los vídeos están en **Medios → facewatch**, en una carpeta por teléfono.

- Se borran solos a los **14 días**.
- Cada uno ocupa entre 5 y 13 MB. Si quedan menos de 2 GB libres, no se graba.
- El teléfono debe tener encendido **Vídeo RTSP** (viene encendido).

---

## 9. Recibir avisos en Home Assistant

Es **opcional**. Para avisos en el móvil, lo más sencillo es **Telegram**, que se configura en el propio
teléfono y no necesita Home Assistant.

Si quieres que Home Assistant haga algo cuando un teléfono ve a alguien (encender una luz, mandar una
notificación), usa el evento **`facewatch_event`**. Este ejemplo sirve para **todos** los teléfonos que
se añadieron solos, también los que añadas después:

1. **Configuración → Automatizaciones y escenas → Crear automatización → Crear nueva automatización.**
2. Menú **⋮** de arriba → **Editar en YAML**. Borra lo que haya, pega esto y guarda:

```yaml
alias: "FaceWatch: persona reconocida"
mode: queued
triggers:
  - trigger: event
    event_type: facewatch_event
conditions:
  - condition: template
    value_template: "{{ trigger.event.data.type == 'person.recognized' }}"
actions:
  - action: persistent_notification.create
    data:
      title: "FaceWatch: {{ trigger.event.data.person.label }}"
      message: "Visto en {{ trigger.event.data.device.name }}"
```

Para una cara desconocida, cambia `person.recognized` por `face.unknown` y quita
`{{ trigger.event.data.person.label }}`. Todos los tipos de aviso están en el
[manual, sección 6](MANUAL.md#6-webhooks-qué-son-y-para-qué-sirven).

> **Si en el teléfono habías puesto un webhook a mano, se respeta**, y entonces sus avisos van a ese
> webhook y no a `facewatch_event`. Para usar el evento, borra la dirección en **Ajustes → Webhook** y
> después pulsa **Desvincular** y **Buscar Home Assistant** en **Ajustes → Home Assistant**. Antes
> quita ese teléfono en Home Assistant ([paso 10](#10-cambiar-o-quitar-un-teléfono)).

---

## 10. Cambiar o quitar un teléfono

En Home Assistant: **Configuración → Dispositivos y servicios → FaceWatch**, menú **⋮** del teléfono.

- **Cambiarle el nombre:** ⋮ → Renombrar. Después recarga el panel.
- **Quitarlo:** en el panel FaceWatch, **Datos** → **Borrar este teléfono** (borra al primer toque, también si
  el teléfono ya no contesta). O bien, aquí mismo, ⋮ → Eliminar. Para que no vuelva a preguntar, responde «No» en el teléfono.

**Si cambia la dirección o el código del teléfono, no hagas nada:** él mismo avisa a Home Assistant.

La entrada que se llama sólo **FaceWatch** es la que permite añadir teléfonos. No la borres.

---

## 11. Si algo falla

| Qué pasa | Qué hacer |
|---|---|
| «FaceWatch» no sale en Añadir integración | Mira que la carpeta esté donde dice el paso 2, reinicia Home Assistant y recarga la página |
| El teléfono no pregunta | Comprueba que está en la misma Wi-Fi y pulsa Ajustes → Home Assistant → Buscar |
| «No se encontró» | Home Assistant tiene que estar encendido y en el puerto 8123. Una Wi-Fi «de invitados» no sirve |
| «Home Assistant ya tiene este teléfono» | Quítalo en Home Assistant (paso 10) y busca otra vez |
| «Apagado o sin conexión» | Mira el teléfono: batería, Wi-Fi y que esté vigilando |
| Se ven fotos sueltas en vez de vídeo | Enciende **Vídeo RTSP** en Ajustes → Vídeo en la red de casa y espera 30 segundos |
| No se graban clips | Enciende «Grabar clips» y «Vídeo RTSP», y mira si queda sitio en el disco |
| La linterna da error | Pulsa **Trasera** y prueba otra vez |

Los errores están en **Configuración → Sistema → Registros**: busca `facewatch`. El aviso «has not been
tested by Home Assistant» es normal en todo complemento que no viene con Home Assistant.

---

## 12. Seguridad

- **Tú decides:** sin tu «Sí» en el teléfono, no se manda ni el código ni el vídeo.
- **Si aparece un teléfono que no es tuyo,** quítalo. Home Assistant te avisa de cada uno que entra.
- **El vídeo y las órdenes van sin cifrar** dentro de tu red. Usa una buena contraseña de Wi-Fi, no
  abras puertos del router hacia los teléfonos y, desde fuera, entra por VPN.
- **Todos los usuarios de tu Home Assistant ven el panel**, no sólo los administradores.
- Los códigos de los teléfonos se guardan en la configuración de Home Assistant. **No compartas copias
  de esa carpeta.**

---

## 13. Actualizar o desinstalar el complemento

**Actualizar:** repite el paso 2 (sin «Añadir integración») y reinicia. Tus teléfonos se conservan.

**Desinstalar:**

1. En Dispositivos y servicios, elimina los teléfonos y la entrada FaceWatch.
2. Borra la carpeta `custom_components/facewatch` y reinicia.
3. En cada teléfono: **Ajustes → Home Assistant → Desvincular**.
