# Blind Touch 홈페이지

시각장애인 미술 인터랙션 프로젝트(SKKU) 홈페이지 — GitHub Pages 배포용 빌드입니다.

## 깃허브에 올리고 공개하는 방법

### 1. 새 저장소 만들기
1. https://github.com/new 접속
2. Repository name: **blind-touch** (반드시 이 이름이어야 경로가 맞습니다)
3. Public 선택 → **Create repository**

### 2. 파일 업로드
가장 쉬운 방법 — 웹에서 드래그 앤 드롭:
1. 방금 만든 저장소 페이지에서 **uploading an existing file** 클릭
2. 이 폴더 안의 모든 파일과 폴더(`index.html`, `404.html`, `static` 폴더, `.nojekyll`, `.github` 폴더 등)를 통째로 드래그해서 업로드
   - `.nojekyll`처럼 점(.)으로 시작하는 파일은 폴더 보기에서 안 보일 수 있으니, 압축을 풀고 "전체 선택"으로 끌어다 놓으세요.
3. 하단의 **Commit changes** 클릭

(Git을 사용하실 수 있다면 터미널에서:)
```bash
git init
git add -A
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/[내아이디]/blind-touch.git
git push -u origin main
```

### 3. GitHub Pages 켜기
1. 저장소 페이지 → **Settings** → 좌측 메뉴 **Pages**
2. **Build and deployment** → Source를 **GitHub Actions**로 선택
   - 저장소에 이미 `.github/workflows/deploy.yml`이 포함되어 있어서, push할 때마다 자동으로 배포됩니다.
3. 1~2분 기다리면 상단에 다음과 같은 주소가 나타납니다:
   **https://[내아이디].github.io/blind-touch/**

### 4. 확인
위 주소로 접속하면 홈페이지가 바로 보입니다. (로컬에서처럼 더블클릭할 필요 없이, 깃허브 서버가 호스팅해주기 때문에 정상적으로 보입니다.)

## 주의사항
- 저장소 이름을 `blind-touch`가 아닌 다른 이름으로 만들면 화면이 안 보입니다. 파일 안의 경로가 `/blind-touch/...`로 고정되어 있기 때문입니다. 다른 이름을 쓰고 싶다면 알려주시면 경로를 다시 맞춰드립니다.
- 이 사이트는 React Router(`BrowserRouter`)를 사용하므로 `404.html`을 `index.html`과 동일하게 넣어두었습니다 — 이게 있어야 새로고침이나 직접 링크 접속 시에도 정상 작동합니다.
