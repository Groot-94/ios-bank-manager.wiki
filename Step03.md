## 3️⃣ STEP 3
### STEP 3 Questions
#### DispatchQueue와 OperationQueue 중 어떤 방식으로 큐를 구현할지 고민을 했습니다. 
- Operation의 경우 상태를 알려주는 메서드를 활용해 실행 상태를 알 수 있습니다.
또한 종속성 추가, 재사용, 취소, 일시 중지 등과 같은 작업을 진행할 수 있습니다.
고객 업무에 따라 다른 쓰레드에서 처리해주는 작업은 위와 같은 메서드가 필요없었기에 최종적으로 DispatchQueue를 사용하였습니다.

#### `notify()` 사용 시 DispatchGroup에 등록한 작업들이 끝나기를 기다리지 않고 다음 코드를 실행하는 문제가 있었어서 고민을 했습니다.
- notify 메서드는 DispatchGroup의 모든 작업이 끝나기를 기다렸다가 코드 블록을 실행시켜준다고 알고 있습니다.
원래는 코드 블록안에 `printCloseMessage()` 를 넣어줘서 호출하려고 했지만, 
`notify()` 메서드를 사용하는 순간 아래 사진과 같은 현상이 나타났습니다.
`wait()`를 사용하여 이 문제를 해결했지만 왜 `notify()`가 기다리지 않고 main의 다음 작업(`printStartMessage()`)을 실행하는지 궁금합니다!

- 실행 코드 
```swift
struct ConsolManager {
    func execute() {
    menuLoop:
        while true {
            printStartMessage()
            switch readLine() {
            case BankStatus.opening.menu :
                let totalCustomer = executeWork()
            case BankStatus.closed.menu :
                break menuLoop
            default :
                print("잘못된 입력입니다.")
            }
        }
    }

    func executeWork() -> Int {
        let bankManagers = DispatchGroup()
        // ... 코드 생략
        let totalCustomer = bank.customerQueue.count
        let startTime = CFAbsoluteTimeGetCurrent()
        
        // ... 코드 생략
        
        let totalTime = CFAbsoluteTimeGetCurrent() - startTime
        
        // ⭐️notfiy 사용 부분
        bankManagers.notify(queue: .main) {
            printCloseMessage(totalCustomer, totalTime)
        }
        return totalCustomer
    }
        
    // ... 코등 생략
}
```

<img src = "https://i.imgur.com/K8wBUhS.png" width="180" height="700"> 

### STEP 3 Answers
#### notify() 사용 시 DispatchGroup에 등록한 작업들이 끝나기를 기다리지 않고 다음 코드를 실행하는 문제가 있어 고민을 했습니다.
요 부분에 대한 저의 의견을 말씀드리겠습니다..!
우선 디스패치 그룹을 사용하려면 디스패치큐들이 해당 그룹에 enter가 되야하고 작업이 비동기적으로 처리된 후 leave를 통해서 빠져나와야하는걸로 알고 있어요. 그렇기에 위 예시로 해주신 코드만 본다면 사실상 group.enter(), group.leave()와 같은 처리가 보이지 않는데 이와 연관이 있지 않을까요??
즉 해당 구조에서는 전체적인 업무의 시작과 끝에서 만들어둔 그룹을 이용하려면 enter와 leave를 통해 실제적인 사용처리가 있어야할것 같아 보여요.
그렇다면 원하시던 notify 사용이 문제없을거라 생각합니다🙋🏻
해당 notify를 정의한 코드 이전에 앞서 말한 업무 처리들이 쭈욱 다 이뤄지게끔 구성하면 원하는 결과를 도출할 수 있을거라 생각해요!
이와 관련해서 여러분과 동일하다고 생각되는 문제에 대한 레퍼런스를 공유드립니다!
https://stackoverflow.com/questions/49376157/swift-dispatchgroup-notify-before-task-finish
### STEP 3 Debugging
#### 비동기 처리 시 모든 업무시작이 출력된 후 업무완료가 출력되는 문제  
|문제가 발생한 출력|정상 출력|
|:---:|:---:|
|<img src = "https://i.imgur.com/ZJf3rBZ.png" width="200" height="500">    |    <img src = "https://i.imgur.com/UthR4c6.png" width="200" height="500">|
    
- 원인 분석
     - 스레드의 수를 제어하지 않고 실행했기 때문에, work 함수를 workQueue에 넣어주는 만큼 스레드가 할당된다. 그러므로 모든 업무를 시작하는 시점이 거의 동일하게 진행된다는 점을 발견.
    ```swift
    // 문제 코드
    static func work(customer: Customer, time: TimeInterval) {
            print("\(customer.name) 고객 \(customer.business.part) 시작")
            Thread.sleep(forTimeInterval: time)
            print("\(customer.name) 고객 \(customer.business.part) 완료")
        }

    workQueue.async(group: bankManagers) {
                BankManager.work(customer: customer, time: time)
            }
    ```
- 해결 방법
    - DispatchSemaphore를 사용해 workQueue에서 사용할 스레드의 개수를 정해주는 방법으로 문제 해결. 
    ```swift
    // 수정 코드
    workQueue.async(group: bankManagers) {
                semaphore.wait()
                BankManager.work(customer: customer, time: time)
                semaphore.signal()
            }
    ```
    
### STEP 3 Concepts
- Synchronous, Asynchronous
- GCD(Dispatch Queue)
- Concurrency Programming
### STEP 3 Reviews And Update
[PRlink](https://github.com/yagom-academy/ios-bank-manager/pull/203)