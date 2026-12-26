<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/banner-mobile-dark.svg">
  <source media="(max-width: 600px) and (prefers-color-scheme: light)" srcset="assets/banner-mobile-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img src="assets/banner-light.svg" alt="Андрей Михайловский - RTL / ASIC / SoC Engineer" width="100%">
</picture>

<p align="center">
  <strong>Михайловский Андрей Васильевич</strong><br>
  <a href="mailto:mihajlovsckij.andrey@yandex.ru">Email</a> · <a href="https://github.com/djadik0">GitHub</a>
</p>

## Профиль

Стажёр RTL Top-Level Integration Engineer в YADRO. Занимаюсь разработкой и интеграцией RTL-модулей в составе СнК, микроархитектурой, логическим синтезом и анализом RTL. Развиваю портфолио проектов на SystemVerilog.

Основной интерес - разработка и интеграция цифровых IP-блоков: SoC top-level, memory-mapped периферия, UART, SPI, AXI4-Lite, AXI-Stream, valid-ready интерфейсы, register map design и базовая верификация RTL-модулей.

## Опыт работы

### <picture><source media="(prefers-color-scheme: dark)" srcset="assets/logo-yadro-white.svg"><img src="assets/logo-yadro.svg" height="20" alt="Логотип YADRO"></picture> YADRO - стажёр RTL Top-Level Integration Engineer

**Период:** июль 2026 - настоящее время

**Организация:** YADRO

- Начал стажировку по программе «Импульс» в июле 2026 года; в сентябре перешёл на основную позицию стажёра в команде RTL Top-Level Integration.
- Разрабатываю и интегрирую RTL-модули в составе СнК.
- Разрабатываю и оптимизирую микроархитектуру цифровых устройств.
- Оптимизирую RTL по площади и временным характеристикам, выполняю логический синтез и анализирую критические пути.
- Разрабатываю регистровые карты и автоматизирую генерацию регистровых блоков.
- Провожу статический анализ и функциональную отладку RTL, готовлю технические спецификации и документацию.


### <img src="assets/logo-miet.png" height="28" alt="Логотип НИУ МИЭТ"> НИЛ ЭСК, НИУ МИЭТ - лаборант, RTL / цифровое проектирование

**Период:** октябрь 2025 - июнь 2026

**Организация:** Научно-исследовательская лаборатория «Энергоэффективные системы на кристалле» (НИЛ ЭСК), Национальный исследовательский университет «МИЭТ»

- Работал в лаборатории по направлению **RTL / цифровое проектирование / SystemVerilog**.
- Участвовал в учебно-исследовательских и инженерных задачах, связанных с разработкой и анализом RTL-модулей.
- Получил опыт в направлениях **FPGA / SoC / IP-блоки / top-level integration / базовая верификация**.

## Технические компетенции

<p>
  <img src="assets/logo-systemverilog.svg" height="30" alt="SystemVerilog">&nbsp;&nbsp;
  <img src="assets/logo-python.svg" height="30" alt="Python">&nbsp;&nbsp;
  <img src="assets/logo-git.svg" height="30" alt="Git">&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/logo-cadence-dark.png"><img src="assets/logo-cadence.svg" height="28" alt="Cadence"></picture>&nbsp;&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="assets/logo-synopsys-white.png"><img src="assets/logo-synopsys.svg" height="28" alt="Synopsys"></picture>
</p>

### Языки и скрипты

- **HDL:** SystemVerilog, Verilog.
- **Скрипты:** Tcl, Python для проверки и связи с FPGA-платой.
- **Описание регистровых карт:** SystemRDL.

### RTL, FPGA и архитектура СнК

- Комбинационная и последовательностная логика, FSM, конвейеры, top-level integration; разработка и подключение IP-блоков.
- Memory-mapped периферия, APB peripheral design, register map design, CRC / checksum hardware blocks.
- BRAM, LUTRAM, FIFO, DSP-блоки, концепции systolic array; FPGA prototyping, XDC / SDC constraints.
- RISC-V RV32I basics, LSU, CSR, interrupts, memory subsystem, SoC top-level integration.

### Интерфейсы и протоколы

- **Последовательные интерфейсы:** UART RX/TX, SPI Master.
- **Системные шины и потоковые интерфейсы:** APB, AXI4-Lite, AXI-Stream, AMBA concepts.
- **Управление потоком:** valid-ready handshake, valid-credit flow control.

