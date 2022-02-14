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



## 외부에서 사용가능한 라이브러리 만들기

윗부분과는 관련이 없지만 외부 프로젝트에서 지금 만든 프로젝트를 사용할 수 있게 하기 위해서는 라이브러리를 만들어야 한다.

만들어야 하는 라이브러리는 사용하는 사용하는 빌드 툴에 따라 달라진다. 여기서는 maven 을 이용하여 만들어 보겠다.


### 라이브러리 생성

라이브러리를 만드는 방법은 기존의 jar 파일을 만드는 방식과 다를게 없다.

maven의 lifecycle을 이용하는 방법인데

mvn clean, mvn package, mvn install 이 3 명령어를 순서대로 실행해 주면된다.


![alt_text](https://user-images.githubusercontent.com/71301248/150760647-d6ad2905-4134-4250-bdd1-76f1eee9efe6.png "image_tooltip")


이를 완료하면 로컬에 끌어다 쓸수 있는 라이브러리가 생긴다.

일반적으로 C:\username\.m2\repository\[package name]에 생기게 된다.


![alt_text](https://user-images.githubusercontent.com/71301248/150760656-2d344863-3be3-45d4-a529-54fece680dd2.png "image_tooltip")
![alt_text](https://user-images.githubusercontent.com/71301248/150760663-0ce80375-5cca-468a-a7b6-c358cdd5aecb.png "image_tooltip")

이런식으로 각 버전별로 설치가 된다.


### 라이브러리 사용


```
<dependency>
   <groupId>[그룹 이름]</groupId>
   <artifactId>[아티팩트 ID]</artifactId>
   <version>[버전]</version>
   <scope>provided</scope>
</dependency>
```


이렇게 입력을 하면된다.


![alt_text](https://user-images.githubusercontent.com/71301248/150760685-400d93b2-655f-45fa-878c-49629dffa897.png "image_tooltip")


로컬 저장소일 경우 별다른 설정없이 바로 이렇게 입력만 하면 이용 할 수 있다.

입력을 마쳤다면


![alt_text](https://user-images.githubusercontent.com/71301248/150760691-7796de7b-bde2-4de3-ad3f-c5b9c21ceccc.png "image_tooltip")


오른쪽위의 버튼을 눌러 다시 로드해 준다.

해당 클래스를 사용하는 클래스로 가서 다시 확인해 보자


![alt_text](https://user-images.githubusercontent.com/71301248/150760699-d2176e09-795a-495b-acfe-7b5435bf725d.png "image_tooltip")


아직도 적용이 안된 것으로 나와있는데


![alt_text](https://user-images.githubusercontent.com/71301248/150760709-42a68c1f-48d0-44db-bc65-ae8d26cb065d.png "image_tooltip")


이렇게 위에 import 부분으로 사용한 다는 것을 추가해주면


![drawing](https://user-images.githubusercontent.com/71301248/150760722-3e575ad7-4f53-46f0-bedd-b9dfcfae2170.png)


정상적으로 나타난다.


## 프로젝트 나누기

이것을 이용해서 기존의 하나의 프로젝트를 둘로 나눠보자


![drawing](https://user-images.githubusercontent.com/71301248/150762474-555a6d26-a80c-4a93-91f7-9bed079e6e21.png)

기존 프로젝트의 동작 방식인데 MQTT에서 데이터를 전송받으면 이벤트를 호출해서 BLOCK을 변경하는 방식이다. 이것을 2개로 쪼개 MQTT 따로 BLOCK변경 따로 plugin을 만들어서 확실하게 디커플링 시킨다.

EVENT는 이렇게 maven 라이브러리로 만들고 MQTT와 BLOCK변경에서 각각 라이브러리를 불러들이면 결국 같은 EVENT를 사용하게 되는 것이니 EVENT 호출 따로 구독 따로 동작하는데 문제가 없을 것이다.


![alt_text](https://user-images.githubusercontent.com/71301248/150762486-8ed82602-e158-4610-929c-d77d1efcdbe4.png "image_tooltip")


이벤트를 나눈뒤 MQTT 하나만 적용한 상태에서는 inhale 값과 exhale 값이 변해도 변화가 없었다.

두개를 적용하면 될줄 알았으나

커스텀 이벤트가 서버를 거쳐 다른 플러그인으로 전달되지 않았다.


![alt_text](https://user-images.githubusercontent.com/71301248/150762495-7c3eb8c1-2f22-48ce-9c99-8fe38272e3fb.png "image_tooltip")


그래서 이벤트를 호출하는 같은 플러그인에 두고 실행하니 정상작동하였다.


![alt_text](https://user-images.githubusercontent.com/71301248/150762507-4ae0698a-8c6b-4919-a6c3-22964e830cf5.png "image_tooltip")



### 결론

커스텀 이벤트를 라이브러리로 불러도 사용 가능하다.

똑같은 라이브러리를 불러와서 사용해도 다른 플러그인 에서는 같은 이벤트로 인식되지 않았다.

POM.xml파일 version 아래에


```
<scope>provided</scope>
```


를 추가하면 정상 작동된다.

이것을 추가하는 이유는 프로그램 실행중에 해당 라이브러리를 참조 한다는 것을 동의 한다는 것이다. 그냥 사용하면 정상적으로 작동 되지 않는다.