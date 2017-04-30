# 2013041007 함성준 WelCome to My WIKI!

WIKI 페이지에서는 각 페이지에 대한 자세한 설명을 하도록 하겠습니다.

## 기능 정리 , 출처 , 히스토리에 대해서...

### Polynote의 기능들 :

* 하늘색 배경색을 기반으로 하여 시각적인 편안함과 상쾌한 기분이 들게 하였습니다.
* 작성된 노트를 데이터베이스에 저장하고 필요할때 다시 볼 수 있습니다.
* 노트를 작성하여 데이터 베이스에 저장 할 수 있습니다.
* 달력 컴포넌트를 통해 스케줄 관리가 용이합니다.
* 타이머 컴포넌트를 통해 시간적인 일을 할때 용이합니다.
* 구글검색 컴포넌트를 통해 필요한 정보를 빠르게 얻을 수 있습니다.
* 날씨 컴포넌트를 통해 한 주간의 날씨를 바로 파악 할 수 있습니다.
* 오디오 컴포넌트를 통해 음악감상이 가능합니다.
* 구글맵 컴포넌트를 통해 세계지리를 둘러볼 수 있습니다.

### 1. 노트 출력 페이지
 <a href="http://tinypic.com?ref=2qxpd1h" target="_blank"><img src="http://i65.tinypic.com/2qxpd1h.png" border="0" alt="Image and video hosting by TinyPic"></a>

설명 : 노트를 데이터베이스에 저장한 후 다시 불러오는 페이지입니다. 구현하는 알고리즘과 개념은 [inureyes]의 GitHub Repository에서 많은 참조를 하였습니다. 여기서는 유저가 직접 이벤트를 발생시킬 무언가는 없습니다. 단순히 작성했던 내용들을 확인 할 수 있는 공간이고
한번 작성하고 SAVE하게 되면 하나의 텍스트 페이퍼가 생겨나서 그 안에 내용이 담겨서 출력됩니다.
사용한 Base DB는 Sqlite입니다. 해당 어플리케이션을 사용하는 유저의 규모가 거의 극소수라고 말할 수 있고 공적인 데이터를 저장한다거나 앱 자체가 DB에게 많은 기능을 사용하도록 요하는 프로그램이 아닙니다. 용량도 가볍고 사용하기 위해 설정해야 할 것도 거의 없기때문에 간편하게 이용할 수 있었습니다. 

### 2. 노트를 작성하는 페이지
<a href="http://tinypic.com?ref=23jk281" target="_blank"><img src="http://i64.tinypic.com/23jk281.png" border="0" alt="Image and video hosting by TinyPic"></a>
설명 : 에디터 컴포넌트를 통해 작성하고자 하는 노트를 작성할 수 있는 페이지 입니다. 에디터 컴포넌트 출처는 WebComponents.org / medium-editor입니다. 폴리머 기반으로 미리 제작된 Component여서 단순 import 선언만으로 쉽게 이용 가능했습니다. 여기서는 "Type your text"라는 회색글씨쯤에 커서를 올려서 클릭하면 유저가 스스로 타이핑할 수 있습니다. 이후 해당 내용은 SAVE를 통해서 "DB에 저장 할 준비
 하게 해!"라는 이벤트를 발생시키고 form형태로 데이터가 전달되어 DB의 하나의 content로 저장되게 됩니다. 

### 3. 달력 페이지
<a href="http://tinypic.com?ref=ncz5sh" target="_blank"><img src="http://i67.tinypic.com/ncz5sh.png" border="0" alt="Image and video hosting by TinyPic"></a>
설명 : 달력 컴포넌트를 통해 날짜 확인과 자기 스케줄을 관리할 수 있습니다. 출처는 WebComponent.org - Calendar검색을 통해 미리 제작된 컴포넌트를 확보 하였고 단순 선언으로 바로 이용 할 수 있었습니다. 진한 파랑색의 년도를 클릭하면 년도를 선택할 수가 있습니다. 그 밑의 요일 , 월 ,일 텍스트를 클릭하면 다시 원래의 달력이 나옵니다. 달력에서 양쪽 화살표를 누르면 월간 이동이 가능합니다.
 

