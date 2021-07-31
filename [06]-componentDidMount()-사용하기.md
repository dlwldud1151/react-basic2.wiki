- 생성 과정 함수 중에 가장 마지막에 실행된다.    
render() 함수가 return 되는 html 형식의 코드를 화면에 그려준 후 실행된다.
- 화면이 모두 그려진 뒤 실행되는 작업들을 넣는다.    
이벤트 처리, 초기화 할 때 활용하는 함수이다.

### 코드로 개념 정리 
```javascript
class ComponentDidMountEx extends Component{
    static getDerivedStateFromProps(props,state){
        console.log('2. getDerivedStateFormProps call :'+props.prop_value);
        return{};
    }
    constructor(props){
        super(props);
        this.state = {};
        console.log('1. construcor Call');
    }
    componentDidMount(){
        console.log('4. componentDidMount Call')  // 생성 함수들 중 가장 마지막에 호출
    }
    render(){
        console.log('3. render Call');
        return(
            <h2>[THIS IS COMPONENTDIDMOUNT FUNCTION]</h2>
        )
    }
}