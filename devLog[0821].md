# today 

### 요구사항 
최근 검색했던 5건의 검색키워드가 아래 노출돼야 한다. <br>
예를들어 '땅콩'을 입력한 후 검색버튼(돋보기)을 누른후에, 다시 웹사이트에 접속하면 최근 검색했던 '땅콩' 키워드가 노출돼야 한다. <br>

1. 생각해보니 그냥 순서데로 recent를 가지고 오게 했는데 최근 5개만 가지고 오도록 수정해야 한다. 


### Issue 

만두 
만두 
같은 keyWord는 중복된다. 이런 부분 방지하기 위해서 Set을 써야 하나? 
```js

export default class SearchFormModel {
  constructor() {
    this.KeyList = []
  }
  saveKeyWords(data) {
    const Idx = localStorage.length
    const key = `keyword-${Idx}`;
    this.KeyList.push({key: data});
    localStorage.setItem(key, data)
  }
  getKeyWords(){
    const keyPrefix = `keyword-`
    const lastIdx = localStorage.length-1;
    const keyWordCounts = 5;
    
    return [...new Array(lastIdx).keys()].map(i=>localStorage.getItem(`${keyPrefix}${i}`)).slice(lastIdx-keyWordCounts)   
  }
}

```