<p align="center">
  <img src="Sources/Assets.xcassets/AppIcon.appiconset/AppIcon.png" alt="Facet" width="112" height="112">
</p>

<h1 align="center">Facet</h1>

<p align="center">
  <a href="https://github.com/huami1314/Facet/releases/latest"><img src="https://img.shields.io/badge/version-0.1.10-blue" alt="Version"></a>
  <a href="#다운로드"><img src="https://img.shields.io/badge/iOS-16.0%E2%80%9327.3%20RC-black?logo=apple" alt="Platform"></a>
  <a href="https://github.com/huami1314/Facet"><img src="https://img.shields.io/badge/Swift-SwiftUI-orange?logo=swift" alt="SwiftUI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPLv3-blue" alt="License"></a>
</p>

<p align="center">
  <a href="README.md">English</a> · <a href="README_ZH-CN.md">简体中文</a> · <a href="README_KO.md">한국어</a>
</p>

지갑(Wallet) 카드 아트워크, 사용자 지정 앱 아이콘, 앱 배지, 상태 막대 재정의, 카메라 스위치, 시스템 트윅, 통화 녹음 안내음, 단축어 및 제어 센터 위젯을 지원하는 iOS 커스터마이징 유틸리티입니다. **iOS 16.0–27.3 RC**를 지원하며 [huamidev](https://github.com/huami1314)가 개발했습니다.

## 기능

| 분류 | 도구 및 옵션 |
| --- | --- |
| 지갑 카드 페이스 | 지갑 패스 탐색, 카드 상세 페이지, 드래그 및 핀치 줌 자르기(`1536×969`), 자동 백업, 백업 기록 및 원탭 복원 |
| 사용자 지정 앱 아이콘 | 홈 화면 앱 아이콘을 정사각형 드래그/확대 자르기로 교체, 원본 앱 자동 숨기기 및 같은 위치 교체, 개별 또는 전체 레이아웃 복원 |
| 앱 배지 | 원하는 앱의 홈 화면 빨간색 알림 배지(숫자 또는 텍스트) 변경, 또는 모든 배지 한 번에 지우기 |
| 상태 막대 | 통신사 이름(듀얼 SIM), 네트워크 유형(`5G` / `5GA` / `5G+` / `4G` / `LTE` / 위성, iOS 27+), 셀룰러 신호 막대, 시계 텍스트, 배터리 잔량, Wi-Fi 신호 막대, 시스템 아이콘 숨기기(VPN, 위치, 화면 회전 잠금, 알람, 무음 벨, 집중 모드, Bluetooth — iOS 27+), 원탭 복원 |
| 카메라 | 검증된 기본 카메라 숨겨진 스위치(실시간 히스토그램, 망원 줌 PIP, 뷰파인더 프로 표시기 / 셔터 속도 / 화이트 밸런스, 전면 및 후면 동시 비디오 녹화) |
| 시스템 트윅 | 시스템 시간에 초 표시(`HH:mm:ss`, 날짜 및 시간 — 상태 막대에는 영향 없음), 상태 막대 빌드 번호, 시계 아이콘 초침 고정, Metal 성능 HUD, 액세서리 개발자 모드 |
| 통화 녹음 안내음 | 통화 녹음 시작/종료 고지 안내음 무음 처리, 자동 백업 및 복원 |
| 단축어 및 제어 센터 | 앱 인텐트(배지 지우기 및 리스프링, 모든 앱 배지 지우기, 단일 앱 배지 지우기, SpringBoard 새로고침) 및 iOS 18+ 제어 센터 위젯 |
| SpringBoard 새로고침 | 내장 NeoSpring 리스프링 |
| 진단 및 다국어 | 내장 로그 뷰어; 영어, 중국어 간체, 중국어 번체, 한국어 |

## 호환성

- **iOS 16.0 – 27.3 RC** (`hotd0g` 호환 빌드 필요).
- **상태 막대**: **iOS 16–26**에서는 기존 `statusBarOverrides` 구조체를, **iOS 27+**에서는 `StatusBarOverrides.archive`를 자동으로 사용합니다.
- **제어 센터 위젯**: **iOS 18.0+**가 필요합니다.

## 스크린샷

<p align="center">
  <img src="docs/facet-tools.png" alt="도구" width="22%">
  <img src="docs/app-card-list.png" alt="지갑 카드" width="22%">
  <img src="docs/statusbar-page.png" alt="상태 막대" width="22%">
  <img src="docs/facet-about.png" alt="정보" width="22%">
</p>

## 다운로드

[Releases](https://github.com/huami1314/Facet/releases/latest)에서 IPA 파일을 다운로드하세요. App Group이나 페어링 파일이 필요하지 않습니다.

자체 서명 시 앱의 번들 ID가 프로비저닝 프로파일의 앱 ID와 일치하는지 확인하거나(또는 와일드카드 프로파일 사용), SideStore, AltStore, LiveContainer를 통해 설치하세요.

## 크레딧

- [lostfnm / Simon Münch — hotd0g](https://github.com/lostfnm/hotd0g)
- [YangJiiii / rooootdev — blobswap](https://github.com/YangJiiii/blobswap)
- [rooootdev — NeoSpring](https://github.com/rooootdev/neospring)
- [LinkPass888 — AirBeep](https://github.com/LinkPass888/AirBeep)
- [leminlimez — Nugget](https://github.com/leminlimez/Nugget)
