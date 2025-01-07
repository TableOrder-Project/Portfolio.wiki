# 담당 : Android Kotlin, React 실시간 MQTT (Audio 포함)

- Android Tablet 주문 데이터를 React로 전송, 2개 이상 메뉴는 팝업으로 확인
  (각 테이블에서 주문 요청후 메뉴 상태 (isAvailable) 실시간 업데이트)
  ※Mosquitto 사용 - QOS1 메세지 최소 1회 이상 전달, 가장 적은 메세지 양
- 각 매장의 ID를 받아와 주문보기로 표시되며 중복 안됨
- 주문 전달시 알림음 (Audio Context를 활용한 Component로 forwardRef를 활용)

![image](https://github.com/user-attachments/assets/9dd847b1-716f-4cab-a334-430aed582609)


### **Please Click The Link** - **https://youtu.be/BYwgC0jOrKk**


- 주문이 들어오면 이렇게 표시
![주문보기 MQTT](https://github.com/user-attachments/assets/7df97213-75ae-402c-b2fe-a667568e80a3)


 # 주문시 이렇게 전달

![image](https://github.com/user-attachments/assets/b077ab82-f673-4de1-b8ff-262888833629)

---

**React**

```javascript
useEffect(() => {
  const client = connectMqtt();
  
  client.subscribe('/b~~/c~~/orders');
  
  client.on('message', (message) => {
    if (message.action === 'newOrder') {
      processNewOrder(message);
    }
  });
}, []);
```

**Kotlin**
```kotlin
private fun sendOrder(order: Order) {
    val orderData = mapOf(
        "action" to "newOrder",
        "orderId" to order.id,
        "table" to order.table,
        "items" to order.items
    )
    
    mqttClient.publish("b~~~/c~~~/orders", orderData)
}
```
---

# 결과 Postman

![image](https://github.com/user-attachments/assets/88f772ea-4bdf-41fd-8591-569576172f2f)

# Troubleshooting 

![image](https://github.com/user-attachments/assets/ce6a95e7-08f0-40bb-8b50-de185a1df0cf)

프로젝트 진행중 React에서 Android로 메뉴 품절 처리 데이터를 전송하는 과정에서 Handler/Looper 사용할때 JSON 파싱 문제가 발생했고
데이터 처리 시 Entity 간 양방향 관계로 인한 순환 참조 문제로 이 문제 해결
