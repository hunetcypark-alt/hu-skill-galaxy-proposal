# HU 스킬 갤럭시 제안 (프로토타입)

스킬 갤럭시를 중심으로 한 HU 학습 서비스 제안용 인터랙티브 HTML 프로토타입이에요.

- `index.html` — 메인 프로토타입 (홈 · 콘텐츠 · 트렌드 · 프리미엄 · 마이클래스)
- `hu-skill-galaxy.html` — 스킬 갤럭시 (index.html이 iframe으로 불러와요)
- `hu-category-icons/`, `hu-premium-thumbs/` — 이미지 자산

세 가지를 같은 폴더에 두고 `index.html`을 열어요. 갤럭시가 iframe이라 로컬 서버로 여는 걸 권장해요.

```bash
python3 -m http.server 8000
```

데이터(포인트, 소개 문구, 수료증 등)는 모두 샘플이에요.
