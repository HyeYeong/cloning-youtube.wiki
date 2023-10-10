1. node js?<br/>
node js 는 브라우저 밖에서 돌아가는 자바스크립트<br/>
크롬 v8자바스크립트 엔진으로 빌드된 자바스크립트 런타임<br/>

2. npm?<br/>
npm은 node js와 상호작용할 수 있게 해 줌<br/>
정말 많은 패키지가 있는데, 패키지 서로를 연결해주고 사용할 수 있게 해 줌<br/>
`--save-dev`<br/> 위 커멘드를 이용해 패키지를 설치하면, package.json애눈 devDependencies 안에 패키지가 기록된다. <br/>
devDependencies: babel같은 경우 개발자를 위한 것. 프로젝트 전체를 위한 것이 아님. 개발자가 개발을 원활하게 하기 위해 필요한 요소.<br/>
 dependencies: express는 서버를 돌려야 하는 거기 때문에 프로젝트를 사용하려면 필수적으로 필요한 요소임.<br/>

3. babel?<br/>
nodeJs도 이해할 수 있게 최신 자바스크립트 언어를 적절히 낮은 버전의 자바스크립트로 변환해줌<br/>
presets은 바벨이 이용하는 플러그인임.

4. nodemon<br/>
우리가 만든 파일이 수정될 때마다 계속 감시하면서 콘솔을 새로고침 해줌<br/>

5. express<br/>
client에서 request를 보낸 후 서버에서 response를 돌려줄 수 있는데, 끝내는 로직을 써주지 않으면 response는 영원히 끝나지 않는다.<br/>
강제로 리퀘스트를 끝낼 수 있는데 response가 가지고 있는 end()함수를 써 주면 그냥 끝내버릴 수 있다. 

5. express
서버란? 항상 켜져있는 컴퓨터임. 인터넷에 연결되어있는 컴퓨터. request와 listening을 하고있다.<br/>
서버와 상호작용하는 모든 request를 listening하고있다. 서버는 항상 유저의 응답을 기다리고있음.<br/>
포트는 컴퓨터 안에 여러개가 있는데, 문이나 창문같은거임. 보통 높은 숫자의 포트들은 비어있음<br/>
`app.listen(4000, handleListening)`

6. http<br/>
서버와 소통하는 방식<br/>
http request는 웹사이트에 접속하고, 서버에 정보를 보내는 방법. 우리가 요청을 하면 브라우저가 대신에 가져다줌
`ex.저 페이지 좀 갖다 줘. 뭐 좀 갖다줘`
클라이언트가 GET 메소드로 request 하면 서버에서는 response를 해 줘야 함.
- GET<br/>

7. middleware<br/>
all handler is all middleware. and this is controller<br/>
=> all **controller** is all **middleware**<br/>
express 환경에서 어떠한 함수가 next 를 호출한다면 이 함수는 미들웨어라는걸 의미함.<br/>
미들웨어는 작업을 다음 함수에게 넘기는 함수임. 응답하는 함수가 아니라.<br/>
`app.use()`는 글로벌 미들웨어를 만들 수 있게 해 줌! 어느 url에서도 작동할 수 있다!

8. router<br/>
url을 쉽게 관리할 수 있게 해줌<br/>
프로젝트를 만들기 전에 가장 먼저 할 일은, 데이터를 어떻게 사용할 것인가. 데이터는 어떤 종류인가<br/>
ex. 비디오, 유저가 이 비디오를 이용할 것이므로, 유저에 대한 데이터 -> 크게 이 두가지가 우리 프로젝트의 도메인이다. <br/>
/ -> home <br/>
/join -> Join <br/>
/login -> login<br/>
/search -> search<br/>

/users/:id -> see user's profile <br/>
/users/logout -> log out<br/>
/users/edit -> edit my profile <br/>
/users/delete -> delete mu ptofile<br/>

/videos/:id -> see video<br/>
/video/:id/edit -> edit video(only writer)<br/>
/video/:id/delete -> delete video(only writer)<br/>
/videos/upload -> upload video<br/>

라우터는 이렇게, 작업중인 주제를 기반으로 url을 그룹화해줌. 라우터는 URL을 그룹화해줌.