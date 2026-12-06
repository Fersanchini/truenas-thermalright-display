# Instalación desde cero

## Objetivo

Esta guía permite instalar y configurar el display del Thermalright Peerless Assassin 140 Digital en TrueNAS SCALE utilizando Docker y una imagen publicada en GitHub Container Registry (GHCR).

Al finalizar la instalación, la pantalla mostrará:

- Temperatura de la CPU.
- Frecuencia de la CPU (MHz).
- Uso de la CPU (%).

La aplicación se iniciará automáticamente junto con TrueNAS.

---

## Requisitos

### Hardware

- Thermalright Peerless Assassin 140 Digital.
- Conexión USB interna del disipador conectada a la placa base.

### Software

- TrueNAS SCALE.
- Servicio Apps configurado correctamente.
- Acceso a Internet desde TrueNAS.

---

## Información del dispositivo validada durante las pruebas

### VID/PID

```text
0416:8001
```

### Identificación USB

```text
Nuvoton HID Transfer
```

### Dispositivo detectado en Linux

```text
/dev/hidraw0
```

### Layout detectado automáticamente

```text
PM=80
SUB=96
layout=lf12
```

---

## Paso 1 - Configurar Apps en TrueNAS

Antes de instalar la aplicación es necesario que el servicio Apps de TrueNAS esté correctamente configurado.

### Verificar Apps

Ir a:

```text
Aplicaciones
```

Si Aplicaciones no está configurado, seguir el asistente de configuración de TrueNAS.

### Verificar acceso a Internet

La descarga de la imagen Docker se realiza desde GitHub Container Registry (GHCR), por lo que TrueNAS debe tener acceso a Internet.

---

## Paso 2 - Instalar mediante YAML

Ir a:

```text
Aplicaciones > Descubrir Aplicaciones > pulsar en los tres puntos que están a la derecha de [Custom App]
→ Install via YAML
```

Introducir como nombre:

```text
thermalright-display
```

---

## Paso 3 - Configuración YAML

Copiar el siguiente contenido:

```yaml
services:
  thermalright:
    image: ghcr.io/fersanchini/truenas-thermalright-display:latest
    restart: unless-stopped
    devices:
      - /dev/hidraw0:/dev/hidraw0
```

Guardar la configuración y desplegar la aplicación.

---

## Paso 4 - Verificar despliegue

La aplicación debe aparecer en TrueNAS con estado:

```text
Corriendo
```

Durante las pruebas realizadas para este proyecto la aplicación se desplegó correctamente utilizando la imagen publicada en GHCR.

---

## Paso 5 - Verificar funcionamiento

Una vez iniciada la aplicación, la pantalla del disipador debe mostrar información en tiempo real.

Información observada durante las pruebas:

- Temperatura de CPU.
- Frecuencia de CPU (MHz).
- Uso de CPU (%).
- Actualmente no se muestra el consumo en W.

La información debe actualizarse automáticamente sin intervención del usuario.

---

## Resultado esperado

Si la instalación ha sido correcta:

```text
TrueNAS
↓
Docker
↓
thermalright-lcd
↓
Pantalla Thermalright
```

La pantalla mostrará métricas del sistema en tiempo real y continuará funcionando después de reiniciar TrueNAS.
