# 신소정 웹 포트폴리오

연구와 프로젝트, 경력을 한국어와 영어로 소개하는 사이트입니다.

**[사이트 열기](https://web-portfolio-beta-opal.vercel.app)** · [이력서 PDF](public/CV-SojeongShin.pdf)

Next.js, React, TypeScript, Tailwind CSS로 만들고 Vercel에 배포했습니다.

## 파일 구조

```
.
├── src/
│   ├── app/              # 페이지와 전역 스타일
│   ├── components/       # 화면 구역별 컴포넌트
│   ├── data/
│   │   ├── content.ts    # 프로젝트, 경력, 수상 내용 (한국어, 영어)
│   │   └── ui.ts         # 화면 문구
│   └── i18n/             # 언어 전환
└── public/
    ├── CV-SojeongShin.pdf
    └── research/         # 연구 그림
```

내용을 바꾸려면 `src/data/content.ts`를 고칩니다.

## 실행

```bash
npm install
npm run dev
```

브라우저에서 http://localhost:3000 을 엽니다.
