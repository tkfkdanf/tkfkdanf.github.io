# tkfkdanf.github.io

Geonhyeong Park's academic homepage.

Built on [WowPage](https://github.com/selen-suyue/selen-suyue.github.io) / AcadHomepage
(design adapted from kimsure.github.io, MIT License).

## 수정 위치
- 본문(소개, News, Experience, 논문, 수상, 스킬): `_pages/about.md`
- 이름·연락처·링크: `_config.yml`의 `author:` 블록
- 상단 메뉴: `_data/navigation.yml`
- 논문 썸네일: `images/pubs/` (파일 이름 그대로 PNG/SVG 교체, 비율 16:9 권장)
- 프로필 사진: `images/profile.jpg`

## Google Scholar 인용 수 자동 표시 (선택)
저장소 Settings → Secrets and variables → Actions → New repository secret
- Name: `GOOGLE_SCHOLAR_ID`, Value: `7N8EjwQAAAAJ`

## CV (Jake's Resume 양식)
- 원본: `cv/cv.tex` (Overleaf에 그대로 붙여 넣어도 컴파일됩니다)
- 사이트에 연결된 PDF: `files/Geonhyeong_Park_CV.pdf` — 수정 후 이 파일만 새 PDF로 교체
