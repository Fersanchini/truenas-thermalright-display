# TrueNAS Thermalright Display
Proyecto para ejecutar la pantalla del Thermalright Peerless Assassin 140 Digital en TrueNAS SCALE mediante Docker.

## Estado actual

### Hardware detectado
VID/PID:
0416:8001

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
PM=80

SUB=96

layout=lf12

### Estado
Proyecto funcional. Pendiente de empaquetar en una imagen Docker reproducible.
