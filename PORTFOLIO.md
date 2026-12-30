# Embedded Systems Portfolio Notes

This repository is a fork-based STM32 HAL learning workspace. The upstream example material and its attribution should remain intact.

## How this repository is used

- Review upstream examples before adopting them.
- Record the source project and upstream URL for imported examples.
- Reproduce and understand the example on a supported board or simulator where possible.
- Keep original modifications clearly distinguishable from upstream material.
- Add a short project note describing the peripheral, configuration, wiring, build environment, test procedure, and observed result.
- Do not claim hardware validation unless the project was actually tested on hardware.

## Portfolio roadmap

The wider Embedded Systems learning domain includes:

- STM32 / ARM Cortex-M and HAL
- AVR / ATmega32 fundamentals
- Embedded C and peripheral drivers
- UART, SPI, I2C, ADC, timers, PWM, and interrupts
- DMA and RTOS fundamentals
- Modbus and industrial communication interfaces

## Suggested organization for original work

```text
original-work/
├── stm32/
├── avr/
├── drivers/
└── communication/
docs/
└── learning-notes/
```

Add folders only when they contain real work. Do not copy entire upstream examples into this repository without preserving attribution and license notices.

## Commit conventions

Use focused commits such as `docs: add ADC experiment notes` or `feat(stm32): add UART DMA example`. A commit should represent a real, reviewable change.
