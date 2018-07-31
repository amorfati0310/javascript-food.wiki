# Animation 0102


### transition 

```css

  & li {
      width: 100%;
      text-align: center;
      overflow: hidden;
      opacity: 0;
      position: absolute;
    }
    img{
      position: relative;
      left: 50%;
      transform: translate(-50%,0)
    }
    .active  {
      transition: opacity 0.5s ease;
      opacity: 1;
      z-index: 3000;
      position: static;
    }
```

왜 postion static이여야 앞으로 나오는 걸까 ?.? 
z-index는 상관이 없음 -> 꺼도 그대로 동작하는 걸 보면 

기존에 아는 개념으로는 position relatvie/ absoulte는 layer개념이여서 붕 뜬다고 알고 있는데 고로 


<script async src="//jsfiddle.net/nt5fk671/embed/">
</script>



