# Embedded Test Harness

Hardware-in-the-loop (HIL) test harness for ESP32 firmware, driven by pytest.

> 🚧 Work in progress

## Stack
Python · pytest · pyserial · PlatformIO · sigrok · ESP32 (DUT) · RP2040 Pico (fixture)

## Test bench
DUT: ESP32 DevKit · Fixture: Raspberry Pi Pico · Bus capture: 8ch logic analyzer
Interfaces: UART, I²C, SPI, GPIO, CAN

## Definition of done
- [ ] UART CLI on DUT, pytest controls it via pyserial
- [ ] I²C/SPI peripheral tests (ID, ranges, disconnect)
- [ ] Power-cycle / recovery test via relay
- [ ] Fault injection from fixture
- [ ] Bus-level verification with sigrok-cli
- [ ] CI on self-hosted runner