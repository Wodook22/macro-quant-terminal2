# Macro Quant Terminal v13 Public Safe

Streamlit 기반 매크로 퀀트 터미널입니다.

## v13 개선점

- 공개 배포 보안 모드 추가
- API Key 입력창 기본 숨김
- Streamlit Secrets / 환경변수 우선 로드
- 첫 화면 핵심 요약 대시보드 추가
- 공개 배포 보안 점검 패널 추가
- 한국 시장 기능 기본 Off
- 중복 탭 라벨 수정

## Streamlit Cloud Secrets 예시

```toml
GEMINI_API_KEY = "your_key"
ANTHROPIC_API_KEY = ""
FRED_API_KEY = ""
KRX_ID = ""
KRX_PW = ""
```

## 로컬 실행

```bash
pip install -r requirements.txt
streamlit run app.py
```

## 보안 주의

`.env`와 `.streamlit/secrets.toml`은 GitHub에 올리지 마세요. 실제 API Key는 Streamlit Cloud의 Secrets에만 저장하세요.
