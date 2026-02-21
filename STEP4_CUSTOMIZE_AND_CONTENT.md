# Jekyll 블로그 커스터마이징 및 콘텐츠 추가

## 왜 이 행위를 하는가?
- 블로그의 개성을 살리고, 방문자에게 더 나은 경험을 제공하기 위해 테마와 레이아웃을 커스터마이즈합니다.
- 샘플 포스트와 README를 추가해 실제 콘텐츠 작성과 프로젝트 소개가 가능하도록 합니다.

## 사용한 명령어 및 스킬

### 1. 테마 및 레이아웃 커스터마이징
- `_config.yml`에서 사이트 정보, 테마, 네비게이션 등 수정
- `/assets/css/style.scss` 파일을 생성하거나 수정해 CSS 커스터마이징
- `_layouts`, `_includes` 폴더의 HTML 파일을 수정해 구조/디자인 변경

### 2. 로컬에서 변경사항 미리보기
```sh
bundle exec jekyll serve
```
- 로컬 서버에서 실시간으로 블로그 디자인과 콘텐츠를 확인하며 수정 가능
- 기본 접속 주소: http://localhost:4000

### 3. 샘플 포스트 추가
```sh
cat > _posts/2026-02-22-sample-post.md <<EOF
---
title: "샘플 포스트"
date: 2026-02-22 12:00:00 +0900
categories: [sample, test]
---

이것은 Jekyll 블로그의 첫 번째 샘플 포스트입니다!
EOF
```
- `_posts` 폴더에 마크다운 형식의 샘플 포스트 추가

### 4. README 작성
```sh
cat > README.md <<EOF
# 나만의 Jekyll 블로그

이 저장소는 Jekyll과 GitHub Pages로 만든 개인 블로그입니다.
- RHEL 8.10 환경에서 Ruby, Jekyll, Bundler, libyaml 직접 설치 및 구성
- 테마, 레이아웃, 포스트 등 자유롭게 커스터마이징 가능

## 로컬 개발
```sh
bundle install
bundle exec jekyll serve
```

## 배포
GitHub Pages에 main 브랜치로 push하면 자동 배포됩니다.
EOF
```
- 프로젝트 및 개발/배포 방법을 안내하는 README 작성

---
이제 실제로 샘플 포스트와 README 파일을 추가하겠습니다.
