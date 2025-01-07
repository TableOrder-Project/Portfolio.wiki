# 담당 : 관리자 공지사항 페이지 CRUD Spring Boot , React , 실시간 MQTT 

- 

--- Notice 
- 공지 생성 createNotice()
- 공지 조회 fetchNotices()
- 공지 수정 updateNotice()
- 공지 삭제 deleteNotice()

  **※MQTT Mosquitto 사용 - QOS1 메세지 최소 1회 이상 전달, 가장 적은 메세지 양**

- Service 사용 
  특정 공지사항 조회 메소드 수정이나 삭제 작업 전 해당 ID의 공지사항이 실제로 존재하는지 검토

- Authorization String authHeader를 통해 관리자가 직접 수정 및 삭제를 할 수 있게 구성 

- End-Point가 /notice/list.do로 공지 및 점검 내용을 확인할 수 있도록 리스트 구성 

- Troubleshooting
  MQTT 2개중 하나가 다른 곳을 전달하고 있지만 그 부분은 사용하지 않음 / 공지 전달용 

**관리자 공지사항 작성**
![공지사항 MQTT 재수정](https://github.com/user-attachments/assets/5b290b49-d250-49bd-8662-70edb9ad7655)
![image](https://github.com/user-attachments/assets/6a6d4f35-abe0-4fb3-8fd6-bb952a3acd67)

---

![image](https://github.com/user-attachments/assets/3bfcbfcc-5e13-42ee-83b4-ae45ddd5e99b)

**공지사항 CRUD 및 수정・삭제 시 사장님 화면에도 즉시 반영**