# Nexo Cocina: sensor de calidad del aire a batería

Un sensor ambiental para Home Assistant con un ESP32-C6 y un BME680, alimentado con
baterías 18650. Duerme casi todo el tiempo: cada diez minutos despierta, mide, publica y
vuelve a dormir apenas termina.

El firmware es [`nexo-cocina.yaml`](nexo-cocina.yaml), un solo archivo de ESPHome con
toda la configuración arriba, en `substitutions`, para reusarlo en otra pieza cambiando
unas pocas variables. El documento de diseño del principio, con el hardware y las
primeras decisiones, está en [`docs/diseno.md`](docs/diseno.md).

## El ciclo de medición

1. Despierta y habilita el divisor que mide la batería.
2. Espera el WiFi hasta 15 segundos. Si no conecta, vuelve a dormir sin publicar nada,
   para no gastar batería esperando a un router que no responde.
3. Espera a que el BME680 publique temperatura y humedad, y a que se calculen el índice
   del aire y la batería, en cadena, a partir de esa lectura.
4. Corta el divisor y duerme. Un límite de 45 segundos despierto queda solo como red de
   seguridad.

## El índice de calidad del aire

Bosch ofrece una librería cerrada (BSEC) para convertir la lectura del BME680 en un
índice. Este proyecto usa uno propio, escrito en lambdas de C++:

- **Gas, 75 puntos.** Compara la resistencia del gas contra una línea base que aprende
  durante días el aire más limpio que ha visto en esa pieza. Cuanto más baja la
  resistencia respecto de esa base, peor el aire.
- **Humedad, 25 puntos.** Completos entre 40 y 60 %, y bajan hacia los extremos.
- **Filtro exponencial** sobre la suma, para que el índice no salte entre lecturas.

Algunas decisiones que salieron de medir:

- **Una sola línea base.** Había una segunda, "rápida", para notar cuando se cocina o se
  ventila. Con una lectura cada diez minutos tardaba unas cinco horas y media en
  reaccionar, igual que la lenta, así que se quitó. Por lo mismo se quitaron los eventos
  como "cocinando" o "ventilando": con esa frecuencia no serían confiables.
- **Nada de NaN en el filtro.** El índice filtrado sobrevive al deep sleep, así que un
  solo cálculo con la humedad todavía sin leer lo dejaría roto para siempre. Por eso se
  espera la humedad antes de calcular, y el cálculo mismo lo vuelve a comprobar.
- **Línea base reiniciable.** Cambiar `baseline_reset` y subir el firmware borra lo
  aprendido en el siguiente despertar, para cuando el sensor cambia de lugar o la base
  quedó contaminada por pruebas.
- **Cálculo en cadena.** Lo derivado del gas (índice, VOC relativo, tendencia, estado) se
  calcula una vez por lectura nueva, en orden. Con intervalos propios, un segundo cálculo
  con el mismo gas dejaba la tendencia en "estable" aunque el aire hubiera cambiado.

## La batería

- **Medición sin fuga.** El voltaje se mide con un divisor 100k/100k, que dos
  transistores (BC547B y 2N3906) solo alimentan mientras se mide. Con el GPIO en bajo o
  flotando durante el deep sleep, los dos quedan apagados y el divisor no consume.
- **Calibrada contra multímetro**: 4,00 V reales frente a 2,02 V en el pin.
- **Porcentaje** por la curva de descarga típica de una celda de litio, con alertas de
  batería baja (20 %) y crítica (10 %) para automatizaciones en Home Assistant.

## Lo que publica

| Entidad | Qué es |
|---|---|
| IAQ estimado | De 0 a 100 |
| VOC relativo | Cuánto bajó la resistencia del gas respecto de la línea base, en porcentaje |
| Tendencia del aire | Mejorando, estable o empeorando, según cuánto cambió el gas desde la lectura anterior |
| Estado del sensor | Inicializando, calibrado o detectando VOC |
| Batería | Voltaje, porcentaje, estado y las alertas de baja y crítica |
| Lecturas directas | Temperatura, humedad, presión y resistencia del gas, con la línea base como diagnóstico |

## Hardware

| Pieza | Conexión |
|---|---|
| ESP32-C6 Super Mini | ESP-IDF |
| BME680 | I2C: SDA GPIO6, SCL GPIO7 |
| Divisor de batería 100k/100k | ADC GPIO4, con 100 nF en el pin |
| Interruptor del divisor (BC547B + 2N3906) | GPIO3 |
| Cargador TP4056 con protección | Entre las baterías y el regulador |
| Regulador LDO MCP1700 de 3,3 V | Con condensadores de 10 µF a la entrada y a la salida |
| Baterías 18650 | Dos en paralelo |

Falta la carcasa, que se imprimirá en 3D.

## Compilar

1. Copia `secrets.example.yaml` como `secrets.yaml` y llénalo. `secrets.yaml` está en
   `.gitignore`: nunca se sube.
2. Compila e instala desde el panel de ESPHome en Home Assistant, o con:

   ```sh
   esphome run nexo-cocina.yaml
   ```
