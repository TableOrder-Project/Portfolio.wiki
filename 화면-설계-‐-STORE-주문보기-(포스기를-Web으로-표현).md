# 담당 : Android Kotlin, React 실시간 MQTT (Audio 포함)

- Android Tablet 주문 데이터를 React로 전송, 2개 이상 메뉴는 팝업으로 확인
  (각 테이블에서 주문 요청후 메뉴 상태 (isAvailable) 실시간 업데이트)
  ※Mosquitto 사용 - QOS1 메세지 최소 1회 이상 전달, 가장 적은 메세지 양
- 주문 전달시 알림음 (Audio Context를 활용한 Component로 forwardRef를 활용)

https://youtu.be/BYwgC0jOrKk



![image](https://github.com/user-attachments/assets/b077ab82-f673-4de1-b8ff-262888833629)
