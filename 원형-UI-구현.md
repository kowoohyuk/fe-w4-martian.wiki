### 1. 계획

원형 UI를 어떤 방식으로 구현할지 고민했습니다.  
처음에는 캔버스로 하려 했습니다.  
그런데 캔버스로 구현하게 되면 글자를 선택했을 때, 어떤 방향으로 반짝임을 줘야할지 갈피가 잡히지 않았어요.  
다행히도 [데이지](https://github.com/damilog) 가 원형 위에 선을 긋는 방식으로 작성했다는 얘기를 듣고 저도 그 방식을 사용하기로 했습니다.  

### 2. 구현

1. **원 만들기**

원형 위에 선을 그으려면 제일 먼저 circle 태그가 있어야 합니다.  
정말 당연한 얘기죠!

**원 구조**

```html
circle-------------------
|                       |
|                       |
-------------------------
circle {
  border-radius: 50%;
}
```

border-radius: 50%; 는 필수이며, 나머지 값은 재량입니다.  
다만 알맞는 크기를 설정하기 위해 width, height 는 300px로 주었습니다.

**결과**

![circle ui-01](https://user-images.githubusercontent.com/45394360/109911543-9f802180-7ced-11eb-938c-882300291fdc.png)

___

2. **선 그리기**

원을 만들었다면 선을 그려야 합니다.  
선은 div로 구성되어 있으며, 16개의 영역을 만들기 위해서는 8개의 div만 있으면 됩니다!  
하지만 저는 글자를 넣는 부분에서의 편의를 위해 16개의 div를 추가했습니다.

**원 + 선 구조**

```html
circle-------------------
|line-1, line-2, ...,   |
|line-16                |
|                       |
-------------------------
circle {
  ...
  position: relative;
}
line {
  position: absolute;
  width: 100%;
  border-bottom: 1px solid #eee;
  transform: rotate(???);
}
```

먼저 부모 태그인 circle에 position: relative; 가 필요합니다.  
이는 line 태그의 width를 100%로 주었을 때, 그 너비가 부모 태그의 너비를 벗어나지 않기 위함입니다.  
또한, line의 transform : rotate 값은 조각의 개수 만큼 변화를 주어야 합니다.  
각 조각의 영역이 같다고 가정했을 때, 올바르게 선을 긋는 식은 아래와 같습니다.  

> 선의 개수가 i, 원하는 조각 수가 i일 때, deg = 360 / i;

[**원형 UI 선 4개 구현 코드**](https://codepen.io/kowoohyuk/pen/eYBKoEO)

이렇게 16개의 선을 만들게 되면 아래의 이미지처럼 원형 UI가 완성됩니다.

**결과**

![circle ui-02](https://user-images.githubusercontent.com/45394360/109911906-5bd9e780-7cee-11eb-8ca2-a5415184055f.png)

___

3. **가변적인 원형 UI 구현**

위의 코드대로 작성하게 되면 조각 수가 변했을 때, 매번 수동적인 작업이 필요합니다.  
물론 미션에서의 조각 수는 고정적이지만 그냥 바꿀 수도 있다고 생각해봅시다!  
가변적인 원형 UI를 구현하면 편리하지 않을까요?!  

```javascript
function CircleUI(target = null, lineCount = null) {
  this.target = target;
  this.lineCount = lineCount;
  this.render = () => {
    if(this.target && this.lineCount) {
      const deg = 360 / this.lineCount;
      for(let i = 0; i < this.lineCount; i++) {
        const line = document.createElement('div');
        line.classList.add('line');
        line.style.transform = `rotate(${deg * i}deg)`;
        this.target.append(line);
      }
    }
  }
}
```

[**가변적인 원형 UI 구현 코드**](https://codepen.io/kowoohyuk/pen/wvoXZmE)

___

4. **글자 입력**

마지막으로 원형 UI의 각 조각 내부에 글자를 추가하는 과정입니다.  
line 태그의 내부에 text 태그가 위치하게 되며, 이를 위해 line의 개수를 조각 만큼 추가했습니다.

**원 + 선 + 글자 구조**

```html
circle-------------------
|line----------------   |
| text              |   |
|--------------------   |
-------------------------
circle {
  ...
}
line {
  ...
}
text {
  position: absolute;
}
```

글자는 기본적으로 position: absolute; 를 가지게 됩니다.  
text의 부모 태그인 line 태그는 height 1px를 기준으로 작성했기 때문이죠!  

**결과**

![circle ui-03](https://user-images.githubusercontent.com/45394360/109916137-6b5d2e80-7cf6-11eb-9a6d-ef4f00c26e4e.png)

이렇게 코드를 구현하면 line 태그의 자식 태그인 text 태그의 글자도 같이 회전하게 됩니다.  
이 회전을 방지하기 위해 text 태그의 rotate의 deg 값을 부모 태그인 line의 deg 값의 반대로 설정합니다.  

**원 + 선 + 글자 회전 방지 구조**

```html
circle-------------------
|line----------------   |
| text              |   |
|--------------------   |
-------------------------
circle {
  ...
}
line {
  ...
}
text {
  ...
  transform: rotate(부모 태그 deg의 반대값);
}
```

이렇게 text 태그까지 최종적으로 구현한 결과는 아래와 같습니다.  

**text 회전 방지**

![circle ui-04](https://user-images.githubusercontent.com/45394360/109916411-efafb180-7cf6-11eb-8138-90d1212e3be5.png)

[**text 회전 방지 코드**](https://codepen.io/kowoohyuk/pen/oNYyRgp)

