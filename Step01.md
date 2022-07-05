## 1️⃣ Step01
### STEP 1 Questions
#### 메서드를 연산프로퍼티로 사용하는 방식의 장점이 궁금합니다.
- 저희는 매개변수가 없고, 내부의 구현이 한 줄로 끝나는 함수는 가독성을 위해서 연산프로퍼티로 변경하였습니다.
- 이 부분이 단순한 가독성 이외에 어떤 장점이 있을지 궁금합니다.
### STEP 1 Answers
#### Q. "메서드를 연산프로퍼티로 사용하는 방식의 장점이 궁금합니다." 의 답변
>우선 연산 프로퍼티를 사용함에 있어서 저는 크게 두가지를 이점으로 생각하고 있습니다!
말씀하신것처럼 첫번째로는, 가독성이죠!
아무래도 메서드에서 할일을 피할 수 있으며 프로퍼티 선언 시 응집해 관심사를 모아줄 수 있는것이 가독성 향상에 많은 도움이 될 것이며 추후 유지보수에도 편리하겠죠.
또한 코드의 양도 연산 프로퍼티를 사용하면 조금이라도 줄 수 있으니 클린 코드가 되지 않을까 싶어요.
두번째로, 관심사 분리와 겹치는 내용인데 은닉화 할 시에도 편리합니다.
예를들어 A라는 타입에서 a라는 평범한 저장 프로퍼티가 있고 b라는 프로퍼티는 a가 존재하느냐에 따라 Bool 값을 가지는 변수라고 생각해보죠..!
그러면 B라는 타입에서 A라는 타입을 초기화 시키고 사용할때 a와 b가 모두 저장 프로퍼티로 존재한다면 a와 b의 값을 모두 지정해주거나 혹은 A 타입에서 a 프로퍼티를 판단해 b의 값을 저장시키는 메서드를 만들고 이를 호출해야겠죠?
근데 그렇게도 할 수 있겠지만 그렇다면 B라는 타입은 b를 직접 접근할 필요가 없을때도 있을것이고 굳이 b값까지 주는것은 B가 하는 역할에 어긋날 수 있다고 생각해요.
반면 연산 프로퍼티를 사용한다면 위의 이슈들을 깔끔하게 해결해줄 수 있어요.
즉 B라는 타입에서는 A를 이니셜할때 a만 지정해주면 모두 끝낼 수 있지 않을까해요ㅎㅎ
저는 이렇게 생각했는데 여러분들이 제 의견을 듣고 사용 기준의 정립이 되면 좋겠습니다!
### STEP 1 Debugging
#### Command Line Tool에서 Unit Test를 위해서 `@testable import` 을 사용할 때 모듈을 찾지 못하는 문제가 발생.

<img src = "https://user-images.githubusercontent.com/96932116/177295560-b2f8ac7d-bf2d-4d97-b77b-75ccaa0fc1f0.png" width="500" height="100">   
          
- 문제 해결을 위한 시도 
    - Unit Testing Bundle을 사용해서 직접 프로젝트 target을 추가했다.
    <img src = "https://i.imgur.com/6B7tJpG.png" width="500" height="300"> 
    - Scheme도 직접 추가하는 방법을 사용.
    1. <img src = "https://i.imgur.com/fZ3vgDw.png" width="500" height="400">
    2. <img src = "https://i.imgur.com/uDCXPub.png" width="600" height="400">
        
    - 마지막으로 테스트에 사용되는 클래스의 target Target Membership을 추가했다.
    <img src = "https://i.imgur.com/9b9xxIp.png" width="500" height="700">
- 테스트 파일에서 `@testable import`를 사용하지 않아도 문제가 일어나지 않았다.
<img src = "https://i.imgur.com/kFp6l0O.png" width="500" height="500">

[참고 페이지](https://jwonylee.tistory.com/entry/XCode-Swift-Command-Line-Tool-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%EC%97%90%EC%84%9C-%EC%9C%A0%EB%8B%9B-%ED%85%8C%EC%8A%A4%ED%8A%B8-%ED%95%98%EA%B8%B0)
### STEP 1 Concepts
- Doubly Linked List
- Queue 
- Generics
### STEP 1 Reviews And Update
[PR link](https://github.com/yagom-academy/ios-bank-manager/pull/183)