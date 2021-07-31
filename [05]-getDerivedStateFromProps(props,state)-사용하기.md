- getDerivedStateFromProps(props,state) 함수는 constructor() 함수 다음으로 실행된다.    
컴포넌트가 새로운 props를 받게 됐을 때 state를 변경해준다.

#### 영어...:smile:    
    derive A from B        
    B로부터 A를 얻다

### 코드로 개념 정리 
```javascript
class GetDerivedStateFromPropsEx extends Component{
    static getDerivedStateFromProps(props,state){
        console.log('2. getDerivedStateFormProps call :'+props.prop_value); // 2번째로 실행
        return{};
    }
    constructor(props){
        super(props);
        this.state = {};
        console.log('1. construcor Call'); // 1번째로 실행
    }
    render(){
        console.log('3. render Call');
        return(
            <h2>[THIS IS CONSTRUCTOR FUNCTION]</h2> // 3번째로 실행
        )
    }
}