# Solución de problemas

Este documento recopila los problemas encontrados durante el desarrollo del proyecto y las posibles soluciones.

---

## La aplicación no arranca en TrueNAS

### Síntoma

La aplicación aparece en estado:

```text
Detenido
```

o

```text
Desplegando
```

durante un tiempo prolongado.

### Posibles causas

- Error en el fichero YAML.
- Error al descargar la imagen Docker.
- Problemas de conectividad a Internet.
- Error en GitHub Container Registry (GHCR).

### Comprobaciones

Verificar:

```text
Aplicaciones
→ Nombre de la aplicación
→ Eventos
```

y

```text
Aplicaciones
→ Nombre de la aplicación
→ Logs
```

---

## La aplicación está ejecutándose pero la pantalla permanece apagada

### Síntoma

La aplicación aparece como:

```text
Corriendo
```

pero la pantalla del disipador no muestra información.

### Posibles causas

- El dispositivo HID no está disponible.
- El dispositivo no se ha mapeado correctamente al contenedor.
- El cable USB interno no está conectado.

### Comprobaciones

Verificar que existe:

```text
/dev/hidraw0
```

Comprobar que el YAML incluye:

```yaml
devices:
  - /dev/hidraw0:/dev/hidraw0
```

---

## No aparece /dev/hidraw0

### Síntoma

El disipador está conectado pero el dispositivo no aparece.

### Comprobaciones

Verificar desde TrueNAS:

```bash
ls /dev/hidraw*
```

Si el dispositivo no aparece:

- Revisar la conexión USB interna.
- Reiniciar el sistema.
- Comprobar que el dispositivo USB es detectado correctamente.

---

## El dispositivo USB no es detectado

### Identificación validada durante las pruebas

VID/PID:

```text
0416:8001
```

Nombre:

```text
Nuvoton HID Transfer
```

### Comprobación

Ejecutar:

```bash
lsusb
```

Debe aparecer un dispositivo similar a:

```text
0416:8001 Nuvoton HID Transfer
```

---

## Error al descargar la imagen Docker

### Imagen utilizada

```text
ghcr.io/fersanchini/truenas-thermalright-display:latest
```

### Comprobaciones

- Verificar conexión a Internet.
- Verificar acceso a GitHub Container Registry.
- Comprobar que la imagen sigue siendo pública.

---

## La pantalla muestra información incorrecta

### Comprobaciones

Verificar los logs de la aplicación.

Durante las pruebas realizadas el software detectó automáticamente:

```text
PM=80
SUB=96
layout=lf12
```

Si se detecta un modelo diferente, el comportamiento puede variar.

---

## Resultado esperado

La instalación es correcta cuando:

```text
Apps
→ thermalright-display
→ Corriendo
```

y la pantalla muestra:

- Temperatura CPU.
- Frecuencia CPU.
- Uso CPU.

actualizados en tiempo real.
