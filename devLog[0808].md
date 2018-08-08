## 리스트 슬라이더 고민 

### 마지막 페이지들 애니매이션 적용 
```js
 

    // animation을 위한 fakedata // 무한 롤링을 주기 위해서 first, last를 같 끝에 추가해줬습니다 .
    this.setPadCounts(slidesCounts)
    this.makeEdgeData(slideData);
    // renderButtons
 
  이 makeEdgeData에서는  
   makeEdgeData(slideData){

    const padArr = [...new Array(this.padElCounts)]
    const padSlide = padTemplate(padArr)

    const firstSlide = padSlide+cardTemplate(slideData.slice(0,this.listItemCounts))
    const lastSlide = cardTemplate(slideData.slice(-this.listItemCounts+this.padElCounts))+padSlide

    this.slideEl.insertAdjacentHTML('beforeend', firstSlide);    
    this.slideEl.insertAdjacentHTML('afterbegin', lastSlide);
    
  }

```

이런 작업을 하는데 보여주는 리스트가 꽉 차지 않을 때 보정값을 해주는 
pad /이를 바탕으로 <br> 빈 카드들 padSlide html문자열을 생성한다.

애니매이션을 주기 위해서 빈공간 카드들과 각 사이드에  페이크 맨 뒤- 진짜 데이터 - 페이크 맨 앞 를 추가해주는 방식으로 <br>
구현하였는데 이런 부수적인 방법 없이 구현할 수 있는 방법이 있을까? 고민을 더 해봐야겠다. 

<br> 
### 배운점 

* 1. 객체 인자로 잘 활용하자 + 객체로 넘길 때 bind해서 넘겨주는 방법 
```js
   this.dataHelper.sendReq({
      "method": 'GET',
       "url" : this.url, 
       "successCallback" : this.getData.bind(this)
      });
객체로 한 번에 데이터들을 받고 처리하기 

```
* 2.분기 클래스네임은 피하자 잘 바뀔수 있는 부분 

```js
피드백 클래스Name으로 구분자를 되도록 주지 않기 그런데 / 한 Method로 처리하지 말고 따로 나누는 방식을 피드해주신 건지 
클래스는 되도록 피하는 부분을 피드해주신 건지 확인해봐야겠다. 
  handleButtonClicked({target}){
    // className보단 안 바뀔 data-속성으로 수정하였는데 left /right Method를 따로 빼는 방식이 더 좋을까요?
    const nextIdx = (target.dataset.id==="left") ? this.currentIdx-1 : this.currentIdx+1
    this.slideEl.style.transitionDuration = "0.5s";
    this.setCurrentIdx(nextIdx)
    this.slideEl.style.transform = `translateX(${this.setPosition(this.currentIdx)}px)`;
  }

```


* 3. 인자를 되도록 이면 받거나 default를 써서 하드코딩 value를 없애도록 하기 

* 4. Style관련 조작은 css가 처리할 수 있는 부분은 최대한 css를 쓰게 class를 추가하고 빼는 형식으로 !!! 


#### 적용할 만한 것들 

1.  tabCardTemplate이랑 ListCard template이랑 스타일 차이만 나고 거의 갖다고 봐도 무관 ! 
type을 받아서 className만 변화 시키는 형태로 잘 활용해서 하나의 파일로 가지고 갈 수 있게 수정해보기 

2. Slider and ListSlider고민 

하나로 쓸 수 있을 것 같은데 ... 은근히 애니매이션과 / 동작 방식이 좀 다르기 때문에 하나의 큰 함수 위에서 나눠주는 형태로 바꿔줄수는 있을 것 같은데 좀 더 필요성이 있나 고민해보고 바꾸는 것이 좋을 것 같은지 생각해보자 