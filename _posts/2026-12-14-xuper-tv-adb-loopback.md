---
layout: post
title: "Xuper TV (Parte 1): dropper trojanizado con capacidades de control remoto mediante ADB-loopback"
categories: [Android, Hacking, Mobile]
permalink: "blog/xuper-tv-adb-loopback"
published: yes
mermaid: yes
---

<img src="/assets/img/xuper-tv/fb-xuper-argentina.png" alt="Xuper TV ejecutándose en un televisor — captura real publicada por usuarios en Facebook">

<div class="aviso ok">
<strong>Propósito de esta investigación:</strong> este análisis se realiza de forma proactiva y con fines exclusivamente defensivos. El objetivo es documentar la amenaza, recomendar medidas de detección y mitigación, y ayudar a entidades financieras, equipos de seguridad y usuarios a protegerse frente a este tipo de malware.
</div>

| Campo | Información |
|---|---|
| **Clasificación** | Malware Android / Dropper / Remote Access Trojan (RAT) |
| **Nivel de riesgo** | <span class="chip rojo">CRÍTICO</span> |
| **Categoría** | Android Malware – Banking Threat – Remote Device Control |
| **Fecha de análisis** | diciembre de 2026 |
| **Estado** | Análisis estático y dinámico parcial |
| **Ámbito** | Seguridad de dispositivos móviles, banca digital y prevención de fraude financiero |

---

## 1. IDENTIFICACIÓN DE LA MUESTRA

| Campo | Información |
|---|---|
| Nombre del archivo | `Xuper_tv_latest_Version.apk` |
| Tamaño | 39 MB |
| Paquete Android | `com.msandroid.mobile` |
| Aplicación interna | `com.mobile.brasiltv` |
| Nombre comercial | Xuper TV / BrasilTV |
| SHA-256 | `0960057e2cb35fd08bbb471643bcfab3ccdf5b829c31ebcc8e6a9c19ea8e590b` |
| SHA-1 | `4d0b393825a1314dcf0145bf4f10ea1a2dc70b02` |
| MD5 | `9526c28fcd99bc6538aba9e5cde15abc` |
| Certificado de firma | Autofirmado |
| Common Name (CN) | `magisapp` |
| SHA-256 del certificado | `D3:0D:C6:0F:D8:62:5D:49:FA:4E:82:EB:44:2C:93:07:74:3F:96:21:00:4B:94:E2:29:DC:C0:1F:6A:90:35:FF` |
| Validez del certificado | Hasta 2123 |
| Empaquetador identificado | ijiami (爱加密) |
| Arquitecturas nativas | ARM / ARM64 |
| Clasificación técnica | Dropper trojanizado con capacidades de control remoto ADB-loopback |

### 1.1. Resumen de la amenaza

La muestra analizada corresponde a una aplicación Android distribuida bajo la apariencia de un servicio de televisión IPTV denominado Xuper TV.

Sin embargo, su estructura interna presenta características incompatibles con una aplicación convencional de reproducción multimedia. El APK incorpora un mecanismo de empaquetamiento y protección mediante ijiami, que oculta el código real de la aplicación dentro de un recurso cifrado denominado `assets/ijiami.dat`.

El archivo `classes.dex`, de aproximadamente 2,2 MB, contiene principalmente un cargador o stub perteneciente al empaquetador. El payload principal, de aproximadamente 6,97 MB, permanece cifrado y es descifrado en memoria durante la ejecución mediante librerías nativas.

La arquitectura identificada y las referencias del análisis de campo describen una cadena de ejecución que contempla:

- Desempaquetamiento del payload protegido.
- Carga dinámica de código mediante `DexClassLoader`.
- Utilización de un cliente ADB integrado en la aplicación.
- Establecimiento de conexiones ADB mediante loopback.
- Obtención de una shell Android con identidad `uid=2000` (`shell`), si se cumplen las condiciones de emparejamiento y autenticación.
- Ejecución de herramientas como `scrcpy-server` o `minicap`.
- Captura y transmisión de la pantalla del dispositivo.
- Inyección de eventos de entrada para controlar aplicaciones.
- Posible comunicación con infraestructura remota mediante el canal ACCS.
- Persistencia mediante receptores de eventos del sistema.
- Posible instalación de componentes adicionales.

La característica más relevante de esta amenaza es que no depende necesariamente de los mecanismos tradicionales de accesibilidad de Android ni de la API estándar MediaProjection para implementar el control remoto descrito.

En lugar de ello, utiliza <mark>una arquitectura basada en ADB</mark>, que puede proporcionar capacidades de ejecución y control superiores a las de una aplicación Android convencional.

<div class="aviso critico">
<strong>Impacto potencial:</strong> si la cadena completa se encuentra operativa, el dispositivo podría convertirse en un punto de observación y control remoto, exponiendo credenciales, sesiones bancarias, códigos de autenticación y otra información sensible.
</div>

### 1.2. Distribución en redes sociales y evidencia de campo

La muestra no se distribuye a través de Google Play. Su propagación se apoya en comunidades de Facebook dedicadas a servicios IPTV "premium" gratuitos, donde los administradores publican nuevas versiones y los usuarios intercambian "códigos" de activación.

