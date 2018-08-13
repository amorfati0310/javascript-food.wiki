# devLog 

## Step8/ 크롱 리뷰 반영하기 


* html validation 돌려보고 적용하기 
```html
Warning: Section lacks heading. Consider using h2-h6 elements to add identifying headings to all sections.

From line 238, column 9; to line 238, column 42

>↩        <section class="tab-card-section">↩     

Warning: Module scripts are not supported in most browsers yet.

From line 389, column 3; to line 389, column 42

 </div>↩  <script type="module" src="./js/app.js"></script>
```
module부분은 추후에 수정하도록 어떻게 수정해야 되지? webpack?

* destructuring으로 코드 간결하게 하기 
```js
2차 destructuring 적용 
  checkBtn({dataset: {id}}){
    if(id==='up'|| id==='down') return true;
    else false;
  }

```

* scrollTop Bottom 비슷한 코드 하나로 해결할 수 있는 방향 및 속도 인자로 받는 방향으로 추가하기 
* scroll-behavior공부하기 

https://developer.mozilla.org/en-US/docs/Web/CSS/scroll-behavior

`scroll-behavior: smooth`속성으로 하면 마치 transition하듯이 자연스럽게 움직인다 



버그 발견 

* 왼쪽 x 축 스크롤 왜 생겼는지 원인 찾아내기 ;ㅁ; 