### Sass 

Syntactically Awesome Style Sheets 문법적으로 멋진 스타일 시트 ...
CSS pre-processor -> css확장 스크립트 언어로 컴파일을 하여 일반 css문법 형태로 변환합니다. (마치 babel같이)

* 변수 
* MathOperators 
* Built-in Functions 
* Nesting 
* import 
* Mixin 
* Functions 

mixin으로 보다 강력한 효과를 가질 수 있다. 

1. 변수
$width: 5em; 


### grid

[css-trick-grid](https://css-tricks.com/dont-overthink-it-grids/)
```sass
clearfix {
    content: " "; 
    display: block; 
    clear: both;
}

[class*='col-'] {
  float: left;
}

:last-of-type 마지막 선택자 선택하는 수도 클래스 

@for $i from 1 through $grid-columns {
 
  .column-#{$i} { 
      width: 100% / $grid-columns * $i;
  }

}

새로 배운 사실  css
* 어려움 그리드... offset을 왼쪽/ 오른쪽 ofl-ofr 로 하면 되려나 ... 내일 다시 
* _private 나타내는 것 같이 _sass에서 파일 이름을 이렇게 저장하고 compile하며 알아서 이 파일은 컴파일 하지 않는다 :ㅇ 

새로 배운 사실 기타 
페이지 다운로드 -> 이미지들 파일 가지고 온다 
background -> open in new tab -> 여기서 다운로드해야 된다. 

// text를 날린다. 스크린 리더기에는 읽히고 일반 user에게는 안 보이게 하기 위해서?
text-indent {
 text-indent: -3000px; 
}
```