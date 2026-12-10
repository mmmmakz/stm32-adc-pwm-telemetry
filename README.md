# ADC-PWM Control Loop — STM32F103 (임베디드시스템 Term Project)

> **한 줄 요약:** 1 kHz로 아날로그 입력을 취득해 16샘플 이동평균으로 20 kHz PWM 듀티를 실시간 제어하고, 그 상태를 UART로 스트리밍·제어하며 IWDG로 감시하는 단일 보드 제어 루프.

---

## 1. 프로젝트명과 한 줄 요약

**프로젝트명:** `stm32-adc-pwm-telemetry` (ADC 취득 → 필터 → PWM 제어 → UART 텔레메트리)

**저장소:** https://github.com/mmmmakz/stm32-adc-pwm-telemetry — 최종 제출본에 `v1.0-final` 태그를 달았다.

**요약:** STM32F103이 1 kHz로 ADC를 취득하고(타이머 하드웨어 트리거 + DMA), 16샘플 이동평균으로 잡음을 줄인 뒤, 그 값을 20 kHz PWM 듀티로 환산해 출력한다. 동작 모드 전환은 버튼과 UART 명령으로 하고, 상태는 115200 bps로 100 ms마다 스트리밍되며, IWDG가 메인 루프를 감시해 2초 이상 멈추면 보드를 자동 리셋한다.

---

## 2. 스펙

### 2.1 필수 3종

| 항목 | 사양 | 본 구현 설정값 |
|---|---|---|
| ADC 샘플링 | 채널당 1 kHz, 1채널 이상 | ADC1_IN0(PA0), **1 kHz** — TIM3 TRGO 하드웨어 트리거, PSC=71, ARR=999, t<sub>smp</sub>=71.5 cycles (84 cycles = 7 µs/변환, f<sub>ADC</sub>=12 MHz) |
| PWM | 20 kHz | TIM1_CH1(PA8), PSC=0, **ARR=3599** → 72 MHz / 3600 = 20 kHz, 듀티 분해능 1/3600 ≈ 11.8 bit, BDTR.MOE=1 |
| UART | USART2, 115200 bps, 8N1 | USART2(PA2/PA3), **BRR=0x0138** (19.5, 실제 115,384 bps, 오차 +0.16 %), 16배 오버샘플링, 100 ms 주기 텔레메트리 + CLI 수신 |

### 2.2 후보 장치 (5종 중 3종 사용)

| 후보 | 사용 | 역할 | 설정 |
|---|---|---|---|
| ① GPIO | ✅ | 샘플링 시점 마커(PB0, AD2 측정용), 모드 LED(PB1), 하트비트 LED(PA5), 모드 버튼(PC13, EXTI13) | PB0 50 MHz push-pull, PC13 rising/falling EXTI + 200 ms 디바운스 |
| ② I2C / SPI | ❌ | 미사용 — 센서가 필요 없는 폐루프 구성이라 외부 직렬 버스가 요구되지 않음 | — |
| ③ DMA | ✅ | ADC1 변환 결과를 메모리로 무복사 전송(DMA1_Channel1, circular, half-word) | 채널1, P2M, 순환, 우선순위 High, ADC1의 DMA 요청과 연결 |
| ④ IWDG | ✅ | 메인 루프 생존 감시, 정지 시 2.0초 후 리셋 | LSI 40 kHz, PSC=32, RLR=624 → 4×32×625/40 kHz = 2.0 s |
| ⑤ RTC | ❌ | 미사용 — 시각 기록 요구가 없고 LSE 크리스털 의존성을 피함 | — |

**사용 주변장치 합계:** 필수 3종(ADC1, TIM1 PWM, USART2) + 후보 3종(GPIO, DMA, IWDG) + 트리거용 TIM3 = 요구(필수 3 + 후보 2 이상) 충족.

### 2.3 하드웨어

| 항목 | 내용 |
|---|---|
| 실보드 | NUCLEO-F103RB (STM32F103RBT6, LQFP64), ST-LINK/V2-1 내장 |
| 클럭 | HSE 8 MHz(X3) → PLL ×9 → SYSCLK 72 MHz, AHB 72 MHz, APB1 36 MHz, APB2 72 MHz, ADC 12 MHz |
| 시뮬레이션 | Proteus VSM, **STM32F103C8**(LQFP48) — F103RB 모델이 없어 대체 |
| 계측 | Analog Discovery 2 (WaveForms): 오실로스코프 2ch, 로직 분석기 16ch, 파형 발생기 |

