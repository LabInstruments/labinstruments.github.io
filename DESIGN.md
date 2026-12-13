---
version: alpha
name: LAB INSTRUMENTS
description: 랩인스트루먼츠 홈페이지 시각 아이덴티티. 정밀 계측 장비 회사의 차분한 네이비·틸 톤.
colors:
  primary: "#0A2540"
  primary-deep: "#0D2E4F"
  accent: "#00A896"
  accent-dark: "#028090"
  gradient-start: "#1F6FB2"
  ink: "#12202E"
  muted: "#5B6B7A"
  background: "#F7F9FA"
  surface: "#FFFFFF"
  line: "#E4E9EC"
  on-primary: "#FFFFFF"
typography:
  display:
    fontFamily: "Pretendard, Noto Sans KR, Segoe UI, sans-serif"
    fontSize: 40px
    fontWeight: 800
    lineHeight: 1.28
    letterSpacing: -0.5px
  headline:
    fontFamily: "Pretendard, Noto Sans KR, Segoe UI, sans-serif"
    fontSize: 30px
    fontWeight: 800
    lineHeight: 1.3
    letterSpacing: -0.3px
  title:
    fontFamily: "Pretendard, Noto Sans KR, Segoe UI, sans-serif"
    fontSize: 17px
    fontWeight: 700
    lineHeight: 1.4
  body:
    fontFamily: "Pretendard, Noto Sans KR, Segoe UI, sans-serif"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.6
  lead:
    fontFamily: "Pretendard, Noto Sans KR, Segoe UI, sans-serif"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 1.6
  kicker:
    fontFamily: "Pretendard, Noto Sans KR, Segoe UI, sans-serif"
    fontSize: 13px
    fontWeight: 800
    lineHeight: 1.2
    letterSpacing: 1.5px
  label:
    fontFamily: "Pretendard, Noto Sans KR, Segoe UI, sans-serif"
    fontSize: 13px
    fontWeight: 700
    lineHeight: 1.2
rounded:
  sm: 8px
  md: 10px
  lg: 16px
  xl: 22px
  full: 999px
spacing:
  xs: 8px
  sm: 14px
  md: 24px
  lg: 48px
  section: 84px
  container: 1120px
components:
  button-primary:
    backgroundColor: "{colors.gradient-start}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    padding: 14px
  button-ghost:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary}"
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    padding: 14px
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
    padding: 28px
  card-dark:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.lg}"
    padding: 28px
  chip:
    backgroundColor: "{colors.background}"
    textColor: "{colors.primary}"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
    padding: 8px
---

## Overview

랩인스트루먼츠는 생체신호·전자기 계측 장비를 맞춤 설계·제작하는 정밀 계측 엔지니어링 회사다. 시각 인상은 "연구실 장비처럼 정확하고 차분한" 쪽이다. 화려한 장식 대신 여백, 얇은 경계선, 일관된 두 가지 색(네이비·틸)으로 신뢰를 준다. 독자는 대학 연구실, 기업 R&D, 임상 연구진이며 한국어가 기본이고 영어 병기를 지원한다.

## Colors

- **primary(네이비 `#0A2540`)**: 제목, 로고, 푸터, 어두운 카드 배경. 페이지의 무게중심이다.
- **accent(틸 `#00A896`)**: 강조점, 아이콘 배지, 호버 경계. 텍스트로 쓸 때는 대비가 부족하므로 **accent-dark(`#028090`)**를 쓴다.
- **gradient**: `gradient-start`(`#1F6FB2`)에서 `accent`(`#00A896`)로 가는 90° 선형 그라디언트. 주 버튼, 아이콘 배지, CTA 패널, 목록 점에만 쓴다.
- **background / surface / line**: 페이지 바탕은 `background`, 카드는 `surface`, 구분은 1px `line`. 섹션은 `background`와 `surface`를 번갈아 쓴다.
- 본문은 `ink`, 보조 설명은 `muted`.

## Typography

한글은 Pretendard를 우선하고 Noto Sans KR로 대체한다. 굵기는 제목 800, 소제목 700, 본문 400의 세 단계만 쓴다. 제목은 자간을 살짝 줄이고(-0.3~-0.5px), 소제목 위의 kicker는 대문자에 자간을 넓혀(1.5px) 구분한다. 한 줄 길이는 리드 문단 기준 약 520px 이내로 제한한다.

## Layout

콘텐츠 최대폭은 1120px, 좌우 여백 24px. 섹션 상하 여백은 84px(히어로는 88/72px). 2·3단 그리드 간격은 24px, 2열 소개 영역은 48px. 860px 이하에서 단을 줄이고 메뉴를 햄버거로 바꾼다. 560px 이하에서는 모두 1열이다.

## Elevation & Depth

그림자는 약하고 푸른 기가 도는 한 종류(네이비 알파 0.28~0.35, 큰 블러, 음수 확산)를 쓴다. 카드는 평소엔 1px 경계선만 있고, 호버 때 4px 떠오르며 경계가 틸로 바뀐다. 헤더는 반투명 배경에 블러를 준 sticky 바다.

## Shapes

카드·패널은 `rounded.lg`(16px), 히어로 로고 상자는 `rounded.xl`, 버튼은 `rounded.md`, 칩·언어 버튼·태그는 `rounded.full`. 모서리 반경을 이 네 단계 밖으로 새로 만들지 않는다.

## Components

- **button-primary**: 그라디언트 배경, 흰 글자, 틸 그림자. 호버 시 2px 상승.
- **button-ghost**: 흰 배경, 네이비 글자, 1px 경계. 호버 시 경계·글자가 틸로.
- **card**: 흰 배경 카드. 서비스·대상 소개에 쓴다. 대상 소개 카드는 `background` 바탕을 쓴다.
- **card-dark**: 개발 사례 카드. 네이비 바탕에 우상단 틸 방사형 광택을 얹는다.
- **chip**: 기술 스택 표시용 알약형 태그.

## Do's and Don'ts

- Do: 강조는 네이비와 틸 두 색으로만 한다. 새 색이 필요하면 먼저 이 파일에 토큰을 추가한다.
- Do: 한국어와 영어 문구를 항상 쌍으로 만든다(`data-ko` / `data-en`).
- Do: 틸을 글자색으로 쓸 때는 `accent-dark`를 쓴다.
- Don't: 보라·주황 등 팔레트 밖 색, 이모지 장식, 강한 그림자를 쓰지 않는다.
- Don't: 그라디언트를 큰 배경 면 전체에 쓰지 않는다(CTA 패널 제외).
- Don't: 미확인 수치나 실적을 문구에 넣지 않는다. 계측 장비 회사의 신뢰가 문구의 정확성에 달려 있다.
