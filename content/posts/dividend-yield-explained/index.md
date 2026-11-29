---
title: "배당수익률 계산법, 배당금이 같아도 왜 다를까?"
description: "배당수익률과 공시 시가배당률의 계산법을 살펴봅니다. 삼성전자와 삼성전자우의 배당금은 주당 4,601원인데 공시 수익률은 1.7%와 2.2%인 이유, 분기 배당을 연간으로 환산할 때의 주의점을 설명합니다."
slug: "dividend-yield-explained"
date: 2026-11-29T00:00:00+09:00
draft: false
image: "dividend-yield-cover.jpg"
categories: ["AI 투자"]
tags: ["배당수익률", "시가배당률", "배당수익률 계산법", "삼성전자우", "분기배당"]
---

<style>
.article-content { container-type: inline-size; }
.dy-figure {
  --paper: #f7f4ec;
  --ink: #193e37;
  --muted: #47665e;
  --card: #fffef9;
  --line: #cad7cc;
  --green: #166f63;
  --accent: #984a36;
  margin: 30px 0;
  padding: 24px;
  border: 1px solid var(--line);
  border-radius: 14px;
  color: var(--ink);
  background: var(--paper);
  line-height: 1.5;
  word-break: keep-all;
}
.dy-figure * { box-sizing: border-box; }
.dy-figure p { margin: 0; }
.dy-figure .dy-kicker { font-size: 13px; font-weight: 700; color: var(--muted); }
.dy-figure .dy-title { margin: 6px 0 17px; font-size: 24px; line-height: 1.35; font-weight: 800; }
.dy-figure .dy-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 12px; }
.dy-figure .dy-card { padding: 16px; border: 1px solid var(--line); border-top: 4px solid var(--green); border-radius: 10px; background: var(--card); }
.dy-figure .dy-warn { border-top-color: var(--accent); }
.dy-figure .dy-label { font-size: 14px; font-weight: 700; color: var(--muted); }
.dy-figure .dy-value { margin: 6px 0; font-size: 30px; font-weight: 800; color: var(--green); }
.dy-figure .dy-warn .dy-value { color: var(--accent); }
.dy-figure .dy-detail { font-size: 14px; }
.dy-figure .dy-note { margin-top: 14px; font-size: 13px; color: var(--muted); }
[data-scheme=dark] .dy-figure {
  --paper: #233c36; --ink: #f0f5ed; --muted: #c3d5cb; --card: #2b453d;
  --line: #587565; --green: #a1e4d1; --accent: #ffc2a9;
}
@container (max-width: 430px) {
  .dy-figure { padding: 17px; }
  .dy-figure .dy-grid { grid-template-columns: 1fr; }
  .dy-figure .dy-title { font-size: 21px; }
}
</style>

같은 가게 지분을 사서 1년에 1,000원씩 나눠 받는다고 해보겠습니다. 친구는 지분을 5만 원에 샀고 저는 4만 원에 샀습니다. 통장에 들어오는 돈은 똑같지만, 투자한 금액으로 나눠보면 친구는 2%, 저는 2.5%입니다.

