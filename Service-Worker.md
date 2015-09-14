## 기본 설명
- WebWoker의 한 종류
	- SharedWorker와 같이 DOM등에 접근할 수 없고 공유해서 사용한다.
- 로컬 프록시라고 생각하면 간단하다.(like fiddler)
- 백그라운드 프로세싱 (push notipication)

## Life Cycle
![life cycle](http://cafe.nhnnext.org/files/attach/images/247260/427/257/312dd18ec8599084d795ff367898c15e.png)
## 실습
1. 전체 사이클
2. 디버깅
3. 업데이트 사이클

## 특징
- 보안등으로 HTTPS만 가능(로컬은 가능-file://,localhost)
- CDN을 사용할 수 없음.(importScripts을 이용하면 가능)
- 필요없으면 없어지고 필요하면 생긴다.
- 페이지가 없어도 동작한다.

## 참고
- http://www.w3.org/TR/service-workers/
- http://www.html5rocks.com/ko/tutorials/service-worker/introduction
- https://github.com/slightlyoff/ServiceWorker/
- https://www.chromium.org/blink/serviceworker/
- http://cafe.nhnnext.org/?module=file&act=procFileDownload&file_srl=257430&sid=932d2362611a33cfe711ca8726ae6fee