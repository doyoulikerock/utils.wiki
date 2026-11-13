[[Home]] › [[bing-wallpaper|Bing-Wallpaper]] › **사용법**

# bing-wallpaper: 사용법

설치만 하면 따로 할 일은 없습니다. 매일 새 이미지로 자동으로 바뀝니다. 아래 명령은 이미지를 직접 고르거나 상태를 확인할 때 씁니다.

## 명령 요약

| 명령 | 동작 |
|---|---|
| `bing-wallpaper` | 가장 최근 이미지 적용. 고정 상태면 아무것도 하지 않음 (타이머가 실행하는 명령) |
| `bing-wallpaper --list` | 최근 약 16일치 이미지 목록 (번호, 날짜, 설명). `*` = 현재 배경화면 |
| `bing-wallpaper --pick` | 목록을 보여주고 번호를 입력받아 적용 + 고정 |
| `bing-wallpaper --pick N` | 목록의 N번 이미지를 바로 적용 + 고정 (`--idx N` 과 같음) |
| `bing-wallpaper --search 단어` | 설명/이름에 단어가 들어간 가장 최근 이미지 적용 + 고정 (대소문자 무시) |
| `bing-wallpaper --date YYYYMMDD` | 해당 날짜 이미지 적용 + 고정 |
| `bing-wallpaper --idx N` | `--list` 의 N번 이미지 적용 + 고정 (0 = 최신) |
| `bing-wallpaper --unpin` | 고정 해제 후 오늘 이미지로 복귀, 매일 자동 갱신 재개 |
| `bing-wallpaper --force` | 이미 받은 이미지도 다시 받아서 다시 적용. 고정 상태에서도 실행됨 |
| `bing-wallpaper --help` | 도움말 |

## 목록에서 골라 바꾸기 (`--pick`)

```
$ bing-wallpaper --pick
  0	20261110	Aerial view of Rose Island, The Bahamas (© Abstract Aerial Art/Getty Images)
  1	20261109	Historic district of Triana, Seville, Spain (© Andrzej Rostek/Getty Images)
  ...
* 6	20261104	People rowing among colourful bald cypress, Xuancheng, Anhui, China (© Jackal Pan/Getty Images)
  ...
  (* = 현재 배경화면)
번호 선택 [0-14], u=고정 해제, Enter=취소: 6
```

| 입력 | 결과 |
|---|---|
| 번호 | 그 이미지로 바꾸고 고정 |
| `u` | 고정 해제, 오늘 이미지로 복귀 |
| Enter | 아무것도 바꾸지 않고 종료 |

번호를 이미 알면 `bing-wallpaper --pick 6` 처럼 바로 지정할 수 있습니다. 번호는 0 = 가장 최신이라 **날마다 하나씩 밀립니다**. 지정하기 전에 `--list` 로 확인하세요.

터미널 없이 실행하면 (예: `Alt+F2` 에 `bing-wallpaper --pick` 입력) **zenity 선택 창**이 뜹니다. 현재 배경화면이 미리 선택되어 있습니다.

## 고정(pin)

`--pick`, `--search`, `--date`, `--idx` 로 이미지를 고르면 자동으로 **고정**됩니다. 고정하지 않으면 매시 실행되는 타이머가 오늘 이미지로 다시 바꿔버리기 때문입니다.

- 고정은 **재부팅 전까지만** 유지됩니다. 재부팅 후 첫 실행에서 고정이 자동으로 풀리고 가장 최근 이미지로 바뀝니다. 로그에 `rebooted since pinning ... — pin cleared` 가 남습니다.
- 고정 중에는 타이머가 실행돼도 건너뜁니다. 로그에 `pinned to ... — skip` 이 남습니다.
- 재부팅 전에 다시 매일 바뀌게 하려면 `bing-wallpaper --unpin` 을 실행하세요.

## 예: Windows에서 보고 있는 이미지와 같게 맞추기

Windows Bing Wallpaper 앱에서 보이는 설명 문구의 일부로 검색합니다.

```bash
bing-wallpaper --search "bald cypress"
```

또는 `bing-wallpaper --pick` 으로 목록을 보고 같은 설명의 번호를 고르면 됩니다. Windows 앱(한국)과 이 스크립트는 같은 이미지(ROW 마켓)를 씁니다.

## 상태 확인과 관리

```bash
systemctl --user list-timers bing-wallpaper.timer   # 다음 실행 시각
journalctl --user -u bing-wallpaper                 # 실행 로그
journalctl --user -u bing-wallpaper -b              # 이번 부팅 이후 로그
systemctl --user start bing-wallpaper.service       # 타이머 기다리지 않고 지금 실행
gsettings get org.gnome.desktop.background picture-uri   # 현재 배경화면 파일

# 자동 갱신 완전히 끄기 / 다시 켜기
systemctl --user disable --now bing-wallpaper.timer bing-wallpaper.service
systemctl --user enable --now bing-wallpaper.timer && systemctl --user enable bing-wallpaper.service
```

---
이전: [[설치|Bing-Wallpaper-Install]] · 다음: [[동작 방식과 설정|Bing-Wallpaper-Internals]]
