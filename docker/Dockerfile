# ==========================================
# TrueNAS Thermalright Display
# Dockerfile para compilar y ejecutar
# thermalright-lcd en un contenedor Docker
# ==========================================

# ==========================================
# FASE 1 - COMPILACIÓN
# ==========================================

# Utilizamos Alpine con Rust ya instalado.
# Esta fase solamente se usa para construir
# el ejecutable thermalright-lcd.

FROM rust:alpine AS builder

# Instalamos Git para descargar el código fuente.
RUN apk add --no-cache git

# Directorio de trabajo dentro del contenedor
WORKDIR /build

# Descargar el código fuente linea antigua a quitar si todo funciona.
# RUN git clone https://github.com/Some1sm/thermalright-lcd.git .

# Descargamos el código fuente del proyecto.
#
# IMPORTANTE:
# Durante el desarrollo de este proyecto se validó
# el commit 9ab0e71 del repositorio original.
#
# Esto garantiza que futuras reconstrucciones
# utilicen exactamente la misma versión que fue
# probada durante las pruebas realizadas.
RUN git clone https://github.com/Some1sm/thermalright-lcd.git .

# Fijar el commit validado durante las pruebas.
RUN git checkout 9ab0e71

# Compilar el proyecto en modo optimizado para producción.
RUN cargo build --release

# ==========================================
# FASE 2 - IMAGEN FINAL
# ==========================================

# Imagen ligera para ejecutar únicamente
# el binario ya compilado.
FROM alpine:latest

# Copiamos únicamente el ejecutable compilado desde la fase builder.
COPY --from=builder /build/target/release/thermalright-lcd /usr/local/bin/thermalright-lcd

# Comando que se ejecutará automáticamente
# cuando el contenedor arranque.
CMD ["/usr/local/bin/thermalright-lcd"]
