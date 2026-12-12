# Sistema IoT de Riego Automatizado con ESP32 (Prototipo TRL5)

Prototipo funcional desarrollado para la **Fase 5 - Proyecto de Grado (UNAD - Curso 202016907)**, enfocado en la automatización del riego mediante monitoreo ambiental y de humedad del suelo.

## Simulación en Línea (Wokwi)
* **Enlace directo al proyecto:** https://wokwi.com/projects/483207058560147457

## Arquitectura de Hardware Simulado
* **Microcontrolador:** ESP32 DevKit V1
* **Sensor ambiental:** DHT22 (Pin GPIO 4) — temperatura y humedad relativa del aire.
* **Sensor de humedad del suelo:** Potenciómetro analógico (Pin ADC1 GPIO 34).
* **Actuador de riego:** Módulo relé de 1 canal (Pin GPIO 26) con indicador LED de estado.

## Lógica de Control
* Lectura periódica cada **5 segundos**.
* **Umbral de activación:** Si la humedad del suelo baja del **35 %**, el sistema emite alerta por monitor serial y activa el relé.
* **Protección por tiempo:** Apagado automático tras **4 segundos** de activación continua de prueba.
