# GitHub Pages 배포 설정 및 연동

## 왜 이 행위를 하는가?
- Jekyll로 만든 블로그를 GitHub Pages에 배포하면, 별도의 서버 없이도 무료로 웹사이트를 운영할 수 있습니다.
- GitHub 저장소에 push만 하면 자동으로 최신 블로그가 배포되어 관리가 매우 편리합니다.
- 오픈소스 테마, 플러그인, 커스텀 도메인 등 다양한 확장성을 쉽게 활용할 수 있습니다.

## 사용한 명령어 및 스킬

### 1. Git 저장소 초기화 및 첫 커밋
```sh
git init
git add .
git commit -m "Initialize Jekyll blog"
```
- 현재 디렉터리를 Git 저장소로 초기화
- Jekyll 프로젝트 전체를 첫 커밋으로 저장

### 2. GitHub 원격 저장소 연결
```sh
git remote add origin https://github.com/사용자명/저장소명.git
```
- GitHub에 새 저장소를 만들고, 원격 저장소로 연결
- (사용자명/저장소명 부분은 본인 계정에 맞게 수정)

### 3. GitHub Pages 브랜치로 푸시
```sh
git branch -M main
git push -u origin main
```
- 기본 브랜치를 main으로 변경 후, 원격 저장소에 푸시

### 4. GitHub Pages 설정
- GitHub 저장소 > Settings > Pages 메뉴에서 배포 브랜치(main)와 경로(/root) 선택
- 저장 후, 제공되는 URL로 블로그 접속 가능

---
이제 테마 커스터마이징 및 샘플 포스트 추가를 이어서 진행합니다.
