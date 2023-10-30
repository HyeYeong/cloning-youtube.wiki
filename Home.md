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

6. express
서버란? 항상 켜져있는 컴퓨터임. 인터넷에 연결되어있는 컴퓨터. request와 listening을 하고있다.<br/>
서버와 상호작용하는 모든 request를 listening하고있다. 서버는 항상 유저의 응답을 기다리고있음.<br/>
포트는 컴퓨터 안에 여러개가 있는데, 문이나 창문같은거임. 보통 높은 숫자의 포트들은 비어있음<br/>
`app.listen(4000, handleListening)`

7. http<br/>
서버와 소통하는 방식<br/>
http request는 웹사이트에 접속하고, 서버에 정보를 보내는 방법. 우리가 요청을 하면 브라우저가 대신에 가져다줌
`ex.저 페이지 좀 갖다 줘. 뭐 좀 갖다줘`
클라이언트가 GET 메소드로 request 하면 서버에서는 response를 해 줘야 함.
- GET<br/>

8. middleware<br/>
all handler is all middleware. and this is controller<br/>
=> all **controller** is all **middleware**<br/>
express 환경에서 어떠한 함수가 next 를 호출한다면 이 함수는 미들웨어라는걸 의미함.<br/>
미들웨어는 작업을 다음 함수에게 넘기는 함수임. 응답하는 함수가 아니라.<br/>
`app.use()`는 글로벌 미들웨어를 만들 수 있게 해 줌! 어느 url에서도 작동할 수 있다!

9. router<br/>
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

10. GET & POST <br/>
기본적으로 method는 GET임<br/>
GET과 함께<br/>
action="{URL}"을 하면 그 경로로 이동하면서 form속의 값을 파라미터를 통해 전달함.<br/>
예시로는, 검색창에 어떤 값을 넣고 검색하여 이동하는것이 있음<br/>
url의 파라미터로 이 값이 함께 나오게 됨. /example?title=first+movies 처럼<br/><br/>

POST는 url상의 파라미터는 보이지 않게 된다.<br/>
프론트 쪽에서 method="post"를 해준다고 끝이 아니고, 서버쪽에서 똑같이 POST로 받는 방법을 작성해줘야 한다.<br/>

11. mongoDB<br/>
mongoose를 통해서, 자바스크립트에서 mongoDB와 상호작용 할 수 있다.<br/>
많은 기업에서 사용중<br/>
<br/>
일반적으로 데이터베이스는 sql-based인데, mongoDB는 document-based이다.<br/>
sql-based는 행과 열로 이루어짐.<br/>
<br/><br/>
document-based 는 object로 생각함. json-like-document -> javascript를 이용해서 데이터를 읽고 수정하고 저장하기 쉬움.
<br/>
mongoose: nodejs와 mongoDB와의 다리가 되어줄 녀석. 자바스크립트로 적으면 mongoose가 mongoDB가 그 내용을 전달해줌<br/>
사용하기 전에 mongoDB가 잘 설치되어있는지 확인해주어야 함. `mongod`

설치하고, mongosh

데이터를 추가해준 후에, 터미널에서 mongosh로 실행.
```
show dbs
use {dataBaseName}
// use wetube
show collections
// db.users.find()
// ↓↓↓ result example ↓↓↓
// [
//   {
//     _id: ObjectId("653b1217fc4f93bbd056edef"),
//     email: 'he@he',
//     username: 'he',
//     password: 'hehe',
//     name: 'he',
//     location: 'hehe',
//     __v: 0
//   },
// ]
```

```
// db 지우는 법
db.videos.find()
db.videos.remove({})
```

collection? <br/>
document들의 묶음임.

12. model이란? 
mongoose에게 우리의 데이터가 어떻게 생겼는지 알려줄 필요가 있음. mongoose가 우리를 제대로 도와주게끔 하기 위해서 데이터의 타입을 지정해줘야함 
데이터의 타입이 모델임

13. callback, promise
callback은 자바스크립트에서 기다림을 표현하는 하나의 방법이다.<br/>
둘 다, 내게 무언가 발생한 다음(then), 어떤 것을 한다. 어떤 것들은 실행과 동시에 적용되지 않을 수도 있다. 잠시 기다림이 있은 후에 실행해야 할 수도 있다는 것.<br/>
이 때를 위해서 사용하는게 callback, promise 이다<br/>

- callback의 장점은, 에러들을 바로 볼 수 있다는 것. 추가적인 코드 없이 에러들을 바로 불러올 수 있다. <br/>
하지만, callback은... function안에 function을 적어야 되고, 가독성이 떨어지게 된다. <br/>

- Promise
await를 적으면 find는 더이상 내가 callback을 필요로 하지 않는다는 걸 알게 된다. <br/>
await가 붙어있으면, 아 자바스크립트가 뭔가를 기다리고 있구나. 라고 생각하면 됨.<br/>
promise에서는 에러의 표시를 위해서, try catch문을 이용한다.<br/>
<br/>
tips! form minLength, maxLength
minLength, maxLength는 프론트, 백엔드 둘 다 설정해줘야 한다. 이유는 프론트쪽에다가만 설장을 해 주면, 개발자 툴에서 input속성 속의 글자 제한을 없애고 데이터에 침입할 수 있게 된다. 반대로 백엔드에만 설정해주면 유저는 영문을 모른 채 폼이 전송되지 않는 상태를 겪게 된다.
<br/><br/>

14. mongoose의 middleware<br/>
documents에 무슨 일이 생기기 전이나 후에 middleware를 적용할 수 있다. (데이터를 save하기 전에 이것저것 원하는대로 가공이 필요할 때)<br/>
주의할 점은, 스키마가 생기기 전에 먼저 미들웨어를 만들어야 한다는 점이다. <br/>
mongoose의 middleware 는 this를 사용할 수 있는데, 이 this는 해당 document를 가리킨다.<br/>

15. State Codes<br/>
따로 처리를 하지 않으면, 어카운트 중복으로 계정등록이 되지 않았는데도 브라우저는 [이 로그인 정보를 저장할까요?] 라고 보여주게 된다. 
하지만 이건 우리가 원하지 않는것이다.<br/>
왜 이렇게 처리가 되냐하면, post요청이 200 ok 라고 브라우저에게 알려줘서 그렇고,<br/>
우리는 포스트 요청은 성공해서 렌더링은 성공했지만, 어카운트 등록은 성공하지 않았다 라고 state를 알려줘야 한다.<br/>
4xx대에서 시작하는건 클라이언트 측에서 발생하는 에러들임. 400을 사용해서 작업이 성공하지 못했다고 알려주기.<br/>
아주 쉽다. 
`res.status(400).render("join", { ... })`

원래같은 경우(200) 브라우저 히스토리에 저장해주지만, status 404 를 지정해줄 경우 404의 경우에는 저장을 해 주지 않는다. (유저들을 위해서도 좋다.)
브라우저는 상태코드를 보내지 않을 경우 우리가 에러 메시지를 출력해주고 있다는걸 모른다. 브라우저에게 상황을 알려줌.