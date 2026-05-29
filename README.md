# 강원특별자치도 사전투표율 비교 대시보드

제8회(2022) vs 제9회(2026) 강원특별자치도 지방선거 사전투표율 실시간 비교 페이지입니다.

## 기능

- **전체 개요**: 현재 사전투표율 및 제8회 대비 증감 지표
- **시군별 비교**: 18개 시군 투표율 상세 비교표 + 바 차트
- **시간별 추이**: 매 정각 자동 기록된 시간별 투표율 추이

## GitHub Pages 배포 방법

1. 이 저장소를 fork 하거나 새 저장소 생성
2. `index.html`을 루트에 업로드
3. Settings → Pages → Source: `main` branch / `/ (root)` 선택
4. 저장 후 `https://{username}.github.io/{repo}/` 접속

## 데이터 업데이트

현재 페이지는 **매 정각**에 중앙선거관리위원회 데이터를 불러오도록 설계되어 있습니다.

> **주의**: NEC API는 CORS 제한이 있어 직접 fetch가 막힐 수 있습니다.
> 이 경우 아래 방법 중 하나를 사용하세요.

### 방법 1: GitHub Actions로 자동 업데이트 (권장)

`.github/workflows/update.yml` 생성:

```yaml
name: Update voting data
on:
  schedule:
    - cron: '0 * * * *'  # 매 정각
  workflow_dispatch:

jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Fetch NEC data
        run: python3 fetch_data.py
      - name: Commit and push
        run: |
          git config user.name "github-actions"
          git config user.email "actions@github.com"
          git add data.json
          git diff --quiet && git diff --staged --quiet || git commit -m "Auto: update voting data"
          git push
```

### 방법 2: `fetch_data.py` 직접 실행

```python
import requests, json
from datetime import datetime

# 선관위 공개 API 또는 HTML 스크래핑
# URL: https://info.nec.go.kr/electioninfo/...

data = {
    "fetchedAt": datetime.now().isoformat(),
    "total": { "voters": 0, "early": 0, "rate": 0.0 },
    "districts": {}
}

with open('data.json', 'w', encoding='utf-8') as f:
    json.dump(data, f, ensure_ascii=False, indent=2)
```

그런 다음 `index.html`에서 `data.json`을 fetch하도록 수정:

```javascript
const res = await fetch('./data.json');
const json = await res.json();
```

## 데이터 출처

- 중앙선거관리위원회 선거통계시스템: https://info.nec.go.kr
- 제8회 지방선거 사전투표 현황: 강원도, 2022.06.01~02
- 제9회 지방선거 사전투표 현황: 2026.05.29~30
