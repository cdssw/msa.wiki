### 레드마인 docker 스크립트
   - docker-compose.yml 설정
```
version: '3'
services:
  redmine:
    container_name: redmine
    image: 'sameersbn/redmine:4.0.9'
    restart: always
    ports:
      - "35000:80"
    environment:
      - DB_ADAPTER=mysql2
      - DB_HOST=cdssw.duckdns.org
      - DB_PORT=3307
      - DB_NAME=redmine
      - DB_USER=DB계정
      - DB_PASS=DB비번
    volumes:
      - '/volume1/docker/redmine/data:/home/redmine/data'
```
   - run.sh 설정
```
#!/bin/sh
docker stop redmine || true && docker rm redmine || true
sudo docker-compose up -d --build
```

### 레드마인 재설치
   - 먼저 dbever를 통해서 redmine db를 백업받는다. 
   - ssh로 접속하여 volume1/docker/redmine로 이동한다.
   - data폴더의 files 폴더를 백업받는다
   - data폴더를 삭제 후 재생성한다.
   - 백업받은 files를 복구한다.
   - run.sh로 레드마인을 다시 실행한다.

### 레드마인 ckeditor 플러그인 설치
   - 현재(21.06.18기준) 레드마인 ckeditor 플러그인은 레드마인 4.1.x까지 지원한다고 되어 있다.
   - 도커 레지스트리에서 sameersbn/redmine:4.0.9 이미지를 다운받는다.
   - 레드마인 ckeditor 플러그인(버전: 1.2.3) 을 다운 받는다. [레드마인 ckedtor git](https://github.com/a-ono/redmine_ckeditor)
   - docker의 volume 연결된 /volume1/docker/redmine/data/plugin 폴더에 압축을 푼다.
   - docker exec -it redmine bash 로 도커로 접속
   - /home/redmine/data/plugins 폴더에서 위에서 압축푼 ckeditor 폴더를 /home/redmine/redmine/plugins 로 이동한다.
   - 이동된 폴더명은 redmine_ckeditor로 변경한다.
   - /home/redmine/redmine/plugins/redmine_ckeditor로 이동
   - bundle install --without development test 명령 실행 후 아래와 같이 나오면 정상
```
...
Using rbpdf 1.19.8
Using redcarpet 3.5.1
Using request_store 1.0.5
Using rich 1.4.8 from https://github.com/a-ono/rich.git (at 1.5.2@f5b5b07)
Using rmagick 2.16.0
Using roadie 3.5.1
Using roadie-rails 1.3.0
Using rouge 3.3.0
Using unicorn 5.8.0
Bundle complete! 36 Gemfile dependencies, 78 gems now installed.
Gems in the groups 'development' and 'test' were not installed.
Bundled gems are installed into `./vendor/bundle`
```
   - rake redmine:plugins:migrate RAILS_ENV=production 명령 실행 후 아래와 같이 나오면 정상
```
...
/home/redmine/data/tmp/bundle/ruby/2.4.0/gems/rake-13.0.3/lib/rake/backtrace.rb:16: warning: already initialized constant Rake::Backtrace::SUPPRESS_PATTERN
/var/lib/gems/2.4.0/gems/rake-13.0.3/lib/rake/backtrace.rb:16: warning: previous definition of SUPPRESS_PATTERN was here
/home/redmine/data/tmp/bundle/ruby/2.4.0/gems/rake-13.0.3/lib/rake.rb:70: warning: already initialized constant FileList
/var/lib/gems/2.4.0/gems/rake-13.0.3/lib/rake.rb:70: warning: previous definition of FileList was here
/home/redmine/data/tmp/bundle/ruby/2.4.0/gems/rake-13.0.3/lib/rake.rb:71: warning: already initialized constant RakeFileUtils
/var/lib/gems/2.4.0/gems/rake-13.0.3/lib/rake.rb:71: warning: previous definition of RakeFileUtils was here
```
   - docker에서 redmine을 종료 후 재시작 한다.
   - 관리에서 ckeditor를 선택하면 끝!