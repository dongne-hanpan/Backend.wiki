
로컬에서 웹소켓 채팅 기능을 구현하는 과정에서 메세지 내용을 담아 송/수신을 구현하였으나, 수신이 작동하지 않음.

![1](https://user-images.githubusercontent.com/108056051/189044014-1be021d9-574c-47e4-b1e3-658019b7a714.JPG)


몇가지 원인을 짚으면서 문제를 찾아가기로 판단함.

1. 스프링 시큐리티에서 채팅을 허용하는 api"/app/chat" 관련 주소를 인증 시 허용했었음 -> 테스트용으로 미인증허용으로 임시수정
2. 웹소켓 설정해주는 websocketconfig, MessageController에서 주소가 일치하지 않았음 -> 주소 리펙토링
![image](https://user-images.githubusercontent.com/108056051/189073754-d0b720c6-c0ce-4b19-b954-bbe49c6ed318.png)   
registerStompEndpoints메서드로 웹소켓 작동주소 설정
configureMessageBroker메서드에서 메세지들을 낚아채서 해당 주소로 처리

![image](https://user-images.githubusercontent.com/108056051/189072430-c116b26a-e547-4cbd-ad1d-f5c23f277887.png)   
ConvertAndSend 메서드의 destination이 미일치, 주소 뒤에 + match_id 붙히지 않음.

3. 테스트용 임시 뷰인 script.js에서 헤더에 엑세스토큰을 넣는 코드가 없었으나, 매치방 작성 및 입장에서 엑세스토큰을 요구했음 -> 토큰부분을 제외하고 테스트 완료
(추후 프론트 작업물과 연결하면서 토큰넣은 매치방 채팅 구현을 확인할 예정)
