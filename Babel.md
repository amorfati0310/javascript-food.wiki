뜻은 알죠?... 엌 
preset 
..뜨끔 그저 jest 에서 es6쓰기 위해서 
babel-jest와 babel-preset-2015를 설치했는데  공부해봅시다 


```
{
  "presets": ["es2015"]
}
```
babel 은 자바스크립트 es2015 이후로 나온 버전들을 브라우저 호환성 맞게 트랜스파일링해주는 도구입니다. 



시작 



npm install --save-dev babel-cli babel-preset-env



.babelrc

필요한 플러그인이나 설정들을 모아넣은 것이 preset
{ "presets": ["env"] }

./node_modules/.bin/babel src --out-dir lib

transformers.


* [Babel설명_잘_나온_블로그](https://jaeyeophan.github.io/2017/05/16/Everything-about-babel/)
* [Babel설명_잘_나온_블로그2](https://blog.outsider.ne.kr/1176)

* [tryPage](https://babeljs.io/repl)

Babel 다양한 모듈을 담는 일종의 상자 역할을 하며 코드를 컴파일 하기 위해 작은 모듈들(ex. presets)을 사용합니다.

