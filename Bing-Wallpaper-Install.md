[[Home]] › [[bing-wallpaper|Bing-Wallpaper]] › **설치**

# bing-wallpaper: 설치

## 요구 사항

| 항목 | 내용 |
|---|---|
| OS | Ubuntu 24.04 (GNOME) 에서 테스트. GNOME을 쓰는 다른 배포판도 동작할 것으로 예상 |
| 명령어 | `curl`, `jq`, `gsettings` (필수), `zenity` (`--pick` 선택 창, 선택), `notify-send` (알림, 선택) |
| 타임존 | 스크립트 안에서 `Asia/Seoul` 로 고정. 시스템 타임존과 상관없음 |

```bash
sudo apt install curl jq
```

## 설치

```bash
git clone git@github.com:doyoulikerock/utils.git
cd utils/wallpaper-ubuntu
./install.sh
```

`install.sh` 가 하는 일:

1. 스크립트를 `~/.local/bin/bing-wallpaper` 에 복사
2. systemd user 유닛 2개를 `~/.config/systemd/user/` 에 복사
3. 타이머 활성화, 로그인 시 실행 활성화
4. 바로 1회 실행해서 가장 최근 이미지 적용

설치 후 터미널에서 `bing-wallpaper` 만 입력해서 실행하려면 **한 번 로그아웃 후 다시 로그인**하세요. `~/.local/bin` 이 이번에 처음 만들어진 경우 다시 로그인해야 PATH에 들어갑니다. 바로 쓰려면 `source ~/.profile` 을 실행하거나 `~/.local/bin/bing-wallpaper` 처럼 전체 경로로 실행하면 됩니다. 실행 위치(현재 폴더)는 상관없습니다.

## 설치되는 파일

| 경로 | 역할 |
|---|---|
| `~/.local/bin/bing-wallpaper` | 이미지 다운로드 + 배경화면 설정 스크립트 |
| `~/.config/systemd/user/bing-wallpaper.service` | 1회 실행 유닛. GNOME 로그인 시 자동 실행 |
| `~/.config/systemd/user/bing-wallpaper.timer` | 매일 17:05 KST + 매시 정각 실행. 꺼져 있던 동안 놓친 실행은 부팅 후 보충 |
| `~/Pictures/BingWallpaper/` | 받은 이미지 (`YYYYMMDD_이름.jpg`). 30일 지나면 자동 삭제 |
| `~/.config/bing-wallpaper/pinned` | 고정 상태 파일 (이미지 파일명 + 부팅 ID). 같은 부팅 동안 자동 갱신 중지 |

## 업데이트

```bash
cd utils && git pull
cd wallpaper-ubuntu && ./install.sh
```

## 제거

```bash
cd utils/wallpaper-ubuntu
./install.sh --uninstall
```

타이머와 서비스를 끄고 스크립트, 유닛, 고정 상태를 지웁니다. 받은 이미지(`~/Pictures/BingWallpaper/`)는 남겨두므로 필요 없으면 직접 지우세요.

---
다음: [[사용법|Bing-Wallpaper-Usage]]
