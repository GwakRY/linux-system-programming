# Linux System Programming

C로 **미니 셸**과 **디렉터리 탐색기**를 만들었습니다. 셸에서는 부모와 자식 프로세스의 역할을 나눴고, 탐색기에서는 파일 정보를 읽어 디렉터리별 목록을 구성했습니다.

2024.09–2024.12 · 리눅스 프로그래밍 전공 개인 프로젝트 · C, Linux, POSIX

## 미니 셸에서 `cd`를 부모가 처리하는 이유

자식 프로세스에서 경로를 바꾸면 그 자식이 끝난 뒤 부모 셸의 작업 디렉터리는 그대로입니다. 그래서 [명령을 실행하기 전](small-shell/smallsh.c#L129-L180)에 `cd`를 구분하고, [부모 셸에서 경로를 변경](small-shell/smallsh.c#L201-L234)했습니다. 다음 명령과 프롬프트 모두 변경한 경로를 사용합니다.

외부 명령은 `fork`로 자식 프로세스를 만든 뒤 `execvp`로 실행합니다. [부모 셸](small-shell/smallsh.c#L188-L198)은 포그라운드 명령이 끝날 때까지 기다립니다. 백그라운드 명령을 실행할 때는 PID를 출력한 뒤 바로 다음 입력을 받습니다. [`SIGCHLD` 핸들러](small-shell/main.c#L34-L48)는 `waitpid(-1, NULL, WNOHANG)`으로 종료한 자식 프로세스를 회수합니다.

## 디렉터리 탐색기

[목록 생성 코드](directory-explorer/dir_explorer.c#L116-L159)에서 `readdir`로 항목을 읽고 `stat`으로 디렉터리와 파일을 구분합니다. 두 목록을 각각 이름순으로 정렬합니다. 상세 모드에서는 [권한, 링크 수, 소유자, 그룹, 크기와 수정 시각](directory-explorer/dir_explorer.c#L21-L50)을 함께 표시합니다.

## 실행해 보기

Linux 또는 WSL에서 GCC와 GNU Make를 사용합니다. 저장소 최상위에서 두 프로그램을 빌드하고 셸을 실행합니다.

```bash
make -C small-shell
make -C directory-explorer
./small-shell/smallsh
```

셸에서 아래 명령을 한 줄씩 입력합니다. 두 번째 `pwd`는 `small-shell`로 끝나는 경로를 출력합니다. `sleep`은 백그라운드에서 실행됩니다.

```text
pwd
cd small-shell
pwd
cd ..
sleep 1 &
exit
```

셸을 종료한 뒤 `./directory-explorer/project1`을 실행합니다. 디렉터리 번호를 입력해 이동하고 `-2`로 상세 표시를 전환합니다. `[X]`는 이동할 수 없는 항목입니다. `-1` 또는 `Ctrl+D`로 종료합니다.

## 구현 한계와 검증

**명령 연결**

[파이프 처리 분기](small-shell/smallsh.c#L84-L108)에서 앞 명령을 실행한 뒤 파이프를 만듭니다. 앞 명령의 출력을 다음 명령의 입력으로 넘기는 파이프라인은 완성되지 않았습니다. 따옴표 해석과 리다이렉션, 완전한 작업 제어도 지원하지 않습니다.

**목록 크기**

정렬 전에 디렉터리와 그 외 항목을 각각 최대 1,024개만 담습니다. 2026년 12월 로컬 환경에서 일반 파일 1,025개를 넣은 폴더를 열자 1,024개만 표시됐습니다.

**수업 이후의 수정과 검증**

[2026년 10월 코드 보완](https://github.com/GwakRY/linux-system-programming/commit/858a94ba49128d3754d162b57a3459c66c05ce64)에서 명령 토큰을 두 번 읽던 문제와 `cd` 이후 입력 루프가 중첩되던 문제를 고쳤습니다. 시그널 집합 초기화, 경로 메모리 관리, 디렉터리 핸들 정리와 잘못된 입력 처리도 보완했습니다.

Linux에서 두 프로그램을 빌드하고 [실행 테스트 8개](tests/smoke.py)를 통과했습니다. 연속 명령과 경로 변경, 백그라운드 실행, 목록 표시, 잘못된 입력 이후의 복구를 확인했습니다.

```bash
python3 tests/smoke.py

# 빌드 결과 정리
make -C small-shell clean
make -C directory-explorer clean
```
