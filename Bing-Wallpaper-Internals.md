[[Home]] › [[bing-wallpaper|Bing-Wallpaper]] › **동작 방식과 설정**

# bing-wallpaper: 동작 방식과 설정

## 실행 흐름

1. **고정 확인**: 옵션 없이 실행됐는데 `~/.config/bing-wallpaper/pinned` 가 있으면, 고정할 때 저장한 부팅 ID(`/proc/sys/kernel/random/boot_id`)와 지금 부팅 ID를 비교합니다.
   - 같으면 (같은 부팅 중): 바로 종료합니다.
   - 다르면 (재부팅됨): 고정 파일을 지우고 계속 진행해서 가장 최근 이미지를 적용합니다.
2. **메타데이터 받기**: Bing API에서 이미지 정보를 받습니다. 네트워크가 아직 준비 안 됐으면 10초 간격으로 최대 12번(2분) 다시 시도합니다. 끝까지 실패하면 `~/Pictures/BingWallpaper/` 에 받아둔 이미지 중 **날짜가 가장 최근인 것**으로 설정합니다. 다음 매시 실행에서 인터넷이 되면 최신 이미지로 다시 확인합니다.
   ```
   https://www.bing.com/HPImageArchive.aspx?format=js&idx=0&n=8&mkt=ko-KR
   https://www.bing.com/HPImageArchive.aspx?format=js&idx=7&n=8&mkt=ko-KR   # 목록/선택 시 추가
   ```
3. **이미지 선택**: 오늘(0번), 또는 `--pick`/`--search`/`--date`/`--idx` 로 고른 이미지.
4. **다운로드**: `https://www.bing.com{urlbase}_UHD.jpg` 를 임시파일로 받고, 크기와 JPEG 헤더를 확인한 뒤에 `~/Pictures/BingWallpaper/YYYYMMDD_이름.jpg` 로 옮깁니다. 실패하면 `_1920x1080.jpg` 로 다시 받습니다. 이미 받은 파일이면 건너뜁니다.
5. **적용**: `gsettings` 로 다음 키를 설정합니다. 이미 같은 파일이 적용돼 있으면 건너뜁니다.
   - `org.gnome.desktop.background picture-uri`, `picture-uri-dark` (키가 있는 경우만), `picture-options = zoom`
   - `org.gnome.desktop.screensaver picture-uri` (잠금화면)
6. **알림**: 새로 적용했을 때 이미지 설명을 데스크톱 알림으로 보여줍니다.
7. **정리**: 파일명의 날짜 기준으로 최신 `BING_KEEP`(7)장만 남기고 지웁니다. 현재 배경화면 파일은 오래됐어도 지우지 않습니다.

같은 이미지면 다운로드와 적용을 모두 건너뛰므로 매시 실행해도 부담이 없습니다.

## 언제 실행되나

| 시점 | 설정 |
|---|---|
| 매일 17:05 KST | `OnCalendar=*-*-* 17:05:00 Asia/Seoul` (ko-KR 이미지 교체 직후) |
| 매시 정각 | `OnCalendar=hourly` (교체 지연이나 네트워크 문제 대비) |
| 부팅 1분 후 | `OnStartupSec=1min` |
| 꺼져 있던 동안 놓친 실행 | `Persistent=true` |
| GNOME 로그인 시 | 서비스의 `WantedBy=graphical-session.target` |

user 서비스라서 **로그인한 동안에만** 실행됩니다. 배경화면은 로그인한 그래픽 세션이 있어야 의미가 있으므로 이걸로 충분합니다.

## 이미지가 바뀌는 시각

Bing API의 `fullstartdate` 는 UTC 기준이고, 마켓마다 이미지가 바뀌는 시각이 다릅니다.

| 마켓 | 교체 시각 (KST) | 비고 |
|---|---|---|
| `ko-KR` (기본) | **17:00** (UTC 08:00) | 실제로는 전 세계 공용(ROW) 이미지. Windows(한국) 앱과 같은 이미지 |
| `en-US` | 17:00 (UTC 08:00) | |
| `en-GB` | 09:00 (UTC 00:00) | |
| `ja-JP` | 00:00 (일본 자정 = 한국 자정) | 한국 자정에 바뀌지만 Windows(한국)와는 다른 이미지 |

그래서 `ko-KR` 에서는 **한국시간 오전~오후 5시 전에는 전날 날짜 이미지가 최신**입니다. 정상 동작입니다. Windows 앱도 같은 시각에 바뀝니다.

API는 최근 약 16일치 이미지만 제공합니다. 그보다 오래된 이미지는 목록에 나오지 않습니다. 이미 받아둔 이미지는 `~/Pictures/BingWallpaper/` 에 최신 7장까지 남아 있습니다.

## 환경 변수

| 변수 | 기본값 | 설명 |
|---|---|---|
| `BING_MKT` | `ko-KR` | Bing 마켓 (`en-US`, `ja-JP`, `en-GB` 등) |
| `BING_DIR` | `~/Pictures/BingWallpaper` | 이미지 저장 위치 |
| `BING_RETRIES` | `12` | 네트워크 재시도 횟수 (10초 간격) |
| `BING_KEEP` | `7` | 보관할 이미지 수 (날짜 기준 최신 N장, Windows Bing Wallpaper 앱과 같음) |

한 번만 바꿔서 실행:

```bash
BING_MKT=ja-JP bing-wallpaper --list
```

자동 실행(타이머)에 계속 적용:

```bash
systemctl --user edit bing-wallpaper.service
```

열린 편집기에 다음을 넣고 저장합니다.

```ini
[Service]
Environment=BING_MKT=ja-JP
Environment=BING_KEEP=14
```

마켓을 바꿨다면 1일 1회 실행 시각도 그 마켓의 교체 시각에 맞추는 게 좋습니다 (`systemctl --user edit bing-wallpaper.timer`). 매시 실행이 있으므로 그대로 둬도 최대 1시간 안에는 반영됩니다.

---
이전: [[사용법|Bing-Wallpaper-Usage]] · 다음: [[문제 해결|Bing-Wallpaper-Troubleshooting]]
