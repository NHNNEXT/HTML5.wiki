비동기를 원활하게 처리하기 위해 사용하는 개념 (여기서는 Promise/A+을 기준으로 설명함)
단순하게 동작이 완료되었다, 실패했다의 동작의 흐름을 제어한다고 생각하면 된다.
사용방법은 간단하다.
아래와 같이 Promise객체를 생성하고 인자로 함수를 넣으면 함수안에 두 개의 인자들 들어온다.
```js
var promise = new Promise(function(resolve,reject){
	if(condition){
		resolve(param1);
	}else{
		reject(param2);
	}
});
```
첫 번째 인자는 정상적으로 완료되었을 때 호출하는 메서드이고, 두 번째 인자는 에러가 났을 때 호출하는 메서드이다.
이렇게 메서드를 호출하면 promise객체에 then이란 메서드로 응답을 받을 수 있다.
```js
promise.then(function(param1){
	// resolve
},function(param2){
	// reject
});
```
then이라는 메서드는 두 개의 함수를 인자로 받으며 첫 번째 인자는 resolve가 호출되었을 때 실행되고, 두 번째 인자는 reject가 호출되었을 때 실행된다.

이를 어떻게 활용할 수 있을까?
기존의 TODOSync을 알아보면, 아래와 같이 되어 있다. (똑같지 않고 그냥 컨셉만)
```js
var TODOSync = {
	"add" : function(url,data,successCallback,errorCallback){
		
	}
};
```
이는 아래와 같이 사용할것이다.
```js
TODOSync.add("add.jsp",{"name":"mixed"},function(data){},function(data){});
```
만약에, add에서 추가한 다음에 다시 Ajax을 통신하여 등록된 데이터를 가져온다고 하면 아래와 같이 작성할 것 이다.
```js
TODOSync.add("add.jsp",{"name":"mixed"},function(data){
 TODOSync.get("get.jsp",{"key":1},function(data){},function(data){});
},function(data){});
```
얼마나 복잡해 보이는가?
이는 Promise을 사용하면 좀 더 보기 좋게 개선할 수 있다.
```js
var TODOSync = {
	"add" : function(){
		return new Promise(function(resolve,reject){
			// Logic
		});
	},
        "get" : function(){
		return new Promise(function(resolve,reject){
			// Logic
		});
	}
};
```
```js
TODOSync.add("url",{}).then(function(){
	return TODOSync.get("url",{});
}).then(function(){
});
```
이렇게 비동기로 동작하는 코드를 좀 더 쉽게 제어하여 코드를 잘 만들 수 있도록 도와준다.
Promise는 표준 spec으로 이를 가지고 구현한 Service Worker, fetch 등이 있으며, 이와 다르지만 비슷한 jQuery Deferred Object가 있다(jQuery 3.x부터는 Promise/A+를 기준으로 동작)