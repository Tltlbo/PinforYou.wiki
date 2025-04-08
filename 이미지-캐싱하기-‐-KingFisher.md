| <img width="866" alt="image" src="https://github.com/user-attachments/assets/321eae11-2085-4385-abfa-57df27e69431" />|
|-----------|

테이블 뷰에서 셀에 필요한 이미지를 가져오기 위해 반복해서 API를 요청하면 불필요한 오버헤드 발생합니다.

| <img width="866" alt="image" src="https://github.com/user-attachments/assets/34ba2dd3-a336-4c5c-8634-cf730228123f" /> |
|-----------|

캐싱을 구현하기 위해서는 Swift에서 지원하는 NSCache를 활용해 받아온 이미지를 캐싱하고 불러오는 과정을 하는 일련의 클래스를 따로 작성해줘야하는 번거로움이 발생했습니다.

| <img width="866" alt="image" src="https://github.com/user-attachments/assets/e9eddc88-a0a1-49a0-b4af-5eec2e87ebb6" /> |
|-----------|

구현의 번거로움을 막기 위해 KingFisher를 활용해 이미지가 저장된 url을 주면 스스로 다운로드하고 캐싱하는 과정을 위임하여 간단하게 구현할 수 있었습니다.