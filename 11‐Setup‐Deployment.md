# Setup & Deployment (배포 & 설정)

---

## 🚀 Vercel 배포

1. 레포 연결  
2. 환경 변수 등록  
3. Deploy  

---

## ☁️ AWS S3 + CloudFront

업로드 흐름:  
Client → API Route → Presigned URL → S3 → CloudFront URL  

사용 목적:  
- 이미지 업로드  
- CDN 배포  