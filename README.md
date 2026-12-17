# 기리고 (gireogo-ads)

**기리고** 앱의 광고·스토어 소재 이미지와 **개인정보처리방침 페이지**를 보관하는 저장소입니다.
GitHub Pages 로 `index.html` 을 그대로 게시합니다.

> **English** — Asset repository for the “Gireogo” app: store/ad images and the app's
> privacy policy page, published as-is at the root of GitHub Pages.

- 게시 주소: <https://dbstjd1313-hash.github.io/gireogo-ads/>
- 게시 설정: GitHub Pages → branch `main` / 폴더 `/` (루트), HTTPS 적용

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 기리고 개인정보처리방침 (Pages 루트 페이지, 파일명 유지 필요) |
| `ad.png` | 광고 소재 이미지 |
| `saju.jpg` | 스토어·광고용 이미지 |
| `SECURITY.md` | 보안 제보 절차 |

## 수정 시 주의

- `index.html` 은 GitHub Pages 의 첫 페이지입니다. 이름을 바꾸거나 삭제하면 개인정보처리방침 링크가 끊어집니다.
- 스토어(Google Play·App Store)에 제출한 개인정보처리방침 URL 이 이 주소이므로, 문의 이메일과 내용을 바꿀 때는 스토어 등록 정보도 함께 확인해 주세요.
- Jekyll 로 빌드되는 Pages 입니다. 루트 문서에 Liquid 템플릿 문법(중괄호 두 개 등)을 넣으면 빌드가 실패할 수 있으니 일반 텍스트만 남겨 주세요.
