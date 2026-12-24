# Linux 권한(Permission) & SUID (실습 노트)

> 보안 기본기 — 리눅스 권한 구조와, 권한 상승(privilege escalation)의 핵심인 SUID.
> 환경: WSL Ubuntu

## 1. 권한 구조 — "누가 × 무엇을"

- 무엇을: `r`(read) `w`(write) `x`(execute)
- 누가: `u`(user/소유자) `g`(group) `o`(other)

## 2. 권한 읽기 (ls -l)

```bash
echo "hello" > test.txt
ls -l test.txt
```

![ls -l](./images/01_ls.png)

```
-rw-r--r-- 1 user user 6 ... test.txt
│ └┬┘└┬┘└┬┘
│  │  │  └ other: r--
│  │  └─── group: r--
│  └────── user:  rw-
└───────── 파일 종류 (- 일반, d 디렉토리)
```

## 3. chmod (권한을 숫자로)

```
r=4, w=2, x=1  (가진 권한 합산)
rw-r--r-- = 644
```

| 숫자 | 권한 | 쓰임 |
|---|---|---|
| 644 | rw-r--r-- | 일반 파일 |
| 755 | rwxr-xr-x | 실행파일/디렉토리 |
| 600 | rw------- | 비밀 파일 |
| 777 | rwxrwxrwx | 전부 허용(위험) |

```bash
chmod 700 test.txt   # -rwx------
chmod 644 test.txt   # -rw-r--r--
```

![chmod](./images/02_chmod.png)

## 4. SUID — 권한 상승의 핵심

**SUID (Set User ID):** 실행 시 "실행자"가 아니라 **"파일 소유자"의 권한**으로 동작.

- 예: `passwd` → 일반 사용자가 비번 변경 시 root 전용 `/etc/shadow` 수정 필요 → SUID root로 설정됨
- 표시: `-rwsr-xr-x` (소유자 x 자리의 `s`)
- 숫자: 앞에 4 (`chmod 4755`)

### 보안 위험 (BOF와 연결)

SUID root 프로그램에 취약점(버퍼 오버플로우 등)이 있으면 → 공격으로 **root 권한 코드 실행 = 권한 상승**.
어제의 `vuln`에 SUID root가 걸렸다면 ret2win 셸이 곧 root 셸.

### SUID 파일 찾기 (privesc 정찰)

```bash
find / -perm -4000 -type f 2>/dev/null
```

![find suid](./images/03_suid.png)

```
/usr/bin/passwd, /usr/bin/su, /usr/bin/sudo, /usr/bin/mount, ...
```

- 전부 정상 SUID. 실전에선 이 "기준선"과 비교해 비정상 SUID(관리자 실수/백도어) 탐지.
- 악용 가능 여부는 **GTFOBins**(gtfobins.github.io)로 대조.

## 정리

| 개념 | 핵심 |
|---|---|
| rwx / ugo | 읽기·쓰기·실행 × 소유자·그룹·그외 |
| chmod | r=4 w=2 x=1 |
| SUID | 소유자 권한으로 실행 → 취약 시 권한상승 벡터 |
