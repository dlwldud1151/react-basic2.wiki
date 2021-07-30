- GET: 데이터를 조회해 가져와 사용할때 이용
- POST: 서버의 상태나 데이터를 변경하는 등의 수행 작업에 이용

- fetch 사용법은 GET호출과 동일하나 두 번째 파라미터로 POST 호출에 대한 정보가 추가된다.

### http 통신에서 ###
    1. header 부분 : 어떤 형태의 데이터를 사용할지 지정
    2. body 부분 : header에서 정의한 형태의 전송할 데이터 작성

### 코드로 개념 정리 
```javascript
class FetchPost extends Component{
    componentDidMount = async () => {
        const response = await fetch('http://date.jsontest.com/', {
            method: 'POST',
            headers:{
                'Content-Type' : 'application/json'    //'Content-Type'변수 고정. json 형태의 데이터 사용
            },
            body:{a:"react", b:200}         // json 형태의 전송할 데이터 
        });
        const body = await response.json();
        alert(body.date)
    }

    render(){
        return(
            <h3>POST 요청해보기</h3>
        )
    }
}