## 요구사항   
검색자동완성에 포커스가 가는 순간에 검색관련 javascript코드를 가져온 후 이를 dom에추가하자. <br>
물론 검색관련 기능의 초기화되 이때 이뤄지도록 코드를 수정한다. <br>

'lazy loading javascript' 로 검색해서 방법을 배운 후에 이를 적용하는 것도 가능하다.<br>


```js

   const searchInputEl = qs(".search-input");
   const searchScriptLoad = ({ target }) => {
   const lazySearchScript = `<script id="lazy-search" type="module" src="./js/lazySearchLoad.js"></script>`;
     document.body.insertAdjacentHTML("beforeend", lazySearchScript);
     target.removeEventListener("focus", searchScriptLoad);
   };
처음에 그냥 script태그를 동적으로 추가하는 부분은 적용이 안 되었다. ;;;
왜 그런지 찾아보다가 물어봐야겠다.

그러다가 예제들 찾아보고 2번째로 시도한 부분 data-src로 속성 값을 가지고 있다가 src값을 넣어준 부분 
  const searchInputEl = qs(".search-input");
  $on(searchInputEl, "focus", () => {
    const searchScript = qs("#lazy-search");
    searchScript.setAttribute("src", searchScript.getAttribute("data-src"));
  });
이런 식으로 적용하니까 제대로 Load가 되고 잘 적용이 된다 _=
아 물론 2번째 것이 html에 붙이는 것 보다 깔끔해서 좋긴 한데 
첫번째 방법이 왜 안되는지 알고 싶다. 왜 안되는 거지 ???

```

왜 안 된다는 이유는 발견 못했다. 추청은 type="module"에서 문자열 기반은 지원 안 하는 걸 수도 ???

1. 우선 type="module" 을 빼고 다른 script를 동적으로 그냥 추가해보자 
type="module"을 빼도 문자열 기반 insertAdjacentHTML로 추가한 것은 update동적으로 반응을 못한다. 

2. node를 만들어서 
dom appendChild로 써야 동적인 로딩이 된다. 
```javascript
 const searchScript = document.createElement("script");
 searchScript.setAttribute("src", "./js/lazySearchLoad.js");
 searchScript.setAttribute("type", "module");
```

