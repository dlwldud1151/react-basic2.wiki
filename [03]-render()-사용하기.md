- 리액트에서의 생명주기란?    
component의 생성, 변경, 소멸 과정을 의미한다.

- 생성 과정 함수 : render() , constructor(), getDerivedStateFormProps(), ComponentDidMount()

- render() : return되는 html형식의 코드를 화면에 그려주는 함수. 화면 내용이 변경돼야 할 시점에 자동으로 호출된다.

### 코드로 개념 정리 
```javascript
class RenderEx extends Component{
    render(){
        console.log('render Call');
        return(
            <h2>[THIS IS RENDER FUNCTION]</h2>     
        )
    }
}