### 4. 타이머 페이지
<a href="http://tinypic.com?ref=2d9zrjq" target="_blank"><img src="http://i64.tinypic.com/2d9zrjq.png" border="0" alt="Image and video hosting by TinyPic"></a>
설명 : 타이머 컴포넌트입니다. 이 컴포넌트 또한 출처는 위와 같습니다. Start버튼을 누르면 1초단위로 타이머가 작동합니다. Stop을 누르면 타이머의 작동이 멈추게 됩니다. Reset버튼을 누르면 타이머의 숫자가 00 : 00 : 00 으로 다시 초기화 되어서 사용 할 수 있습니다.

### 5. 다이렉트 구글 서치 페이지
<a href="http://tinypic.com?ref=xn93q0" target="_blank"><img src="http://i68.tinypic.com/xn93q0.png" border="0" alt="Image and video hosting by TinyPic"></a>
설명 : 구글 페이지랑 연동되어 있는 검색페이지 입니다. 구글 검색임을 바로 알 수 있도록 검색바옆에 구글 로고를 동반하여 유저입장에서 바로 이해가 되기 쉽게 해두었습니다. 검색할 내용을 박스안에 쓰고 버튼을 누르게 되면 해당내용은 구글에서 검색한 것과 동일하게 작동하게 됩니다.

### 6. 날씨 페이지
<a href="http://tinypic.com?ref=dqpfs" target="_blank"><img src="http://i67.tinypic.com/dqpfs.png" border="0" alt="Image and video hosting by TinyPic"></a>
설명 : 날씨 컴포넌트를 통해서 한주간의 날씨를 살펴 볼 수 있습니다. 페이퍼디자인으로 디자인이 매우 훌륭하고 기상확인도 쉽게 가능합니다. 또 간단한 소스 조작으로 현재 살고있는 도시뿐만 아니라 자신의 위치에 대한 기상정보도 쉽게 확인 가능합니다.
<div class="card">

      <paper-weather location="Ansan, KR"></paper-weather>

    </div>
폴리머 뷰페이지 상의 개발자가 직접 작성한 코드입니다. 현재 Ansan , KR로 되어 있어 한국 , 안산의 기상을 확인 할 수 있는 것입니다.
이사를 간다거나 자기가 이쪽에서 오래 살게 될거 같다 하면 이 부분만 수정해주면됩니다. 출처는 위와 같고
paper-weather로 검색하면됩니다.

### 7. 오디오 페이지
<a href="http://tinypic.com?ref=2jezjmv" target="_blank"><img src="http://i67.tinypic.com/2jezjmv.png" border="0" alt="Image and video hosting by TinyPic"></a>
설명 : 오디오 플레이어 컴포넌트를 통해서 음악 감상을 할 수 있습니다. 사용법은 매우 간단합니다. 오디오 플레이어의 좌측 재생버튼을 클릭하면 음악이 재생됩니다. 음악의 시작과 함께 진행률 바도 오른쪽 끝을 향해가기 때문에 진행률 확인도 가능하고 필요하다면 진행바의 뒷부분을 클릭하거나 더 앞부분을 클릭해서 듣고싶은 부분으로 바로 건너뛰는것도 가능합니다.
다른 음악이 듣고 싶다거나 음악을 추가하고 싶으면 해당 페이지에 써져 있는 번호로 연락을 하시면 도와드리겠습니다.
출처는 위와 같고 paper-audio-player를 검색하시면 됩니다.

