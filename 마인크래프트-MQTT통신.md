# 마인크래프트 MQTT통신

Lungrow 디바이스에서 블루투스 통신을 통해 스마트폰으로 inhale 값과 exhale 값을 전달하면 스마트폰에서 MQTT 통신을 통해 inhale 값과 exhale값을 **Lungrow/YOUR-EMAIL-ADDRESS/data**주제로 보낸다.

이 플러그인의 핵심은 주제로 보낸 json 데이터를 구독하여 스마트폰에서 MQTT 브로커로 데이터가 보내질때마다 갱신하여 그에 따라 변화 하는 것이다.


## MQTT 접속 설정

MQTT 브로커에 접속을 하려면 클라이언트를 구성해야 하는데 JAVA에서는 `org.eclipse.paho.client.mqttv3`

를 이용하여 클라이언트를 만든다.


```
public class MinecraftMqttClient implements MqttCallback {
   MqttLungrow mqttLungrow;
   MqttClient client;
   MqttConnectOptions connOpt;
   Logger logger;
   String Topic;

   public MinecraftMqttClient(Logger logger) {
       this.logger = logger;
   }
public void setup(String brokerUrl, String clientId, String topic, String Username, String Password, MqttLungrow mqttLungrow) throws MqttException {
   //setup mqttLunggrow
   this.mqttLungrow = mqttLungrow;
   // Start connection setup with password
   Topic = topic;
   connOpt = new MqttConnectOptions();
   connOpt.setCleanSession(true);
   connOpt.setAutomaticReconnect(true);
   connOpt.setKeepAliveInterval(30);
   connOpt.setUserName(Username);
   connOpt.setPassword(Password.toCharArray());

   MemoryPersistence persistence = new MemoryPersistence();

   client = new MqttClient(brokerUrl, clientId);
   client.setCallback(this);
   client.connect(connOpt);

   // Setup subscriber
   int subQoS = 0;
   client.subscribe(Topic, subQoS);
}
```


코드는 기존의 예제코드를 변형해서 만들었으며 이 코드에서 주의깊게 봐야하는 부분이 connOpt.setUserName, connOpt.setPassword 이 두 부분인데 이부분은 사용하는 MQTT 브로커에 이름과 비밀번호가 설정 되어있어서 접속을 위해 추가한 부분이다. 예제에서 사용할 부분을 설정했으니 실행을 해보았다.


### 통신방법 변경

접속을 실행하려니 계속해서 접속이 되지 않았다. 웹 페이지를 통해 접속을 할 때와 차이를 비교해보니 