### Верификация, синтез и анализ

- Testbench на SystemVerilog, моделирование RTL, анализ осциллограмм, self-checking testbench на базовом уровне, тестирование с помощью cocotb.
- Логический синтез и анализ отчётов; анализ критических путей, оптимизация RTL по площади и временным характеристикам, оптимизация микроархитектуры.
- Статический анализ RTL (Lint); разработка регистровых карт и автоматическая генерация RTL регистровых блоков.

### Инструменты и рабочая среда

- Xilinx Vivado, Cadence Genus (синтез, площадь и timing), Synopsys SpyGlass (Lint), QuestaSim на базовом уровне, Verilator (моделирование RTL).
- PeakRDL / PeakRDL-regblock, Git, GitHub, GitLab, OpenProject, Linux.

<details>
<summary>Навыки, продемонстрированные в проектах</summary>

- **SoC / top-level integration:** сборка целостных систем из нескольких RTL-блоков, подключение памяти, периферии, контроллеров и интерфейсных модулей.
- **Memory-mapped периферия:** разработка регистровых блоков, register map, APB/AXI4-Lite read/write транзакции, чтение/запись по адресам, частичная запись через byte strobe.
- **Интерфейсные IP-блоки:** UART RX/TX, SPI Master, AXI4-Lite slave, AXI-Stream width converter, valid-ready pipeline stage.
- **FPGA-прототипирование:** подготовка XDC constraints, работа с платой, RGB LED, 7-segment display, UART-связь с ПК.
- **Потоковая обработка данных:** AXI-Stream, backpressure, FIFO, width conversion, valid/ready handshake.
- **Вычислительные RTL-блоки:** matrix multiplier, CNN inference pipeline, conv / pooling / fully-connected / argmax.
- **Командный FPGA-проект:** разработка музыкального плеера для Nexys A7 с чтением WAV с SD-карты, управлением воспроизведением и визуализацией на VGA.

</details>

## Проекты

Портфолио включает небольшие учебные RTL-модули и интеграционные проекты: RISC-V mini SoC, UART-to-AXI4-Lite bridge, аппаратный AI UART classifier, лабораторные работы по FPGA и мини-проекты по интерфейсам и цифровой логике.


### 1. RISC-V Processor System on FPGA

**Стек:** SystemVerilog, C/C++, Vivado

**Ссылка:** https://github.com/djadik0/riscv-mini-soc-fpga

Учебная 32-битная RISC-V SoC-система на SystemVerilog.

<details>
<summary>Что реализовано</summary>

- процессорное ядро на базе подмножества **RV32I**;
- память инструкций и память данных с инициализацией из `.mem` файлов;
- LSU с поддержкой load/store операций и byte enable;
- CSR-подсистема и базовая обработка trap / interrupt;
- memory-mapped периферия для переключателей и светодиодов;
- контроллер внешних прерываний;
- пример встроенной программы на **C/C++** для работы с периферией.

</details>


### 2. UART to AXI4-Lite Bridge

**Стек:** SystemVerilog, Python, Vivado, XDC

**Ссылка:** https://github.com/djadik0/uart_axi_lite

Учебный RTL-проект, в котором ПК через UART управляет AXI4-Lite регистровым блоком на FPGA.

<details>
<summary>Что реализовано</summary>

- `uart_rx` и `uart_tx` для обмена байтами с ПК;
- `uart_to_axi_lite_master` для преобразования UART-команд в AXI4-Lite read/write транзакции;
- `axi4_lite_slave` с 32-битными регистрами;
- `top_uart_axi_lite` для интеграции UART и AXI4-Lite частей;
- Python-консоль `uart_axi_lite_console.py` для команд `write` и `read`;
- поддержка register map и частичной записи через `WSTRB`;
- testbench для проверки AXI4-Lite slave;
- XDC constraint-файл для FPGA-платы.

</details>


### 3. FPGA AI UART Classifier

**Стек:** SystemVerilog, Python, Vivado

**Ссылка:** https://github.com/djadik0/fpga-ai-uart-classifier

Учебный аппаратный классификатор изображений на FPGA с загрузкой данных по UART и RTL inference pipeline.

<details>
<summary>Что реализовано</summary>

