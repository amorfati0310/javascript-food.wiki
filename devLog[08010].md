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