![alt_text](https://user-images.githubusercontent.com/71301248/150677418-0a8fac06-f4ca-4524-a906-ca54e7d2bbdc.png "image_tooltip")



웹 페이지 에서는 접속 방식이 SSL로 되어있는 것을 확인하고 다시 접속 시도를 해 보았는데 여전히 접속이 되지 않았다.

원인을 찾아 스마트폰으로 MQTT를 이용하여 연결을 해보니 원인을 찾았다.

웹 페이지의 클라이언트는 web socket 방식을 이용하여 접속을 하는데 이럴경우 ssl접속시의 주소가 ssl://가 아니라 wss://로 시작해야 접속이 된다.


## JSON 파일 분리

접속이 원활하게 되니 이제 MQTT로 받아들인 데이터를 정리해서 뽑아내야 한다. JSON을 다루는 라이브러리는 많은데 여기서는 구글에서 만든 Gson을 이용하였다. 개인적으로는 가장 코드가 간편해 보여서 골랐다.


```
public class jsonParsing {
   MqttLungrow mqttLungrow;
   String message;
   String inhale;
   String exhale;
   Logger logger;

   public jsonParsing(String message, Logger logger, MqttLungrow mqttLungrow){
       this.mqttLungrow = mqttLungrow;
       this.message = message;
       this.logger = logger;
   }

   private boolean keyValueParsing(){
       // gson을 이용하여 json string을 객체로 바꾼다.
       if(message == null) {
           logger.severe("mqtt message is null");
           return false;
       }
       JsonElement element = JsonParser.parseString(message);

       if(!element.isJsonObject()) {
           logger.severe("element is not json object");
           return false;
       }
       JsonObject jsonObject = element.getAsJsonObject();

       if(!jsonObject.has("inhale")) {
           logger.severe("inhale value is null");
           return false;
       }
       inhale = jsonObject.get("inhale").getAsString();

       if(!jsonObject.has("exhale")) {
           logger.severe("exhale value is null");
           return false;
       }
       exhale = jsonObject.get("exhale").getAsString();
       return true;
   }

   public void updatemqttValue(){
       if(!keyValueParsing())
           return;
       int inhaleValue = Integer.parseInt(inhale);
       int exhaleValue = Integer.parseInt(exhale);
       mqttLungrow.updateValue(inhaleValue, exhaleValue);
   }

}
```


위의 코드를 사용했는데 생성자 부분은 넘어가고 keyValueParsing부분을 자세히보면 먼저 null값 검사를 한다. null이 아니면 메시지를 json 객체로 만들고 그 후 만들어진 json 객체가 정상적인 객체인지 다시 확인을 한다. 일일이 확인을 하는 이유는 이부분에서 문제가 발생하면 이 코드와 연결되어있는 MQTT 통신 연결이 끊기기 때문이다. 이렇게 끊기면 정상적으로 끊긴게 아니라서 클라이언트가 자동으로 다시 재접속 시도를 하지 않아 서버를 종료해야 해서 이부분에서 오류를 잡아준다.

그 뒷부분도 json 객체에 inhale 값과 exhale 값 모두 정상적으로 존재하는 지를 확인하고 저장하는 코드이다.

그 아래 updatemqttValue코드는 위에서 설명한 저부분이 정상적이지 않으면 종료하고 아닐경우 플러그인의 value를 업데이트 하는 코드이다. 이코드는 public 코드로 직접 실행되는 코드는 이코드이다.

이코드에서 문제점을 발견했는데 현재는 하나의 장치만 사용하니 문제가 없지만 추후에 장치를 늘릴경우 inhaleValue와 exhaleValue를 저장하는 방식을 메인이 아닌 따로 객체를 생성해서 관리해야 전체적으로 오류가 발생하지 않을 것 같다.


## EVENT 발생

main class, 이 코드에서는 MqttLungrow 클래스에 있는


```
public void updateValue(int inhale, int exhale){
   this.inhale = inhale;
   this.exhale = exhale;
   getLogger().info("exhale inhale value is updated\ninhale : " + this.inhale + " exhale : " + this.exhale);
   lungrowValueUpdateEvent event = new lungrowValueUpdateEvent("Sample Message");
   event.updateValue(this.inhale, this.exhale);
   Bukkit.getScheduler().runTask(this, () -> Bukkit.getPluginManager().callEvent(event));
}
```


이 코드를 보면 event를 부르는데 바로 이벤트를 부르는게 아닌 스케줄러를 이용해 스케줄을 등록을 하고 거기서 이벤트를 실행시킨다. 이는 bukkit 플러그인에서 이벤트를 비동기적으로 실행해야 작동되도록 만들어서 이런 방식을 사용해야 직접 이벤트를 호출할 수 있다.

그리고 코드를 보면 lungrowValueUpdateEvent라는 커스텀 이벤트가 존재하는데


```
/**
* lungrowValueUpdateEvent 입니다.
* MQTT 값이 전송되어 Inhale value와 exhale value가 업데이트 되었을 때 호출됩니다.
*/
public final class lungrowValueUpdateEvent extends Event{
   private static final HandlerList handlers = new HandlerList();
   private String message;
   private int inhale = 0;
   private int exhale = 0;


   /**
    * @param message 전달받는 테스트 인자입니다.
    */
   public lungrowValueUpdateEvent(String message) {
       this.message = message;
       Bukkit.getServer().getLogger().info("lungrowEventEnable");
   }

   public String getMessage() {
       return message;
   }

   @Override
   public @NotNull HandlerList getHandlers() {
       return handlers;
   }

   public static HandlerList getHandlerList() {
       return handlers;
   }

   /**
    * @param inhale 이벤트를 통해 전달 할 inhale value를 업데이트 합니다.
    * @param exhale 이벤트를 통해 전달 할 exhale value를 업데이트 합니다.
    */
   public void updateValue(int inhale, int exhale){
       this.inhale = inhale;
       this.exhale = exhale;
   }

   /**
    * @return 이벤트에 저장된 inhale값을 돌려줍니다.
    */
   public int getInhale(){
       return inhale;
   }

   /**
    * @return 이벤트에 저장된 exhale값을 돌려줍니다.
    */
   public int getExhale(){
       return exhale;
   }
}
```


이런식으로 구성되어있고 이벤트가 실행되면 이벤트 객체에 필요한 정보를 담아 뿌리게 되고

리스너가 존재하면 해당 이벤트를 캐치해서 이벤트 객체 안에 있는 정보를 꺼내 반응하게 된다.

이렇게 이벤트를 활용하면 도중에 코드에 문제가 생겨도 이벤트 이후에 있는 코드 작성중 문제가 생기면 해당 부분만 수정하면 되서 이득이 된다.

그리고 이벤트를 기준으로 플러그인을 생성하면 구조가 더 단순해 지는데 동일한 커스텀 이벤트를 다른 플러그인에서 공유 할 수 있는 방법을 사용하면 가능 할 것 같다.

---

이벤트를 통해서 사용되도록 코드를 변경하였다.

이벤트 전용 메소드 제작방법은 [여기](https://github.com/k-chan-l/Hansung_Minecraft/wiki/%EB%A7%88%EC%9D%B8%ED%81%AC%EB%9E%98%ED%94%84%ED%8A%B8-JAVA-API#%EC%99%B8%EB%B6%80%EC%97%90%EC%84%9C-%EC%82%AC%EC%9A%A9%EA%B0%80%EB%8A%A5%ED%95%9C-%EB%9D%BC%EC%9D%B4%EB%B8%8C%EB%9F%AC%EB%A6%AC-%EB%A7%8C%EB%93%A4%EA%B8%B0)를 참조하면 된다.
