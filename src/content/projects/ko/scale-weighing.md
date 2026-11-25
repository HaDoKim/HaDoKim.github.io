---
title: "저울 계량 시스템"
description: "레시피에 맞춰 저울 두 대로 계량하고, 허용 범위 판정과 라벨 인쇄, 결과 기록까지 하는 계량 프로그램. 전체를 개발했고, 현장 적용을 준비하고 있습니다."
date: 2026-11-13
stack: ["C#", ".NET 8", "WPF", "MVVM", "MahApps.Metro", "SQLite", "RS-232C", "xUnit"]
featured: false
draft: false
---

레시피에 정해진 원료를 정해진 무게만큼 계량하는 시스템입니다. 작업자가 레시피와 작업량을
고르면, 원료마다 목표 무게와 허용 범위를 계산해 보여 줍니다. 원료 크기에 맞춰 소형·대형 저울
두 대 중 하나에 올리고, 무게가 범위 안에서 안정되면 완료합니다. 완료할 때마다 라벨을 인쇄하고
계량 결과를 일자별 엑셀 파일에 기록합니다.

프로그램 전체를 개발했습니다. 원료·레시피·작업자 관리 화면, 자동·시험 계량 화면, 저울 통신,
라벨 인쇄, 결과 저장과 설정까지 맡았고, 지금은 실물 저울·라벨 프린터 연동과 현장 시험을 앞두고
있습니다.

<figure>
<svg viewBox="0 0 680 300" role="img" aria-label="소형·대형 저울 두 대가 RS-232C로 계량 프로그램에 무게를 보낸다. 프로그램 안의 계량 규칙 계층이 목표 무게, 허용 범위, 완료 조건을 판정한다. 원료·레시피·작업자 원본은 SQLite 데이터베이스에 있고 엑셀은 내보내고 불러오는 파일로만 쓴다. 완료하면 라벨을 인쇄하고 계량 결과를 일자별 엑셀에 기록한다">
  <defs>
    <marker id="mw-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="currentColor" />
    </marker>
  </defs>
  <rect x="20" y="30" width="130" height="44" rx="6" fill="none" stroke="currentColor" opacity="0.65" />
  <text x="85" y="57" text-anchor="middle" font-size="13" fill="currentColor">소형 저울</text>
  <rect x="20" y="96" width="130" height="44" rx="6" fill="none" stroke="currentColor" opacity="0.65" />
  <text x="85" y="123" text-anchor="middle" font-size="13" fill="currentColor">대형 저울</text>
  <line x1="150" y1="52" x2="216" y2="80" stroke="currentColor" marker-end="url(#mw-a)" />
  <line x1="150" y1="118" x2="216" y2="96" stroke="currentColor" marker-end="url(#mw-a)" />
  <text x="183" y="26" text-anchor="middle" font-size="11" fill="currentColor" opacity="0.7">RS-232C</text>
  <rect x="220" y="20" width="240" height="150" rx="6" fill="none" stroke="currentColor" />
  <text x="340" y="44" text-anchor="middle" font-size="13" fill="currentColor">계량 프로그램</text>
  <rect x="240" y="60" width="200" height="94" rx="6" fill="none" style="stroke:var(--accent)" stroke-width="2" />
  <text x="340" y="84" text-anchor="middle" font-size="13" style="fill:var(--accent)">계량 규칙</text>
  <text x="340" y="104" text-anchor="middle" font-size="11" style="fill:var(--accent)">목표 무게 = 레시피 × 작업량</text>
  <text x="340" y="122" text-anchor="middle" font-size="11" style="fill:var(--accent)">무게 구간별 허용 범위</text>
  <text x="340" y="140" text-anchor="middle" font-size="11" style="fill:var(--accent)">완료 = 안정 + 범위 안</text>
  <rect x="520" y="20" width="140" height="56" rx="6" fill="none" stroke="currentColor" opacity="0.85" />
  <text x="590" y="44" text-anchor="middle" font-size="13" fill="currentColor">라벨 프린터</text>
  <text x="590" y="62" text-anchor="middle" font-size="11" fill="currentColor" opacity="0.7">완료할 때마다</text>
  <line x1="460" y1="60" x2="516" y2="48" stroke="currentColor" marker-end="url(#mw-a)" />
  <rect x="520" y="110" width="140" height="56" rx="6" fill="none" stroke="currentColor" opacity="0.85" />
  <text x="590" y="134" text-anchor="middle" font-size="13" fill="currentColor">계량 결과</text>
  <text x="590" y="152" text-anchor="middle" font-size="11" fill="currentColor" opacity="0.7">일자별 엑셀</text>
  <line x1="460" y1="130" x2="516" y2="138" stroke="currentColor" marker-end="url(#mw-a)" />
  <line x1="300" y1="170" x2="300" y2="226" stroke="currentColor" marker-end="url(#mw-a)" marker-start="url(#mw-a)" />
  <rect x="200" y="230" width="200" height="56" rx="6" fill="none" stroke="currentColor" opacity="0.85" />
  <text x="300" y="254" text-anchor="middle" font-size="13" fill="currentColor">원본 데이터 (SQLite)</text>
  <text x="300" y="272" text-anchor="middle" font-size="11" fill="currentColor" opacity="0.7">원료 · 레시피 · 작업자</text>
  <line x1="400" y1="258" x2="476" y2="258" stroke="currentColor" marker-end="url(#mw-a)" marker-start="url(#mw-a)" />
  <rect x="480" y="230" width="180" height="56" rx="6" fill="none" stroke="currentColor" opacity="0.65" />
  <text x="570" y="254" text-anchor="middle" font-size="13" fill="currentColor">엑셀 파일</text>
  <text x="570" y="272" text-anchor="middle" font-size="11" fill="currentColor" opacity="0.7">내보내기 · 불러오기</text>
