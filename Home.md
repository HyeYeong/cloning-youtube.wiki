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