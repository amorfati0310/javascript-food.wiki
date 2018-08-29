# .. 맨날  LazyLoading적어 놓고 넘어가질 않네 

어제 디버깅 오래 걸린 이유 ..!!! 넘어갈 부분 breakPoint찍어가면서 debugging하자 그냥 step누르는게 습관되어 있다 보니 너무 오래걸린다 . 
이 습관 고치자 ! 

## refactoring 

 //view.bindSaveKeyWord(this.saveKeyWords.bind(this));

    // view.bindGetRecentKeyWord(this.getRecentKeyWords.bind(this));
    view.bindGetData = this.getData.bind(this);
    view.bindSearchKeyWord = this.searchKeyWord.bind(this);
    view.bindSaveCacheKeyWords = this.saveCacheKeyWords.bind(this);

단계적으로 하나씩 해봅시다. 
체크리스트 작성하기 



1.1 검색어를 입력한다. 

캐시 검색어가 있으면 캐시 에서 가지고 오고 / 아니면 서버 요청해서 가지고 오고 없으면 없애고 


