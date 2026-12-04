# 경남카메라 (kncamera.com)

경남카메라 매장 소개 페이지입니다. 필름카메라 수리, DSLR·디지털 카메라 수리, 카메라 부품·악세사리 판매, 택배수리를 안내합니다.

- 운영 주소: <https://kncamera.com> (GitHub Pages + 사용자 도메인, `CNAME` 파일로 연결)
- 위치: 경상남도 창원시 마산합포구 불종거리로 2-1 1층 / 055-248-9198
- 구성: Jekyll + Bootstrap 기반 한 페이지 사이트 (`_layouts/front.html`에서 섹션 조합)

## 수정 안내

- `_config.yml`: 사이트 제목·설명·전화·주소·네이버 지도 링크
- `_includes/`: 머리말(meta·Open Graph·구조화 데이터), 내비게이션, 서비스, 작업 사진, 지도, 스크립트
- `_sass/_base.scss`: 스타일 (Jekyll이 `css/main.css`로 빌드)
- `img/portfolio/*.webp`: 작업 사진 (가로 1600px WebP)
- `img/og.jpg`: 카카오톡·SNS 공유 미리보기 이미지 (1200×630)

`CNAME` 파일은 지우거나 고치지 마세요. 사용자 도메인 연결이 끊깁니다.
