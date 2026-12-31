---
title: "어린이 버스 하차 알림 앱"
description: "아이가 버스에서 내릴 정거장을 놓치지 않게, 남은 정거장을 보여 주고 내리기 전에 소리·진동·음성으로 알려 주는 안드로이드 앱. 가족 휴대폰에서 탑승 시험 중입니다."
date: 2026-12-31
stack: ["C#", ".NET MAUI", "Android", "GPS", "공공 버스 API", "xUnit"]
featured: false
draft: false
---

아이가 버스 타는 것을 어려워해서 만든 앱입니다. 버스가 언제 오는지, 몇 정거장 남았는지,
언제 벨을 눌러야 하는지를 아이가 혼자 판단하기는 어렵습니다. 자주 다니는 경로를 등록해 두면
버스 도착 시간을 보여 주고, 타고 가는 동안 남은 정거장 수를 크게 보여 주다가 내리기 전에
알려 줍니다. 보호자에게는 탔을 때, 내릴 곳에 왔을 때, 내렸을 때 문자가 갑니다.

혼자 설계하고 개발했습니다. 가족용이라 스토어에 올리지 않고 설치 파일로만 배포하며, 지금은
보호자가 함께 타면서 실제 탑승 시험을 하고 있습니다.

<figure>
<svg viewBox="0 0 680 300" role="img" aria-label="정류장에서 출발하기를 누르면 버스 도착 시간과 남은 정거장을 보여 준다. 탔어요를 누르거나 노선을 따라 움직이면 탑승으로 본다. 버스 안에서는 곧 내려요, 다음에 내려요 벨을 누르세요, 여기서 내려요 순서로 알린다. 탑승, 도착, 하차와 위치 끊김 같은 이상 상황은 보호자에게 문자로 보낸다">
  <defs>
    <marker id="kb-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="currentColor" />
    </marker>
  </defs>
  <rect x="20" y="30" width="140" height="64" rx="6" fill="none" stroke="currentColor" opacity="0.85" />
  <text x="90" y="56" text-anchor="middle" font-size="13" fill="currentColor">기다리기</text>
  <text x="90" y="76" text-anchor="middle" font-size="11" fill="currentColor" opacity="0.7">몇 분 뒤 · 몇 정거장 전</text>
  <line x1="160" y1="62" x2="196" y2="62" stroke="currentColor" marker-end="url(#kb-a)" />
  <rect x="200" y="30" width="140" height="64" rx="6" fill="none" stroke="currentColor" opacity="0.85" />
  <text x="270" y="56" text-anchor="middle" font-size="13" fill="currentColor">탑승</text>
  <text x="270" y="76" text-anchor="middle" font-size="11" fill="currentColor" opacity="0.7">탔어요! 또는 움직임</text>
  <line x1="340" y1="62" x2="376" y2="62" stroke="currentColor" marker-end="url(#kb-a)" />
  <rect x="380" y="20" width="280" height="150" rx="6" fill="none" style="stroke:var(--accent)" stroke-width="2" />
  <text x="520" y="44" text-anchor="middle" font-size="13" style="fill:var(--accent)">버스 안 — 남은 정거장으로 판단</text>
  <text x="394" y="74" font-size="12" fill="currentColor">두 정거장 전</text>
  <text x="488" y="74" font-size="12" fill="currentColor">곧 내려요</text>
  <text x="394" y="102" font-size="12" style="fill:var(--accent)">바로 앞 정거장</text>
  <text x="488" y="102" font-size="12" style="fill:var(--accent)">다음에 내려요. 벨을 누르세요</text>
  <text x="394" y="130" font-size="12" fill="currentColor">도착</text>
  <text x="488" y="130" font-size="12" fill="currentColor">여기서 내려요</text>
  <text x="394" y="156" font-size="11" fill="currentColor" opacity="0.7">지나치면 전화 버튼</text>
  <line x1="270" y1="94" x2="270" y2="226" stroke="currentColor" stroke-dasharray="4 3" marker-end="url(#kb-a)" />
  <line x1="520" y1="170" x2="520" y2="226" stroke="currentColor" stroke-dasharray="4 3" marker-end="url(#kb-a)" />
  <rect x="200" y="230" width="460" height="56" rx="6" fill="none" stroke="currentColor" opacity="0.65" />
  <text x="430" y="254" text-anchor="middle" font-size="13" fill="currentColor">보호자 문자</text>
  <text x="430" y="272" text-anchor="middle" font-size="11" fill="currentColor" opacity="0.7">탔어요 · 도착 · 지나침 · 내렸어요 · 위치 끊김 · 다른 버스 (위치는 넣지 않음)</text>