### 8. 지구촌 페이지
<a href="http://tinypic.com?ref=70xovb" target="_blank"><img src="http://i66.tinypic.com/70xovb.png" border="0" alt="Image and video hosting by TinyPic"></a>
설명 : 구글맵 컴포넌트를 통해서 지구촌을 둘러 볼 수 있습니다. 구글사에서 미리 제작해둔 폴리머 컴포넌트로 퀄리티가 매우 우수합니다.
이 컨텐츠를 사용하기 위해서는 구글측에서 주는 API_KEY를 받아야만 컴포넌트 사용이 가능했습니다. 혹시 왜 컴포넌트 사용이 안되는지 모르고 있었다면 API_KEY에 대한 정보를 알아보시기 바랍니다. 해당 지도는 Draggable 상태기 때문에 필요하다면 계속 옮겨다닐 수 있고 위성 , 지도 모드 둘다 존재해서 위성모드를 클릭하면 지형까지 확인 가능합니다. +- 버튼을 통해서 확대 또는 축소도 가능해서 UI가 매우 훌륭하게 제작되어 있습니다.

P.s 처음엔 리액트가 쉽고 좋다고 해서 정말 그런가 보다 해서 어플리케이션의 프론트를 React로 하려 했는데 도통 어려웠습니다. 사실 교수

님께서 Polymer를 예제로 소스를 짜주시니까 보고 따라오기가 정말 쉬웠습니다. 또 Polymer라이브러리를 사용해보니 제가 실제로 코딩한 부분

이 있나 싶을 정도로 install하고 가져다 쓰고 install하고 가져다 쓰고의 반복이었습니다. 원래 기능들 추가 할때 Game-Snake라는 컴포넌

트도 추가하려고 했었는데 이거는 게임 외견은 출력이 되는데 실행이 어떻게 조작해줘도 되지를 않아서 그냥 빼버렸습니다.

그리고 너무 흰색 바탕으로 하면 심심할거 같아서 Top Bar의 색은 붉은색으로 하고 컨텐트 Wrapper 배경색은 푸른색으로 주었습니다.

마치 애국심을 상징하는 것 같군요;

Polymer 컴포넌트 계속 뒤지다 보니 Bower Component를 디자인 컴포넌트 상자처럼 만들어둔게 많았습니다 대표적으로

**"Material Design"** 아직 평소 인터넷 상에서 저희가 보는 웹디자인은 이런 현대적인 디자인을 사용하고 있는것 같진 않은데

종종 이 디자인을 사용한 페이지가 있었습니다. 매우 보기에 깔끔했습니다. 이번에 프로젝트 하면서 웹디자인에 대한 흥미가 좀 생겼고

처음에 수업내용 들으면서 하나씩 해볼때는 이거 진짜 완성은 할 수 있을까 걱정이 많았는데 이미 구현되어 있는 것들을 레고처럼 조립하는

정도가 되더군요 점점 **HTML import**가 정말 강력한 기능인것 같습니다. 그리고 마지막으로 패키징에 대해서

써보려고 합니다. electron을 통해서 패키징을 했는데 제 패키징 방식은 완전 오픈형입니다. asar형태로 패키징하면 읽기 전용으로 됩니다. electron-packager를 통해서 명령하나만으로

패키징이 끝났는데 자꾸만 Sqlite3의 Node_Module이 없다고 고집을 부리면서 패키징 못하겠다고 난리였습니다.

해결방법은 말 그대로 노드 모듈을 추가해줌으로써 패키징 가능하게 만드는 것이었는데 해결하는데 참조한 사이트는

**https://discuss.atom.io/t/sqlite3-cannot-find-node-sqlite3-node-question/16530 **이곳입니다. 기존의 Sqlite3는 노드모듈에서 지워

내버리고 먼저 windows - build - tool을 설치하고 .. eletron-rebuild 설치하고 .. 다시 sqlite 설치하고... CMD에서 npm run rebuild

명령 주면 실제로 Sqlite3 node_module 파일을 만들어 주더군요! 무사히 electron에서도 파일을 읽어오는데 성공하고 패키징은 무난 했습니

다. 지금에서야 이렇게 간단하게 쓰지만 이거 해결하려고 한두시간정도 구글에서 수소문하고 다녔습니다.

참 그리고 패키징된 파일리스트는 git에 푸시하지 못하고 Slack에서 압축된 형태로 올려드렸습니다.

