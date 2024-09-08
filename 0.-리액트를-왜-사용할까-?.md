> 리액트란 ? 

사용자 인터페이스 구축을 위한 자바스크립트 `라이브러리` 

<br/>

> 왜 사용할까 ?

ex. 넷플릭스 : 부드러운 전환(smooth transition), 즉각적, 새 페이지가 로딩되는 느낌X

- 리액트는 자바스크립트 라이브러리라서 브라우저의 자바스크립트를 이용해 웹페이지와 페이지에 표시되는 사용자 인터페이스를 재로딩없이 업데이트 한다. <br/>
&rarr; 이게 가능한 이유는 자바스크립트가 웹사이트의 백그라운드에서 실행되며, 로딩이 완료된 페이지를  읽고 조작할 수 있기 때문이다. <br/> 
(fetches data without reloading or leaving the page)

- 근데 왜 자바스크림트로 "만" 개발하지 않는 것일까  ? <br/>
&rarr; 할게 많고 불편해서 <br/> 
리액트의 큰 특징 중 하나가 HTML과 자바스크립트 코드를 섞어 쓸 수 있다는 점이다. (동적코드가 HTML 코드에 섞여 있음)  <br/>
  조건, 목표상태, 상태변경 조건 정의하면 UI 업데이트를 알아서 해준다.  (리액트 내부에서 자바스크립트로 UI를 업데이트 하는 것) 

| react | vanilla js |
| -- | -- |
| 선언형 (declarative)| 명령형(imperative) | 
| 💡 목표로하는 UI 상태를 정의할 뿐, 거쳐야 할 단계를 정의하지 않음. 리액트가 과정을 알아서 파악하여 필요한 단계를 수행 (조건 / 목표상태 / 상태변경조건)| 목표가 아니라 거쳐야 할 단계를 정의 | 

<br/>

> 리액트 프로젝트에 별도의 초기설정이 필요한 이유는 ? 

JSX로 작성되기 때문에 변환이 필요하다. 

<br/>

## 리액트의 동작방식 

> public/index.html

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <link rel="icon" type="image/svg+xml" href="/vite.svg" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>React Essentials</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/index.jsx"></script>
  </body>
</html>

```

body 섹션에 id="root"인 div 태그만 포함되어 있다. <br/>
그 이유는 리액트 앱에서는 html이 아니라 React가 사용자 인터페이스를 모두 렌더링하기 때문이다. 

<br/>

> src/index.js

```javascript
import ReactDOM from "react-dom/client";

import App from "./App.jsx";
import "./index.css";

const entryPoint = document.getElementById("root");
ReactDOM.createRoot(entryPoint).render(<App />);
```

본격적인 내용은 사실 이 파일에서부터 시작한다. <br/>
`document.getElementById("root")` 코드로 root가 id인 div를 선택하여 (index.html 파일의 `<div id="root"></div>`) 그 내용을 제어하는 것이다. 

<br/>

> src/App.jsx

```javascript 
import { useState } from "react";

import Header from "./components/Header/Header.jsx";
import CoreConcepts from "./components/CoreConcepts.jsx";
import Examples from "./components/Examples.jsx";

function App() {
  return (
    <div>
      <Header />
      <main>
        <CoreConcepts />
        <Examples />
      </main>
    </div>
  );
}

export default App;
```

App() 함수에서 특이한 것은 자바스크립트 코드에 html 마크업이 들어있다는 점인데, 이는 자바스크립트의 기본 기능이 아니다. <br/>
리액트의 핵심 기능 중 하나는 html과 자바스크립트 코드를 섞어서 사용할 수 있다는 점이다. 

더불어, (vanilla js 처럼) 명령형 코드로 작성되어 있지 않고 html 코드 안에 동적 요소가 들어있다. <br/>



