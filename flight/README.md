# 근교 항공권 감시

매일 GitHub Actions가 돌면서 인천/김포 출발 **일본·대만·중국·홍콩·마카오** 왕복 항공권 중 싼 것을 메일로 알려줍니다. (2026-12-26에 전 세계 감시에서 근교용으로 바꿈)

## 알림 기준 (왕복 운임, 위탁수하물 제외)

| 등급 | 가격 |
|---|---|
| 🔥 대박 | 15만 원 이하 |
| 👀 괜찮음 | 20만 원 이하 |

## 동작 방식

1. **넓게 훑기**: Google Travel Explore로 주말·1주 일정 최저가를 `data/history.json`에 쌓습니다. 기본 검색 2회에 일본 2회, 중국 1회를 더해 매일 5회입니다
2. **후보 고르기**: 오늘 20만 원 이하인 근교 도시를 싼 순서로 최대 3곳. 최근 3일 안에 본 곳은 3% 이상 더 싸졌을 때만 다시 봅니다
3. **정밀 검사**: Google Flights에서 도시당 일정 3개를 확인합니다. 경유 체류는 **6시간 이하 또는 24시간 이상**만 통과
4. **메일**: Claude(Haiku 5.5)가 짧게 요약해 카드형 메일로 보냅니다. 이미 알린 일정은 3% 이상 더 내려가야 다시 알립니다

### 검색 횟수

SerpApi 무료 플랜(월 250회) 중 240회까지만 씁니다. 훑기에 월 155회쯤 먼저 떼어 두고 남는 횟수를 매일 적립해 정밀 검사에 씁니다. 대박 가격은 적립을 기다리지 않고 바로 확인합니다.

### 평소 가격 자료 (`data/baseline.json`)

한국인이 많이 가는 도시 91곳(`destinations.csv`, 중국 본토는 5곳만)의 Google Flights 달력 가격을 2026-11-21에 브라우저로 모아 둔 것입니다. 서울 출발 왕복, 수하물 미포함 최저가이고 여행 길이는 일본·대만·홍콩·중국 4일, 동남아·괌·몽골·중앙아 5일, 장거리 7일입니다. 도시마다 2026년 11~12월 일부와 2027년 3·4·6·7월의 출발일별 가격에서 월별 중앙값·하위 25%·최저가를 냈습니다.

- 메일의 "평소보다 몇 % 저렴" 표시에서 Google이 평소 가격대를 안 줄 때만 대신 씁니다. 알림 여부에는 영향이 없습니다
- 다시 모으면 `baseline_raw.txt`를 갈아끼우고 `python build_baseline.py`를 돌리면 됩니다
- 1월·2월·5월처럼 자료가 없는 달은 다른 달 값으로 대신해서 정확도가 떨어집니다

## 설치

### 1. 키 3개 준비

| 이름 | 받는 곳 |
|---|---|
| `SERPAPI_KEY` | serpapi.com 가입 → Dashboard → Your Private API Key |
| `ANTHROPIC_API_KEY` | platform.claude.com → API Keys |
| `GMAIL_APP_PASSWORD` | Google 계정 → 보안 → 2단계 인증 켜기 → "앱 비밀번호" 생성 (16자리) |

Gmail 앱 비밀번호는 평소 로그인 비밀번호가 아니라 이 용도로 따로 만드는 비밀번호예요. 2단계 인증이 켜져 있어야 메뉴가 보입니다.

### 2. 위치

이 폴더는 공연 감시 저장소의 `flight/`에 들어 있고, 워크플로는 `.github/workflows/flight.yml`입니다. 공연 감시(`watch.py`, `watch.yml`)와는 서로 건드리지 않습니다.

### 3. Secrets

메일 Secret은 공연 감시용으로 등록해 둔 것을 그대로 씁니다.

| Secret 이름 | 용도 |
|---|---|
| `SMTP_USER` | 보내는 Gmail 주소 (이미 있음) |
| `SMTP_PASS` | Gmail 앱 비밀번호 (이미 있음) |
| `EMAIL_TO` | 받을 주소 (이미 있음) |
| `SERPAPI_KEY` | **새로 등록** |

```powershell
gh secret set SERPAPI_KEY -R jiho370/chungpae-watch
```

Claude API는 키 대신 **워크로드 ID 페더레이션**으로 인증합니다. Console의 규칙 `chungpae-watch-flight`가 이 저장소의 main 브랜치에서 돈 워크플로만 허용하고, 규칙 ID와 조직 ID는 `flight.yml`에 적혀 있습니다(비밀값 아님). `ANTHROPIC_API_KEY` Secret은 필요 없습니다.

### 4. 첫 실행

저장소 → **Actions** 탭 → `flight-deal-watcher` → **Run workflow**. 실행 모드에서 `test-claude`(Claude 인증 확인), `test-email`(메일 확인), `run`(실제 감시)을 고를 수 있어요. 초록색으로 끝나고 `flight/data/` 폴더에 커밋이 생기면 성공입니다.

커밋 단계에서 권한 오류가 나면 **Settings → Actions → General → Workflow permissions**를 "Read and write permissions"로 바꿔주세요.

## 설정 바꾸기 (`config.yaml`)

| 항목 | 기본값 | 설명 |
|---|---|---|
| `tiers.hot_max` / `good_max` | 150000 / 200000 | 🔥/👀 상한 (왕복 운임) |
| `near_countries` | 일본·대만·중국·홍콩·마카오 | 알림을 볼 나라 (영문 국가명) |
| `trip_lengths_days` | `[3,4,2]` | Explore가 찾은 일정 다음으로 확인할 길이 |
| `max_candidates_per_run` | `3` | 하루에 정밀 검사할 도착지 수 |
| `exclude_date_ranges` | 없음 | 출발하면 안 되는 기간 (예: 시험 기간) |
| `layover` | 360 / 1440분 | 경유 체류 허용 범위 |
| `baggage.airline_fee_per_leg` | 항공사별 | 위탁수하물 추정 요금 (편도) |

실행 시각은 `.github/workflows/flight.yml`의 `cron`에서 바꿉니다 (UTC 기준이라 KST보다 9시간 느립니다).

## 내 컴퓨터에서 테스트

```powershell
pip install -r requirements.txt
cd flight
$env:SERPAPI_KEY="..."; $env:GMAIL_USER="..."; $env:GMAIL_APP_PASSWORD="..."
python monitor.py --test-email   # 메일 설정 확인
python monitor.py --dry-run      # 메일·기록 저장 없이 결과만 출력 (검색 횟수는 소모됨)
```

## 한계

- 하루 한 번만 봐서 몇 시간짜리 기습 특가는 놓칠 수 있습니다
- 수하물 요금은 **추정치**이고 참고용으로만 보여줍니다. Google 결과에 정확한 수하물 요금이 나오지 않아서 항공사별 대략적인 금액을 더합니다
- 국내 LCC는 Google에 유료 표시가 없으면 수하물 포함으로 간주합니다. 표시가 누락된 경우 실제보다 싸게 보일 수 있어요
- 경유 조건은 **가는 편만** 확인합니다. 오는 편까지 보려면 일정마다 검색이 한 번씩 더 필요해서 뺐어요
- GitHub Actions의 예약 실행은 정시보다 몇 분에서 수십 분 늦어질 수 있습니다
