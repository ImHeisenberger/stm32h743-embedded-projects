# STM32H743 Embedded Systems Exercises

A graded series of firmware exercises for the STM32H743 microcontroller (Arm Cortex-M7), written in C with the STM32 HAL. Each exercise is a small CubeMX/CubeIDE project that isolates one concept, such as edge detection, timer-driven interrupts, timer-triggered ADC sampling or DMA. Every project folder has its own README with the goal, the configuration read from the CubeMX `.ioc` file, and a description of how to observe the result.

## Motivation

The exercises are building blocks for a data-acquisition system that digitizes pulses from plastic scintillator detectors, for neutron/gamma pulse-shape discrimination. For that work the microcontroller must sample an analog signal at an exact rate, move the samples to memory without CPU load, and transfer them to a PC. The later chapters (ADC, DMA, DSP) follow this path.

## Hardware and tools

- Microcontroller: STM32H743IITx on a development board with two LEDs (LED1 on PB0, LED2 on PB1), a push button (KEY1 on PH3) and USART1 on PA9/PA10
- SWD debug probe
- STM32CubeMX and STM32CubeIDE; HAL from STM32Cube FW_H7 V1.13.0
- A serial terminal on the PC (115200 baud, 8N1) for the UART examples
- System clock: 64 MHz in all projects

## Repository layout

```
<chapter>/<topic>/[<variant>/]
    <name>.ioc          CubeMX configuration (the source of truth for the peripherals)
    Core/ (or Src/, Inc/)  generated code; own code sits between USER CODE markers
    Startup/, *.ld      startup file and linker scripts
    README.md           goal, configuration, concepts, how to observe the result
```

Topics with several variants (for example `03-fundamentals/05-button-debouncing`) hold the versions in the order in which they were written. Each version changes one thing, so the folders show how the solution developed.

## Getting started

The ST HAL and CMSIS drivers are not stored here, which keeps the repository small and avoids copying ST's code 28 times. To build a project:

1. Open the project's `.ioc` file in STM32CubeMX.
2. If asked, download the firmware package STM32Cube FW_H7 V1.13.0.
3. Click **Generate Code**. CubeMX adds the `Drivers/` folder and keeps the code in the `USER CODE` sections.
4. In STM32CubeIDE choose *File → Import → Existing Projects into Workspace*, select the project folder, build, and flash.

## Projects

### 03 · Fundamentals: GPIO, interrupts, UART

| Project | What it shows |
|---|---|
| [01-button-input](03-fundamentals/01-button-input/) | Read a push button and mirror its state on an LED. |
| [02-edge-detection/1-level-with-delay](03-fundamentals/02-edge-detection/1-level-with-delay/) | Toggle an LED from a button, using only the button level. |
| [02-edge-detection/2-rising-edge](03-fundamentals/02-edge-detection/2-rising-edge/) | Toggle an LED exactly once per button press. |
| [03-uart/1-transmit](03-fundamentals/03-uart/1-transmit/) | Send text from the microcontroller to a PC terminal. |
| [03-uart/2-receive-polling](03-fundamentals/03-uart/2-receive-polling/) | Receive characters in blocking mode. |
| [03-uart/3-receive-interrupt](03-fundamentals/03-uart/3-receive-interrupt/) | Receive characters without blocking the main loop. |
| [03-uart/4-receive-dma](03-fundamentals/03-uart/4-receive-dma/) | Receive a block of bytes with DMA. |
| [03-uart/5-receive-dma-rearm](03-fundamentals/03-uart/5-receive-dma-rearm/) | Receive blocks of 10 bytes continuously. |
| [03-uart/6-receive-dma-circular](03-fundamentals/03-uart/6-receive-dma-circular/) | Receive blocks of 10 bytes with no software re-arming. |
| [04-external-interrupt/1-callback](03-fundamentals/04-external-interrupt/1-callback/) | React to a button press with an interrupt instead of polling. |
| [04-external-interrupt/2-callback-and-main-loop](03-fundamentals/04-external-interrupt/2-callback-and-main-loop/) | Show that an interrupt runs while the main loop does other work. |
| [05-button-debouncing/1-no-debounce](03-fundamentals/05-button-debouncing/1-no-debounce/) | Count button presses and observe contact bounce. |
| [05-button-debouncing/2-blocking-delay](03-fundamentals/05-button-debouncing/2-blocking-delay/) | Reduce false counts with a delay after the first edge. |
| [05-button-debouncing/3-nonblocking-lockout](03-fundamentals/05-button-debouncing/3-nonblocking-lockout/) | Ignore further input for a fixed time without blocking the CPU. |

### 04 · Timers: counters, PWM, capture, compare

| Project | What it shows |
|---|---|
| [01-timer-basics](04-timers/01-timer-basics/) | Understand prescaler, auto-reload and the counter. |
| [02-timer-interrupt](04-timers/02-timer-interrupt/) | Generate a periodic interrupt and blink an LED from it. |
| [03-pwm/1-single-channel](04-timers/03-pwm/1-single-channel/) | Generate a PWM signal and set its duty cycle. |
| [03-pwm/2-two-channel-led](04-timers/03-pwm/2-two-channel-led/) | Control LED brightness with two PWM channels. |
| [04-input-capture](04-timers/04-input-capture/) | Measure the period of a signal with a hardware timer. |
| [05-output-compare/1-interrupt](04-timers/05-output-compare/1-interrupt/) | Trigger an event at a chosen counter value. |
| [05-output-compare/2-toggle-output](04-timers/05-output-compare/2-toggle-output/) | Generate a square wave in hardware with output compare. |

### 05 · ADC: polling, interrupt, trigger, DMA

| Project | What it shows |
|---|---|
| [02-adc-configuration](05-adc/02-adc-configuration/) | Configure ADC1 and process each sample in software. |
| [03-adc-polling](05-adc/03-adc-polling/) | Read one ADC value at a time in polling mode. |
| [04-adc-interrupt](05-adc/04-adc-interrupt/) | Receive ADC results in an interrupt callback. |
| [06-adc-external-trigger](05-adc/06-adc-external-trigger/) | Start ADC conversions from a timer trigger instead of from software. |
| [07-adc-dma](05-adc/07-adc-dma/) | Let DMA move ADC results to memory while the CPU only reads the latest value. |
| [08-adc-timer-dma](05-adc/08-adc-timer-dma/) | Sample at an exact rate: TIM6 triggers every conversion, DMA stores the result. |

### 09 · DSP

| Project | What it shows |
|---|---|
| [04-digital-filters](09-dsp/04-digital-filters/) | Capture a block of samples at a fixed rate and send it to the PC for offline analysis and filter design. |

## Roadmap

The next chapters follow the same format. They are not part of this repository yet:

- ADC: basics, continuous conversion, dual ADC, performance
- DMA: concepts, memory-to-memory, peripheral-to-memory, circular and double buffering, DMA with cache
- Memory and cache: STM32H743 memory map, SRAM regions, DTCM/ITCM, MPU, D-cache
- Communication: SPI, I2C, CAN, USB
- DSP: sampling, quantization, aliasing, FIR and IIR filters, FFT, CMSIS-DSP
- RTOS: concepts, FreeRTOS tasks, queues, semaphores, interrupts versus tasks

## License and generated code

Code written for the exercises (inside the `USER CODE` sections) and all READMEs are released under the MIT License (see `LICENSE`). Files generated by STM32CubeMX (startup files, linker scripts, peripheral initialization, interrupt vectors) keep the license headers of STMicroelectronics.

## Author

Zahra Madankan, University of Tehran. To cite this repository, see `CITATION.cff`.
