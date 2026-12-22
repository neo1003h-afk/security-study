# 스택 프레임 · 호출 규약 · 시스템콜

> 함수가 메모리에서 도는 방식 (리버싱·포너블의 뼈대)

## 스택 프레임 (쟁반 비유)

함수마다 자기 변수를 올려둘 "쟁반"을 스택에 올린다.

| 레지스터 | 역할 |
|----------|------|
| `rsp` | Stack Pointer — 스택 **꼭대기** |
| `rbp` | Base Pointer — 내 프레임 **바닥(기준)** |

- 내 프레임 = `rbp` ~ `rsp` 사이
- 스택은 **낮은 주소로 자란다** → `push`하면 `rsp`가 **작아짐**

### 프롤로그 / 에필로그

```asm
; 프롤로그 (함수 시작 — 쟁반 올리기)
push rbp
mov  rbp, rsp

; 에필로그 (함수 끝 — 쟁반 치우기)
leave          ; = mov rsp,rbp + pop rbp
ret            ; 돌아갈 주소로 복귀
```

- `leave` = `mov rsp, rbp` + `pop rbp` 한 번에
- 스택에 저장된 **return address(돌아갈 주소)** = 버퍼 오버플로우가 노리는 표적

## 호출 규약 (Calling Convention) — x86-64

함수 인자를 **레지스터**로 전달:

| 순서 | 1 | 2 | 3 | 4 | 5 | 6 | 반환값 |
|------|---|---|---|---|---|---|--------|
| 레지스터 | `rdi` | `rsi` | `rdx` | `rcx` | `r8` | `r9` | `rax` |

- `call` = 함수로 점프 + 돌아올 주소를 스택에 저장
- `ret` = 저장된 주소로 복귀
- 리버싱: `mov rdi, X; mov rsi, Y; call f` → `f(X, Y)`로 읽는다

> (참고) x86 32비트는 인자를 **스택에 push**해서 전달 (옛날 방식)

## 시스템콜 (syscall)

OS(커널)한테 특권 작업(출력·파일·종료 등)을 부탁:

```asm
mov rax, 60    ; 시스템콜 번호 (60 = exit)
mov rdi, 0     ; 인자 (종료 코드)
syscall        ; 실행
```

| 레지스터 | 역할 |
|----------|------|
| `rax` | **시스템콜 번호** (0=read, 1=write, 2=open, 60=exit) |
| `rdi, rsi, rdx, r10, r8, r9` | 인자 (4번째가 `rcx`→`r10`인 점만 함수와 다름) |

- 함수 호출: `call 주소` / 시스템콜: `rax`에 번호 넣고 `syscall`
- `int 0x80` = 32비트 시절 syscall (하는 일 동일)

## gdb로 확인하는 법

```
break <함수>      # 함수에 중단점
run
info args         # 인자 확인
info registers     # 레지스터
disassemble        # 프롤로그/에필로그 확인
finish             # 함수 끝까지 → 반환값(rax) 확인
backtrace          # 호출 스택(쟁반 더미) 확인
```