Entre los grupos identificados figuran [XUPER HYDRA 4k](https://www.facebook.com/groups/1102171602735094) y *Xuper TV Argentina 6.0*, con publicaciones periódicas, solicitudes de códigos de acceso y reportes de problemas de actualización:

<img src="/assets/img/xuper-tv/fb-grupo-xuper-hydra.png" alt="Grupo de Facebook XUPER HYDRA 4k: usuario pidiendo ayuda con un código de actualización" class="inlinetwo">
<img src="/assets/img/xuper-tv/fb-xuper-argentina.png" alt="Grupo Xuper TV Argentina 6.0: usuario solicitando el código de activación" class="inlinetwo">

La evidencia más significativa procede de Ecuador: la aplicación **Banca Guayaquil** detecta la presencia de Xuper TV —y aplicaciones similares como NectarLink— y bloquea el acceso a la banca móvil mostrando el aviso *"Acceso restringido a la app"*, hasta que el usuario la desinstala:

<img src="/assets/img/xuper-tv/fb-banca-guayaquil-bloqueo.png" alt="Banca Guayaquil bloquea el acceso a su app si detecta Xuper instalado" class="inlinetwo">
<img src="/assets/img/xuper-tv/fb-comentarios-usuarios.png" alt="Comentarios de usuarios obligados a eliminar Xuper para usar su banca móvil" class="inlinetwo">

<div class="aviso">
<strong>Relevancia:</strong> el bloqueo implementado por Banco Guayaquil confirma en campo que las entidades financieras ya tratan esta aplicación como una amenaza activa — exactamente el escenario de abuso de sesión bancaria descrito en la sección 5. Los comentarios de los usuarios muestran además la percepción real: muchos interpretan la medida como invasiva, sin conocer las capacidades de la aplicación.
</div>

---

## 2. ANÁLISIS DE LA ESTRUCTURA INTERNA DEL APK

El análisis del contenido del paquete revela una separación entre el código visible, el cargador del empaquetador y el payload real.

### 2.1. Componentes principales

| Componente | Tamaño / ubicación | Función identificada |
|---|---|---|
| `classes.dex` | 2,2 MB | Stub del empaquetador ijiami |
| `AndroidManifest.xml` | Raíz del APK | Declaración de la aplicación y configuración inicial |
| `assets/ijiami.dat` | 6,97 MB | Payload principal cifrado |
| `assets/ijiami.ajm` | 2,76 MB | Metadatos del empaquetador, magic `indl01` |
| `assets/IJMDal.Data` | 51 KB | Datos auxiliares del empaquetador |
| `assets/af.bin` | 43 KB | Blob cifrado, posible segundo stage |
| `assets/signed.bin` | 87 KB | Blob cifrado, posible segundo stage |
| `assets/ijm_lib/` | Cuatro ABI | Librerías nativas de desempaquetamiento |
| `assets/domain_test.json` | Assets | Endpoints IPTV ofuscados mediante valores `xx` |
| `assets/lelink_config` | Assets | Configuración de dispositivos del SDK de cast |

### 2.2. Cargador ijiami

El archivo `classes.dex` no contiene directamente la lógica principal que se atribuye a la amenaza.

Se identificaron referencias al espacio de nombres:

`s.h.e.l.l.*`

Entre los elementos de carga identificados figuran:

- `s.h.e.l.l.S`
- `s.h.e.l.l.A`
- `N.al()`

El manifiesto identifica como clase de aplicación original:

`com.mobile.brasiltv.app.App`

El mecanismo de ejecución contempla:

1. Inicialización del stub de ijiami.
2. Copia de las librerías nativas necesarias hacia el directorio privado de la aplicación.
3. Inicialización del motor nativo de desempaquetamiento.
4. Descifrado de `ijiami.dat` en memoria.
5. Recuperación del código ejecutable.
6. Carga dinámica del payload mediante `DexClassLoader`.

El objetivo de esta arquitectura es impedir que una inspección convencional del APK permita acceder directamente a la implementación real.

### 2.3. Librerías nativas del empaquetador

Ubicación:

`assets/ijm_lib/`

Arquitecturas:

- `armeabi`
- `arm64-v8a`
- `x86`
- `x86_64`

Bibliotecas:

- `libexec.so`
- `libexecmain.so`

Se observaron alineaciones `p_align=0x4000`, compatibles con alineación de 16 KB.

Estas bibliotecas participan en el proceso de desempaquetamiento y carga del payload.

### 2.4. Librerías del SDK y componentes adicionales

El APK también contiene 15 bibliotecas nativas relacionadas con componentes multimedia, transmisión y telemetría.

| Biblioteca / componente | Función |
|---|---|
| `libijk*.so` | Reproducción multimedia |
| `libcast-jni` | Integración con SDK de casting |
| `libranger-jni` | Funcionalidades del SDK Lelink / hpplay |
| `libed25519.so` | Criptografía utilizada por el protocolo hpplay |
| `libtnet-3.1.14.so` | Aliyun ACCS, canal de comunicación push |
| `libumeng-spy.so` | Telemetría |
| `libcrashlytics*.so` | Firebase Crashlytics |

Se observó la referencia al thread `handlerTitan` en un registro de fallo asociado al componente de red.

La presencia de `libed25519.so` no debe interpretarse como evidencia de que esa biblioteca implemente la autenticación ADB: corresponde a un componente criptográfico identificado en el SDK de casting.

Asimismo, el uso de ACCS constituye una posible infraestructura de comunicación persistente, aunque no se dispone de evidencia suficiente para atribuirle por sí sola una función de C2 malicioso.

### 2.5. Particularidad de las arquitecturas

El directorio `lib/x86_64/` del APK se encuentra vacío.

El código nativo principal está orientado a ARM y ARM64. En el entorno de emulación x86_64 se observó ejecución mediante traducción Berberis.

Esta circunstancia debe tenerse en cuenta al interpretar los fallos del análisis dinámico.

---

## 3. ANÁLISIS DEL MANIFIESTO Y PERMISOS ANDROID

Uno de los aspectos más relevantes de la muestra es la combinación de permisos solicitados y la ausencia de determinados mecanismos convencionales de captura.

### 3.1. Permisos identificados

| Permiso | Función legítima | Riesgo asociado |
|---|---|---|
| `REQUEST_INSTALL_PACKAGES` | Solicitar instalación de aplicaciones | Posible instalación de componentes adicionales |
| `MANAGE_EXTERNAL_STORAGE` | Acceso amplio al almacenamiento | Acceso a documentos y archivos del usuario |
| `GET_TASKS` | Información sobre tareas del sistema, según versión y restricciones | Posible identificación de aplicaciones activas |
| `CHANGE_WIFI_STATE` | Modificar configuración Wi-Fi | Gestión de conectividad |
| `ACCESS_WIFI_STATE` | Consultar estado Wi-Fi | Identificación de conectividad |
| `CHANGE_WIFI_MULTICAST_STATE` | Gestión de multicast Wi-Fi | Compatibilidad con servicios de red |
| `CHANGE_NETWORK_STATE` | Modificar conectividad | Gestión de interfaces de red |
| `CAMERA` | Acceso a cámara | Posible captura del entorno |
| `INTERNET` | Acceso a Internet | Comunicación con servidores externos |
| `ACCESS_NETWORK_STATE` | Consultar conectividad | Detección de disponibilidad de red |
| `WAKE_LOCK` | Mantener activo el dispositivo | Ejecución prolongada en segundo plano |
| `POST_NOTIFICATIONS` | Mostrar notificaciones | Comunicación con el usuario |

**Observación:** `GET_TASKS` tiene restricciones importantes en versiones modernas de Android. Su presencia no garantiza que una aplicación convencional pueda enumerar libremente todas las aplicaciones en primer plano.

### 3.2. Receptores de eventos del sistema

Se identificaron referencias a los siguientes eventos:

- `BOOT_COMPLETED`
- `CONNECTIVITY_CHANGE`
- `TIME_SET`
- `USER_PRESENT`
- `BATTERY_*`
- `POWER_*`

Estos eventos pueden utilizarse para activar tareas cuando:

- El dispositivo termina de iniciar.
- Se modifica la conectividad.
- Se producen cambios relacionados con la hora.
- El usuario desbloquea o utiliza el dispositivo.
- Cambia el estado de batería o alimentación.

Su presencia es compatible con mecanismos de reactivación y ejecución en segundo plano.

No obstante, la persistencia efectiva depende de las restricciones de Android, las versiones del sistema y la implementación real del payload.

### 3.3. Permisos y mecanismos ausentes

Durante la inspección del manifiesto se identificó la ausencia de:

| Elemento ausente | Relevancia |
|---|---|
| `BIND_ACCESSIBILITY_SERVICE` | No se identifica un servicio convencional de accesibilidad declarado en el manifiesto |
| `MediaProjection` | No se identifica una implementación declarada mediante el flujo estándar de captura MediaProjection |
| `SYSTEM_ALERT_WINDOW` | No se identifica el permiso convencional para overlays |
| `READ_SMS` | No se solicita acceso directo al buzón SMS |
| `FOREGROUND_SERVICE` | No aparece declarado en el manifiesto stub inspeccionado |

La ausencia de estos elementos resulta relevante porque la arquitectura descrita se basa en una ruta alternativa de control del dispositivo.

La hipótesis técnica es que el componente de control remoto puede operar <mark>mediante privilegios de shell obtenidos a través de ADB</mark>, evitando depender de los mecanismos convencionales de accesibilidad y captura.

<div class="aviso alerta">
<strong>Importante:</strong> la ausencia en el manifiesto inspeccionado corresponde al APK analizado. Dado que el payload se carga dinámicamente, debe verificarse por separado si existen componentes, permisos o servicios adicionales declarados o utilizados durante la ejecución.
</div>

---

## 4. MODUS OPERANDI: CADENA COMPLETA DE ATAQUE

La amenaza presenta una arquitectura dividida en etapas, desde la instalación inicial hasta la posible utilización del dispositivo como plataforma de control remoto.

Para lectores sin perfil técnico, esta animación explica el ataque en simple:

{% include xuper-animacion-simple.svg %}

<p class="center"><em>Animación. La app promete TV gratis, pero abre una puerta oculta: un desconocido copia tu pantalla y puede usar tu teléfono — también tu banco — como si fueras tú.</em></p>

Y para quien quiera el detalle técnico, el mismo ataque como diagrama de secuencia:

{% include xuper-animacion.svg %}

<p class="center"><em>Animación. La app descifra su código oculto, abre un canal ADB contra el propio teléfono, obtiene una shell y a partir de ahí la pantalla fluye hacia el operador mientras sus toques regresan inyectados.</em></p>

<div class="mermaid">
flowchart TD
    classDef stage fill:#5a2b2b,stroke:#c07070,color:#ffe8e8
    classDef risk fill:#7a1f1f,stroke:#d05050,color:#ffffff
    classDef victim fill:#2f2f2f,stroke:#888888,color:#ffffff
    classDef decision fill:#222222,stroke:#8a8a8a,color:#ffffff,stroke-dasharray:5 5

    ADB{"¿ADB inalámbrico<br/>disponible?"}:::decision
    ADB -->|"No"| SE["Ingeniería social<br/>Induce a habilitar<br/>Opciones de desarrollador"]
    SE --> ADB
    ADB -->|"Sí"| CLI["Cliente ADB embebido<br/>libadb-android"]
    CLI --> PAIR["ADB Pair / Connect<br/>127.0.0.1:puerto"]
    PAIR --> TLS["ADB-TLS<br/>libconscrypt"]

    VIC["VÍCTIMA<br/>Descarga Xuper TV APK<br/>39 MB"]:::victim
    VIC --> S0["STAGE 0 - DROPPER<br/>com.msandroid.mobile"]:::stage
    S0 --> PACK["Packer ijiami<br/>s.h.e.l.l.S"]
    PACK --> LIBS["Carga librerías nativas<br/>libexec.so + libexecmain.so"]
    LIBS --> DECR["Descifrado de ijiami.dat<br/>Únicamente en memoria"]
    DECR --> PAY["Carga del payload real<br/>DexClassLoader"]:::stage

    TLS --> S2["STAGE 2 - SHELL<br/>uid=2000"]:::stage
    PAY --> S2

    S2 --> STG2["Posible instalación<br/>de segundo stage"]
    STG2 --> PM["pm install / payload adicional"]
    PM --> PERS["Persistencia"]
    PERS --> EVT["BOOT_COMPLETED<br/>CONNECTIVITY_CHANGE<br/>USER_PRESENT"]
    EVT --> S1["STAGE 1 - ACTIVACIÓN<br/>Canal ADB interno"]:::stage
    S1 -.-> ADB

    S2 --> APPP["Ejecución app_process"]
    APPP --> SCR["scrcpy-server / minicap"]
    SCR --> S3["STAGE 3 - CAPTURA<br/>SurfaceControl / screencap"]:::stage
    S3 --> FRAMES["Captura de pantalla<br/>H.264 / frames"]
    FRAMES --> C2["Canal de comunicación<br/>ACCS / posible C2"]

    S2 --> INJ["Inyección de eventos<br/>input tap / swipe / text"]
    INJ --> REMCTL["Control remoto de interfaz"]

    C2 --> OP["Operador remoto"]
    REMCTL --> OP
    OP --> S4["STAGE 4 - ABUSO DE SESIÓN"]:::stage
    S4 --> DET["Detección de app bancaria"]
    DET --> LOGIN["Visualización de login<br/>PIN / OTP"]
    LOGIN --> OPER["Operación de interfaz<br/>mediante control remoto"]
    OPER --> FRAUDE["Riesgo de fraude financiero"]:::risk
</div>

<p class="center"><em>Figura 1. Flujo de infección, ejecución y operación de Xuper TV.</em></p>

### 4.1. STAGE 0 — Distribución e instalación del dropper

La víctima descarga e instala voluntariamente la aplicación Xuper TV.

Paquete inicial:

`com.msandroid.mobile`

La aplicación se presenta como un servicio de televisión IPTV.

Una vez instalada, se ejecuta el cargador de ijiami:

`s.h.e.l.l.S → s.h.e.l.l.A → N.al()`

El cargador realiza las siguientes operaciones:

1. Inicializa las librerías nativas.
2. Copia `libexec.so` y `libexecmain.so` al almacenamiento privado.
3. Accede al recurso cifrado `ijiami.dat`.
4. Descifra el payload en memoria.
5. Carga el código real mediante `DexClassLoader`.

El código principal no necesita permanecer como un archivo DEX convencional en el almacenamiento del dispositivo.

El paquete original funciona como contenedor y mecanismo de activación.

### 4.2. STAGE 1 — Activación del canal ADB interno

La siguiente etapa contempla la disponibilidad de ADB inalámbrico en el dispositivo.

La aplicación puede depender de dos escenarios:

**Escenario A: dispositivo con ADB inalámbrico habilitado.**

Algunos TV Box y dispositivos Android TV pueden presentar configuraciones de depuración habilitadas por el fabricante.

En determinadas implementaciones también puede encontrarse un servicio ADB TCP expuesto sin una configuración de autenticación adecuada.

**Escenario B: activación inducida mediante ingeniería social.**

La aplicación podría guiar al usuario para habilitar:

`Opciones de desarrollador → Depuración inalámbrica`

Esta activación podría presentarse como un requisito para utilizar funciones de emisión, conexión o modo TV.

En Android stock, una aplicación normal no puede habilitar silenciosamente la depuración inalámbrica sin intervención o privilegios adicionales.

#### Componentes involucrados

- `libadb-android`: cliente ADB embebido.
- `libconscrypt`: implementación criptográfica y TLS.
- Protocolo ADB Pairing.
- Protocolo ADB Connect.
- Autenticación ADB.

La secuencia descrita contempla:

- Emparejamiento mediante `adb pair`.
- Conexión mediante `adb connect`.
- Negociación ADB `CNXN`.
- Autenticación `AUTH`.
- Apertura de un servicio `shell:`.

La dirección de conexión identificada como referencia es:

`127.0.0.1:<puerto>`

La conexión utiliza el canal ADB inalámbrico y, cuando corresponde, mecanismos de autenticación y cifrado ADB-TLS.

La existencia de `libconscrypt` es compatible con la implementación de operaciones TLS, pero la negociación concreta debe verificarse directamente en el payload.

### 4.3. STAGE 2 — Obtención de shell dentro del dispositivo

Una vez establecida una sesión ADB válida, el cliente puede obtener una shell Android con identidad:

`uid=2000 (shell)`

Esta identidad <mark>no equivale a root</mark>.

Sin embargo, ofrece capacidades superiores a las disponibles para una aplicación Android convencional.

Entre las operaciones descritas se encuentran:

| Comando / mecanismo | Capacidad |
|---|---|
| `app_process` | Ejecutar código Java dentro del entorno Android |
| `pm install` | Solicitar instalación de paquetes |
| `settings put` | Modificar determinados parámetros del sistema |
| `input tap` | Simular pulsaciones |
| `input swipe` | Simular gestos |
| `input text` | Introducir texto |
| `am start` | Iniciar actividades |
| `am stop` | Detener procesos o componentes compatibles |
| `screencap` | Capturar pantalla |
| `screenrecord` | Grabar pantalla |
| Escritura en `/data/local/tmp` | Almacenar archivos temporales y componentes ejecutables |

El alcance efectivo de estas operaciones depende de la versión de Android, SELinux, políticas del fabricante y permisos de cada servicio.

### 4.4. STAGE 3 — Captura de pantalla mediante scrcpy o minicap

La arquitectura descrita contempla la utilización de:

- `scrcpy-server`
- `minicap`
- `app_process`
- `SurfaceControl`
- Servicios de captura de pantalla del sistema.

El objetivo es obtener una representación visual de la pantalla del dispositivo y transmitirla hacia el componente que controla la sesión.

El flujo conceptual es:

1. Ejecución del servidor de captura.
2. Acceso a las superficies de visualización.
3. Obtención de frames o secuencias de vídeo.
4. Codificación H.264 o transmisión de imágenes.
5. Envío mediante un canal de comunicación.
6. Visualización remota por parte del operador.

#### Particularidad de FLAG_SECURE

`FLAG_SECURE` es un mecanismo de protección de ventanas Android que restringe su inclusión en determinadas capturas y salidas no autorizadas.

La arquitectura descrita pretende utilizar capacidades de captura privilegiadas asociadas a procesos del sistema o shell.

Esto puede permitir acceder a contenido que no estaría disponible mediante una captura convencional.

Sin embargo, no debe asumirse que cualquier proceso con UID `shell` puede capturar universalmente todas las ventanas protegidas.

El comportamiento depende de la versión de Android, las restricciones de SurfaceFlinger, el método de captura y los privilegios efectivos.

La hipótesis de evasión de `FLAG_SECURE` requiere validación en dispositivos físicos y versiones concretas del sistema operativo.

### 4.5. STAGE 4 — Control remoto de la interfaz

Además de observar la pantalla, el mecanismo de inyección de eventos permitiría interactuar con las aplicaciones instaladas.

Las capacidades descritas incluyen:

- Pulsaciones.
- Deslizamientos.
- Introducción de texto.
- Navegación por pantallas.
- Apertura de aplicaciones.
- Interacción con formularios.
- Ejecución de acciones dentro de aplicaciones autenticadas.

Esto transforma el escenario de una simple captura de pantalla en un posible mecanismo de control remoto interactivo.

La diferencia es importante: el atacante no se limitaría a observar información, sino que <mark>podría intentar operar la interfaz del dispositivo</mark>.

<div class="mermaid">
flowchart TD
    classDef remote fill:#5a2b2b,stroke:#c07070,color:#ffe8e8

    subgraph APK["Xuper TV — com.msandroid.mobile"]
        direction TB
        IPTV["Aplicación visible IPTV"] --> PAY["Payload ijiami descifrado"] --> CLI["Cliente libadb-android"] --> CONS["libconscrypt"]
        SCR["scrcpy / minicap"]
        ACCS["Canal ACCS"]
    end

    subgraph DEV["Dispositivo Android comprometido"]
        direction TB
        PAIR["ADB Pairing / Authentication"] --> ADBD["adbd"]
        LOOP["127.0.0.1 — Loopback"] --> ADBD
        ADBD --> SH["Shell UID 2000"] --> APPP["app_process"]
        APPP --> SURF["SurfaceControl"] --> PANT["Pantalla y aplicaciones"]
        APPP --> INP["InputManager"] --> PANT
    end

    subgraph REM["Infraestructura remota"]
        direction LR
        OP["Operador remoto"]:::remote <--> SRV["Servidor / posible C2"]:::remote
        CMD["Comandos remotos"]:::remote <--> SRV
    end

    CONS --> PAIR
    CLI --> LOOP
    SCR --> APPP
    SCR -->|"Video / frames"| SRV
    SRV -->|"Acciones transmitidas"| INP
    ACCS <--> SRV
</div>

<p class="center"><em>Figura 2. Arquitectura de control remoto mediante ADB-loopback y componentes Android.</em></p>

### 4.6. STAGE 5 — Comunicación con infraestructura remota

El APK incorpora:

`libtnet-3.1.14.so`

Esta biblioteca corresponde al componente Aliyun ACCS.

Durante el análisis se identificó una referencia al thread:

`handlerTitan`

El canal ACCS podría utilizarse para mantener comunicación push y activar tareas en segundo plano.

La hipótesis de operación contempla:

- Recepción de instrucciones.
- Activación de funcionalidades.
- Comunicación de estado.
- Transmisión de información.
- Coordinación entre el dispositivo comprometido y un operador remoto.

No se dispone de una identificación concluyente de los dominios, direcciones IP ni protocolo C2 malicioso.

Por tanto, la función de ACCS como infraestructura de mando y control debe considerarse una hipótesis pendiente de validación.

### 4.7. STAGE 6 — Posible instalación de segundo stage

Se identificaron dos archivos cifrados:

- `assets/af.bin`
- `assets/signed.bin`

Sus características son compatibles con blobs cifrados, pero no fueron descifrados.

La arquitectura contempla que puedan contener componentes secundarios o material auxiliar para una segunda etapa.

La combinación de:

- `REQUEST_INSTALL_PACKAGES`
- `pm install`
- Blobs cifrados
- Carga dinámica
- Posible comunicación remota

es compatible con un mecanismo de instalación de componentes adicionales.

No obstante, no se ha confirmado el contenido de dichos archivos ni que efectivamente sean APK de segundo stage.

---

## 5. CADENA DE COMPROMISO Y RIESGO DE FRAUDE BANCARIO

La capacidad más preocupante de la arquitectura descrita es su posible utilización contra aplicaciones financieras.

El escenario contempla que la aplicación maliciosa identifique cuándo la víctima utiliza una aplicación bancaria y active mecanismos de captura y control remoto.

### 5.1. Identificación de aplicaciones bancarias

La referencia a `GET_TASKS` y otros mecanismos de observación de procesos podría utilizarse para identificar aplicaciones activas.

En Android moderno, esta capacidad está sujeta a restricciones y no debe asumirse que permite enumerar cualquier aplicación.

Si el mecanismo funciona, el malware podría identificar cuándo la víctima accede a:

- Aplicaciones bancarias.
- Billeteras digitales.
- Aplicaciones de autenticación.
- Plataformas de pagos.
- Servicios que manejan información financiera.

### 5.2. Observación de credenciales

Una vez detectada una aplicación bancaria, la arquitectura descrita permitiría iniciar o utilizar un mecanismo de captura de pantalla.

La información potencialmente expuesta incluye:

- Usuario de acceso.
- Contraseña.
- PIN.
- Códigos OTP mostrados en pantalla.
- Información de cuentas.
- Saldos.
- Beneficiarios.
- Detalles de transferencias.
- Datos personales.

La ausencia de `READ_SMS` <mark>no elimina el riesgo de captura de OTP</mark> cuando estos aparecen visualmente en la pantalla.

### 5.3. Control de la sesión bancaria

Mediante la inyección de eventos, el operador podría intentar interactuar con la aplicación bancaria.

Esto puede incluir navegación, selección de opciones y cumplimentación de formularios.

El escenario no requiere necesariamente un overlay ni un ataque convencional de phishing.

La amenaza se asemeja a una herramienta de administración remota oculta que opera sobre la interfaz del dispositivo.

### 5.4. Acceso a documentos y datos personales

El permiso:

`MANAGE_EXTERNAL_STORAGE`

puede proporcionar acceso amplio al almacenamiento compartido.

Esto incrementa la exposición de:

- Documentos personales.
- Fotografías.
- Comprobantes.
- Archivos descargados.
- Documentación utilizada en procesos KYC.
- Información potencialmente aprovechable para ingeniería social.

### 5.5. Uso potencial de la cámara

La aplicación declara el permiso `CAMERA`.

Su presencia permite considerar escenarios de acceso a la cámara, sujetos a las restricciones y autorizaciones de Android.

En un escenario de abuso, podría aumentar la exposición de información visual del entorno.

La utilización para capturar pruebas de vida o realizar ataques biométricos no está demostrada en esta muestra y debe mantenerse como hipótesis de riesgo.

### 5.6. Impacto potencial

| Activo | Riesgo |
|---|---|
| Credenciales bancarias | Exposición visual |
| PIN | Captura cuando se muestra en pantalla |
| OTP | Captura visual |
| Sesiones autenticadas | Operación remota de la interfaz |
| Transferencias | Posible manipulación de operaciones |
| Documentos KYC | Acceso a archivos compartidos |
| Información personal | Exposición y uso en ingeniería social |
| Autenticación biométrica | Riesgo contextual, no demostrado |
| Integridad del dispositivo | Posible instalación de componentes adicionales |

<div class="aviso critico">
<strong>Conclusión:</strong> el principal riesgo no se limita al robo de credenciales. La arquitectura podría permitir la utilización de una sesión bancaria legítima desde el propio dispositivo comprometido.
</div>

<div class="mermaid">
flowchart TD
    classDef c2 fill:#5a2b2b,stroke:#c07070,color:#ffe8e8
    classDef risk fill:#7a1f1f,stroke:#d05050,color:#ffffff
    classDef decision fill:#222222,stroke:#8a8a8a,color:#ffffff,stroke-dasharray:5 5

    INF["Dispositivo infectado"] --> XTV["Xuper TV ejecutándose"]
    XTV --> MON["Monitoreo de aplicaciones<br/>GET_TASKS"]

    DEC{"¿Usuario abre<br/>aplicación bancaria?"}:::decision
    DEC -->|"No"| MON
    DEC -->|"Sí"| CAP["Activación / utilización<br/>de captura remota"]
    CAP --> VIS["Visualización de pantalla<br/>scrcpy / minicap"]

    MES["MANAGE_EXTERNAL_STORAGE"] --> DOC["Acceso a documentos<br/>y archivos"]
    CAM["CAMERA"] --> BIO["Posible captura<br/>del entorno / biometría"]

    VIS --> TX["Transmisión al operador<br/>posible canal C2"]:::c2
    DOC --> TX
    BIO --> TX

    TX --> OBS["Operador observa<br/>credenciales y navegación"]
    OBS --> CTL["Control de interfaz<br/>mediante eventos inyectados"]
    CTL --> SES["Acceso a sesión bancaria"]
    SES --> PIN["Visualización de PIN / OTP<br/>cuando aparecen en pantalla"]:::c2

    PIN --> AUTH{"¿La operación requiere<br/>autenticación adicional?"}:::decision
    AUTH -->|"Sí"| ATT["Intento de completar<br/>la autenticación"]
    AUTH -->|"No"| EJEC["Posible ejecución<br/>de operaciones"]
    ATT --> EJEC
    EJEC --> FRAUDE["Riesgo de transferencia<br/>o fraude financiero"]:::risk
</div>

<p class="center"><em>Figura 3. Escenario de compromiso de sesiones bancarias mediante captura y control remoto.</em></p>

---

## 6. TÉCNICAS DE EVASIÓN Y ANTIANÁLISIS

Durante la inspección se identificaron varios elementos compatibles con técnicas de ocultamiento y resistencia al análisis.

### 6.1. Empaquetamiento ijiami

El código principal no se encuentra directamente disponible en `classes.dex`.

El payload permanece cifrado en `assets/ijiami.dat`.

Su entropía aproximada es de 7,99/8,0, compatible con datos cifrados o altamente comprimidos.

### 6.2. Descifrado en memoria

El código real se descifra durante la ejecución.

El análisis reporta que el DEX recuperado no permanece como un archivo convencional en el almacenamiento.

También se observó un mecanismo de modificación del encabezado DEX:

`dex\n`

Este mecanismo elimina o modifica el magic identificador una vez cargado el código.

Durante el escaneo de memoria realizado no se encontraron coincidencias del encabezado DEX convencional.

Esto dificulta las técnicas tradicionales de extracción de código.

### 6.3. Detección de entornos virtualizados

En los registros de ejecución se observaron intentos de consultar:

- `/proc/tty/drivers`
- `qemu_hw_prop`
- `qemu_sf_lcd_density_prop`

Las consultas fueron denegadas por SELinux.

Estas referencias son compatibles con comprobaciones de entorno de emulación.

### 6.4. Blobs secundarios cifrados

Se identificaron:

| Archivo | Tamaño | Entropía |
|---|---:|---:|
| `af.bin` | 43 KB | 8,0 |
| `signed.bin` | 87 KB | 8,0 |

No se identificaron firmas ZIP o DEX reconocibles.

No fue posible determinar su contenido.

### 6.5. Compatibilidad con páginas de memoria de 16 KB

Las librerías nativas del empaquetador presentan alineación de 16 KB.

Sin embargo, varias bibliotecas del SDK multimedia presentan incompatibilidades relacionadas con alineaciones de 4 KB.

Esto es relevante para interpretar los fallos observados en el entorno de análisis dinámico.

### 6.6. Ausencia de cadenas visibles relacionadas con ADB

El stub DEX no presenta referencias visibles a:

- ADB.
- scrcpy.
- minicap.
- Conscrypt.
- libadb-android.

Esto es coherente con la hipótesis de que dichos componentes se encuentran dentro del payload cifrado y no en el código inicial.

---

## 7. INDICADORES DE COMPROMISO (IOC)

Los siguientes indicadores deben utilizarse para búsquedas, correlación y detección en dispositivos Android y entornos de análisis.

### 7.1. Indicadores estáticos

| Tipo | Indicador |
|---|---|
| SHA-256 | `0960057e2cb35fd08bbb471643bcfab3ccdf5b829c31ebcc8e6a9c19ea8e590b` |
| SHA-1 | `4d0b393825a1314dcf0145bf4f10ea1a2dc70b02` |
| MD5 | `9526c28fcd99bc6538aba9e5cde15abc` |
| Package | `com.msandroid.mobile` |
| Aplicación interna | `com.mobile.brasiltv` |
| Nombre comercial | Xuper TV / BrasilTV |
| Certificado CN | `magisapp` |
| Certificado | Autofirmado, validez hasta 2123 |
| Archivo de firma | `META-INF/MAGISOTT.RSA` |
| Packer | ijiami |
| Payload | `assets/ijiami.dat` |
| Metadatos | `assets/ijiami.ajm` |
| Datos auxiliares | `assets/IJMDal.Data` |
| Blob 1 | `assets/af.bin` |
| Blob 2 | `assets/signed.bin` |

### 7.2. Indicadores de comportamiento

| Indicador | Relevancia |
|---|---|
| Pairing ADB hacia localhost | Posible canal ADB interno |
| `127.0.0.1:<puerto>` | Conexiones loopback |
| `adbd` TCP en puerto 5555 | Posible servicio ADB expuesto |
| `app_process` | Ejecución de componentes Java |
| `scrcpy-server` | Posible captura y control remoto |
| `minicap` | Posible captura de pantalla |
| `handlerTitan` | Thread observado en registros |
| `adb_wifi_enabled` | Estado de depuración inalámbrica |
| Notificación persistente de depuración inalámbrica | Señal contextual |
| Instalaciones posteriores | Posible segundo stage |

### 7.3. Indicadores de permisos

La combinación que merece especial atención es:

- `REQUEST_INSTALL_PACKAGES`
- `MANAGE_EXTERNAL_STORAGE`
- `GET_TASKS`
- `CAMERA`
- `INTERNET`
- Permisos de gestión Wi-Fi y conectividad.

La presencia conjunta de estos elementos en una aplicación IPTV <mark>debe considerarse un indicador de riesgo</mark> que requiere investigación.

No constituye, por sí sola, prueba concluyente de infección.

---

## 8. DETECCIÓN Y THREAT HUNTING EN DISPOSITIVOS ANDROID

Se proponen las siguientes comprobaciones para identificar posibles dispositivos afectados.

### 8.1. Verificación del estado ADB inalámbrico

```bash
adb shell settings get global adb_wifi_enabled
```

Un resultado inesperado de `1` debe investigarse.

También debe revisarse el estado general de depuración y las opciones de desarrollador.

### 8.2. Identificación de procesos sospechosos

```bash
adb shell ps -A | grep -E "app_process|scrcpy|minicap"
```

Se deben revisar los procesos encontrados, sus UID, PID, argumentos y relaciones de ejecución.

La aparición de `app_process` por sí sola no es maliciosa: es un componente legítimo de Android.

La correlación con una aplicación IPTV recién instalada y procesos de captura no autorizados incrementa la sospecha.

### 8.3. Inspección de servicios ADB

```bash
adb shell dumpsys adb
```

Permite obtener información sobre el estado del servicio ADB y, según la versión del sistema, sus conexiones y emparejamientos.

### 8.4. Identificación del puerto TCP 5555

En un entorno de investigación autorizado:

```bash
adb shell ss -lntp
```

La presencia de un servicio ADB escuchando en TCP debe investigarse, especialmente en dispositivos de uso personal o corporativo donde no se justifica su exposición.

### 8.5. Inspección de aplicaciones instaladas

```bash
adb shell pm list packages
```

Buscar específicamente:

```bash
adb shell pm list packages | grep -E "com.msandroid.mobile|com.mobile.brasiltv"
```

También se recomienda revisar la procedencia de instalación y la fecha de incorporación de paquetes adicionales.

### 8.6. Correlación de eventos

El SOC debe correlacionar:

1. Instalación de una aplicación IPTV no autorizada.
2. Activación de depuración inalámbrica.
3. Presencia de procesos `app_process`.
4. Ejecución de componentes de captura.
5. Conexiones de red persistentes.
6. Apertura de aplicaciones financieras.
7. Actividad de autenticación o transacciones inusual.

La coincidencia temporal de varios indicadores puede representar una señal de compromiso de alta prioridad.

---

## 9. REPRODUCCIÓN CONTROLADA DE LA TÉCNICA

La arquitectura ADB-loopback descrita puede estudiarse mediante componentes legítimos de Android, sin necesidad de ejecutar la muestra maliciosa.

<div class="aviso alerta">
<strong>Aviso:</strong> esta sección está destinada exclusivamente a laboratorios controlados y dispositivos propios.
</div>

### 9.1. Requisitos

- Dispositivo Android de laboratorio.
- Opciones de desarrollador habilitadas.
- Depuración inalámbrica habilitada.
- Equipo de análisis conectado a la misma red.
- Herramientas ADB.
- scrcpy.

### 9.2. Verificación del comportamiento de captura

Desde el equipo de análisis:

```bash
adb pair <IP>:<puerto_pairing>
```

Introducir el código de vinculación mostrado por el dispositivo.

Posteriormente:

```bash
adb connect <IP>:<puerto_adb>
```

Comprobar la conexión y ejecutar:

```bash
adb shell screencap -p /sdcard/x.png
```

Para evaluar el comportamiento de captura de aplicaciones con `FLAG_SECURE`, utilizar una aplicación de prueba propia que implemente esta protección.

La respuesta obtenida debe documentarse por versión de Android y fabricante.

No debe extrapolarse el resultado de un dispositivo a todos los modelos.

### 9.3. Limitaciones del escenario stock

Una aplicación convencional no puede habilitar silenciosamente la depuración inalámbrica en Android stock.

El emparejamiento requiere intervención del usuario y autorización mediante el mecanismo correspondiente.

Por ello, la hipótesis de operación depende de:

- Ingeniería social.
- Depuración inalámbrica previamente habilitada.
- Configuraciones vulnerables del fabricante.
- Dispositivos Android TV con servicios ADB expuestos.
- Entornos con políticas de depuración deficientes.

La presencia de ADB TCP en el puerto 5555 tampoco implica automáticamente que el servicio permita acceso no autenticado.

---

## 10. RECOMENDACIONES DE MITIGACIÓN

### 10.1. Acciones para el usuario final

Ante una sospecha de compromiso:

1. Desinstalar `com.msandroid.mobile`.
2. Identificar aplicaciones instaladas posteriormente.
3. Desactivar la depuración inalámbrica.
4. Desactivar las opciones de desarrollador si no son necesarias.
5. Revisar los dispositivos emparejados en el menú de depuración inalámbrica.
6. Eliminar emparejamientos desconocidos.
7. Revisar aplicaciones con permisos de instalación de paquetes y acceso amplio al almacenamiento.
8. Cambiar las credenciales bancarias desde un dispositivo limpio.
9. Revisar movimientos y operaciones financieras.
10. Notificar inmediatamente al banco ante indicios de fraude.
11. Evaluar un restablecimiento de fábrica cuando exista evidencia de persistencia o instalación de componentes adicionales.

La desinstalación de la aplicación <mark>no garantiza que se hayan eliminado las claves ADB emparejadas</mark> ni otros componentes instalados durante una posible segunda etapa.

### 10.2. Detección dentro de aplicaciones bancarias

#### A. Detección de depuración

Se recomienda evaluar el estado de depuración del dispositivo.

Ejemplo Kotlin:

```kotlin
fun debugChannelsEnabled(ctx: Context): Boolean {
    return try {
        val adb = Settings.Global.getInt(
            ctx.contentResolver,
            Settings.Global.ADB_ENABLED,
            0
        ) == 1

        val wifi = Settings.Global.getInt(
            ctx.contentResolver,
            "adb_wifi_enabled",
            0
        ) == 1

        val dev = Settings.Global.getInt(
            ctx.contentResolver,
            Settings.Global.DEVELOPMENT_SETTINGS_ENABLED,
            0
        ) == 1

        adb || wifi || dev
    } catch (e: SecurityException) {
        false
    }
}
```

En versiones modernas de Android, algunas lecturas pueden estar restringidas.

Una excepción o un valor no disponible no debe interpretarse automáticamente como ausencia de depuración.

**Acción recomendada:** incorporar esta información al motor de riesgo y evaluar advertencias o autenticación adicional en pantallas sensibles.

#### B. Detección de ADB TCP

Como señal complementaria, puede evaluarse la disponibilidad de conexiones loopback hacia puertos ADB conocidos.

Ejemplo:

```kotlin
fun adbdTcpListening(): Boolean = try {
    Socket().use {
        it.connect(
            InetSocketAddress("127.0.0.1", 5555),
            300
        )
        true
    }
} catch (e: Exception) {
    false
}
```

La detección debe tratarse como una señal de riesgo, no como una prueba concluyente de infección.

#### C. Emparejamientos ADB

Los emparejamientos autorizados pueden persistir después de reinicios y de la desinstalación de una aplicación.

En dispositivos administrados mediante MDM/EMM se recomienda revisar:

- `dumpsys adb`
- Estado de depuración inalámbrica.
- Clientes conectados.
- Dispositivos emparejados.
- Políticas de depuración.
- Configuración del fabricante.

Los archivos internos de claves ADB requieren privilegios adicionales para su inspección directa.

#### D. Detección de eventos de entrada anómalos

Se recomienda estudiar las características de los eventos táctiles recibidos por las pantallas sensibles.

| Señal | Comportamiento habitual | Comportamiento potencialmente sospechoso |
|---|---|---|
| `getDevice()` | Dispositivo táctil físico | Dispositivo virtual |
| `device.isVirtual()` | Generalmente falso | Posiblemente verdadero |
| `downTime` / `eventTime` | Variabilidad natural | Patrones repetitivos o sintéticos |
| Presión | Variaciones naturales | Valores constantes |
| Trayectoria | Microvariaciones humanas | Trayectorias excesivamente lineales |
| Ritmo de escritura | Variable | Secuencias mecánicas |

Ejemplo de instrumentación:

```kotlin
override fun dispatchTouchEvent(ev: MotionEvent): Boolean {
    val device = ev.device

    val injected = device?.isVirtual == true ||
        (ev.source and InputDevice.SOURCE_TOUCHSCREEN) == 0 ||
        (ev.pressure == 1.0f && ev.eventTime == ev.downTime)

    if (injected) {
        riskEngine.report(
            "suspicious_input",
            ev.deviceId
        )
    }

    return super.dispatchTouchEvent(ev)
}
```

Estas heurísticas no constituyen prueba de actividad maliciosa.

Las tecnologías legítimas de accesibilidad, dispositivos virtuales y otras modalidades de interacción pueden generar eventos diferentes a los de una pantalla táctil convencional.

Se recomienda utilizarlas como variables de un modelo de riesgo.

#### E. Detección de displays externos

Ejemplo:

```kotlin
val dm = ctx.getSystemService(
    Context.DISPLAY_SERVICE
) as DisplayManager

val displays = dm.getDisplays()
```

La existencia de pantallas adicionales o virtuales puede utilizarse como indicador complementario.

Sin embargo, algunas implementaciones de scrcpy no necesariamente exponen un display virtual visible a aplicaciones convencionales.

#### F. Inventario de paquetes

En Android 11 y posteriores, la visibilidad de paquetes está restringida.

Para identificar la muestra por nombre se pueden declarar consultas específicas:

```xml
<queries>
    <package android:name="com.msandroid.mobile"/>
    <package android:name="com.mobile.brasiltv"/>
</queries>
```

Comprobación:

```kotlin
val installed = try {
    pm.getPackageInfo("com.msandroid.mobile", 0)
    true
} catch (e: PackageManager.NameNotFoundException) {
    false
}
```

En entornos empresariales también puede estudiarse el inventario de aplicaciones que combinan:

- `REQUEST_INSTALL_PACKAGES`
- `MANAGE_EXTERNAL_STORAGE`

La enumeración genérica puede requerir permisos adicionales y está restringida por las políticas de Google Play.

#### G. Integridad del dispositivo

Se recomienda incorporar:

**Play Integrity API**

Evaluar las señales de integridad del dispositivo y correlacionarlas con otros indicadores.

La depuración inalámbrica por sí sola no implica que falle la integridad del dispositivo.

**Android Keystore / StrongBox**

Utilizar claves criptográficas protegidas por hardware cuando estén disponibles.

**Device Binding**

Vincular las sesiones y operaciones sensibles a claves criptográficas no exportables.

La finalidad es dificultar que una sesión legítima pueda trasladarse o reproducirse desde otro dispositivo.

---

## 11. MITIGACIONES ARQUITECTÓNICAS PARA EL SECTOR FINANCIERO

La protección de aplicaciones bancarias no debe depender exclusivamente de mecanismos visuales como `FLAG_SECURE`.

Se recomienda implementar controles complementarios.

### 11.1. Autenticación reforzada por transacción

Para operaciones de riesgo elevado:

- Confirmación adicional.
- Autenticación independiente.
- Validación del beneficiario.
- Confirmación del importe.
- Segundo dispositivo cuando corresponda.
- Mecanismos de autenticación resistentes a la manipulación de la interfaz.

El objetivo es impedir que la simple observación y manipulación de la pantalla sea suficiente para ejecutar una operación financiera.

### 11.2. Device Binding criptográfico

Implementar vinculación del dispositivo mediante claves generadas en Android Keystore.

Cuando esté disponible, utilizar StrongBox o mecanismos de protección respaldados por hardware.

Las claves privadas deben permanecer protegidas y no ser exportables.

Se recomienda incorporar atestación durante el enrolamiento y cambios sensibles de credenciales, considerando las limitaciones y disponibilidad de cada dispositivo.

### 11.3. Análisis de fraude

El motor antifraude debe correlacionar:

- Estado de depuración.
- Instalación reciente de aplicaciones.
- Indicadores de sideloading.
- Eventos de entrada anómalos.
- Patrones de navegación.
- Cambios de IP o región.
- Comportamiento de autenticación.
- Cambios de dispositivo.
- Operaciones inmediatamente posteriores al acceso.

El objetivo es detectar sesiones que presentan características de operación remota no habitual.

### 11.4. Alertas proactivas

Cuando se identifiquen señales de riesgo elevado, se recomienda:

- Informar al usuario.
- Solicitar validación adicional.
- Aplicar restricciones temporales.
- Notificar eventos financieros sensibles.
- Registrar el incidente para análisis posterior.

### 11.5. Protección frente a captura de OTP

La ausencia de `READ_SMS` no debe considerarse una garantía de seguridad.

Si el código OTP se muestra en pantalla, puede quedar expuesto a mecanismos de captura visual.

Se recomienda priorizar:

- Confirmación push con detalle de la transacción.
- Autenticación criptográfica vinculada al dispositivo.
- Confirmación de beneficiario e importe.
- Factores resistentes a la manipulación remota de interfaz.

Un OTP TOTP visualizado en el mismo dispositivo <mark>también puede ser observado</mark> por un mecanismo de captura de pantalla.

### 11.6. Política para Android TV y TV Box

Los dispositivos Android TV y TV Box deben evaluarse como una categoría de riesgo diferenciada.

Se recomienda:

- Deshabilitar ADB inalámbrico cuando no sea necesario.
- Restringir conexiones ADB TCP.
- Revisar configuraciones predeterminadas del fabricante.
- Evitar instalaciones desde fuentes no confiables.
- Incorporar controles de integridad.
- Aplicar políticas específicas cuando se utilicen para servicios financieros.

---

## 12. DETECCIÓN PARA SOC Y THREAT HUNTING CORPORATIVO

| Capa | Señal de detección | Acción recomendada |
|---|---|---|
| Endpoint Android | `adb_wifi_enabled = 1` sin justificación | Investigar |
| Endpoint Android | Procesos `app_process`, `scrcpy-server`, `minicap` | Analizar árbol de procesos |
| Aplicaciones | Instalación de `com.msandroid.mobile` | Aislar e investigar |
| Aplicaciones | Certificado `CN=magisapp` | Correlacionar con IOC |
| Aplicaciones | Combo de permisos sospechosos | Revisión de seguridad |
| Red | Tráfico TLS sostenido durante captura | Analizar destino y patrón |
| Red | Comunicación persistente con servicios externos | Identificar infraestructura |
| Fleet / MDM | ADB habilitado en dispositivos no autorizados | Aplicar política |
| Fleet / MDM | Aplicaciones IPTV de origen desconocido | Revisar instalación |
| Banca digital | Eventos de entrada sintéticos | Alimentar motor antifraude |

### 12.1. Correlación de eventos de seguridad

Se recomienda generar una alerta de alta prioridad cuando coincidan varios de los siguientes elementos:

- Aplicación Xuper TV instalada.
- Depuración inalámbrica habilitada.
- Procesos de captura activos.
- Conexiones loopback ADB.
- Comunicación persistente no habitual.
- Aplicación bancaria en primer plano.
- Eventos táctiles anómalos.
- Actividad financiera inmediatamente posterior.

Esta correlación permite reducir falsos positivos frente a la detección aislada de herramientas legítimas como `app_process`.

---

## 13. LIMITACIONES DEL ANÁLISIS

Es necesario documentar las limitaciones para establecer el alcance real de las conclusiones.

### 13.1. Payload cifrado

El payload principal permanece cifrado en:

`assets/ijiami.dat`

No se obtuvo una extracción completa y verificable del código DEX original.

Por ello, los componentes internos relacionados con ADB, scrcpy, minicap y comunicación remota se sustentan en referencias de campo y evidencias estructurales, no en una revisión completa del código fuente recuperado.

### 13.2. Archivos secundarios

Los siguientes archivos no fueron descifrados:

- `assets/af.bin`
- `assets/signed.bin`

No es posible establecer con certeza su contenido ni su función definitiva.

### 13.3. Análisis dinámico

La ejecución se realizó en un emulador Android 37 x86_64 con páginas de memoria de 16 KB.

Se verificaron:

- Inicio de la aplicación.
- Desempaquetamiento mediante ijiami.
- Carga de librerías `libexec`.
- Presentación del diálogo de permisos.
- Emisión de solicitudes de red.

Posteriormente se produjeron fallos relacionados con bibliotecas del SDK que presentan incompatibilidades de alineación de memoria.

Entre las bibliotecas involucradas se encuentran:

- `libc++_shared`
- `libtnet`
- `libranger-jni`

Los fallos son compatibles con problemas de compatibilidad entre bibliotecas compiladas para páginas de 4 KB y el entorno de 16 KB.

### 13.4. Comportamiento ADB y control remoto

No se dispone de una demostración completa y reproducible de toda la cadena ADB-loopback ejecutándose en un dispositivo físico con la muestra original.

Por tanto, se recomienda considerar las capacidades de control remoto y captura privilegiada como comportamiento reportado o inferido, pendiente de validación dinámica completa.

### 13.5. Infraestructura C2

No se dispone de una relación concluyente de:

- Dominios C2.
- Direcciones IP.
- Certificados de servidores remotos.
- Endpoints de exfiltración.
- Protocolos de mando y control malicioso confirmados.

La presencia de ACCS no permite atribuir automáticamente una actividad maliciosa a toda la infraestructura del proveedor.

---

## 14. CONCLUSIONES

El análisis de `Xuper_tv_latest_Version.apk` identifica una aplicación distribuida bajo la apariencia de un servicio IPTV que incorpora una arquitectura de empaquetamiento y carga dinámica mediante ijiami.

La muestra presenta elementos que justifican una clasificación de alto riesgo, especialmente por la combinación de permisos de instalación de paquetes, acceso amplio al almacenamiento, gestión de conectividad y componentes nativos destinados a ocultar el código principal.

La arquitectura identificada plantea un escenario de compromiso significativamente más complejo que el de una aplicación Android convencional.

La utilización potencial de un cliente ADB embebido, junto con mecanismos de shell, captura de pantalla e inyección de eventos, podría permitir que el dispositivo funcione como una plataforma de observación y control remoto.

Desde la perspectiva financiera, el riesgo más importante es la posibilidad de exponer sesiones bancarias legítimas y facilitar operaciones no autorizadas mediante el control de la interfaz del propio dispositivo.

La ausencia de permisos convencionales de accesibilidad y MediaProjection no debe interpretarse como evidencia de seguridad. La arquitectura descrita contempla mecanismos alternativos que requieren una evaluación específica.

No obstante, debido a que el payload principal no pudo inspeccionarse completamente y la ejecución dinámica presentó limitaciones, algunas funcionalidades deben permanecer clasificadas como hipótesis técnicas pendientes de validación.

<div class="aviso critico">
<strong>Dictamen técnico:</strong> la muestra debe tratarse como una aplicación potencialmente maliciosa de criticidad elevada, con capacidades reportadas de dropper y control remoto mediante ADB-loopback. Se recomienda bloquear su distribución en entornos corporativos, incorporar sus IOC a los mecanismos de detección y evaluar las medidas antifraude de las aplicaciones financieras frente a escenarios de captura y manipulación remota de dispositivos Android.
</div>

---

## 15. PRÓXIMA ENTREGA — PARTE 2: ANÁLISIS DINÁMICO EN DISPOSITIVO FÍSICO

La segunda parte de este análisis documentará la ejecución controlada de la muestra en un dispositivo Android físico, con el objetivo de validar las hipótesis que permanecen abiertas tras el análisis estático:

- Activación real del canal ADB interno y captura de la negociación `pair` / `connect` / `CNXN` / `AUTH`.
- Obtención de la shell `uid=2000` y ejecución efectiva de `app_process`, `scrcpy-server` y `minicap`.
- Comportamiento de la captura frente a ventanas protegidas con `FLAG_SECURE`.
- Extracción del payload desde memoria durante el descifrado de `ijiami.dat`.
- Análisis del tráfico de red y caracterización de la infraestructura remota (ACCS / posible C2).
- Contenido real de los blobs `af.bin` y `signed.bin` tras su descifrado en ejecución.
- Comportamiento de detección de aplicaciones bancarias, contrastado con la evidencia de Banca Guayaquil documentada en la sección 1.2.

*En preparación.*

---

## 16. REFERENCIAS TÉCNICAS

Componentes y tecnologías relacionadas con el análisis:

| Tecnología | Referencia |
|---|---|
| ijiami | Empaquetador y protección de aplicaciones Android |
| libadb-android | `github.com/MuntashirAkon/libadb-android` |
| scrcpy | `github.com/Genymobile/scrcpy` |
| minicap | `github.com/openstf/minicap` |
| Conscrypt | Implementación criptográfica y TLS |
| Android ADB | Android Debug Bridge |
| Android Keystore | Almacenamiento criptográfico protegido |
| Play Integrity | API de integridad de aplicaciones y dispositivos |
| Android SurfaceControl | Gestión y captura de superficies de visualización |
| Android InputManager | Gestión de eventos de entrada |

---

*Este análisis se publica con fines defensivos y educativos. Las técnicas descritas se documentan para que entidades financieras, equipos de seguridad y usuarios puedan detectarlas, mitigarlas y protegerse.*

**Hash principal de referencia:** `0960057e2cb35fd08bbb471643bcfab3ccdf5b829c31ebcc8e6a9c19ea8e590b`

<p class="center">
<img src="/assets/img/gato.png" alt="El gato del analista supervisando el teclado durante el reversing" class="differentSize30"><br>
<em>El supervisor del análisis.</em>
</p>
