---
title: "DEF CON 33 리뷰: 암호화된 메신저가 조용히 흘리는 정보"
slug: defcon33-silent-signals-review
category: research
date: 2026-12-04
description: WhatsApp과 Signal의 전달 확인, WhatsApp의 일회용 사전 키를 이용한 공격을 보며 종단간 암호화의 보호 범위를 다시 생각했다.
label: DEF CON 33
cover: ../assets/posts/defcon33-silent-signals-review/silent-pings.png
---

## 왜 이 발표를 골랐나 {#why}

메신저에서 '종단간 암호화'라는 문구를 보면 대화가 안전하다는 생각부터 든다. 나도 메시지 내용이 암호화되면 일단 큰 문제는 없을 거라고 생각했다. 그래서 DEF CON 33의 **Silent Signals: Exploiting Security and Privacy Side-Channels in End-to-End Encrypted Messengers** 발표가 눈에 들어왔다. 발표자 Gabriel Gegenhuber와 Maximilian Günther는 WhatsApp과 Signal의 암호를 직접 깨지 않고도, 메신저가 보내는 작은 응답을 통해 사용자의 정보를 알아낼 수 있다고 설명한다.

이 글은 [DEF CON 발표 영상](https://www.youtube.com/watch?v=BgneDTH81EY)과 연구진의 두 논문을 함께 보며 이해한 내용을 정리한 리뷰다. 공격을 내 환경에서 재현한 기록은 아니다.

## 첫 번째 이야기: 보이지 않는 메시지에도 답이 돌아온다 {#receipts}

보통 전달 확인은 상대 기기에 메시지가 도착했는지 알려주는 편의 기능이다. 발표에서는 존재하지 않는 메시지 ID에 반응하는 식으로 특수하게 만든 메시지가 **상대 화면에는 표시되지 않으면서 전달 확인은 유발**할 수 있다고 보여준다. 보내는 쪽에서는 조용한 '핑'을 반복하고, 응답이 언제 돌아오는지 관찰할 수 있는 셈이다.

![화면에 표시되지 않는 메시지로 전달 확인을 유발하는 발표 슬라이드](../assets/posts/defcon33-silent-signals-review/silent-pings.png "DEF CON 33 발표 영상 화면, 슬라이드 19")

여기서 내가 놓치고 있던 부분은 **전달 확인과 읽음 확인은 다르다**는 점이다. 연구진이 보는 것은 상대가 메시지를 읽었다는 파란 체크 표시가 아니다. 기기가 응답했다는 사실과 그 시간 차이다. 논문에서는 이런 응답을 여러 번 측정해 기기의 온라인 상태, 화면이나 앱의 활동 상태, 연결된 기기의 사용 패턴 등을 추정했다. 다만 응답 시간은 기기와 네트워크 환경의 영향도 받기 때문에, 측정 한 번으로 상대의 행동을 정확히 알아낸다는 뜻은 아니다. [Careless Whisper 논문](https://publications.sba-research.org/publications/RAID_2025_Careless_Whisper_Exploiting_Silent__Gabriel%20Gegenhuber.pdf)

휴대전화와 PC에서 같은 메신저를 쓰는 사람이라면 더 신경 쓰이는 내용이다. 발표에 따르면 여러 기기에 각각 메시지를 전달하는 구조에서는 어느 기기가 응답했는지도 단서가 된다. 집 PC가 켜지는 시간이나 휴대전화 사용 패턴이 쌓이면, 메시지 본문을 몰라도 생활 리듬을 짐작할 수 있다. 암호화의 수학적 강도와 별개로, 서비스의 동작 자체가 정보를 만들고 있었다.

## 두 번째 이야기: WhatsApp의 키를 소진시키면 {#prekeys}

발표 후반부는 WhatsApp의 **일회용 사전 키(one-time prekey)**로 넘어간다. 상대가 오프라인이어도 새 대화를 시작할 수 있도록, 기기는 미리 만든 키를 서버에 올려둔다. 새 대화를 시작하는 쪽이 그 키 하나를 사용하면, 서버에 남은 수량은 줄어든다.

![기기별 사전 키 소진과 재충전 상태를 비교한 발표 슬라이드](../assets/posts/defcon33-silent-signals-review/prekey-refill.png "DEF CON 33 발표 영상 화면, 슬라이드 41")

연구진은 이 키를 의도적으로 계속 소진시켜, 기기가 다시 채우는 동작을 관찰했다. 첨부된 그래프에서 빨간색은 키가 소진된 상태, 파란색은 키가 있는 상태다. 기종과 화면·네트워크 상태에 따라 패턴이 다르게 나타난다는 점이 흥미로웠다. 같은 기능을 구현해도 운영체제와 클라이언트의 동작 차이가 또 다른 단서가 될 수 있다는 뜻이다.

키가 바닥난 상황에서는 일부 새 대화의 **순방향 비밀성(PFS)**이 약해질 수 있다고 연구진은 설명한다. 순방향 비밀성은 나중에 장기 키가 유출되더라도 과거 메시지까지 한꺼번에 위험해지지 않도록 하는 성질이다. 이 결과를 'WhatsApp 대화가 바로 복호화된다'로 받아들이면 과장이다. 논문의 주장은 특정 조건에서 새 대화의 보안 성질이 약화될 수 있다는 것이다. [Prekey Pogo 논문](https://www.usenix.org/conference/woot25/presentation/gegenhuber)

가용성 문제도 있었다. 발표에서는 공격자가 키를 계속 소진시키는 동안, 다른 사람이 피해자와 새 대화를 시작하려 할 때 서버가 **503 오류**를 돌려주는 장면을 설명한다. 단순히 암호화 수준만의 문제가 아니라, 메시지를 시작할 수 있느냐의 문제로도 이어진다.

![사전 키 소진으로 새 대화 시작 요청에 503 오류가 발생하는 발표 슬라이드](../assets/posts/defcon33-silent-signals-review/prekey-dos.png "DEF CON 33 발표 영상 화면, 슬라이드 45")

## 보고 나서 남은 생각 {#thoughts}

가장 인상 깊었던 건 두 공격 모두 평소에는 유용한 기능에서 출발한다는 점이다. 전달 확인은 대화가 잘 도착했는지 알려주고, 사전 키는 상대가 오프라인이어도 안전하게 첫 메시지를 보낼 수 있게 한다. 그런데 이 기능을 반복해서 호출하거나 응답을 세밀하게 관찰하면, 원래 의도하지 않은 정보가 나온다.

처음에는 '종단간 암호화인데 왜 이런 일이 가능하지?'라는 생각이 들었다. 발표를 따라가며 내가 암호화가 보장하는 범위를 너무 넓게 생각했다는 걸 알았다. **본문을 읽지 못하게 하는 것**과 **사용자의 상태가 전혀 드러나지 않는 것**은 서로 다른 문제다. 특히 상대 화면에 아무것도 보이지 않는데 관찰은 계속될 수 있다는 점이 불편하게 느껴졌다.

연구진의 대응 제안 중에서는 알 수 없는 사용자에게 전달 확인을 즉시 보내지 않거나, 클라이언트가 잘못된 메시지 참조를 더 엄격히 검증하자는 부분이 와닿았다. 응답 시간을 조금 거칠게 만들고 과도한 요청을 제한하는 방법도 있다. 편의성과 개인정보 보호 사이에서 어떤 동작이 정말 실시간이어야 하는지 다시 따져봐야 한다. [Careless Whisper의 대응 방안](https://publications.sba-research.org/publications/RAID_2025_Careless_Whisper_Exploiting_Silent__Gabriel%20Gegenhuber.pdf)

한편 발표와 논문은 연구 당시의 앱·서버 동작을 분석한 결과다. 지금 사용하는 버전에 모든 공격이 그대로 통하는지는 별도 확인이 필요하다. 나는 이 연구를 '메신저는 안전하지 않다'는 결론보다, **암호화된 서비스도 메타데이터와 기능의 응답까지 함께 설계해야 한다**는 사례로 받아들였다.

## 참고 자료 {#references}

1. [DEF CON 33 공식 발표 영상](https://www.youtube.com/watch?v=BgneDTH81EY)
2. [Careless Whisper: Exploiting Silent Delivery Receipts to Monitor Users on Mobile Instant Messengers](https://publications.sba-research.org/publications/RAID_2025_Careless_Whisper_Exploiting_Silent__Gabriel%20Gegenhuber.pdf)
3. [Prekey Pogo: Investigating Security and Privacy Issues in WhatsApp's Handshake Mechanism](https://www.usenix.org/conference/woot25/presentation/gegenhuber)

> [!NOTE] 이미지 출처
> 본문 이미지는 위 DEF CON 33 공식 발표 영상에서 학습·리뷰를 위해 캡처한 화면이다. 이미지의 연구 내용과 슬라이드 저작권은 원저작자에게 있다.
