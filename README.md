# HTML 뷰어 (htmlviewer)

HTML을 붙여 넣으면 바로 미리보기가 되고, 버튼 하나로 웹 페이지로 배포할 수 있는 정적 HTML 편집기입니다.

- 편집기: https://shooy31.github.io/htmlviewer/
- 배포된 페이지: `https://shooy31.github.io/htmlviewer/1/`, `https://shooy31.github.io/htmlviewer/2/` 처럼 번호가 붙은 주소

배포할 때마다 저장소에 `1/index.html`, `2/index.html` 처럼 번호 폴더가 차례로 커밋되고, GitHub Pages가 그 폴더를 웹 페이지로 보여 줍니다.

## 주요 기능

- **붙여 넣고 바로 보기**: 왼쪽 칸에 HTML을 붙여 넣거나 `.html` 파일을 끌어다 놓으면 오른쪽에 바로 미리보기가 그려집니다.
- **직접 수정**: 미리보기에서 글자, 서식, 이미지를 눌러 바로 고치면 코드에서 해당 요소만 바뀝니다.
- **코드와 미리보기 동기화**: 코드 칸에서 커서를 옮기면 미리보기가 해당 요소 위치로 스크롤됩니다.
- **모바일 폭 · 전체화면**: 미리보기를 모바일 화면 폭으로 보거나, 코드/미리보기 칸을 각각 전체화면으로 볼 수 있습니다.
- **새 페이지 배포 및 덮어쓰기**: 버튼 하나로 다음 번호 주소에 배포되며, 방금 만든 페이지는 같은 주소에 다시 덮어쓸 수 있습니다.
- **HTML 파일로 저장**: 작성한 코드를 `.html` 파일로 내려받습니다.
- **관리자 페이지**: 중계 서버의 `/admin` 경로에서 비밀번호로 로그인해 배포 목록 검색, 수정, 선택 삭제, 번호 초기화를 할 수 있습니다.

## 동작 구조

```
사용자 브라우저 ──(HTML)──▶ 중계 서버 (Vercel, 토큰 보관) ──▶ GitHub 저장소 ──▶ GitHub Pages
관리자 브라우저 ──(로그인)─▶ 관리자 페이지 (중계 서버 /admin) ──▶ GitHub 저장소
```

- 브라우저에는 GitHub 토큰이 노출되지 않으며, Vercel 중계 서버(`relay/`)가 대신 커밋을 처리합니다.
- 관리자 페이지는 배포 페이지와 다른 도메인(중계 서버)에서 열려 로그인 쿠키를 안전하게 분리합니다.
- 번호는 `counter.json`으로 관리되어 여러 명이 동시에 배포해도 번호가 겹치지 않습니다.

## 운영 및 설정

- **편집기 · 번호 페이지**: `main` 브랜치에 반영되면 GitHub Pages에 자동 배포됩니다.
- **중계 서버 (`relay/`)**: Vercel 프로젝트(`Root Directory: relay`)로 자동 배포됩니다.

### Vercel 환경 변수

| 이름 | 내용 |
|---|---|
| `GITHUB_TOKEN` | Fine-grained 토큰 (`Shooy31/htmlviewer` 저장소, **Contents: Read and write**) |
| `EDIT_SECRET` | 덮어쓰기 키 및 관리자 로그인 쿠키 서명용 무작위 문자열 |
| `ADMIN_PASSWORD` | 관리자 페이지 로그인 비밀번호 |
| `ALLOWED_ORIGINS` | `https://shooy31.github.io` |
| `DEPLOY_CODE` | (선택) 설정 시 최초 배포할 때 입력해야 하는 참여 코드 |
| `MAX_BYTES` | (선택) 한 페이지 최대 크기 (기본 2MB) |

환경 변수를 변경하거나 토큰 만료로 교체한 뒤에는 Vercel에서 **Redeploy**해야 반영됩니다.

## 출처

이 프로젝트는 [yhk1m/htmlviewer](https://github.com/yhk1m/htmlviewer) (김용현)를 기반으로 개인 용도에 맞게 설정하여 운영합니다.
