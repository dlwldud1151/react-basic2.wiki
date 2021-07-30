클라이언트와 서버는 http 프로토콜을 통해 요청과 응답을 주고 받는다.
이때, Get과 Post를 가장 많이 사용한다.

Get을 통해 데이터를 조회하고 가져와서 사용할 수 있다.

fetch를 통해 get 방식으로 데이터를 가져올 수 있다. 
fetch로 비동기 통신을 구현할 수 있다.
* 비동기 통신이란? 선행된 작업의 완료 여부에 상관잆이 다음 작업이 수행되는 통신

```javascript
function FetchGet(){
    useEffect(async()=>{
        const response = await fetch('http://date.jsontest.com/');
        const body = await response.json();
        alert(body.date);
    }) 
    return(
        <h3>get 호출해보기</h3>
    )
}