</svg>
<figcaption>
강조된 버스 안 단계가 핵심입니다. 화면을 꺼서 주머니에 넣어도 휴대폰이 GPS로 남은 정거장을
세고, 벨을 누를 시간이 남도록 바로 앞 정거장에서 가장 강하게 알립니다.
</figcaption>
</figure>

## 설계에서 신경 쓴 것

**조용히 실패하지 않기.** 설계서 맨 앞에 "절대 일어나면 안 되는 일"로 적은 것이 "하차 감지가
멈췄는데 아이는 정상 작동 중이라고 믿는 것"입니다. 그래서 위치를 1분 넘게 받지 못하거나 노선에서
300m 넘게 벗어나면 아이 화면에 바로 띄우고 보호자에게도 문자를 보냅니다. 화면을 끄면 안내가 멈출
수 있는 상태라면 화면에 띠를 띄워 알립니다. 권한이 없거나 GPS가 꺼져 있으면 출발 자체를 막고 켜는 방법을
그림으로 안내합니다. 장비 제어에서 지켜 온 원칙을 그대로 가져왔습니다.

**GPS만으로 정거장 세기.** 버스 위치 정보는 하루 호출 한도가 작고 아이가 탄 차량을 정확히 골라야
해서 쓰지 않았습니다. 대신 노선의 정류소 순서와 좌표를 휴대폰에 저장해 두고, GPS 위치를 그 순서에
맞춥니다. 순서는 앞으로만 진행해서 GPS가 튀어도 되돌아가지 않고, 정류소 하나를 놓쳐도 그다음
정류소가 확인되면 따라잡습니다. 오차가 큰 위치는 버리고, 인터넷이 끊겨도 하차 안내는 계속됩니다.

**유턴 노선의 함정.** 도착 정거장까지의 직선거리만 보면, 길 건너편 정류소를 먼저 스쳐 가는
노선에서 너무 일찍 내리게 됩니다. 예상한 길 위를 정상적으로 가고 있을 때는 거리 규칙을 쓰지 않고,
위치만으로 가는 길과 돌아오는 길을 구분할 수 없는 구간은 지나온 거리로 정류소를 놓쳤는지 판단합니다.

**모든 정류소에 가상으로 내려 보기.** 시내버스 전체 노선의 모든 정류소를 도착지로 두고 가상 주행을
돌리는 시험을 만들었습니다. 여기서 실제 규칙 두 가지를 찾아 추가했습니다. 바로 앞 정류소가 도착
정류소와 아주 가까우면 한 정류소 더 앞에서 알려 벨 누를 시간을 주고, 유턴 노선에서는 지나온 거리로
놓친 정류소를 판단합니다. GPS 튐·끊김, 정류소 건너뜀, 지나침 경로도 모두 자동 시험으로 재생합니다.

**기기 시험을 먼저.** 앱 화면보다 먼저, 화면을 끈 채 30분 넘게 위치 확인과 알람이 유지되는지
확인하는 시험 앱부터 만들었습니다. 아이가 실제로 쓰는 휴대폰에서 이게 안 되면 개발을 멈추고 방법을
다시 정하기로 했습니다.
알람 음량을 써서 무음 모드에서도 울리고, 앱이 강제로 꺼졌다가 다시 열리면 하던 안내를 이어 갑니다.

**아이의 위치는 휴대폰 밖으로 나가지 않는다.** 위치는 남은 정거장을 판단하는 데만 쓰고 기록하거나
보내지 않습니다. 버스 정보 서버에는 정류소와 노선 번호만 보내고, 보호자 문자에도 위치는 넣지
않습니다. 회원가입·광고·사용 분석은 넣지 않았습니다.

**완료 기준.** 보호자가 함께 타고 서로 다른 경로로 화면을 끈 채 10회 연속 성공해야 통과입니다. 한
번이라도 조용히 실패하면 그 상황을 실패하는 시험으로 먼저 만들어 고치고, 1회부터 다시 셉니다.
통과하기 전에는 아이 혼자 이 앱에만 의지하지 않습니다.

## 사용 기술

C# / .NET MAUI (안드로이드 10 이상), 포그라운드 위치 서비스, 공공데이터포털 버스 도착·노선 API,
Google 지도, 음성 안내(TTS), xUnit
