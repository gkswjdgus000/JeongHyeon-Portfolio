# RISC-16 SRAM Processor Portfolio

SRAM을 내장한 16비트 RISC 프로세서를 RTL부터 Sign-off까지 구현한 교육 과제의 포트폴리오입니다.
Front-End(합성)와 Back-End(P&R, 물리 검증) 두 개의 문서로 정리했습니다.

## Documents

| 문서 | 내용 |
|---|---|
| [DC_RISC16_FrontEnd_Portfolio (1).pdf](DC_RISC16_FrontEnd_Portfolio%20%281%29.pdf) | Design Compiler 기반 논리 합성, 3개 공정 비교 |
| [ICC_RISC16_PnR_Portfolio (10).pdf](ICC_RISC16_PnR_Portfolio%20%2810%29.pdf) | IC Compiler II 기반 P&R, IC Validator 물리 검증 |

## Overview

- 과제: SRAM 내장 16비트 프로세서 (RISC-16)
- 공정: SAED 32nm, TSMC 130nm / 180nm (교육용 라이브러리)
- 사용 툴: Design Compiler, Formality, IC Compiler II, StarRC, PrimeTime, IC Validator

## What I did

- 동일한 설계를 3개 공정에서 합성하고 공정별 Timing, Area, Power 결과를 비교했습니다.
- 32nm 공정에서 P&R부터 물리 검증까지 수행했습니다.
- Clock 주기를 2.0ns에서 1.86ns(537.6MHz)로 줄이는 Spec-up을 진행해 동작 주파수를 약 7.5% 높였습니다.
- P&R 이후 발생한 다수의 DRC 위반을 IC Validator로 유형별로 분류하고, 원인을 라이브러리 생성 단계에서 찾아 해결했습니다.

## Results

| 항목 | 결과 |
|---|---|
| Clock period | 1.86ns (537.6MHz) |
| Route DRC | 0 |
| LVS | 0 |
| PrimeTime setup / hold | PASS |
| Formality | 177/177 |

## Note

공정 라이브러리, 교육 제공 자료 등 사용 권한이 제한된 파일은 포함하지 않았고, 직접 정리한 문서만 공개합니다.

## Contact

한정현 · gkswjdgus000@gmail.com
