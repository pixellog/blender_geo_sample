# 흙막이 굴착 3D 시각화

Blender로 만든 3D 지층 모델과 흙막이 굴착 6단계 애니메이션을 정리한 한 페이지 웹사이트입니다.

> 시추 자료와 굴착 제원은 시연용 가상 데이터입니다.

## 구성

| 경로 | 내용 |
|---|---|
| `site/index.html` | 웹페이지 본문 |
| `site/excavation.mp4` | 굴착 단계별 애니메이션 (16초, 960×600) |
| `site/img/` | 지층 모델 렌더, 단계별 장면 이미지 |
| `index.html` | 저장소 루트에서 `site/index.html`로 이동시키는 안내 페이지 |

## 보는 방법

- **GitHub Pages**: 저장소 Settings → Pages → Source를 `Deploy from a branch`, 브랜치 `main` / `(root)`로 지정하면
  `https://<계정>.github.io/blender_geo_sample/` 주소로 열립니다.
- **로컬**: 저장소를 내려받아 `site/index.html`을 브라우저로 엽니다.
