<img width="1000" alt="image" src="https://github.com/user-attachments/assets/99fa7e93-2029-4409-b9b5-7e2659b0cb9b" />

SwiftUI구조에서는 ViewController라 할 수 있는 객체를 만들기 까다롭기 때문에 MVC 패턴을 사용하기 어려운 문제가 있어 MVVM 패턴을 적용하기로 하였습니다. SwiftUI에서 지원하는 Observable 관련 프로퍼티 래퍼를 이용하여 ViewModel이 Model의 변화를 감지하고 UI에 전달하며, View의 이벤트를 받아 Container, Service의 흐름대로 요청한 정보를 받아오는 일련의 과정으로 진행되게 만들었습니다.