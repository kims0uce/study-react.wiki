### 자바스크립트 코드를 어떻게 브라우저에 추가할까 ? 
1. <script> 태그 사이에 추가 
2. <script src=""> 의 src에 자바스크립트 파일 import &rarr; 일반적으로 이 방법 사용 

<br/>
<script> 태그에 더 많은 속성을 추가할 수 있다.

<br/>

- `defer` : 
나머지 HTML문서를 파싱한 후에 스크립트가 나중에 실행되도록 만들 수 있다.
자바스크립트 코드로 다른 HTML 요소를 사용해야 할 때 

- 💡 `type="module"` : import 하는 자바스크립트 파일을 하나의 모듈로 취급한다. <br/>
자바스크립트 파일을 하나의 모듈로 취급하면 해당 파일에서도 import 를 사용해 다른 자바스크립트 파일에서 export한 함수들을 불러와서 사용할 수 있다. <br/>
(참고로 리액트에서는 필요 X)

<br/>

### import / export 

> export 

변수 앞에 `export` 를 추가하면 다른 파일에서도 사용할 수 있다. 

```javascript
export let apiKey = "qwerty123";
```

변수를 선언하거나 이름을 할당하지 않고 `export default`를 추가하면 다른 파일에서도 사용할 수 있다. <br/>
`default` 키워드를 추가하면 이 파일에서 export 하는 기본값으로 지정한다는 뜻이된다. <br/>
파일별로 단 하나의 default export만 존재할 수 있다. 

```javascript
export default "qwerty123";
```
한 파일에서 여러개의 모듈을 export 할 수 있다.  

```javascript
export defualt "soyModule";
export let name = "soy";
export let age = "29";
```

<br/>

> import 

사용할 파일에서 `import` 한다. 

```javascript
import { apiKey } from "script/utils.js"
```

만약 다른 파일에서 default export 해준 경우, 중괄호를 빼고 작성할 수 있다. 
```javascript
import apiKey from "script/utils.js"
```

`as` 키워드를 사용하여 별칭을 할당할 수 있다. 
```javascript
import {name, age as content} from "script/utils.js"

console.log(name);
console.log(content);
```

여러 개의 모듈을 자바스크립트 객체로 묶어 한번에 import 할 수도 있다. 
```javascript
import * as util from "script/utils.js"

console.log(util.default);
console.log(util.name);
console.log(util.age);
``` 
(참고로 리액트에서는 확장자를 빼고 작성해줘도 빌드하면서 확장자를 추가해주기 때문에 OK)



