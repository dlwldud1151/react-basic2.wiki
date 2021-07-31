- react의 생명주기에서 '변경' 과정에 속하는 함수    
변경이란? props나 state의 변경을 의미

- 📝 shouldComponentUpdate() 함수를 이용하여 props나 state 변수가 변경될 때마다 render()함수를 재실행해    
화면을 재구성할 수 있다. 

### 코드로 개념 정리 
```javascript
class ShouldComponentUpDateEx extends Component{
   // 1 - 2 - 3 - 4 - 2 - 5 - 3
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
        console.log('4. componentDidMount Call')
        this.setState({tmp_state2:true});    // state 변수 선언& 초기화
    }
    shouldComponentUpdate(props,state){
        console.log('5. shouldComponentUpdate Call / tmp_state2 = ' + state.tmp_state2);  // state변경으로 인한 호출
        return state.tmp_state2
    }
    render(){
        console.log('3. render Call');  // shouldComponentUpdate의 return값이 true 일때 render() 재호출
        return(
            <h2>[THIS IS SHOULDCOMPONENTUPDATE FUNCTION]</h2>
        )
    }
}
