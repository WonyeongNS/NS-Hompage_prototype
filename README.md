# Northern Spy Home

정적 HTML 홈페이지입니다. 빌드 과정이 없습니다.

```
index.html
css/style.css
fonts/            # Archivo (SIL OFL 1.1)
vercel.json
```

## 로컬 확인
```
python3 -m http.server 8000
```
브라우저에서 http://localhost:8000 을 엽니다.

## GitHub에 올리기
```
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<내-아이디>/<저장소-이름>.git
git push -u origin main
```
(GitHub 웹에서 "uploading an existing file"로 폴더 내용을 끌어다 놓아도 됩니다. 폴더 자체가 아니라 안의 파일들이 저장소 루트에 있어야 합니다.)

## Vercel에 배포
1. vercel.com → Add New → Project → GitHub 저장소 선택(Import)
2. Framework Preset: **Other**
3. Build Command, Output Directory는 비워 둠 (Root Directory는 `./`)
4. Deploy

## 참고
- 한글 폰트(Noto Sans KR)는 Google Fonts(fonts.gstatic.com)에서 불러옵니다.
- 포인트 색상은 css/style.css와 index.html의 `#FFD500`을 바꾸면 됩니다.
