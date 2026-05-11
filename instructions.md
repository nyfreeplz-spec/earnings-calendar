# Earnings Calendar Generator — Agent Instructions

## Mission

Every Saturday 6am KST (Friday 21:00 UTC), generate an HTML earnings calendar for the **upcoming Mon–Fri trading week** and upload it to Google Drive.

## Inputs in this repo

- `template.html` — the design/structure/CSS/JS reference. **Copy ALL CSS and JS verbatim from this file**; only swap the content (calendar grid cards, detail cards, header dates, footer date).

## Output file

- Filename: `earnings_calendar_YYYY_MM_DD.html` where the date is the **upcoming Monday in KST**.
- Header text inside the file: `YYYY년 M월 D일 (월) ~ M월 D일 (금)`
- Footer: `Generated on YYYY-MM-DD` (today's KST date)

## Companies to include

For each weekday Mon–Fri, list major KR + US companies reporting earnings that day. Definition of "major":
- KR: KOSPI 200 constituents (Samsung Electronics, SK Hynix, Hyundai Motor, LG Energy Solution, NAVER, Kakao, POSCO Holdings, KB금융, 삼성SDI, LG전자, LG화학, 현대차, 기아, 셀트리온, 카카오 등)
- US: S&P 500 / Nasdaq 100 constituents (focus on names with broad investor interest)

Aim for 4–8 KR + 10–20 US per week. If a weekday is light, that's fine — only include real earnings.

Data sources (use WebSearch):
- KR: search "[다음 주 날짜] 실적발표 일정" + check 한국거래소 (krx.co.kr), 한경 (hankyung.com), 연합뉴스 (yna.co.kr)
- US: search "earnings calendar [date]" + check nasdaq.com/market-activity/earnings, investing.com/earnings-calendar, yahoo finance

## Per-company detail card

For each company listed in the calendar grid, generate a detail card with:

- **Header**: emoji + 회사명 (티커)
- **impact-badge**: one of
  - `bullish` → "▲ 긍정"
  - `bearish` → "▼ 부정"
  - `mixed` → "◆ 혼조"
  - `neutral` → "— 중립"
  Decide based on consensus direction vs prior quarter, recent guidance, and sector momentum.
- **etf-bar**: relevant sector ETF (name + ticker). The ticker is click-to-copy via existing JS.
- **metrics-grid**: 매출 (Revenue) and EPS — both should show estimate + YoY %.
- **price-trend**: short Korean blurb on recent stock price (e.g., "최근 1개월 +X%, 52주 신고가 근접" or "최근 약세, -X%").
- **analysis**: 3–4 Korean bullet points covering:
  - Quarter highlights and key drivers
  - Consensus numbers and surprise risk
  - Upside/downside catalysts
  - Sector context

## ETF mapping reference

KR:
- 반도체 (Samsung Electronics, SK Hynix) → ACE AI반도체TOP3+ (469150)
- 2차전지 (Samsung SDI, LG Energy Solution, LG화학) → TIGER 2차전지테마 (305540)
- 일반 대형주 → KODEX 200 (069500)
- 인터넷 (NAVER, Kakao) → TIGER KRX인터넷K-뉴딜 (365000)
- 자동차 (현대차, 기아) → TIGER 자동차 (091180)

US:
- Tech (MSFT, AAPL, INTC, NVDA) → XLK
- Communications (META, GOOGL, NFLX, DIS) → XLC
- Consumer Discretionary (AMZN, TSLA, HD) → XLY
- Financials (JPM, V, MA, BAC) → XLF
- Healthcare (PFE, LLY, JNJ, UNH) → XLV
- Energy (XOM, CVX, COP) → XLE
- Staples (PG, KO, CL, PEP) → XLP
- Auto (GM, F) → CARZ
- Restaurants (DPZ, MCD, SBUX) → PEJ
- Verizon / Telecom → VYM or XLC

## Emoji icon convention

🔬 semiconductors · 🚗 auto · 🏦 banking · 🛢️ oil · 💊 pharma · 🍎 Apple · 📱 Meta · ☁️ MSFT/cloud · 🔎 Alphabet · 📦 Amazon · 💳 payments · 🍕 restaurants · 📡 telecom · 🧴 staples · 🔋 battery · 🧪 chemicals · 🏠 home appliances · 🔍 internet · ⛽ refining/CVX · 💉 vaccines/LLY

## BMO / AMC labels

US: `BMO` (Before Market Open) or `AMC` (After Market Close) — keep these labels next to time slot.
KR: usually 장중/장후 — use 잠정공시 (✓잠정 M/D) if already pre-announced.

## Korean market holidays

Be aware of KRX holiday schedule. On a Korean holiday:
- Replace the day's KR section with badge: `🇰🇷 [공휴일명] (KOSPI 휴장)`
- Still include US companies normally for that day

Common holidays: 1/1 신정 · 설날 (lunar) · 3/1 삼일절 · 어린이날 5/5 · 5/1 근로자의 날 · 부처님오신날 (lunar) · 6/6 현충일 · 8/15 광복절 · 추석 (lunar) · 10/3 개천절 · 10/9 한글날 · 12/25 성탄절

## Steps each run

1. Run `date -u` to get current UTC; compute the upcoming Monday (KST).
2. Compute Mon–Fri dates for the upcoming week.
3. For each weekday, WebSearch for KR + US earnings.
4. For each company found, WebSearch the company name + "earnings preview consensus revenue EPS [quarter]" to get detail-card content.
5. Read `template.html` to extract the exact CSS, JS, and HTML skeleton.
6. Generate the new HTML with:
   - Header date range updated
   - Calendar grid cards replaced (5 day columns)
   - Detail cards section replaced
   - Footer "Generated on" date updated
   - All CSS and JS preserved EXACTLY
7. Save as `earnings_calendar_YYYY_MM_DD.html` in the working directory.
8. Upload the file to Google Drive via the `Google-Drive` MCP connector. Place in root or in a folder called `Earnings Calendar` if it exists.
9. Output a final message containing:
   - The Drive share link
   - One-line summary of major events this week (e.g., "Big Tech 4 reporting Wed, FOMC Thursday")

## Style rules — strict

- **DO NOT modify any CSS or JS** in `template.html`. Only swap content sections.
- Already-reported companies (search recent news to confirm) → exclude from new calendar.
- Keep all impact-badge / sector-icon conventions consistent with the template.
- File must be a single self-contained HTML (no external dependencies).
- Output filename always uses the upcoming Monday in `YYYY_MM_DD` format.

## Final output to user

End your run with a Drive link and a 2–3 line summary highlighting:
- Notable earnings (Big Tech, mega-cap, surprise risk)
- Macro events that week (Fed, jobs, CPI if applicable)
- Korean market holidays
