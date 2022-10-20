### react localhost 테스트 방법
   - http://locahost:3000 으로 휴대폰으로 접속하면 됨
   - 크롬은 문제가 없음
   - 사파리는 자동으로 https로 리디렉션 처리됨.
   - 따라서 ngrok를 설치한다. npm install -g ngrok
   - npm start를 통해서 웹사이트를 띄운다.
   - 터미널에서 ngrok http localhost:3000 을 실행한다.
   - ngrok에서 만들어진 https domain주소로 사파리에서 접속한다.

### 깃헙에서 git-receive-pack not permitted 에러가 발생하면서 push가 안되는 증상
   - 보안정책 변경으로 [https://curryyou.tistory.com/344](https://curryyou.tistory.com/344) 이 내용 참고하여 토큰으로 로그인 해야함
   - 깃헙에서 리파지토리 가져올때 아이디를 넣고 패스워드를 위에서 생성한 토큰으로 넣어야 됨

### 시놀로지 인증서 갱신이 안되는 경우
   - 제어판 → 보안 → 인증서에서 시스템 기본설정을 synology.me로 옮겼다가 다시 원래 dns인증서로 옮기면 적용된다.

### 시놀로지 재부팅시 아래의 명령어를 실행해야 함
   - sudo chown root:docker /var/run/docker.sock
   - sudo chmod 666 /var/run/docker.sock

### 시놀로지 ssh 접속후 docker사용시 sudo 안하도록 설정방법
   - sudo synogroup —add docker {username}
   - sudo chown root:docker /var/run/docker.sock
   - sudo chmod 666 /var/run/docker.sock
   - docker network create eureka-network

### jenkins 컨테이너 내부에서 시놀로지 공유폴더 접근 설정
   - sudo chown -R 1000:1000 /volume1/docker/
   - sudo chown -R 1000:1000 /var/run/docker.sock

### Nas Docker에서 젠킨스 띄우기
   - sudo docker run -d -p 9999:8080 -p 50000:50000 -e TZ=Asia/Seoul -v $(which docker):/usr/bin/docker -v /var/run/docker.sock:/var/run/docker.sock -v /volume1/docker/:/volume1/docker/ --name jenkins jenkins/jenkins
   - npm 설치
   - sudo docker exec -it -u root jenkins bash로 접속
   - curl -sL https://deb.nodesource.com/setup_12.x | bash -
   - 젠킨스 NodeJs 플러그인 설치
   - global tool configuration - NodeJs 추가 name: node, installation directory : /usr/bin 으로 설정 * auto install은 하지 않음


### Docker에 kafka 띄우기
bash
```
docker-compose -f docker-compose.yml up -d
```
docker-compose.yml
```
version: '2'
services:
  jenkins:
    image: 'jenkins/jenkins'
    container_name: 'jenkins'
    ports:
      - '9999:8080'
      - '50000:50000'
    expose:
      - '8080'
      - '50000'
    volumes:
      - '/usr/local/bin/docker:/usr/bin/docker'
      - '/var/run/docker.sock:/var/run/docker.sock'
      - '/volume1/docker/:/volume1/docker/'
    environment:
      TZ: "Asia/Seoul"
```
sudo docker-compose up -d

### Nas Docker에서 이미지서버 띄우기
   - sudo docker run -d -p 8100:80 -v /volume1/docker/file:/volume1/docker/file -v /volume1/docker/dev/img-server:/etc/nginx/conf.d:ro --name img-server nginx:latest
   - 도커 접속 : docker exec -it 0b7a572905f4 /bin/bash

### Jenkins 등록
   - global tool configuration
     1. JDK 추가 
        * name : jdk1.8 
        * version 선택 
        * oracle id/pw 추가 
   
     2. Git 추가 
        * Name : GitHub 
        * Install automatically 체크 

     3. Maven 추가 
        * Name : Maven 3.6.3 
        * Install automatically 체크 
        * Install from Apache 에서 3.6.3 선택 
   
     4. Credentials 
        * Add Domain 에서 dev 추가 
        * 추가된 Domain 선택 후 Add Credentials 선택 
        * Username with password 
        * Global 
        * Username & Password : github 계정 
        * ID : 계정 이름
        * 추가
	  
     5. 새로운 Item 추가
        * Git 주소 추가 및 계정 설정
        * Branch 선택
        * 빌드 유발 -> GitHub Hook trigger for GITScm polling 체크
        * Build  
          Add build step -> Invoke top-level Maven targets  
	  Maven 3.6.3 선택  
	  Goals : package  
	  Properties: jasypt.encryptor.password={password}<br>  
	  Add build step -> Execute shell 선택<br>
          + 생성된 jar를 배포 위치로 옮김<br>
	  cp /var/jenkins_home/workspace/authorization-server/target/authorization-server-0.0.1-SNAPSHOT.jar /volume1/jenkins/authorization-server<br>
          + 기존에 실행되던 컨테이너 종료 및 컨테이너/이미지 제거<br>
          docker stop authorization-server || true && docker rm authorization-server || true<br>
          + 도커 이미지 생성<br>
          docker build -t authorization-server /volume1/jenkins/authorization-server<br>
          + 컨테이너 실행  
          docker run --name authorization-server -d -p 8095:8095 authorization-server:latest<br>
    	  + 컨테이너 실행  
          docker run --name api-gateway —-network eureka-network -d -p 8095:8095 authorization-server:latest<br>

       6. 새탭 추가
          - dev list 탭으로 추가  
           [보기 수정] -> 작업필터 에서 authorization-server 선택

       7. 새로운 Item 추가 pipeline 추가 (프리스타일 말고 pipeline으로 등록시 아래와 같이 등록한다.)
          pipeline 스크립트에 아래와 같이 추가한다.
```
pipeline {
    agent any
    tools {
        maven 'Maven 3.6.3' 
    }
    stages {
    	stage('parameter check') {
    	    steps
    		{
    			 echo "Current workspace : ${workspace}"
    			 sh 'mvn -version'
    		}
    	}
        stage('clone project') {
            steps {
                git branch: 'master',
                credentialsId: 'GitHub',
                url: 'https://github.com/cdssw/meet.git'
            }
    	}
    	stage('build') {
            steps {
            	sh 'mvn clean package -Djasypt.encryptor.password={password}'
            }
        }
        stage('deploy') {
            steps {
            	sh 'cp /var/jenkins_home/workspace/meet-service/target/meet-*-SNAPSHOT.jar /volume1/docker/dev/meet-service'
            	sh 'docker stop meet-service || true && docker rm meet-service || true && docker rmi meet-service || true'
            	sh 'docker build -t meet-service /volume1/docker/dev/meet-service'
            	sh 'docker run --name meet-service --network eureka-network -d -p 10000:10000 meet-service:latest'
            	sh 'docker network connect kafka_default meet-service'
            }
        }
    }
    post { 
        always { 
            cleanWs()
        }
    }
}
```