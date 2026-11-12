[[Home]] › [[bing-wallpaper|Bing-Wallpaper]] › **문제 해결**

# bing-wallpaper: 문제 해결

먼저 로그를 확인하세요.

```bash
journalctl --user -u bing-wallpaper -n 30
```

## `bing-wallpaper: 명령어를 찾을 수 없음`

`~/.local/bin` 이 아직 PATH에 없습니다. 설치하면서 이 폴더가 처음 만들어진 경우에 생깁니다.

- 로그아웃 후 다시 로그인하거나 재부팅하면 해결됩니다 (`~/.profile` 이 로그인할 때 PATH에 추가).
- 지금 터미널에서 바로 쓰려면 `source ~/.profile`
- 또는 전체 경로로 실행: `~/.local/bin/bing-wallpaper`

자동 실행은 systemd가 전체 경로로 실행하므로 이 문제와 상관없이 동작합니다.

## 오늘 날짜 이미지가 아니라 어제 이미지가 나와요

정상입니다. `ko-KR` 이미지는 **한국시간 17:00** 에 바뀝니다. 그 전에는 전날 이미지가 최신입니다. 자세한 내용은 [[동작 방식과 설정|Bing-Wallpaper-Internals]] 의 "이미지가 바뀌는 시각"을 보세요.

## 배경화면이 매일 안 바뀌어요

1. 고정 상태인지 확인합니다. 로그에 `pinned to ... — skip` 이 보이면 고정된 상태입니다. 고정은 재부팅하면 풀리고, 바로 풀려면 `--unpin` 을 실행합니다.
   ```bash
   cat ~/.config/bing-wallpaper/pinned
   bing-wallpaper --unpin
   ```
2. 타이머가 켜져 있는지 확인합니다.
   ```bash
   systemctl --user list-timers bing-wallpaper.timer
   systemctl --user enable --now bing-wallpaper.timer
   ```
3. 로그에 `failed to fetch metadata` 가 있으면 네트워크 문제입니다. `curl -I https://www.bing.com` 으로 확인하세요.

## Windows에서 보이는 이미지와 달라요

- Windows Bing Wallpaper 앱은 이전 이미지를 넘겨볼 수 있어서, 최신이 아닌 이미지가 선택돼 있을 수 있습니다. 앱에서 보이는 설명 문구로 찾아서 맞추세요.
  ```bash
  bing-wallpaper --search "설명의 일부"
  ```
- `BING_MKT` 를 `ko-KR` 이 아닌 값으로 바꿨다면 이미지 자체가 다릅니다.

## 원하는 이미지가 목록에 없어요

Bing API는 최근 약 16일치만 제공합니다. 그보다 오래된 이미지는 받을 수 없습니다. 예전에 받아둔 이미지가 `~/Pictures/BingWallpaper/` 에 있다면 GNOME 설정 → 배경에서 직접 고를 수 있습니다. 이때는 `bing-wallpaper --idx 0` 처럼 아무 이미지나 한 번 골라 고정 상태로 만들어 두어야 타이머가 덮어쓰지 않습니다. 그 뒤에 GNOME 설정에서 원하는 파일을 고르세요. 이 방법도 재부팅 전까지만 유지됩니다.

## `--pick` 창이 안 떠요

터미널 없이 실행할 때는 `zenity` 가 필요합니다.

```bash
sudo apt install zenity
```

## `gsettings` 관련 오류

- `“picture-uri-dark” 키가 없습니다`: GNOME 버전에 따라 키가 없을 수 있습니다. 현재 버전은 이 키가 없으면 건너뜁니다. 이 오류가 보이면 최신 스크립트로 업데이트하세요.
- SSH 등 그래픽 세션 밖에서 실행하면 설정이 실제 화면에 반영되지 않을 수 있습니다. 데스크톱의 터미널에서 실행하세요.

---
이전: [[동작 방식과 설정|Bing-Wallpaper-Internals]] · 목차: [[bing-wallpaper|Bing-Wallpaper]]
