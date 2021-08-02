- Alert: 단순히 알림 내용을 표시
- UncontrolledAlert: 알림 영역 삭제 가능 기능 보유

- color 속성 값으로 가능: primary, secondary, success, danger, warning, info, ...

### 코드로 개념 정리 
```javascript
class ReactStrapAlerts extends Component{
    render(){
        return(
            <div>
                <Alert color="light">
                    Simple Alert [color : light]
                </Alert>
                <UncontrolledAlert color="warning">
                    UncontrolledAlert Alert [color: warning]
                </UncontrolledAlert>
            </div>
        )
    }
}
