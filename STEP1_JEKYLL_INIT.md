# Jekyll 블로그 프로젝트 초기화

## 목적
- Jekyll 기반의 개인 블로그 프로젝트를 현재 디렉터리에 생성하여, GitHub Pages에 바로 배포할 수 있는 구조를 갖춘다.

## 사용한 명령어 및 스킬

### 1. Jekyll 블로그 프로젝트 생성
```sh
jekyll new . --force
```
- 현재 디렉터리에 Jekyll 블로그 기본 구조를 생성
- 기존 파일이 있어도 강제로 덮어씀(`--force`)
- Gemfile, _config.yml, _posts, index.md 등 필수 파일 자동 생성

### 2. 의존성 자동 설치
- 명령 실행 시 Bundler가 자동으로 필요한 gem(테마, 플러그인 등)을 설치
- `bundle install`이 자동으로 실행되어 환경이 바로 준비됨

---
이제 GitHub Pages 배포 설정 및 테마 커스터마이징을 이어서 진행합니다.
