### 1. 크롱 리뷰 반영 

data 넘겨주는 값이 아니라면 굳이 속성값을 안 넘기는 편이 좋다. 

```js
  toggleDisplay() {   
    const isHide = this.dropdwonEl.className.indexOf('show')===-1
    if (isHide){
      this.dropdwonEl.classList.add('show');
    } 
    else{
      this.dropdwonEl.classList.remove('show')
    } 
  }
저번에 leftBtn rightButton을 className으로 구분한 거는 좀 그렇다고 하신 거는 이렇게 확실히 show / hide같이 style변화 속성과 data구분도 동일시 되는 경우에는 className으로 구분지어도 괜찮다고 생각하시는 것 같다. 
되도록이면 별도의 상태값은 안 만들어 주는 방향으로 코딩을 하자 

```

1.2

```js
    if(this.padElCounts!==0){
      const padArr = [...new Array(this.padElCounts)];
      padSlide =  padTemplate(padArr) 
pad라는 네이밍 ;;;어떻게 수정하면 더 좋을지 고민해보고 수정해보자 아직 미반영 ;;; 
직관적인 가짜 데이터를 채우는 

그리고 가짜 데이터/빈공간 채우지 말고 아예 그 빈칸에 다음 데이터를 땡겨오는 방식도 생각해봐야겠다. 
다른데 리스트 슬라이더들은 어떻게 구현되어 있는지도 찾아보고 비교해보기 
```

### 1.3 
이밖에도 리팩토링 찾아서 계속 주기적으로 하기 

### 2. Step 8 

스크롤 버튼 markup rendering 

마크업/ 스타일링에서 고민한 부분 
배민찬 페이지 처럼 
개인적으로는 페이지 크기와 상관 없이 버튼이 보였으면 하는 바람으로 배민찬 실제 페이지에서는 작은 화면에서는 안보이는 것을 
내가 작업하고 있는 페이지에서는 집어넣었다.

#### 2.1 고민한 부분 스크롤 버튼이  메인 컨텐츠영역에서 오른쪽으로 조금만 떨어져 있는 것 고정 

보통 영역중 컨텐츠 주요 영역 980px에서 오른쪽으로 조금만 떨어지게 하고 싶었는데 position fixed를 잡으면 전체 스크린 기준으로 기준이 되기 때문에 이 부분을 어떻게 처리해주어야 될지 잘 모르겠어서 추후에 아이디어가 떠오르면 원래 생각한 방향으로 작업해보려 한다. 


#### 2.2 애니매이션 

점점 가속되는 부분을 표현을 그냥 점차 더해지면 되겠지라 생각했는데 변화폭이 계속 증가되야 된다. 그러면 *로 증가시켜주어야 한다. 
이런 부분을 미리 잘 생각 못해서 구글링에 도움을 받아서 해결했다. 

```js
  handleUpBtnClicked(){
    animation.scrollTop(window, 0);
  }
  handleDownBtnClicked(){
    animation.scrollBottom(window, document.body.offsetHeight);
  }


  scrollBottom(window, maxHeight){
    let speed = 0.05;
    let scrollY = window.scrollY;

    (function scrollToBottom() {
      speed*=2;
      scrollY+= speed;
      window.scrollTo(0,scrollY); 
      if (scrollY>maxHeight) {
        return true;
      }
      requestAnimationFrame(scrollToBottom);
    }());
  }


``` 
그래도 기존에 animation틀을 잡아논 부분이 있어서 import해서 상태 변화부분만 다르게 해주어서 조금 수월했다. 
그런데 앞서 opacity변화도 초과 된 부분 값을 max나 min값으로 맞춰 준 것이 있어서 
scroll도 그렇게 맞춰주려고 
window.scroll = 0 이런 걸 집어넣었더니 꼬이는 부분이 있었다.
어차피 스크롤이 갈 수 있는 최소/최대에서 정지하고 그 값을 읽어오므로 굳이 이런 작업을 할 필요는 없었다. 근데 보정을 해도 되야 되는데 ...
window.scrollY에 값을 저장시킨 결과를 놓은 걸수도 다시 mdn읽어봐야겠다 

아무튼 이 부분 때문에 생각보다 문제 해결이 너무 오래걸렸다. ;;; 그러했다 브라우저에 찍었을 때 값으로 저장해서 다음 변화값을 읽어오지 않고 그 값이 저장되어 있다 고로 return 할 때 마지막에 window.scrollY프로퍼티에 값을 저장시키면 아니된다. 이건 읽어오는 애 get해오는 애에다가 값을 덮어씌운 꼴이였다. 