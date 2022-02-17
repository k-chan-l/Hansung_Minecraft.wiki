# JAVA API 만들기

JAVA로 만든 파일을 API로 만들어 다른사람이 사용하게 편하게 만들기 위해서는 API를 만들어야 한다. 이곳에서는 Intellij를 통해 만드는 방법을 설명한다.


## JAVA DOC 만들기

JAVA DOC은 만든 java 파일의 설명을 html 문서로 만든 것인데 구글에 java api라고 입력하면 나오는 그러한 사이트 같은 것들이다.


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
```


만드는 방법은 간단하게 /**이런식으로 시작하고 닫는 방식으로 만들면 된다.

intellij에서는 해당 부분에 커서를 올리고 shift를 두번 누르면


![alt_text](https://user-images.githubusercontent.com/71301248/150760572-e52f9103-0055-4f30-b6d6-e6cd78314467.png "image_tooltip")


이런 식으로 창이 나오는데 문서 주석 수정을 누르면 해당 부분에 주석을 입력할 수 있도록 창이 나온다.


```
/**
* @return
*/
public String getMessage() {
   return message;
}
```


클릭을 하면 이렇게 설명해야 할 부분을 자동으로 만들어주며 해당 부분에 설명을 입력하면 된다.

입력이 완료되었다면 당장 해당 메소드를 호출한 곳으로 가서 마우스를 위에 올려보자


![alt_text](https://user-images.githubusercontent.com/71301248/150760582-f4dbb4a5-441a-4085-97f2-2a2f63e3b001.png "image_tooltip")


이런식으로 방금 작성한 설명이 올라가 있는 것을 알 수 있다.


### javadoc 파일 생성

위의 방법으로 설명이 필요한 메소드를 만들었다면 해당 설명들을 모아서 문서로 만들 수 있다. 해당 class로 가서 다시 shift를 두 번 누르면 


![alt_text](https://user-images.githubusercontent.com/71301248/150760590-e6dd1caf-11c2-462b-861a-9d7c7c79ec32.png "image_tooltip")


javadoc 생성이 있는데 이걸 클릭 한다.

그러면 이런식으로

![alt_text](https://user-images.githubusercontent.com/71301248/150760598-dab9f90d-e2fd-4165-8452-69550dc68f5c.png "image_tooltip")

나온다.

javaDoc 생성 범위는 만들고 싶은 부분을 지정하면 되는데 전체를 사용하려면 전체 프로젝트를 사용하면된다. 이 문서에서는 방금 만든 한 파일을 범위로 지정한다.

생성 옵션 부분에서는 출력 디렉터리를 지정해 주면된다. 

그 아래에 private,package,protected,public이 있는데 private로 지정된 것 까지 전부 다 생성하려면 private를 선택하면 되고 공개하고 싶은 부분까지 하나씩 수준을 낮추면 된다.

그아래 기타 명령줄 인수가 중요한데 설명을 한글로 사용했으면

-encoding UTF-8 -charset UTF-8 -docencoding UTF-8

부분이 필수적으로 들어가야 한글이 깨지지 않는다.

그 후 확인을 누르면 이렇게 html파일이 생성된다.
![alt_text](https://user-images.githubusercontent.com/71301248/150760612-f59096cc-05c8-44bf-a121-2e902635cab0.png "image_tooltip")


클릭해서 들어가보면 설명까지 잘 나와있는 것을 확인 할 수 있다.


![alt_text](https://user-images.githubusercontent.com/71301248/150760621-931a8d27-7ffc-4300-9796-3bbd21ec39a7.png "image_tooltip")
