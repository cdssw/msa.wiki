시놀로지 ssh 접속후 docker사용시 sudo 안하도록 설정방법

sudo synogroup —add docker {username}

sudo chown root:docker /var/run/docker.sock

jenkins 컨테이너 내부에서 시놀로지 공유폴더 접근 설정

sudo chown -R 1000:1000 /volume1/docker/jenkins/

sudo chown -R 1000:1000 /var/run/docker.sock