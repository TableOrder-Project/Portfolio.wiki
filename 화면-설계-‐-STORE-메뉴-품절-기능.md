# 담당 Android Kotlin에서 React로 실시간 MQTT

![image](https://github.com/user-attachments/assets/06ccedd6-6fdd-4ca3-976c-a6501ea6b089)

# Please Click The Link - https://www.youtube.com/watch?v=n2JuFzkGT9Y


- 메뉴 중 재료 소진 시 사장님이 Web에서 품절 설정 가능
- Handler와 Looper를 활용한 Main Thread UI Update
- LiveData를 활용한 메뉴 상태 관리와 품절 처리

※ Mosquitto 사용 - QOS1 메세지 최소 1회 이상 전달, 가장 적은 메세지 양

---

(Troubleshooting)

![image](https://github.com/user-attachments/assets/e1260d98-0101-4816-a759-368d7cbb9623)

- 품절 기능 프로젝트 진행 중 React에서 Android로 메뉴 품절 처리 데이터를 전송하는 과정에서 Handler/Looper 사용할때 JSON 파싱 문제가 발생했고
  데이터 처리 시 Entity 간 양방향 관계로 인한 순환 참조 문제로 이 문제 해결을 위해 Menu Entity에 @JsonIgnore 을 직렬화하여 과정의 순환 참조를 방지함
- Okttp3를 사용해 디버깅하며 어디가 문제인지 해결할 수 있었음

