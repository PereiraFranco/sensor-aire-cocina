# Nexo Cocina - Contexto completo del proyecto

## Objetivo

Desarrollar un sensor ambiental inteligente para Home Assistant basado en ESPHome y un ESP32-C6 Super Mini.

El dispositivo será alimentado mediante batería(s) 18650 y permanecerá en Deep Sleep la mayor parte del tiempo para maximizar la autonomía.

El sensor estará instalado en la cocina y medirá principalmente:

- Temperatura
- Humedad
- Presión atmosférica
- Calidad del aire mediante BME680
- Voltaje de batería
- Porcentaje de batería

El proyecto está pensado para ser reutilizable posteriormente en otros ambientes (living, dormitorio, oficina, etc.) simplemente modificando algunas variables.

---

# Hardware

## Microcontrolador

ESP32-C6 Super Mini

Framework:

- ESP-IDF

Conectividad disponible:

- WiFi 6
- BLE
- Zigbee

En este proyecto inicialmente se utilizará WiFi.

---

## Sensor ambiental

BME680

Comunicación:

I²C

Pines:

SDA -> GPIO6

SCL -> GPIO7

Dirección:

0x77

---

## Alimentación

Batería:

18650

Inicialmente:

1 batería

Posteriormente puede ampliarse a:

2 baterías 18650 en paralelo

---

## Cargador

TP4056

Con protección.

Conexiones:

B+ -> positivo batería

B- -> negativo batería

OUT+ -> entrada MCP1700

OUT- -> GND

---

## Regulador

MCP1700-3302E

Regulador LDO de 3.3V

Conexiones:

IN -> OUT+ TP4056

GND -> OUT- TP4056

OUT -> 3V3 ESP32

Capacitores:

Entrada:

10uF electrolítico

Salida:

10uF electrolítico

También puede añadirse un cerámico 104 (100nF) en entrada y salida.

---

## Medición de batería

Se añadirá posteriormente.

Divisor resistivo:

100k

100k

Resultado:

Máximo voltaje al ADC:

2.1V aproximadamente

Seguro para el ESP32-C6.

---

# Filosofía del firmware

No se busca simplemente leer sensores.

El dispositivo debe interpretar el ambiente.

El firmware debe estar preparado para crecer sin modificar la estructura principal.

Todo debe estar organizado mediante:

substitutions

id

globals

comentarios

---

# Nombre del proyecto

Nombre interno:

Nexo Cocina

Nombre ESPHome:

friendly_name:

Nexo Cocina

---

# Filosofía del código

Un solo YAML.

No múltiples archivos.

Muy comentado.

IDs para todos los sensores.

Código limpio.

Preparado para reutilizar.

---

# Estructura del YAML

## substitutions

Se desea centralizar toda la configuración.

Ejemplo:

device_name

friendly_name

ip

sample_interval

sleep_time

run_time

wifi_timeout

temperature_offset

battery_low

battery_critical

diagnostic_interval

---

## Logger

Modo desarrollo

DEBUG

Modo batería

WARN

---

## WiFi

IP fija.

Power Save:

LIGHT

Fast Connect:

true

---

## OTA

Mantener OTA activa.

---

## API

Mantener API cifrada.

---

## I2C

Bus único.

GPIO6

GPIO7

100kHz

---

# Sensores principales

Temperatura

Humedad

Presión

Gas Resistance

---

# IAQ

No se utilizará BSEC.

Se desarrolló un algoritmo propio.

Objetivos:

- estable
- fácil de interpretar
- sin cambios bruscos
- adaptativo
- reutilizable

---

# IAQ estimado

Escala:

0-100

Debe combinar:

75%

Gas

25%

Humedad

Con filtrado exponencial.

---

# Baseline

Inicialmente existía una única baseline.

Posteriormente se decidió utilizar dos.

## Baseline rápida

Aprende relativamente rápido.

Detecta:

- cocinar
- alcohol
- humo
- abrir ventana

---

## Baseline lenta

Aprende durante días.

Representa el aire normal de la cocina.

No debe contaminarse con eventos puntuales.

---

# Variables globales

gas_baseline_fast

gas_baseline_slow

iaq_filtrado

voc_relativo

ultimo_gas

delta_gas

temperatura_anterior

humedad_anterior

voc_alto_contador

aire_limpio_contador

---

# Entidades finales

## Sensor

Temperatura

---

## Sensor

Humedad

---

## Sensor

Presión

---

## Sensor

Resistencia del Gas

---

## Sensor

Gas Baseline

---

## Sensor

Gas Baseline Rápida

---

## Sensor

Gas Baseline Lenta

---

## Sensor

VOC Relativo

---

## Sensor

IAQ Estimado

---

## Text Sensor

Nivel del Aire

Valores:

Excelente

Buena

Aceptable

Regular

Mala

Muy Mala

---

## Text Sensor

Tendencia del Aire

Valores:

Mejorando

Estable

Empeorando

---

## Text Sensor

Estado del Sensor

Valores:

Inicializando

Calibrado

Detectando VOC

---

## Sensor

Estabilidad Ambiental

0-100%

---

# Eventos

Se implementaron ideas para:

Cocinando

Alta humedad

Ventilando

Aire limpio

Aire empeorando

Sin embargo, debido a que el sensor funcionará con Deep Sleep y una lectura aproximadamente cada 10 minutos, se decidió NO implementar estas entidades por ahora, ya que no serían fiables con una frecuencia de muestreo tan baja.

---

# Batería

Pendiente.

Se añadirá:

Voltaje

Porcentaje

Estado

Batería Baja

Batería Crítica

---

# Diagnóstico

RSSI

Uptime

Versión ESPHome

IP

SSID

MAC

Con intervalos largos para reducir consumo.

---

# Filosofía de consumo

El dispositivo NO permanecerá despierto constantemente.

Debe funcionar así:

Dormido

↓

Despierta

↓

Conecta WiFi

↓

Inicializa sensores

↓

Lee BME680

↓

Calcula IAQ

↓

Lee batería

↓

Publica sensores

↓

Entra inmediatamente en Deep Sleep

---

# Deep Sleep

Objetivo:

Consumir lo mínimo posible.

No esperar tiempos innecesarios.

Dormir inmediatamente después de publicar.

No mantener WiFi activo más de lo necesario.

---

# Intervalos

Objetivo inicial:

Una medición cada:

10 minutos

No obstante, todos los tiempos deben centralizarse mediante substitutions para facilitar cambios futuros.

---

# Reutilización

Todo el firmware debe servir para crear nuevos dispositivos únicamente modificando:

device_name

friendly_name

IP

offset temperatura

intervalos

---

# Mejoras futuras

- Medición de batería mediante divisor resistivo 100k/100k.
- Deep Sleep optimizado para dormir justo después de publicar todos los estados.
- Eliminar `update_interval` fijos cuando sea posible y controlar las lecturas de forma centralizada.
- Posible migración futura a Zigbee (si ESPHome lo soporta de forma estable para este caso de uso).
- Dashboard Lovelace específico para Nexo Cocina.
- Automatizaciones basadas en IAQ (por ejemplo, notificaciones por mala calidad del aire o batería baja).

---

# Objetivo final

Obtener un sensor ambiental de muy bajo consumo, completamente local, con firmware limpio y reutilizable, optimizado para funcionar durante meses con una o dos baterías 18650, proporcionando una estimación robusta de la calidad del aire mediante un algoritmo propio basado en el BME680 y preparado para crecer con futuras funcionalidades sin cambiar la arquitectura del proyecto.