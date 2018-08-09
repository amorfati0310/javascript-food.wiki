* Step7 진행 중 

- [ ] 구조 및 기능 개선점 보이면 수정하기
- [ ] 스타일링 및 마크업 적용 안 된 부분 리스트 뽑아서 적용하기 
- [ ] css js 분리할 수 있는 코드 분리 하기 /하드코딩 밸류 없애기 
- [ ] step8

### 크롱 피드백 받은 부분 
1. html validator돌려서 적용하기 
2. renderData -> naming수정 


### 배너 image 작업 

* crop image 

```css
.banner__slide-list {
  width: 100%;
  text-align: center;
  overflow: hidden;
  img {
    object-fit: cover;
    min-width: 980px;
    position: relative;
    left: 50%;
    transform: translate(-50%,0)
  }
}
```