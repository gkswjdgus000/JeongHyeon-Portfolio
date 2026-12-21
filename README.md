# 한정현 | ASIC Design Portfolio

청주대학교 전자공학과 졸업예정 · AI 기반 시스템 반도체 설계 교육 이수 (2026.04 ~ 2026.11)

RTL 설계부터 합성, 타이밍 분석, P&R, Sign-off까지 ASIC 설계 전 과정을 직접 수행했습니다.

Synthesis, Timing, Physical Implementation 분야에 특히 관심이 있습니다.

## Documents

| 문서 | 내용 |
|---|---|
| [DC_RISC16_FrontEnd_Portfolio.pdf](DC_RISC16_FrontEnd_Portfolio.pdf) | RISC-16 Front-End: RTL 검증, Design Compiler 합성, Formality, 3개 공정 비교, Spec-up |
| [ICC_RISC16_PnR_Portfolio.pdf](ICC_RISC16_PnR_Portfolio.pdf) | RISC-16 Back-End: IC Compiler II P&R, StarRC, PrimeTime ECO, IC Validator, Formality |

## Projects

### RISC-16 SRAM Processor
SRAM을 내장한 16비트 RISC 프로세서를 RTL부터 Sign-off까지 구현했습니다.

- 공정: SAED 32nm, TSMC 130nm / 180nm (교육용 라이브러리)
- 동일한 설계를 3개 공정에서 합성하고 공정별 Timing, Area, Power를 비교했습니다.
- Clock 주기를 2.0ns에서 1.86ns(537.6MHz)로 줄이는 Spec-up을 진행해 동작 주파수를 약 7.5% 높였습니다.
- 32nm에서 P&R부터 물리 검증까지 수행했고, ICV DRC 위반을 유형별로 분석해 원인을 해결했습니다.

| 항목 | 결과 |
|---|---|
| Clock period | 1.86ns (537.6MHz) |
| Route DRC / LVS | 0 / 0 |
| PrimeTime setup / hold | PASS |
| Formality | 177/177 |

### 8-bit CISC Processor
- 714MHz 목표로 합성·검증 후 6-corner MCMM 환경에서 P&R부터 PrimeTime Sign-off까지 수행했습니다.
- CTS에서 CCD를 적용해 timing을 개선하고, PrimeTime에서 발견된 위반은 ECO로 수정했습니다.
- 결과: Formality 198/198, Routing DRC 0, LVT 24.45%, PT Sign-off PASS

### Error Detection Code Block
- 4-way 최대·최소 비교기와 오류 검출 블록을 합성하고 Floorplan부터 Filler 삽입까지 P&R 전 과정을 수행했습니다.
- 결과: Routing DRC 0, LVS·Legality·PG PASS, Formality 144/144

## Certificate

Synopsys RTL to GDSII Program "ASIC Design" 수료 (2026.11.27)

![Synopsys Certificate of Completion](Synopsys_Certificate.png)

## Tools

Design Compiler · Formality · PrimeTime · StarRC · IC Compiler II · IC Validator · VCS · Verdi · Verilog · Linux

## Note

공정 라이브러리와 교육 제공 자료 등 사용 권한이 제한된 파일은 포함하지 않았고, 직접 정리한 문서만 공개합니다.

## Contact

한정현 · gkswjdgus000@gmail.com
