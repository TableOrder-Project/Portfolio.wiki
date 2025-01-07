# 담당 : 관리자 공지 페이지 CRUD , React , 실시간 MQTT 

![공지사항 MQTT 재수정](https://github.com/user-attachments/assets/5b290b49-d250-49bd-8662-70edb9ad7655)

- Service 사용 
  특정 공지사항 조회 메소드 수정이나 삭제 작업 전 해당 ID의 공지사항이 실제로 존재하는지 검토
  **※MQTT Mosquitto 사용 - QOS1 메세지 최소 1회 이상 전달, 가장 적은 메세지 양**

- Troubleshooting
  MQTT 2개중 하나가 다른 곳을 전달하고 있지만 그 부분은 사용하지 않음 / 공지 전달용 
 