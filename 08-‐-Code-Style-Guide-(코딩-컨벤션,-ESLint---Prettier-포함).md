# Code Style Guide (코딩 컨벤션)

---

## 📌 기본 코드 스타일

- 파일명: camelCase  
- 컴포넌트: PascalCase  
- SCSS 파일: kebab-case.scss  
- 상수: UPPER_SNAKE_CASE  
- 함수는 화살표 함수 사용 권장  

---

## 🧹 ESLint 규칙

### 주요 룰
- no-unused-vars: warn  
- no-console: warn  
- react-hooks/rules-of-hooks: error  
- react-hooks/exhaustive-deps: warn  

### .eslintrc.json
```json
{
  "extends": ["next/core-web-vitals"],
  "rules": {
    "no-unused-vars": "warn",
    "no-console": "warn",
    "react-hooks/rules-of-hooks": "error",
    "react-hooks/exhaustive-deps": "warn"
  }
}
```
---

✨ Prettier 규칙
.prettierrc
json
```json

{
  "semi": true,
  "singleQuote": true,
  "trailingComma": "all",
  "printWidth": 100,
  "tabWidth": 2
}
```

🔧 lint-staged (옵션)
json
```json

"lint-staged": {
  "*.{js,jsx}": ["eslint --fix", "prettier --write"]
}