</svg>
<figcaption>
강조된 계량 규칙은 저울·프린터·파일을 모르는 계층입니다. 규칙이 바뀌어도 이 부분만 고치고,
실물 저울 없이 가상 저울로 개발하고 시험할 수 있습니다.
</figcaption>
</figure>

## 설계에서 신경 쓴 것

**규칙과 장비를 떼어 놓기.** 목표 무게 환산, 허용 범위, 포장 단위 계산 같은 계량 규칙은 저울·
프린터·엑셀·데이터베이스를 전혀 모르는 계층에 두고, 장비와 파일은 모두 인터페이스 뒤에서
구현했습니다. 덕분에 실물 저울 없이 가상 저울과 조작 창으로 화면과 시퀀스를 끝까지 만들고
단위 테스트로 규칙을 검증했습니다. 아직 현장에서 확정되지 않은 규칙은 계산 클래스 하나에 모아,
바뀌면 그 파일만 고치도록 했습니다.

**허용 범위와 완료 조건.** 목표 무게 구간마다 허용 오차 비율을 다르게 두고(100 g 이하 1% …
10 kg 초과 5%), 아주 적은 양은 저울 눈금 한 칸보다 좁아지지 않게 했습니다. 완료 버튼은 저울이
안정 상태이고 무게가 범위 안일 때만 눌리며, 설정에 따라 영점을 먼저 잡아야 합니다. 첫 원료를
계량한 뒤에는 작업량을 바꿀 수 없게 막아, 한 배치 안에서 목표가 바뀌지 않게 했습니다.

**원본 데이터를 엑셀에서 데이터베이스로.** 처음에는 원료·레시피를 엑셀 파일 그대로 썼지만,
개발 중에 원본을 SQLite 데이터베이스로 옮겼습니다. 엑셀은 내보내고 불러오는 파일로만 쓰고, 불러올 때는 코드 기준으로 추가·갱신할 건수를 먼저
보여 준 뒤 반영합니다. 기존 엑셀은 처음 실행할 때 한 번만 옮기고, 저장은 한 트랜잭션으로 해
중간에 실패해도 이전 내용이 남습니다. 데이터베이스는 하루 한 번 자동 백업합니다.

**현장에서 멈추지 않기.** 결과 파일이 엑셀에서 열려 있어 저장하지 못하면 결과를 따로 보관했다가
30초마다 다시 저장합니다. 저울 통신이 끊기면 5초마다 다시 연결하고, 라벨 프린터가 20초 안에
응답하지 않으면 기다리지 않고 알립니다. 설정 파일이 손상되면 직전 정상본으로 시작하고, 비정상
종료는 다음 실행 때 감지해 보고서를 남깁니다.

**한글 라벨.** 처음에는 라벨 프린터 전용 명령(ZPL)으로 인쇄했는데, 프린터 내장 글꼴에 한글이
없었습니다. Windows 글꼴로 라벨을 그려 드라이버로 인쇄하는 방식으로 바꾸고, 라벨 양식은 텍스트
파일로 빼서 현장에서 파일만 고쳐 글씨 크기와 위치를 바꿀 수 있게 했습니다.

## 사용 기술

C# 12 / .NET 8, WPF (MVVM, CommunityToolkit.Mvvm, 의존성 주입), MahApps.Metro, SQLite,
ClosedXML, RS-232C 저울 통신, xUnit