### 2.4 핀맵

| 핀 | 신호 | 방향 | 설명 | C8(48핀) 사용 가능 |
|---|---|---|---|---|
| PA0 | ADC1_IN0 | AI | 아날로그 입력 (포텐셔미터 / AWG) | ✅ |
| PA2 | USART2_TX | AF PP | 텔레메트리 출력 → USB-시리얼 RX | ✅ |
| PA3 | USART2_RX | 입력 | CLI 입력 ← USB-시리얼 TX | ✅ |
| PA5 | LED_HEARTBEAT | 출력 | 500 ms 주기 점멸 (Nucleo LD2) | ✅ |
| PA8 | TIM1_CH1 | AF PP | 20 kHz PWM 출력 | ✅ |
| PB0 | ADC_EVENT | 출력 | ADC 완료 시 High 펄스 (AD2 오실로스코프) | ✅ |
| PB1 | LED_MODE | 출력 | AUTO=OFF / MANUAL=ON | ✅ |
| PC13 | BTN_MODE | EXTI | 모드 전환 버튼, active low (Nucleo B1) | ✅ (F103C8에도 존재) |

> PC0~PC12, PD2는 48핀 패키지에 없으므로 **어떤 신호도 이 핀에 배정하지 않았다.** 따라서 시뮬레이션(C8)에서 핀 부재로 인한 기능 누락이 없다. 자세한 매핑 차이는 최종 보고서 6.3에 적었다.

---

## 3. 동작 요약

### 3.1 데이터 흐름

```
  아날로그 입력 (0~3.3 V)
        │  PA0 / ADC1_IN0
        ▼
  ┌───────────────┐   TRGO(1 kHz)   ┌──────────────────┐
  │   TIM3        │ ──────────────► │   ADC1           │ 12-bit, 7 us/conv
  │ PSC=71 ARR=999│                 │  ext. trigger    │
  └───────────────┘                 └────────┬─────────┘
                                             │ EOC → DMA 요청
                                    ┌────────▼─────────┐
                                    │ DMA1_Channel1    │ 순환, half-word
                                    └────────┬─────────┘
                                             │ TC 인터럽트
                                    ┌────────▼─────────┐
                                    │ ISR(1 kHz)       │ PB0 펄스, 16샘플 이동평균
                                    └────────┬─────────┘
                                             │ avg (0~4095)
                     ┌───────────────────────┼──────────────────────┐
                     ▼                       ▼                      ▼
            ┌────────────────┐      ┌────────────────┐     ┌────────────────┐
            │ 듀티 환산       │      │ USART2 송신     │     │ IWDG 리프레시   │
            │ CCR=avg×3600/   │      │ 100 ms 텔레메트리│     │ (메인 루프)     │
            │ 4095            │      │ + CLI 응답      │     │ 2 s 타임아웃    │
            └───────┬────────┘      └────────────────┘     └────────────────┘
                    ▼
            ┌────────────────┐
            │ TIM1_CH1 PWM   │ 20 kHz, PA8 → LED/모터/RC 필터
            └────────────────┘
```

### 3.2 각 장치의 역할

| 장치 | 역할 | 다른 장치와의 연결 |
|---|---|---|
| TIM3 | 1 kHz 시간 기준 생성(TRGO=update) | ADC1의 외부 트리거 소스. 소프트웨어 지연 없이 샘플 간격을 결정 |
| ADC1 | 아날로그 입력을 12 bit로 변환 | TIM3가 변환 시작을 지시, 결과는 DMA로 전달 |
| DMA1_Channel1 | 변환 결과를 메모리로 전송, CPU 개입 제거 | ADC1의 요청을 받아 `adc_dma_value`에 기록, 완료 시 ISR 발생 |
| GPIO(PB0) | 샘플링 시점 표시 | ISR 진입에서 High, 종료에서 Low → AD2가 주기·지터를 측정 |
| GPIO(PA5/PB1/PC13) | 상태 표시와 사용자 입력 | 버튼이 모드를 바꾸면 LED와 UART 출력이 함께 바뀜 |
| TIM1 | 20 kHz PWM 생성 | ADC 평균값이 CCR을 결정 → 입력→출력 폐루프 |
| USART2 | 상태 스트리밍과 명령 수신 | 같은 상태값을 사람이 읽는 형태로 출력, 명령은 듀티·모드를 변경 |
| IWDG | 프로그램 생존 감시 | 메인 루프에서만 리프레시 → 루프가 멈추면 보드 리셋 |

