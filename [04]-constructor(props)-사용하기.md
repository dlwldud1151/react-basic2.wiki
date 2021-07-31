- constructor(props) 함수는 생명주기 함수 중 가장 먼저 실행된다.    
APP실행 처음 한 번만 호출된다.
- 컴포넌트 내부에서 사용되는 state를 선언하고 부모 객체에서 전달받은 props를 초기화할 때 사용한다.
- super() 함수는 가장 위에 호출하는 걸 잊지말기


### 코드로 개념 정리 
```javascript
class ConstructorEx extends Component {
    constructor(props){ //생명주기 함수 중 가장 먼저 실행. 1번만 호출
        super(props);  //가장 위에 호출 
        this.state = {};  //state 선언
        console.log('construcor Call'); // render보다 먼저 호출
    }
    render(){
        console.log('render Call');
        return(
            <h2>[THIS IS CONSTRUCTOR FUNCTION]</h2>
        )
    }
}