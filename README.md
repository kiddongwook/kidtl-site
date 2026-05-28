# kidtl.com

(주)한국인식기술연구소 공식 홈페이지

## 기술 스택

- 정적 HTML + 인라인 CSS
- Pretendard 폰트 (CDN)
- Vercel 호스팅

## 배포

GitHub에 푸시 → Vercel 자동 배포.

```
main 브랜치에 commit → 30초 이내 라이브 반영
```

## 폴더 구조

```
kidtl-site/
├── index.html       # 메인 페이지
├── robots.txt       # 검색엔진 크롤러 가이드
├── sitemap.xml      # 사이트맵
├── vercel.json      # Vercel 배포 설정
└── README.md
```

## TODO (개선 가능 항목)

- [ ] Wix CDN 이미지를 우리 자산으로 다운로드해 자체 호스팅
- [ ] 회사연혁 2023-2026 마일스톤 추가
- [ ] OG 공유 이미지 (1200×630) 제작 및 적용
- [ ] 다국어 지원 (영문) — `/en` 경로
- [ ] 문의 폼 백엔드 (Vercel Functions + 이메일 발송)
