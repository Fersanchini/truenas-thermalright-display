# Historial del proyecto

## Objetivo inicial

Determinar si era posible utilizar la pantalla del disipador Thermalright Peerless Assassin 140 Digital desde TrueNAS SCALE sin utilizar Windows ni el software oficial de Thermalright.

---

## Situación inicial

Al comenzar el proyecto se desconocía:

- Si el display era accesible desde Linux.
- Si el display funcionaría dentro de un contenedor Docker.
- Si TrueNAS permitiría acceder al dispositivo USB.
- Qué software era compatible con el disipador.

---

## Fase 1 - Identificación del hardware

Se verificó la detección del dispositivo USB desde TrueNAS.

Dispositivo identificado:

```text
VID:PID 0416:8001
```

Nombre detectado:

```text
Nuvoton HID Transfer
```

Resultado:

✅ Hardware detectado correctamente.

---

## Fase 2 - Identificación del dispositivo HID

Se verificó la presencia del dispositivo HID dentro del sistema.

Dispositivo detectado:

```text
/dev/hidraw0
```

Resultado:

✅ El hardware es accesible desde Linux.

---

## Fase 3 - Pruebas con Docker

Se creó un contenedor Alpine de pruebas utilizando Install via YAML.

Configuración utilizada:

```yaml
services:
  alpine:
    image: alpine:latest
    command: sleep infinity
    devices:
      - /dev/hidraw0:/dev/hidraw0
```

Resultado:

✅ El dispositivo fue accesible desde el contenedor.

✅ Docker puede comunicarse con el hardware.

---

## Fase 4 - Localización del software compatible

Se identificó el proyecto:

```text
Some1sm/thermalright-lcd
```

como compatible con el dispositivo:

```text
0416:8001
```

Resultado:

✅ Se encontró software compatible con Linux.

---

## Fase 5 - Compilación del software

Se compiló el proyecto utilizando Rust dentro de un contenedor Alpine.

Comando utilizado:

```bash
cargo build --release
```

Resultado:

```text
Finished `release` profile [optimized]
```

Resultado:

✅ Compilación completada correctamente.

✅ Generación del ejecutable `thermalright-lcd`.

---

## Fase 6 - Verificación de comunicación con la pantalla

Se ejecutó la prueba de diagnóstico incluida en el proyecto.

Comando utilizado:

```bash
./target/release/thermalright-lcd --test
```

Resultado obtenido:

```text
cooler identified: PM=80 SUB=96
/dev/hidraw0: layout lf12
```

Durante la prueba se verificó:

- Encendido de iconos.
- Encendido de etiquetas.
- Encendido de segmentos.
- Visualización de números de prueba.

Resultado:

✅ Comunicación confirmada con el display.

✅ Layout detectado automáticamente.

---

## Fase 7 - Lectura de métricas reales

Se ejecutó el programa en modo normal.

Comando utilizado:

```bash
./target/release/thermalright-lcd
```

La pantalla mostró correctamente:

- Temperatura CPU.
- Frecuencia CPU.
- Uso CPU.

Resultado:

✅ Funcionamiento correcto del display.

---

## Fase 8 - Creación del Dockerfile

Se creó una imagen Docker multi-etapa para automatizar:

1. Descarga del código fuente.
2. Compilación automática.
3. Generación de una imagen ligera de producción.

### Versión congelada para garantizar reproducibilidad

Inicialmente el Dockerfile descargaba siempre la versión más reciente disponible del proyecto:

```text
https://github.com/Some1sm/thermalright-lcd
```

Aunque este funcionamiento permitía beneficiarse automáticamente de futuras mejoras, también suponía el riesgo de incorporar cambios no validados.

Para garantizar que cualquier reconstrucción futura utilice exactamente la misma versión que fue probada durante el desarrollo del proyecto, se decidió fijar el siguiente commit:

```text
9ab0e71
```

El Dockerfile fuerza el uso de dicho commit durante la construcción de la imagen.

Resultado:

✅ Reconstrucciones reproducibles.

✅ Mismo software utilizado durante las pruebas.

✅ Protección frente a cambios futuros no validados.

✅ Dockerfile funcional.

✅ Construcción automática reproducible.

---

## Fase 9 - Automatización mediante GitHub Actions

Se creó un workflow de GitHub Actions para:

- Construir la imagen Docker.
- Publicar automáticamente la imagen.
- Mantener actualizada la versión publicada.

Fichero utilizado:

```text
.github/workflows/build.yml
```

Resultado:

✅ Workflow operativo.

✅ Construcción automática validada.

---

## Fase 10 - Publicación en GitHub Container Registry

La imagen fue publicada correctamente en GitHub Container Registry.

Imagen publicada:

```text
ghcr.io/fersanchini/truenas-thermalright-display:latest
```

Resultado:

✅ Imagen pública disponible.

✅ Descarga automática desde Internet.

---

## Fase 11 - Despliegue final en TrueNAS

Se desplegó la imagen utilizando:

```text
Apps
→ Install via YAML
```

Configuración utilizada:

```yaml
services:
  thermalright:
    image: ghcr.io/fersanchini/truenas-thermalright-display:latest
    restart: unless-stopped
    devices:
      - /dev/hidraw0:/dev/hidraw0
```

Resultado:

✅ Aplicación iniciada correctamente.

✅ Estado "Corriendo" en TrueNAS.

✅ Pantalla funcionando correctamente.

✅ Actualización automática de métricas.

---

## Conclusión

Se demuestra que el Thermalright Peerless Assassin 140 Digital puede utilizarse correctamente en TrueNAS SCALE mediante Docker sin necesidad de utilizar Windows ni el software oficial del fabricante.

Resultado final:

✅ Hardware detectado.

✅ Comunicación USB funcional.

✅ Comunicación HID funcional.

✅ Contenedor Docker funcional.

✅ Display funcional.

✅ Imagen Docker pública.

✅ Despliegue reproducible mediante YAML.

✅ Instalación documentada.