- загрузка изображения `64x64` с ПК в FPGA по UART;
- `uart_image_loader` и внутренний memory buffer;
- вычислительный RTL-конвейер: convolution layer, max-pooling, fully-connected layer, argmax;
- хранение весов в `.mem` файлах;
- Python-часть для обучения модели, экспорта весов и отправки изображений;
- полный top-level тракт `UART RX -> memory -> conv -> pooling -> FC -> argmax -> UART TX`;
- testbench полного уровня и XDC constraints.

</details>


### 4. FPGA / RTL Labs

**Стек:** SystemVerilog, Tcl, Vivado

**Ссылка:** https://github.com/djadik0/FPGA_labs

Репозиторий с лабораторными работами по FPGA, RTL-проектированию и автоматизации Vivado.

<details>
<summary>Основные темы</summary>

- Tcl-автоматизация создания проекта в Vivado;
- LUT, CARRY и триггеры;
- DSP-ячейки;
- LUTRAM и BRAM;
- pipelines и systolic arrays;
- valid-ready, AXI-Stream и credit flow control;
- crossing clock domains;
- системная шина APB и аппаратный вычислитель CRC.

</details>


### 5. RTL / FPGA Practice

**Стек:** SystemVerilog, Vivado, SDC

**Ссылка:** https://github.com/djadik0/rtl-fpga-practice

Репозиторий с небольшими RTL-задачами и мини-проектами.

<details>
<summary>Внутри есть</summary>

- 4-битный ALU;
- BCD-counter;
- FSM автомата продажи кофе;
- counter на FSM;
- flatten layer;
- valid-ready pipeline stage;
- pulse generator / waveform project;
- SDC constraints для `MY_DESIGN`;
- **SPI Master**;
- **AXI-Stream Width Converter 32-to-8**.

</details>


### 6. RGB LED and 7-Segment Display Controller for Nexys A7-100T

**Стек:** SystemVerilog, XDC

**Ссылка:** https://github.com/djadik0/RGB-LED

Учебный FPGA-проект для платы Nexys A7-100T.

<details>
<summary>Что реализовано</summary>

- управление встроенным RGB LED через PWM;
- разбиение значения переключателей на RGB-компоненты;
- формирование 24-битного `hex_RGB`;
- вывод значения на 6-разрядный 7-segment display;
- динамическое мультиплексирование разрядов индикатора;
- hex-to-7-segment decoder;
- простой testbench;
- XDC constraints под реальную FPGA-плату.

</details>


### 7. Matrix Multiplier on SystemVerilog

**Стек:** SystemVerilog

**Ссылка:** https://github.com/djadik0/Matrix-Multiplier

Параметризуемый модуль умножения квадратных матриц на SystemVerilog.

<details>
<summary>Что реализовано</summary>

- параметризуемый размер матрицы;
- параметризуемая разрядность элементов;
- последовательное вычисление через FSM;
- операция multiply-accumulate;
- внутренний аккумулятор;
- сигнал `done` после завершения вычислений;
- состояния автомата для запуска, MAC, сохранения ячейки, перехода к следующей ячейке и завершения.

</details>


### 8. Hack Lab 2026 - командный проект

**Стек:** SystemVerilog, Vivado

**Ссылка:** https://github.com/Konaree/hacklab26

Командный проект музыкального плеера для платы Nexys A7.

<details>
<summary>Что реализовано в репозитории</summary>

- чтение WAV-файлов с SD-карты через SPI и FAT32;
- управление воспроизведением и отображение информации на VGA и семисегментном индикаторе;
- визуализация уровня и спектра звука;
- модули для PS/2-клавиатуры и акселерометра ADXL362;
- автоматический переход в режим сна.

</details>


## Образование

**Учебное заведение:** Национальный исследовательский университет «Московский институт электронной техники» (НИУ МИЭТ)

**Курс:** 4-й курс

**Направление / профиль:** Информатика и вычислительная техника

**Ожидаемая дата окончания:** 2027 год

## Достижения и соревнования

| Дата | Мероприятие | Результат |
| --- | --- | --- |
| Апрель 2026 | Соревнование по проектированию СнК, трек RTL | **5-е место** |
| Октябрь 2026 | VIII Всероссийские технологические соревнования «Радиофест-2026», НИУ МИЭТ, Москва | Участник |
| Ноябрь 2026 | Хакатон Сбера Hack Lab 2026 | **3-е место** |