삼성전자 2026년 3분기 배당 공시에서도 비슷한 숫자를 볼 수 있습니다. **주당배당금은 보통주와 우선주 모두 4,601원**인데, 시가배당률은 보통주 1.7%, 우선주 2.2%였습니다. 지난 글에서는 누가 이번 배당을 받는지 봤습니다. 이번에는 공시에 적힌 퍼센트가 어떻게 나왔는지 살펴보겠습니다. [삼성전자 3분기 배당 공시](https://www.samsung.com/sec/ir/reports-disclosures/public-disclosure/4083/)

## 배당수익률은 어떻게 계산하나요?

**배당수익률 = 주당배당금 ÷ 기준 주가 × 100**

같은 배당금을 주더라도 분모인 주가가 낮으면 배당수익률은 높아집니다. 여기서는 두 가지를 먼저 확인합니다. 주당배당금이 한 분기치인지, 연간 합계인지 봅니다. 그리고 주가가 지금 가격인지, 공시가 정한 기준 가격인지 봅니다. 위 가게 예시처럼 내 매수가를 넣으면, 내가 들인 돈에 비해 배당을 얼마나 받았는지 계산할 수 있습니다.

| 지표 | 무엇을 비교하나요? | 예시 |
|---|---|---|
| 배당수익률 | 주당배당금과 기준 주가 | 연간 1,000원 ÷ 주가 5만 원 = 2% |
| 배당성향 | 회사의 현금배당총액과 당기순이익 | 배당 20억 원 ÷ 순이익 100억 원 = 20% |

회사가 벌어들인 이익을 얼마나 배당했는지는 [배당성향](/p/dividend-payout-ratio-explained/)을 보면 됩니다. 주식 한 주의 가격에 비해 배당이 얼마나 되는지는 배당수익률을 봅니다.

## 삼성전자와 삼성전자우의 공시 수익률은 왜 달랐을까요?

삼성전자 공시의 ‘기타 투자판단과 관련한 중요사항’에 계산 기준이 있습니다. 이번 공시는 <strong>배당기준일의 두 거래일 전을 기준으로 거슬러 올라간 1주일간의 거래소 종가 평균</strong>을 사용했습니다. 보통주와 우선주의 종가 평균이 서로 다르니 같은 4,601원을 넣어도 결과가 달랐습니다. 공시 시가배당률을 볼 때는 공시 하단에서 어떤 가격을 썼는지 확인하면 됩니다. [삼성전자 3분기 배당 공시 11항](https://www.samsung.com/sec/ir/reports-disclosures/public-disclosure/4083/)

<div class="dy-figure" role="figure" aria-label="삼성전자 2026년 3분기 공시에서 주당배당금은 보통주와 우선주 모두 4,601원입니다. 평균 주가가 달라 공시 시가배당률은 보통주 1.7퍼센트, 우선주 2.2퍼센트입니다.">
  <p class="dy-kicker">삼성전자 · 2026년 3분기 배당 공시</p>
  <p class="dy-title">주당 4,601원은 같고 계산에 쓰인 주가는 다릅니다</p>
  <div class="dy-grid">
    <div class="dy-card">
      <p class="dy-label">삼성전자 보통주</p>
      <p class="dy-value">1.7%</p>
      <p class="dy-detail">4,601원 ÷ 보통주 기준 가격</p>
    </div>
    <div class="dy-card">
      <p class="dy-label">삼성전자 우선주</p>
      <p class="dy-value">2.2%</p>
      <p class="dy-detail">4,601원 ÷ 우선주 기준 가격</p>
    </div>
  </div>
  <p class="dy-note">두 값은 한 분기 배당에 대해 회사가 공시한 시가배당률입니다.</p>
</div>

같은 공시를 내 투자에 적용할 때는 매수가를 넣거나, 현재 주가를 쓰고 계산 기준을 명시할 수 있습니다. 지난 배당을 현재 주가로 나눈 값은 과거 배당을 가정한 비교값입니다. 다음 배당을 새로 받을 수 있는지는 [해당 배당의 기준일과 결제 일정](/p/dividend-record-date-explained/)에 달려 있습니다.

## 분기 배당을 네 배 하면 연간 배당일까요?

이번 4,601원에 4를 곱하면 18,404원입니다. 연간 배당을 이렇게 환산하려면 같은 금액이 네 분기 내내 반복된다고 가정해야 합니다. 삼성전자 보통주의 2026년 배당 공시를 시간순으로 놓고 보면 1분기 372원, 2분기 374원, 3분기 4,601원입니다. 회사는 3분기 배당에 정규 분기배당과 추가 환원이 함께 들어간다고 안내했습니다. [삼성전자 3분기 분기보고서](https://images.samsung.com/kdp/ir/business-report/2026_3Q_Interim_Business_Report_kr.pdf) · [주주환원 계획 공시](https://www.samsung.com/sec/ir/reports-disclosures/public-disclosure/4047/)

<div class="dy-figure" role="figure" aria-label="삼성전자 보통주 2026년 1분기 372원, 2분기 374원, 3분기 4,601원의 합계는 5,347원입니다. 3분기 배당만 네 배 하면 18,404원이지만 이는 동일한 금액이 네 번 나온다는 가정입니다.">
  <p class="dy-kicker">삼성전자 보통주 · 2026년 공시 금액</p>
  <p class="dy-title">세 분기의 실제 합계와 한 분기를 네 배 한 값</p>
  <div class="dy-grid">
    <div class="dy-card">
      <p class="dy-label">1~3분기 공시 합계</p>
      <p class="dy-value">5,347원</p>
      <p class="dy-detail">372원 + 374원 + 4,601원</p>
    </div>
    <div class="dy-card dy-warn">
      <p class="dy-label">같은 금액이 네 번 나온다고 가정</p>
      <p class="dy-value">18,404원</p>
      <p class="dy-detail">3분기 4,601원 × 4</p>
    </div>
  </div>
  <p class="dy-note">확정된 연간 배당액을 보려면 결산배당까지 확인해야 합니다.</p>
</div>

그래서 앱에서 ‘연간 배당수익률’을 볼 때는 최근 12개월에 지급한 배당을 합친 값인지, 다음 12개월의 예상 배당을 쓴 값인지 봅니다. 지난 12개월에 큰 추가 배당이 있었다면 과거 수익률에도 그 금액이 들어갑니다. 앞으로의 배당을 예상할 때는 정규배당과 추가 배당을 따로 확인할 필요가 있습니다.

## 정리

배당수익률의 퍼센트를 보면 저는 먼저 <strong>어느 기간의 배당금을 어느 시점의 주가로 나눴는지</strong> 확인합니다. 같은 배당액에도 보통주와 우선주의 시가배당률이 달라질 수 있고, 분기 배당은 분기마다 금액이 달라질 수 있습니다.

가격 변동까지 포함한 손익도 따로 계산해 봅니다. 예를 들어 5만 원에 산 주식에서 1,000원의 배당을 받아도, 이후 주가가 4만 7천 원이면 주가 하락분이 배당금을 넘습니다. 이 경우 세금과 거래 비용을 빼기 전에도 주당 2천 원 손실입니다. 배당수익률 옆에 실제로 받은 배당과 주가 변화를 같이 적어두면 내가 얼마를 벌었는지 더 잘 보입니다.

---

⚠️ 이 글은 AI를 활용해 투자 관련 내용을 공부하며 정리한 글입니다. 특정 종목이나 투자 방식에 대한 권유가 아니며, 내용에 오류가 있거나 최신 정보와 다를 수 있습니다. 실제 투자 전에는 공식 자료를 직접 확인하시기 바랍니다. 투자 판단과 그 결과에 대한 책임은 투자자 본인에게 있습니다.
