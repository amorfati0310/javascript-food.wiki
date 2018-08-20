# Debounce Throttling And KeyBoard Event
+ Step 9 Refactoring 

* debounce 
* Throttling 
공부하고 적용하기 

특히 debounce 검색에 적용시켜야 될 것 같다. 

* 쓰로틀링: 마지막 함수가 호출된 후 일정 시간이 지나기 전에 다시 호출되지 않도록 하는 것
* 디바운싱: 연이어 호출되는 함수들 중 마지막 함수(또는 제일 처음)만 호출하도록 하는 것
```js
  deBounceKeyEvents(e){
    const event = e;
    this.timer && clearTimeout(this.timer);
    this.timer = setTimeout((e = event)=>this.setAjax(e), 200);
  }
debounce적용 
```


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




### 이슈02 

LocalStorage사용 중에 key/Value쌍으로 저장하고 꺼내올 때도 key값을 통해서 value를 꺼내오는데 <br>
LocalStorage사용으로 값을 읽어 올 때 어떤 식으로 해야할지 고민 <br>
1. key값 리스트를 저장하고 나중에 그 key를 통해서 꺼내온다. 
이렇게 되면 새로고침시에는 ? keyList가 날라가면 꺼내올 방법이 없기 때문에 
1.1 keyList를 const로 미리 정해놓고 maxKeyWordsLength를 지정한다. 

2번 방법은 preFix만 저장해놓고 
localStorage 
preFix-length-1
preFix-length-2
이런식으로 꺼내서 쓴다?

```js

export default class SearchFormModel {
  constructor() {
    this.id = 0;
    this.KeyList = []
  }
  saveKeyWords(data) {
    const key = `keyword-${this.id++}`;
    this.KeyList.push({key: data});
   // 로컬스토리지 사본을 저장하면 뭐하러 로컬스토리지 씀?
    localStorage.setItem(key, data)
  }
  getKeyWords(){
    // 문제는 새로고침시 로컬 스토리지에 Key값을 어떻게 아는지 ...
   
    const recentKeyWords = []
    localStorage.getItem()
  }
}
```
### Solve 02
2번째 방식으로 적용함! 


### todoMVC 참고 바인딩 하는 부분 

todoMvc참고 관계 맺는 방식 이 방식에 좋은 점 ! 
view인자는 view메소드에 this를 그대로 가지고 있다. view에 종속되서  호출했으니 this는 view다 
근데 또 handler에서는 원하는 컨트롤러로 넘겨주었고 이 부분 딱히 view에서 처리하는 로직이 별 거 없이 바로 실행한다면 arrow를 써도 괜찮음 👍 
```js
 view.bindSaveKeyWords(this.saveKeyWords.bind(this))
    view.bindGetRecentKeyWords(this.getRecentKeyWords.bind(this))

```


### 이슈 3 

가로 스크롤이 생기는 부분이 있다 아직 우선순위 하위로 기록만 해놓고 해결 할 것 !!! 

![2018-08-20 10 54 40](https://user-images.githubusercontent.com/25189066/44344639-21abf000-a4cc-11e8-9d55-efc5669e257f.png)



keydown - 모든 키를 눌렀을때 (shift, alt, control, capslock 등의 키도 모두 인식한다. 단 한영변환, 한자 등의 특수키는 인식못함)

keyup - 모든 키를 눌렀다 땠을때 (onkeydown에서 인식하는 키들을 인식)

keypress - 실제로 글자가 써질때 (shift, enter 같은 키는 인식하지 못한다)

keydown keypress keyup 순서 input에서 마지막 글자까지 인식해서 e.target.value로 key값을 긁어 올 수 있는 것은 keyup일 때다! 

[출처_키이벤트_차이](http://ghstylus.tistory.com/24)



 


