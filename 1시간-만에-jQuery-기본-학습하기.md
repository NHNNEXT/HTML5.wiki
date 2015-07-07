## jQuery을 학습하기 전에 알고 있어야 하는 사전 지식
- [css selector](http://www.nextree.co.kr/p8468/)
- 기본 DOM 조작

## Basic
- jQuery에는 많은 기능이 있지만, DOM과 관련한 작업을 할 때 쉽게 사용한다.

### jQuery는 css selector을 기준으로 동작한다.
![문법](https://github.com/NHNNEXT/2015-02-HTML5/blob/master/resource/1.png)
```html
<ul id="foo">
 <li>1</li>
 <li class="bar">2</li>
 <li>3</li>
 <li class="bar">4</li>
</ul>

<script>
$("#foo .bar").append(div); // 아이디가 foo인 엘리먼트 밑에 bar라는 클래스가 있는 엘리먼트들에 li을 추가한다.
</script>
<!--
// 결과
<ul id="foo">
 <li>1</li>
 <li class="bar">2<div></li>
 <li>3</li>
 <li class="bar">4<div></li>
</ul>
-->
```
이렇게 css selector로 찾은 **모든 엘리먼트**에 append을 수행한다. 특징으론 css selector에 적합한 엘리먼트가 없어도 에러가 나타나지 않기 때문에 디버깅할 때 혼란스러울 수 있다.
``` js
// 위에 예에서 아래처럼 하면 꼭 append가 동작하지 않은 것 처럼 보이는데 사실은 `.bar`을 `.baz`라고 했기 때문이다.
$("#foo .baz").append(div);
```

### 메서드를 사용하는 패턴
jQuery에서 사용하는 패턴은 몇 가지 패턴들이 있다.
- setter/getter을 파라메터로 구분하기 (css, attr, prop, offset, data...)
```js
$("선택자").메서드("키"); // getter
$("선택자").메서드("키","값"); // setter
$("선택자").메서드({ // multiple setter
 "키1":"값1",
 "키2":"값2"
}); // setter
```
``` js
// sample
$("#foo .bar").css("width");
$("#foo .bar").css("width","100px");
$("#foo .bar").css({
 "width" : "100px",
 "height" : "100px"
});
```
- setter/getter을 단일 파라메터로 구분하기(val, height, width...)
```js
$("선택자").메서드(); // getter
$("선택자").메서드("값"); // setter
```
``` js
// sample
$("#foo .bar").val();
$("#foo .bar").val("foo");
```
- 반환 값이 없는 경우 기본적으로는 `선택한 jQuery 객체`, jQuery객체이면 연결하여 쓸 수 있다.
```js
$("#foo .bar").css("width","100px"); // return $("#foo .bar")
$("#foo .bar").val("foo"); // return $("#foo .bar")
$("#foo .bar").css("width","100px").append(li); // return $("#foo .bar")
```

### 많이 사용하는 메서드
각 메서드는 API을 확인하여 한번쯤 확인해 볼 필요가 있음. jQuery API보다는 [jquery cheatsheet](http://oscarotero.com/jquery/)에서 찾아본다.
- 돔을 제어하는 append, prepend, html...
- 애니메이션을 도와주는 animate, fadeOut, slideUp...
- 이벤트를 할당할 때 사용하는 on
- class을 제어하는 addClass, removeClass, toggleClass...
- Ajax을 쉽게 도와주는 $.ajax

### 각종 팁
 - dom이 들어가는 자리는 기본적으로 native element, html 문자, jQuery객체 다 들어감.
``` js
$("#foo").append(documet.createElement("li"));
$("#foo").append("<li class='bar'></li>");
$("#foo").append($(".bar"));
```
 - animate와 같이 비동기 동작도 연결해서 쓰면 **한 엘리먼트인 경우** 순차적으로 실행된다.(callback을 사용하지 않아도 됨)
``` js
$("#foo").slideUp().slideDown().fadeOut().remove();// #foo을 위로 올리고, 아래로 내리고, 천천히 숨기고 삭제한다.
```
 - filter하면 반환 값이 필터링된 엘리먼트로 변경된다.
``` js
$("li").closest("ul").addClass("foo"); // li의 가장 가까운 부모인 ul에 foo클래스 추가
// 다시 li에 작업을 하고 싶다면 end메서드를 활용.
$("li").closest("ul").addClass("foo").end().addClass("bar");
 // li의 가장 가까운 부모인 ul에 foo클래스 추가하고, li에 bar클래스 추가
```
 - custom css selector을 잘 활용하면 편하다
``` js
$(".foo:visible"); // foo라는 클래스를 가지면서 보이는 엘리먼트
$("input:checked"); // input이면서 check된 엘리먼트
$(":file"); // file 엘리먼트
```
 - 선택된 엘리먼트에 특정 인덱스 엘리먼트를 찾고 싶을 때
``` js
// native element
$("div")[0];
$("div").get(0);

//jQuery
$("div").eq(0);
```