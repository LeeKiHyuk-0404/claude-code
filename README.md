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