저번에 force push하다가 지난 기록들 다 지워져서 피눈물을 한번 흘려서이기도 하고 패키징된 어플은 push

하면 지금 자꾸 특정파일에 Unable to access오류가 나서 온전하게 푸시하기도 힘든 상태입니다. 

패키징된 파일의 사용은 압축을 해제하신후 electron 아이콘의 MyApp을 더블클릭을 하시면 웹앱이 실행이 됩니다.

이후 인터넷 주소창에 http://localhost:3000이라고 입력해주면 사용하실 수 있습니다. 아 그리고 진짜 마지막으로 간혹 EADDRINUSE::3000

오류가 날 수 있는데 말 그래도 해당 포트를 사용하고 있다는 뜻입니다. 즉 이미 웹앱을 실행시켜준걸 잊어버리고 다시 실행시킨 경우죠!

이미 실행되어 있으니 해당포트주소를 치고 들어가면 이미 실행되어 있으니 바로 사용할 수 있습니다. 포트를 다시 클린하게 만들어 주고 

싶다면 Ctrl + Alt + Delete를 통해서 작업관리자의 프로세스 상에서 electron이라 되어 있는 부분을 프로세스 끝내기를 한다던가

CMD 상에서 taskkill 명령어를 사용할 수 있습니다. [taskkill /f /pid 프로세스 아이디(<-3000번을 쓰니 3000이라고 쓰면되겠죠)]

⋇Note-App Total flow
-Used FrameWork
1) Front :: Polymer 2) Back :: Express 3) DB :: SQLite

1. Cmd창에서 Node app.js 명령어를 통해 이제는 단순 로컬 브라우저 상이 아닌 서버와 통신할 수 있는 상태로 실행한다. 그다음 index.html의 href = My-App.html페이지를 통해 개발자가 따로 개발해 두었던 Polymer Library 기반 Frontend Page에 접근한다. 사용자는 여기서 입출력을 통해 어플리케이션과 상호작용 할 수 있다. NoteApp 프론트 페이지와 서버가 통신할 수 있게 하는 로직은 Express Backend가 route라는 개념을 통해 제공한다. Write-view에서 구현되어 있는 편집기에 내용을 작성하고 Save버튼을 누르게 되면 내용과 Save를 클릭한 이벤트가 <form>태그를 통해 묶음으로 전달되고 Save클릭 이벤트는 내용을 데이터베이스 상에 전달하겠다는 명령으로 받아들여지고 작성된 내용은 content라는 변수상에 들어가 DB내에 존재하게 된다.(by rest_api.js write) 하나의 노트를 작성하고 제출 할 때마다 DB에 기록이 되고 다시 새로 기록할 수 있는 노트를 갖게 되는 이유를 살펴보면 <form>형태의 묶음으로 입력을 전달할 때 action이라는 Request URL = /api/add를 호출하게 되는데 이때 app.js에서는 api = new rest_api()라는 하나의 라우터 객체가 생성하게 하여 계속해서 DB상에 기록할 수 있게 되고 온전히 write request가 이루어지면 write-view페이지의 window.location.href = '/'; 문장을 통해 처음 아무것도 기록되어 있지않은 새창을 띄우게 하여 새로 기록할 수 있는 노 트를 가지게 된다. 라우팅개념인 rest_api.js가 write-view와 DB간의 통신통로 역할을 한다는 것을 알아두어야 하겠다. 
2. 이번엔 Memories-view가 Write-view에서 Save를 누를 때 갱신되는 원리를 살펴보도록 한다. Save버튼을 누르게 되면 <form>태그 내의 method = post도 같이 전달이 되는데 이것은 Memories-view에서 app.js에게 Request URL = /api/list를 호출하게 하여 라우터 rest-api.js 상에서 list메소드를 통해 배열하나를 생성하여 DB의 내용각각의 ID 1개씩을 Push를 통해 담아 하나의 Paper당 한 ID의 content를 표시하게 한다.    