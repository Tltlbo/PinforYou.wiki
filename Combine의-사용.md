|<img width="740" alt="image" src="https://github.com/user-attachments/assets/be7b9d6f-3447-4cf5-90f7-261e2dd60ab0" />| ![image](https://github.com/user-attachments/assets/e6dce7ee-5926-4c46-a108-50e8dfef9734)
|-----------|------------|

API통신은 비동기적으로 이루어져야 하므로 비동기 이벤트에 대한 작업을 핸들링 해줄 필요가 있었습니다. iOS에서 지원하는 Combine 프레임워크를 이용하여 ViewModel측에서 Container에 등록된 서비스의 요청 함수를 구독하고 비동기 함수 동작에 대한 리턴값이 들어오면 해당 값을 model에 비동기적으로 전달하게 하였습니다.


