# Git Branch Strategy (브랜치 전략)

---

## 📌 브랜치 종류

- main — 배포 브랜치  
- feature/기능명 — 기능 개발  
- fix/버그명 — 버그 수정  

---

## 📌 브랜치 예시

feature/login
feature/drag-n-drop
feature/upload
fix/axios-error

---

## 📌 merge 규칙

- main에는 직접 push 금지  
- PR → 리뷰 1명 이상 승인 필요  
- 커밋 컨벤션 준수 필수  

---
## 기본 Git 흐름

1. `main` pull
2. `feature/기능명` 브랜치 생성
3. 코드 작성
4. 커밋 → PR
5. 코드 리뷰
6. main merge