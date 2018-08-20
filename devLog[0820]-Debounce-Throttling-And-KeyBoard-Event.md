# Debounce Throttling And KeyBoard Event
+ Step 9 Refactoring 

* debounce 
* Throttling 
공부하고 적용하기 

특히 debounce 검색에 적용시켜야 될 것 같다. 


### Step10 
고민 

1.localStorage 키 값을 어떻게 해야 될까 ?
2. Model따로 뺄 필요가 있을까? 
idea 
* SearchForm-> Controller -> Model 
* SearchForm-> Controller -> LocalStorage
* SearchForm-> method로 LocalStorage직접 접근 why not?

모델 컨트롤러 따로 뺄 필요성을 못 느껴서 바로 접근해서 저장시키려 하는데 문제는 ?<br> key값을 어떻게 지정해줄까?? <br>
또 따로 프로퍼티를 빼야 되나 이렇게 생각하면 이 부분을 Model에 위임하는 것도 괜찮을지도 ;;;<br>
왜냐하면 뭔가 저장되는 속성값을 FormView가 가지고 있는 것은 좀 이상하단 생각이 든다. <br>
```js
  saveKeyWord(){
    localStorage.setItem(this.searchInputEl.value)
  }
```

###  이슈 01 
왜? Enter이벤트를 form이 안 받는 것인가? 버튼은 또 받고 이상하다 
```js
  bindSaveKeyWords(handler){
    $on(this.searchFormEl, 'submit', (e)=>{
      e.preventDefault();
      const keyword = this.searchInputEl.value.trim();
			keyword && handler(keyword);
    })    
  }

```

### Solve 01
 그 전에 resetKeyword를 받는 input event에서 e.preventDefault()가 걸려 있었기 때문에 form Event를 받지 못했었다. <br>
그런데 활성화 된 것을 선택했을 때는 e.preventDefault()가 있어야 되기 때문에 !!! keyWord length가 있으면 e.preventDefault()가 실행되도록 수정했다. 