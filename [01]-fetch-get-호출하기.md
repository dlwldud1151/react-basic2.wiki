- 클라이언트와 서버는 http 프로토콜을 통해 요청과 응답을 주고 받는다.    
이때, GET과 POST를 가장 많이 사용한다.

- GET을 통해 데이터를 조회하고 가져와서 사용할 수 있다.

- 자바스크립트 내장 함수 fetch를 통해 GET 방식으로 데이터를 가져올 수 있다. 
fetch로 비동기 통신을 구현할 수 있다.    
(비동기 통신이란? 선행된 작업의 완료 여부에 상관잆이 다음 작업이 수행되는 통신)

- fetch함수의 첫 번째 파라미터로 호출할 url 정보를 전달한다.

- 비동기 통신을 할 때, 선행되어야 하는 코드가 완료되기도 전에 다음 줄의 코드가 실행될 수 있다.    
이때 발생할 에러를 방지하기 위해 함수에 동기적인 기능을 추가할 수 있다.     
async와 await 문법을 사용하여 동기적으로 구성할 코드 부분에 추가한다.    

### 코드로 개념 정리 
```javascript
class FetchGet extends Component{
    componentDidMount = async () => {
        const response = await fetch('http://date.jsontest.com/');  //get 방식으로 데이터 호출
        const body = await response.json();   //json 데이터를 사용가능한 형태로 변환
        alert(body.date);
    }
    return(){
        <h3>get 호출해보기</h3>
    }
}
