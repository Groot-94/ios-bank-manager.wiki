## 4️⃣ STEP 4
### STEP 4 Questions
#### 초기화 버튼 클릭 시 BlockOperation의 cancle() 메서드를 이용해서 진행중이던 operation을 중지했지만, 작업이 계속 실행되는 문제가 있었습니다.
- 대기중, 업무중 화면에 Label을 삽입, 삭제 해주는 비동기 처리문은 cancle()을 이용해서 중지가 가능했습니니다.
```swift
OperationQueue.main.addOperation(labelOperation)

labelOperations.append(labelOperation)

self.labelOperations.forEach {
            $0.cancel()
        }
```
- `하지만, 실제 업무를 처리하는 workOperation도 똑같은 방법으로 중지했을 때 계속 실행되는 문제가 있었습니다.`
```swift
workOperations.append(workOperation)

customQueue?.addOperation(workOperation)

self.workOperations.forEach {
            $0.cancel()
        }
```
- 이러한 문제가 나타나는 이유를 찾지 못해서 질문을 드립니다.. 단순히 main 스레드에서 실행하는 작업과 global 스레드에서 실행하는 작업의 차이인지.. 어떤 부분이 문제일지 찾지 못했습니다!
### STEP 4 Answers
### STEP 4 Concepts
- Operation Queue
- UIKit Concurrency 
### STEP 4 Reviews And Update