### 3.3 무엇을 하면 어떤 결과가 나오는가

| 사용자 동작 | 시스템 반응 | 관측 방법 |
|---|---|---|
| 포텐셔미터를 돌린다 | ADC 평균이 변하고 그에 비례해 PWM 듀티가 변한다 | 오실로스코프(PA8) 듀티 변화, UART `duty=xx.x%` |
| AWG로 PA0에 5 Hz 사인(1.65 V ± 1.0 V)을 인가한다 | 듀티가 사인파를 따라 20~80 % 사이를 왕복한다 | UART `avg`, `min`, `max` 값, 오실로스코프 |
| 버튼(PC13)을 누른다 | AUTO ↔ MANUAL 전환, PB1 LED 점등, 다음 텔레메트리의 `mode=M` | LED, UART |
| `d 35` + Enter | 듀티 35 %로 고정(자동 MANUAL 전환), `ACK duty_set` | 오실로스코프 듀티 35.0 % |
| `s` + Enter | 즉시 상태 1줄 출력 | 터미널 |
| `x` + Enter | 워치독 리프레시 중단 → 약 2초 뒤 보드 리셋 | 터미널 끊김 후 `BOOT reset_cause=IWDG` |

### 3.4 UART 출력 예시

```
=== ADC/PWM/UART/IWDG term project ===
SYSCLK=72MHz ADC=1kHz PWM=20kHz UART=115200-8N1
BOOT reset_cause=POWER_ON
T=1002ms N=1000 raw=2045 avg=2047 duty=49.9% mode=A ccr=1798 min=2040 max=2055
T=1103ms N=1100 raw=2051 avg=2048 duty=50.0% mode=A ccr=1800 min=2040 max=2055
ACK duty_set
T=1204ms N=1200 raw=2050 avg=2048 duty=35.0% mode=M ccr=1260 min=2040 max=2055
```

---

## 4. 시연 영상

시연 영상(최대 5분)은 YouTube에 전체 공개로 올리고 LMS 과제에 링크를 함께 낸다. 영상 파일 자체는 이 저장소에 넣지 않는다.

**구성:** ① 설계 개요와 블록도 30초 → ② Proteus 시뮬레이션: 오실로스코프의 20 kHz PWM(50 µs)과 가상 터미널의 UART 출력 90초 → ③ 포텐셔미터를 돌릴 때 ADC `avg`와 듀티가 같이 움직이는 장면 90초 → ④ 시뮬레이션에서 재현하지 못한 항목(IWDG 리셋, 클럭 1/9) 설명 60초 → ⑤ 디버깅 사례 1건 소개 60초 → ⑥ 마무리 10초

---

## 5. 폴더 구성

```
.
├── README.md                    이 문서 (과제 요약서)
├── firmware/
│   ├── main.c                   보드(Nucleo-F103RB)용 최종 소스 — HSE 8 MHz ×9 = 72 MHz, IWDG 사용
│   └── main.h                   핀 맵 정의
├── proteus/
│   └── STM32F103C8_ADC_PWM.pdsprj  Proteus 시뮬레이션 원본 프로젝트 (Proteus 8.17)
├── project/
│   └── ADC_PWM_C8/              Proteus 시뮬레이션용 프로젝트 (PlatformIO, STM32F103C8)
│       ├── platformio.ini
│       ├── ADC_PWM_C8.ioc       CubeMX 프로젝트 파일
│       ├── Core/                CubeMX가 만든 init 코드 + 응용 코드
│       └── Drivers/             HAL·CMSIS (플랫폼에서 받아 온 사본)
└── docs/
    └── figures/                 회로도, CubeMX 설정, 오실로스코프·터미널 캡처
```

