## 서버 설치
1. Install Node.js(>= 4.0.0) and NPM, PM2
2. git clone https://github.com/wafflestudio/Siksha-Server.git
3. cd Siksha-Server
4. npm install


## 서버 실행
프로젝트 root 폴더에서 sh ./start.sh를 실행


## 서버 운영
### primary server(와플스튜디오 linode 서버)
* 현재 node.js(v0.12.7, v4.0.0)에서 운영하고 있습니다. 현재 node.js의 버전이 v5.4.0까지 나온 관계로, 버전 업그레이드와 그에 맞춘 서버 코드의 업그레이드가 필요합니다. 이용 중인 node.js 버전이 두 개인 이유는 현재 siksha-old라는 프로세스 명의 서버와 siksha라는 프로세스명의 서버, 총 2개의 서버가 운영 중이기 때문입니다.
* siksha-old는 식샤 ios가 이용하는 서버이며, siksha는 식샤 android가 이용중인 서버입니다. siksha-old는 sails라는 웹 프레임워크를 사용해서 개발했고, 이후에 이전 개발자가 sails 대신 express를 웹 프레임워크로 이용하게 되면서 다시 서버 코드를 짜게 되는 바람에 서버가 분리되게 되었습니다. 두 서버 모두 내용은 비슷하지만, api 주소와 이용하고 있는 포트 등 몇 가지 사항이 다릅니다. 이후에 맡을 개발팀이 이 두 서버를 통합하여 한 서버에서 api versioning을 해줬으면 좋겠습니다.
* pm2를 이용하여 서버 프로세스를 일종의 daemon process로 운영하고 있습니다. 'pm2 list' 명령어를 이용하여 현재 운영중인 서버 프로세스를 볼 수 있습니다.
* 서버 계정 정보는 와플스튜디오 드랍박스 공유 폴더의 식샤 폴더 내에 파일로 저장해놓았습니다.
* siksha-old와 siksha는 node-cron 모듈을 통해서 일정한 시각에 매일 식단 crawling을 합니다. siksha-old는 하루에 1번씩 식단을 crawling하며, siksha는 하루에 3번씩 식단을 crawling합니다. 또한 siksha는 매주 월요일 아침, 수의대 사이트에 금주 식단이 갱신되면 또 crawling합니다.
* crawling을 통해 가져오는 식단 정보는 현재 json으로 저장되어서, 앱에 전달할 때 json 파일을 서버가 읽어서 그대로 화면에 뿌려주는 방식으로 제공되고 있는데, 이 과정에서 db에 저장하고, db에서 식단 정보를 호출하는 방식으로 구현한다면 더욱 좋을 것 같습니다. 


### secondary server
- primary 서버에 문제가 생길 것을 대비해 secondary 서버를 두었습니다. 앱은 primary 서버에 먼저 요청을 넣은 뒤, 서버의 응답이 올바르지 않으면 secondary 서버에 요청을 넣게 됩니다.
- secondary 서버는 현재 이전 개발자의 개인 서버를 이용하고 있습니다. 이후에 맡을 개발팀이 새로운 secondary 서버를 찾아 이용했으면 좋겠습니다. 개인 서버 마련이 힘들다면, 와플 dev 서버를 이용해도 괜찮을 것 같습니다.


## 서버 api routing
* siksha-old는 프로젝트 root 폴더에서 config/routes.js 참고
* siksha는 프로젝트 root 폴더에서 routes/index.js를 참고


## 앞으로 해야할 일
* siksha-old와 siksha 통합
* 서버 업그레이드 시 version 명시
* secondary 서버 마련


## 식샤 server 초기 개발진
[Gyu Kang](https://github.com/kanggyu94)