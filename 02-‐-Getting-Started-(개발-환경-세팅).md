# Getting Started (개발 환경 세팅)

Next.js + SCSS + axios + dnd-kit + ESLint + Prettier + S3/CloudFront 기반 프로젝트 초기 설정 가이드입니다.

---

## 📦 1. 프로젝트 생성

npx create-next-app@latest


설정 추천:

TypeScript ❌ No

ESLint ✔ Yes

Tailwind ❌ No

App Router ✔ Yes

src 디렉토리 ✔ Yes

import alias ✔ Yes

📚 2. 필수 라이브러리 설치
---
SCSS
npm install sass

axios
npm install axios

dnd-kit
npm install @dnd-kit/core @dnd-kit/sortable

Prettier + ESLint 통합
npm install -D prettier eslint-config-prettier eslint-plugin-prettier

ESLint React 플러그인
npm install -D eslint-plugin-react eslint-plugin-react-hooks eslint-plugin-import eslint-plugin-jsx


🔐 3. 환경 변수 설정 (.env.local)
---
NEXT_PUBLIC_API_URL=

AWS_S3_REGION=

AWS_S3_BUCKET=

AWS_S3_UPLOAD_URL=

AWS_S3_ACCESS_KEY=

AWS_S3_SECRET_KEY=


▶️ 4. 프로젝트 실행
---
npm run dev