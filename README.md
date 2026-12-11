# 장비 캘린더

여러 사람이 함께 쓰는 장비의 빈 시간을 찾고 예약하는 웹 캘린더입니다. 장비마다 색을 정해 월·주·일 단위로 일정을 보고, 예약이 겹치면 저장할 때 안내를 받습니다. 시간 표시는 한국 시간(KST)을 기준으로 합니다.

<img src="docs/examples/week.webp" alt="세 대의 가상 장비에 대해 요일과 시간대별로 예약이 표시된 주간표" width="920">

*공개된 자체 호스팅 서버에 가상 장비와 예약을 입력해 그린 주간표입니다. 같은 색은 같은 장비를 뜻합니다. 실제 웹 화면은 아래의 자체 호스팅 실행 방법으로 열 수 있습니다.*

## 예약하기

1. 로그인해 표시할 이름을 확인하고, 보고 싶은 장비를 선택합니다.
2. 빈 날짜를 누르거나 **새 예약**을 열어 장비와 시작·종료 시간을 정합니다. 자정을 넘기는 예약도 입력할 수 있습니다.
3. 저장한 예약은 장비 색상, 예약자 이름과 함께 표시됩니다. 다른 예약의 종료 시각부터 다음 예약을 잡을 수 있습니다.

## 구성

| 경로 | 내용 |
| --- | --- |
| `cloud/frontend` | Vercel 프런트엔드와 Cloudflare Worker로 요청을 전달하는 게이트웨이 |
| `cloud/worker` | Cloudflare Workers API, D1 스키마와 설정 예시 |
| `self-hosted` | Python 표준 라이브러리와 SQLite를 사용하는 자체 호스팅 버전 |
| `tests` | 예약 충돌, 로그인과 날짜 이동 등에 대한 자동 검사 |

클라우드와 자체 호스팅 버전은 별도의 저장소를 사용하며 데이터가 자동 동기화되지 않습니다. 실제 예약 데이터, 계정별 설정, 로그인 비밀값과 서버 주소는 포함하지 않았습니다.

## 자체 호스팅 시험

Python 3을 설치한 뒤 다음과 같이 실행합니다. 아래 명령은 현재 PC에서만 접속합니다.

```bash
cd self-hosted
python server.py --host 127.0.0.1 --port 8765
```

브라우저에서 `http://localhost:8765`를 열고 시험용 이름으로 로그인한 뒤 장비를 추가합니다. 이름만 입력하는 기본 시험 모드는 신원 확인이 없으므로 실제 예약 운영에 사용하면 안 됩니다. Google 로그인과 HTTPS 설정은 [자체 호스팅 안내](self-hosted/README.md)를 참고하세요.

## 클라우드 구성

클라우드 배포는 별도의 Cloudflare, Vercel, Google Cloud 설정이 필요합니다.

1. Cloudflare D1 데이터베이스를 새로 만들고 `cloud/worker/schema.sql`을 적용합니다. Worker에는 데이터베이스를 `DB`로 바인딩합니다.
2. `cloud/worker/wrangler.example.toml`을 복사하여 본인의 Worker와 D1 설정을 준비합니다. 예시는 접근 허용 목록을 비워 두므로 목록을 설정하기 전에는 로그인이 허용되지 않습니다.
3. Worker에 `PUBLIC_ORIGIN`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`을 설정합니다. Google 비밀값은 소스에 기록하지 말고 서비스의 비밀값 저장 기능을 사용하세요. Google OAuth의 반환 주소는 `https://사용할-프런트엔드-주소/auth/google/callback`입니다.
4. Worker의 `ACCESS_POLICY`를 `all`로 설정하면 인증된 모든 Google 계정을 허용합니다. 특정 사용자만 허용하려면 `restricted`와 함께 `ALLOWED_EMAILS` 또는 `ALLOWED_GOOGLE_DOMAINS`를 지정하세요. 허용된 모든 사용자는 공유 예약을 볼 수 있습니다.
5. Vercel의 프로젝트 루트를 `cloud/frontend`로 설정하고, `WORKER_ORIGIN` 환경 변수에 본인의 `https://...workers.dev` 원본 주소를 설정합니다. 현재 게이트웨이는 다른 Worker 도메인을 허용하지 않습니다.

설정 예시는 새 환경을 위한 것입니다. Google 동의 화면 상태, 사용자의 접근 권한, 백업·복원과 실제 배포는 각 환경에서 확인해야 합니다. 새 저장소를 기존 운영 서비스에 연결하거나 배포하는 작업은 별도입니다.

## 검사

다음 명령은 저장소의 가상 사용자와 임시 데이터만 사용합니다. Node.js 24 및 Python 3.13에서 실행했습니다.

```bash
node --test tests/test_today_motion.mjs tests/test_cloud_worker.mjs
python -m unittest discover -s tests -p "test_*.py"
```

## 개발자와 라이선스

개발자 **SMSM** · Copyright © 2026 SMSM. SMSM이 작성한 코드와 문서는 [MIT 라이선스](LICENSE)로 배포합니다. 소프트웨어의 사본이나 중요한 부분을 배포할 때는 저작권 고지와 라이선스 전문을 포함해 주세요. Wanted Sans의 조건은 [폰트 라이선스](self-hosted/web/OFL.txt)에 있습니다.
