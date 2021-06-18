### 레드마인 재설치
   - 먼저 dbever를 통해서 redmine db를 백업받는다. 
   - ssh로 접속하여 volume1/docker/redmine로 이동한다.
   - data폴더의 files 폴더를 백업받는다
   - data폴더를 삭제 후 재생성한다.
   - 백업받은 files를 복구한다.
   - run.sh로 레드마인을 다시 실행한다.