> 최종 보고서 PDF는 학번·이름이 들어가므로 이 저장소에 올리지 않았다. 실보드 측정은 하지 않았고, 시뮬레이션(Proteus)까지 확인한 결과만 담았다. 자세한 내용은 최종 보고서 6.4와 7장에 있다.

---

## 6. 빌드 및 실행

### 6.1 시뮬레이션 (STM32F103C8, Proteus)

```bash
cd project/ADC_PWM_C8
pio run -e proteus          # .pio/build/proteus/firmware.elf
```

Proteus에서 MCU의 Program File을 `.pio/build/proteus/firmware.elf`로 지정하고, Configure Power Rails에서 `3.3` 터미널을 3.3 V에 매핑한 뒤 가상 터미널을 115200 8N1로 열면 된다.

회로 원본은 `proteus/STM32F103C8_ADC_PWM.pdsprj`(Proteus 8.17 저장본)로 함께 넣어 두었다. 열면 MCU(STM32F103C8)의 Program File이 `.pio\build\nucleo_f103rb\firmware.elf`로 기억되어 있으므로, 위에서 빌드한 `.pio/build/proteus/firmware.elf`로 다시 지정하면 그대로 시뮬레이션된다.

이 프로젝트는 `SystemClock_Config()`와 `MX_IWDG_Init()` 호출이 주석 처리되어 있어서 내부 HSI 8 MHz로 돈다. 그래서 시간축(`N` 증가율, PWM 주기)을 읽을 때는 HSE 72 MHz 기준으로 9배를 보정해야 한다. 시뮬레이터에서 `N`이 100 ms당 11~12씩 늘고 PWM 주기가 450 µs로 보인 것이 이 때문이다.

### 6.2 실보드 (Nucleo-F103RB)

1. STM32CubeIDE(또는 CubeMX + Makefile)에서 `STM32F103RBTx`로 새 프로젝트를 만들고 6.3의 설정대로 주변장치를 잡는다.
2. `firmware/main.c`, `firmware/main.h`를 `Core/Src`, `Core/Inc`에 넣고 빌드한다. 이 파일은 CubeMX 초기화 함수까지 들어 있는 완성본이라 그대로 덮어쓰면 되고, `USER CODE BEGIN ~ END` 안쪽만 옮겨도 된다.
3. ST-LINK로 다운로드한다. 보드의 CN1(USB-시리얼, ST-LINK VCP)이 `USART2`(PA2/PA3)에 연결되어 있으므로 별도 USB-TTL 없이 터미널을 열 수 있다.
4. 터미널 설정: **115200 bps, 8 data bits, no parity, 1 stop bit, no flow control** (PuTTY / Tera Term / `screen /dev/ttyACM0 115200`).

### 6.3 CubeMX 설정 요약

| 항목 | 값 |
|---|---|
| RCC | HSE = Crystal/Ceramic Resonator, PLL Source = HSE, PLLMUL = ×9 |
| Clock | SYSCLK 72 MHz, AHB /1, APB1 /2 (36 MHz), APB2 /1 (72 MHz), ADC /6 (12 MHz), Flash latency 2 WS |
| ADC1 | IN0, Single, Continuous = Disable, External Trigger = Timer 3 Trigger Out event, Sampling 71.5 cycles, Right alignment |
| DMA | DMA1 Channel1, Peripheral→Memory, Circular, Half Word, Mem inc, High priority |
| TIM1 | CH1 PWM Generation, PSC 0, ARR 3599, Pulse 1800, Auto-reload preload Enable |
| TIM3 | Internal clock, PSC 71, ARR 999, Trigger Event Selection = Update Event |
| USART2 | Asynchronous, 115200, 8N1, 16× oversampling, NVIC USART2 interrupt Enable |
| USART2 클럭 | APB1 = 36 MHz → BRR 0x0138 (115,384 bps, +0.16 %) |
| IWDG | Prescaler 32, Reload 624 |
| GPIO | PA5/PB0/PB1 output PP, PC13 EXTI falling + pull-up, NVIC EXTI15_10 Enable |

---

## 7. 시뮬레이션 제약 사항

