# Jekyll 블로그 환경 구축 개요 및 명령어 정리

## 1. 개요
- **목적:** RHEL 8.10 환경에서 최신 Ruby와 Jekyll을 이용해 GitHub Pages용 개인 블로그를 구축합니다.
- **방향성:**
  - 시스템 기본 저장소에 없는 패키지는 소스 빌드로 직접 설치
  - 최신 Ruby 환경을 RVM으로 관리
  - Jekyll, Bundler 등 필수 gem을 최신 버전으로 설치
- **방법:**
  1. 시스템 패키지 및 개발 도구 설치
  2. RVM을 통한 Ruby 최신 버전 설치
  3. libyaml 등 필수 라이브러리 소스 설치
  4. Jekyll, Bundler 설치 및 블로그 프로젝트 초기화

## 2. 프로젝트 진행시 사용한 명령어

### 1단계: 시스템 패키지 설치 및 환경 준비
```sh
yum install -y ruby ruby-devel gcc make zlib-devel
```
- Ruby 및 개발 도구 설치 (기본 저장소 버전은 낮음)

### 2단계: RVM 설치 및 최신 Ruby 설치
```sh
yum remove -y ruby
curl -sSL https://rvm.io/mpapis.asc | gpg --import -
curl -sSL https://rvm.io/pkuczynski.asc | gpg --import -
curl -sSL https://get.rvm.io | bash -s stable
source /etc/profile.d/rvm.sh
rvm install 3.2.2
rvm use 3.2.2 --default
```
- RVM(Gem 관리 및 Ruby 버전 관리 도구) 설치
- Ruby 3.2.2 설치 및 기본 사용 설정

### 3단계: libyaml 소스 설치 (psych gem 의존성 해결)
```sh
curl -LO https://pyyaml.org/download/libyaml/yaml-0.2.5.tar.gz
tar -xzvf yaml-0.2.5.tar.gz
cd yaml-0.2.5
./configure --prefix=/usr/local
make
make install
cd ..
```
- libyaml-devel 패키지가 저장소에 없어 소스 빌드로 직접 설치

### 4단계: Ruby 재설치 (libyaml 연동)
```sh
rvm reinstall 3.2.2 --with-libyaml-dir=/usr/local --disable-binary
source /etc/profile.d/rvm.sh
rvm use 3.2.2 --default
```
- libyaml 연동을 위해 Ruby를 다시 빌드

### 5단계: Jekyll, Bundler, psych gem 설치
```sh
gem install psych
gem install jekyll bundler
```
- psych, Jekyll, Bundler gem 정상 설치

---
이후 Jekyll 블로그 프로젝트 초기화 및 GitHub Pages 연동을 진행합니다.
