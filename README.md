# TrueNAS Thermalright Display
Proyecto para ejecutar la pantalla del Thermalright Peerless Assassin 140 Digital en TrueNAS SCALE mediante Docker.

## Estado actual

### Hardware detectado
VID/PID:

```text
0416:8001
```

Identificado como:

Nuvoton HID Transfer

### Detección HID
Detectado correctamente:
/dev/hidraw0

### Resultado de las pruebas

✅ Acceso al dispositivo desde Docker.

✅ Compilación correcta de thermalright-lcd.

✅ Comunicación correcta con la pantalla.

✅ Visualización de temperatura CPU.

✅ Visualización de frecuencia CPU.

✅ Visualización de uso CPU.

### Información detectada
```text
PM=80
SUB=96
layout=lf12
```
### Estado del proyecto

✅ Hardware validado.

✅ Detección HID funcional.

✅ Comunicación con la pantalla operativa.

✅ Visualización de temperatura CPU.

✅ Visualización de frecuencia CPU.

✅ Visualización de uso CPU.

✅ Compilación correcta de thermalright-lcd.

## Hito 3 - Imagen Docker publicada
Se ha creado correctamente una imagen Docker pública del proyecto mediante GitHub Actions.

### Imagen disponible
ghcr.io/fersanchini/truenas-thermalright-display:latest

### Descarga manual
```bash
docker pull ghcr.io/fersanchini/truenas-thermalright-display:latest
```


### Resultado obtenido
✅ Construcción automática mediante GitHub Actions.

✅ Publicación automática en GitHub Container Registry (GHCR).

✅ Imagen pública accesible para cualquier usuario.

✅ Preparada para ser utilizada desde TrueNAS SCALE.

### Próximos pasos
⬜ Crear truenas/app.yaml.

⬜ Probar despliegue desde cero en TrueNAS.

⬜ Documentar procedimiento completo de instalación.

⬜ Publicar guía definitiva para usuarios.

