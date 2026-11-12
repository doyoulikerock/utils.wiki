[[Home]] › **bing-wallpaper**

# bing-wallpaper

Windows 11의 **Bing Wallpaper** 앱처럼, 매일 Bing 오늘의 이미지를 받아 Ubuntu GNOME의 배경화면과 잠금화면으로 자동 설정합니다.

- 한국 마켓(`ko-KR`) 이미지 = Windows(한국) Bing Wallpaper 앱과 같은 이미지
- **UHD(3840×2160)** 해상도로 받고, UHD가 없으면 1920×1080으로 받음
- systemd **user** timer로 동작하므로 root 권한이 필요 없고, 재부팅/로그인 후에도 자동으로 적용
- 최근 약 16일치 이미지 중 하나를 골라 **고정(pin)** 할 수 있음 (Windows 앱에서 이전 이미지를 고르는 것과 같은 기능). 고정은 재부팅 전까지 유지
- 부팅 후에는 항상 가장 최근 이미지로 시작. 인터넷이 안 되면 받아둔 이미지 중 가장 최근 것 사용

소스: [`wallpaper-ubuntu/`](https://github.com/doyoulikerock/utils/tree/main/wallpaper-ubuntu)

## 빠른 시작

```bash
git clone git@github.com:doyoulikerock/utils.git
cd utils/wallpaper-ubuntu && ./install.sh
bing-wallpaper --pick      # 최근 이미지 중 골라서 바꾸기
```

## 문서

| 문서 | 내용 |
|---|---|
| [[설치|Bing-Wallpaper-Install]] | 요구 사항, 설치, 설치되는 파일, 업데이트, 제거 |
| [[사용법|Bing-Wallpaper-Usage]] | 명령 요약, 목록에서 고르기(`--pick`), 고정(pin), Windows 이미지와 맞추기, 상태 확인 |
| [[동작 방식과 설정|Bing-Wallpaper-Internals]] | 실행 흐름, 실행 시점, 이미지 교체 시각, 환경 변수 |
| [[문제 해결|Bing-Wallpaper-Troubleshooting]] | 명령어를 못 찾음, 어제 이미지가 나옴, 안 바뀜, Windows와 다름 등 |
