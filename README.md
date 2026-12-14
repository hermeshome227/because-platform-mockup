# 善動 / Kind Active — Thin Platform Mockup

**Built:** 14 December 2026 · **Type:** static HTML mockup, no JavaScript, no working data
**Live:** https://because-platform.hermeshome227.workers.dev

A clickable model of the smallest product that lets **a charity choose a provider** and a
**provider publish an activity**. Nine screens, each in English and Traditional Chinese.

Open `index.html` (Chinese) or `index-en.html` (English). All navigation works; nothing is saved,
submitted or charged. No build step, no dependencies — it runs over `file://`.

---

## Screens

| File | Side | Shows |
|---|---|---|
| `index.html` · `index-en.html` | — | Overview: what is in scope, what is deliberately excluded |
| `charity-brief.html` · `-zh` | Charity | Structured needs brief — beneficiary group, **activity-type dropdown + rate card**, accessibility, sessions, venue, language, budget cap |
| `charity-bench.html` · `-zh` | Charity | The vetted bench: filters, credential check-lists with dates, budget fit, one provider unbookable for lapsed insurance |
| `charity-compare.html` · `-zh` | Charity | Side-by-side comparison, programme cost vs budget cap, approval chain, procurement pack |
| `charity-programme.html` · `-zh` | Charity | Live programme: attendance by session, repeat participation, spend, funder report |
| `provider-dashboard.html` · `-zh` | Provider | Booked hours, earnings, payout dates, credential wallet with expiry states |
| `provider-offering.html` · `-zh` | Provider | Session spec builder — one all-in price, ticked inclusions, no add-on field |
| `provider-verification.html` · `-zh` | Ops | Verification queue — three submissions read against the platform's own rules |
| `join-as-coach.html` · `-zh` | Public | Coach sign-up, capturing the same fields as the paper form with the defects fixed |

## Activity taxonomy and pricing

`charity-brief.html` offers a **dropdown of 20 activity types** grouped into three bookable domains,
plus a full rate card. Categories follow the taxonomy Hong Kong's district health centres use for
their own public programmes.

| Domain | Range per session | Per head at 12 |
|---|---|---|
| Movement & physical function | HK$1,100–1,500 | HK$92–125 |
| Health education (registered professionals) | HK$2,400–2,800 | HK$200–233 |
| Workshops & mind-body (materials included) | HK$1,400–2,200 | HK$117–183 |

Rates are per session, all-in, for 8–15 participants at the charity's venue. Benchmarked against
published Hong Kong figures — tutor-led activity groups HK$180–300/hour, studio yoga drop-in
HK$150–400/class, registered-professional health talks HK$2,300–3,800/hour.

**The rate card is the master price list.** `charity-bench.html` and `charity-compare.html` price a
movement programme, so their figures sit inside the movement band.

Two things are deliberately out of scope and stated on the page: chronic disease self-management
courses, post-stroke/post-operative rehabilitation, and clinical screening are led by healthcare
professionals and are **referred, not brokered**.

## The three mechanics that carry the argument

**1. There is no add-on field anywhere.** In `provider-offering.html` the price is a single all-in
figure, and a "Not offered" list names what a provider would normally upsell. Extra stretching
billed on the day is answered by the data model, not by a policy.

**2. Verification decays.** In `provider-dashboard.html` one credential is expiring soon with a
45-day warning; in `charity-bench.html` a provider is listed but unbookable because insurance
lapsed. Trust is a live state, not a badge awarded once.

**3. Charities need a defensible choice, not maximum choice.** `charity-compare.html` generates a
procurement pack — credentials, insurance certificates, safeguarding declaration, price schedule
and a *reason-for-selection record*. That artefact is what gets a programme past a board and a
funder, and it is what a booking tool doesn't have.

## Bilingual

**Chinese is the root.** `/` serves the Traditional Chinese homepage; `index-en.html` is English.
Every other screen is a pair (`X.html` English, `X-zh.html` Chinese) with a switcher in the top bar.

Traditional Chinese, not Simplified: the platform targets Hong Kong charities and Cantonese-speaking
beneficiaries, where 繁體 is the norm. Each Chinese page carries `lang="zh-Hant"` and `class="zh"`,
which switches the font stack to PingFang HK / Noto Sans HK, removes the negative letter-spacing
used for Latin text, and opens up line-height.

Terminology follows Hong Kong usage — 性罪行定罪紀錄查核 for the Sexual Conviction Record Check,
公眾責任保險 for public liability, 保護弱勢成人 for safeguarding of vulnerable adults, and
全包價格 for the all-in price.

## What is fictional

Everything. St Mary's Community Services, Ares Chan, Wong Mei-ling, Chan Kwok-wai, all prices,
attendance figures, certificate dates and reliability metrics are invented for illustration.
**Names are not trademark-cleared.** The product brand is 善動 / Kind Active; "BeCause" is the
umbrella and collides with Because Market. Neither has been through a register search.

## Personal data

Coach records are **anonymised** on the verification screens (導師甲/乙/丙, Coach A/B/C). The raw
submissions live in `coaches/` and are **excluded from this repository and from the deployment** —
that folder holds names, phone numbers, qualifications and SCRC status, which fall under Hong Kong's
Personal Data (Privacy) Ordinance (Cap. 486) and must not be published.

## Deploying

Static assets on Cloudflare Workers — no build step, every file published as-is.

```bash
npx wrangler@4 deploy
```

**Use wrangler, not `cf deploy`.** The `cf` CLI reads `cloudflare.config.ts`, which has no
`assets.directory` field, so it ignores this `wrangler.jsonc`: the Worker gets named after the
directory and `html_handling` reverts to the default (a 307 hop on every internal link).

`html_handling: "none"` is deliberate — it serves exact paths, so `/charity-brief.html` is not
rewritten to `/charity-brief`. The side effect is that `/` no longer auto-resolves to `index.html`,
which is what `_redirects` handles:

```
/  /index.html  200
```

Files in `.assetsignore` (the `coaches/` folder, README, config) are never uploaded.

## What is deliberately excluded

Consumer marketplace · in-app chat (WhatsApp owns this in Hong Kong) · native mobile app ·
automated matching · public ratings and reviews · multi-vertical support.
