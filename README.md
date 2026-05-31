# Practica10_PWM — Generación de Señal PWM con TIM1

Proyecto STM32CubeIDE para STM32F0 Discovery. Genera una señal PWM usando el Timer 1 (TIM1) del STM32F051.

## Funcionamiento

Configura TIM1 en modo PWM y varía el ciclo de trabajo (duty cycle) para controlar el brillo de un LED o la velocidad de un motor.

## Periféricos usados

- **TIM1**: generación de PWM
- **GPIO**: salida PWM (ver configuración CubeMX)

## Herramientas

- STM32CubeIDE
- HAL Library (STM32F0xx) — TIM, GPIO
- Microcontrolador: STM32F051 (Discovery board)
