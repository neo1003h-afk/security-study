# Mitigations — Stack Canary & checksec (실습 노트)

> 시스템 해킹 공부 2일차 — 보호기법(mitigation)이 어떻게 공격을 막는지 직접 확인.
> 어제의 ret2win 공격을 보호막을 켜고 재시도 → 차단되는 과정 관찰.
> 환경: WSL Ubuntu / gcc / gdb(pwndbg)

## 1. Stack Canary

함수 진입 시 buffer와 return address 사이에 랜덤 값(canary)을 심고,
함수 종료 직전 값이 그대로인지 검사. 오버플로우로 덮이면 검사 실패 → `__stack_chk_fail` → 강제 종료.

```
┌─────────────────┐
│  buffer[16]     │
├─────────────────┤
│  CANARY (random)│ ← 여기부터 덮이면 걸림
├─────────────────┤
│  saved rbp      │
├─────────────────┤
│  return address │
└─────────────────┘
```

### 어제 성공한 공격을 canary 켜고 재시도

```bash
gcc -o vuln_canary vuln.c -no-pie -g   # -fno-stack-protector 제거 = canary on
./vuln_canary < payload                # 어제 ret2win 성공한 payload
```

![canary blocked](./images/01_canary_blocked.png)

```
*** stack smashing detected ***: terminated
Aborted
```

→ 동일 공격이 차단됨. return address 도달 전에 canary가 막음.

## 2. gdb로 canary 메커니즘 확인

`disassemble vuln` — gcc가 자동 삽입한 canary 코드:

![canary asm](./images/02_canary_asm.png)

```asm
; prologue (심기)
mov  rax, QWORD PTR fs:0x28      ; 랜덤 canary 원본 (TLS)
mov  QWORD PTR [rbp-0x8], rax    ; 스택에 심기

; epilogue (검사)
mov  rax, QWORD PTR [rbp-0x8]
sub  rax, QWORD PTR fs:0x28      ; 원본과 비교
je   <정상 종료>
call __stack_chk_fail            ; 불일치 시 자폭
```

- buffer = `rbp-0x20`, canary = `rbp-0x8` → 거리 24바이트 (canary가 return address로 가는 길목을 지킴)

심어진 canary 값 (`x/gx $rbp-0x8`):

![canary value](./images/03_canary_value.png)

```
0x8ee7623b7f3e0500
```
- 매 실행 랜덤 → 추측 불가
- 끝 바이트 `00`(null) → 문자열 함수 leak 방지 트릭

## 3. checksec — 보호기법 확인

| 보호기법 | 의미 |
|---|---|
| Canary | 스택 경보값 |
| NX | 데이터 영역(스택) 코드 실행 금지 |
| PIE / ASLR | 주소 랜덤 배치 |
| RELRO | GOT 영역 읽기전용화 |

canary 유무 비교:

![checksec canary](./images/04_checksec_canary.png)
![checksec no canary](./images/05_checksec_nocanary.png)

```
vuln_canary → Stack: Canary found
vuln        → Stack: No canary found
```

## 어제 공격과의 연결

- **NX**: 스택에 넣은 코드는 실행 불가 → 그래서 코드 주입 대신 기존 함수로 점프하는 **ret2win**. NX 우회 = **ROP**.
- **No PIE**: win 주소(`0x4011b6`) 고정이라 공격이 쉬웠음. PIE 켜지면 주소 랜덤 → **leak 필요**.

## 다음 단계

- Canary 우회: 먼저 canary 값을 **leak** → 페이로드에 그대로 끼워넣어 검사 통과
- NX 우회: ROP