| 항목 | 내용 |
|---|---|
| 보드 모델 | Proteus에 F103RB 모델이 없어 F103C8(LQFP48)으로 대체. 동작 클럭과 사용 핀은 동일하게 유지 |
| 핀 부재 | C8에는 PC0~PC12, PD2가 없다. 본 설계는 해당 핀을 사용하지 않아 기능 손실 없음 |
| 클럭 | C8 프로젝트는 `SystemClock_Config()`를 빼고 돌려서 HSI 8 MHz(설계값의 1/9)로 동작. 시간 값은 9배 보정해서 읽었다 |
| IWDG | Proteus의 STM32 모델이 IWDG 리셋을 재현하지 못한다. **"모델 미지원"이 사유**이며, 시뮬레이션에서는 `MX_IWDG_Init()`을 주석 처리하고 코드로만 남겼다 |
| DMA | 일부 Proteus 버전은 ADC-DMA 순환 전송의 TC 인터럽트를 재현하지 못한다. 이 경우 폴링 모드(`HAL_ADC_GetValue`)로 대체해 ADC·PWM·UART 동작을 확인한다 |
| USB-시리얼 | Proteus에는 ST-LINK VCP가 없어 `COMPIM` + Virtual Terminal로 대체 |

---

## 8. 알려진 한계

- ADC는 12 bit(≈0.8 mV/LSB)이고 내부 VREF를 사용하므로 절대 정확도는 ±2 LSB 수준이다. 정밀 계측에는 외부 레퍼런스가 필요하다.
- 이동평균 16샘플은 약 8 ms의 군지연을 만든다(계단 입력 기준). 응답을 빠르게 하려면 창 길이를 줄이거나 IIR로 바꿔야 한다.
- IWDG는 LSI(30–60 kHz)를 쓰므로 실제 타임아웃은 1.33–2.67 s로 변동한다. 정확한 주기가 필요하면 외부 워치독을 쓴다.
- 텔레메트리는 메인 루프에서 `HAL_UART_Transmit`(블로킹)로 보낸다. 1줄 ≈ 4.2 ms이므로 100 ms 주기에서 버스 점유율은 약 4 %이며 제어 루프에는 영향이 없지만, 주기를 더 줄이려면 DMA 송신이 필요하다.
- 버튼은 소프트웨어 디바운스(200 ms)만 적용했다. 접점 노이즈가 큰 환경에서는 RC 필터를 추가하는 편이 좋다.
- 실보드(Nucleo + AD2) 측정은 하지 않았다. 1 kHz·20 kHz·2.0초 같은 값은 3장의 계산으로 정한 설계값이고, 시뮬레이션에서는 클럭 비율이 맞는다는 것까지 확인했다.

---

## 9. 제출물

- **보고서**: 사이버캠퍼스에 PDF로 제출(8장 구성). 학번·이름이 들어가서 이 저장소에는 넣지 않았다.
- **소스**: `firmware/`(보드용), `project/ADC_PWM_C8/`(시뮬레이션용)
- **회로·캡처**: `docs/figures/` — Proteus 회로, 오실로스코프 파형, 가상 터미널, CubeMX 설정 화면
- **Proteus 원본**: `proteus/STM32F103C8_ADC_PWM.pdsprj` — 시뮬레이션 회로·계측기·펌웨어 설정이 들어 있는 프로젝트 파일
- **시연 영상**: YouTube에 전체 공개로 올리고 LMS에 링크 제출(4장)
- **태그**: `v1.0-final`
- 저장소에는 이름·학번·이메일·로컬 경로를 넣지 않았다.

---

## 10. 참고자료

1. STMicroelectronics, *RM0008 Reference manual — STM32F101xx/102xx/103xx/105xx/107xx advanced Arm-based 32-bit MCUs*, rev 21.
2. STMicroelectronics, *STM32F103x8/STM32F103xB Datasheet*, DS5319.
3. STMicroelectronics, *UM1724 — STM32 Nucleo-64 boards user manual*.
4. STMicroelectronics, *AN2834 — How to get the best ADC accuracy in STM32 microcontrollers*.
5. STMicroelectronics, *Description of STM32F1 HAL and low-layer drivers* (UM1850).
6. Digilent, *Analog Discovery 2 Reference Manual* 및 *WaveForms Reference Manual*.
