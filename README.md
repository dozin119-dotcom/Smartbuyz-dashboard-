# 스마트바이즈 현황판

인스타그램(@smartbuyz124)·스레드 발행 현황을 한 화면에 보여 주는 정적 웹페이지입니다.
2026년 12월 5일 기준 현황이며, 화면 하단에 기준 시각이 표시됩니다.

## 구성

- `index.html` — 현황판 페이지 (외부 라이브러리·빌드 없이 단독으로 동작)
- `hero.jpg` — 상단 대표 이미지

## Netlify 배포

1. Netlify에서 **Add new site → Import an existing project**를 고릅니다.
2. GitHub 저장소 `smartbuyz-dashboard`를 선택합니다.
3. Build command는 비워 두고, Publish directory는 `/` (또는 빈 값)로 둡니다.
4. Deploy를 누르면 `https://<사이트이름>.netlify.app` 주소가 만들어집니다.

파일을 직접 올리는 방법도 됩니다: https://app.netlify.com/drop 에 이 폴더(또는 zip)를 끌어다 놓으면 바로 배포됩니다.
