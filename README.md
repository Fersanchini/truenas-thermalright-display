# TrueNAS Thermalright Display

Proyecto para ejecutar la pantalla del Thermalright Peerless Assassin 140 Digital en TrueNAS SCALE mediante Docker.

## Estado del proyecto

Estado actual:

✅ Hardware validado.

✅ Detección HID funcional.

✅ Comunicación con la pantalla operativa.

✅ Visualización de temperatura CPU.

✅ Visualización de frecuencia CPU.

✅ Visualización de uso CPU.

✅ Imagen Docker publicada en GitHub Container Registry (GHCR).

✅ Despliegue validado desde TrueNAS mediante Install via YAML.

✅ Software congelado en el commit validado durante las pruebas.

---

## Información del hardware validada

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

## Imagen Docker

Imagen pública disponible:

```text
ghcr.io/fersanchini/truenas-thermalright-display:latest
```

Descarga manual:

```bash
docker pull ghcr.io/fersanchini/truenas-thermalright-display:latest
```

---

## Instalación rápida

1. Ir a:

```text
Apps
→ Install via YAML
```

2. Utilizar el contenido de:

```text
truenas/app.yaml
```

3. Introducir un nombre para la aplicación:

```text
thermalright-display
```

4. Desplegar la aplicación.

---

## Documentación

### Instalación

- [Instalación desde cero](docs/instalacion-desde-cero.md)

### Historial del proyecto

- [Historial del proyecto](docs/historial-del-proyecto.md)

### Solución de problemas

- [Solución de problemas](docs/solucion-de-problemas.md)

---

## Resultado esperado

La aplicación debe aparecer en TrueNAS con estado:

```text
Corriendo
```

y la pantalla debe mostrar:

- Temperatura CPU.
- Frecuencia CPU.
- Uso CPU.

actualizados en tiempo real.

---

## Estructura del repositorio

```text
README.md
docker/
├── Dockerfile

truenas/
├── app.yaml

docs/
├── instalacion-desde-cero.md
├── historial-del-proyecto.md
└── solucion-de-problemas.md

.github/
└── workflows/
    └── build.yml
```

---

## Licencia

Este proyecto se distribuye bajo licencia MIT.
