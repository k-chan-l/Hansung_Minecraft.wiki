# Hansung Minecraft


---


## 구조도


![drawing](https://user-images.githubusercontent.com/71301248/154488712-aa176ae9-f051-4503-b560-b40fe321db36.png)

간단하게는 다른 모든 플러그인들이 Lungrow Event를 통해 다른 플러그인과 주고받는 구조이다.


---


## 동작 순서도


![drawing](https://user-images.githubusercontent.com/71301248/154488720-753d5a85-054b-40b3-956e-5c3a31e232c8.png)

1. 서버가 시작되고 플레이어가 접속(playerJoinEvent)하면 해당 플레이어의 닉네임을 바탕으로 http get요청을 통해 DynamoDB에서 해당 플레이어의 정보 JSON String형식으로 받아온다(httpGetClearEvent).

2. JSON String형식으로 받아오면(httpGetClearEvent) 해당 JSON 데이터에서 가장 최신의 데이터를 찾아 사용가능한 형태(JSON Object)로 가공하고 JsonObjectParsingEvent에 JSON Object를 담아 서버에 이벤트를 호출한다.


---


![drawing](https://user-images.githubusercontent.com/71301248/154488725-d24307d3-a0fc-43d7-a812-fe1d652e461b.png)

1. JsonObjectParsingEvent를 받으면 JSON Object에서 npc의 도착지점을 받는다.

2. npc 도착지점 확인 후 npc를 생성한다.

3. npc 생성 후 바로 이동하면 npc가 순간이동하는 현상이 있어 5초간 대기한다.

4. 5초간 대기 후, npc 이동 중 일정거리 이상 멀어질 경우 npcSpeakEvent를 호출하여 해당 npc와 출력할 대사를 담아 이벤트를 호출한다.


---


![drawing](https://user-images.githubusercontent.com/71301248/154488737-7ad39605-0c17-4e4d-9723-1acd0f58c9ab.png)

1. npcSpeakEvent가 실행되면 npc위에 말풍선을 띄운다.(Holographic Display 이용)


---


![drawing](https://user-images.githubusercontent.com/71301248/154488746-8b50ed9d-2ae4-4a14-8669-29ced4982ba9.png)

1. JsonObjectParsingEvent를 통해 받은 JSON Object에서 MQTT에서 구독할 Subject를 뽑아낸다.

2. MQTT 클라이언트를 연결하고 Subject를 구독한다.

3. 구독된 MQTT 클라이언트에서 메시지가 도착하면 해당 메시지의 inhale, exhale값을 추출해서 event에 담아서 호출한다.


---


![drawing](https://user-images.githubusercontent.com/71301248/154489151-4d05a50c-5a4d-4bcd-adcf-0430ccf8f79c.png)

1. lungrowValueUpdateEvent를 통해 받은 inhale, exhale 값으로 MqttHolo의 값을 업데이트 한다.

2. 호흡측정 단계에 따라 inhale, exhale 상태 변화를 측정해서 단계를 변경한다.

3. buildblock의 갯수가 가득차면 ButtonClickedEvent를 활성화 하고 그 상태에서 버튼을 클릭하면 block을 초기화한다.


---


![drawing](https://user-images.githubusercontent.com/71301248/154488759-1b27cd24-81f1-42a3-b321-8af3ca4c40a6.png)

1. JsonObjectParsingEvent를 통해 JSON Object를 받아 저장한다. 

2. 저장한 JSON 오브젝트에 플레이어의 이동경로를 추적하여 저장한다.


---


![drawing](https://user-images.githubusercontent.com/71301248/154488771-ecda865c-0c10-4650-8e9f-66d8f96c14b6.png)

1. 플레이어 종료시 playerQuitEvent를 발생 Checkpath의 경우 지금까지 기록된 경로를 모두 저장 그후 현재 시간까지 JSON Object의 SK 저장한다.  Mattholo의 경우 해당 플레이어의 holographic display를 전부 삭제, Mqttlungrow의 경우 lungrow 커넥션을 종료한다, NPCPlugin은 생성된 NPC를 삭제한다.

2. JSON Object를 추가한 playerExitWithJsonObejctEvent를 호출한다.

3. 해당 JSON Object를 http connection으로 전달한다.

4. 해당 JSON Object를 post method를 통해 DynamoDB로 전달한다.