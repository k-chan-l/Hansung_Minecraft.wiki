# http 사용

http 사용은 okhttp3를 이용하여 웹페이지와 http 통신을 한다. 이때 json object를 받아서 해당 json object의 데이터를 읽어 사용하거나 반대로 json object를 보내 DB에 저장하는 역할을 한다.


## 사전 설정


```
<dependencies>
   <dependency>
       <groupId>com.squareup.okhttp3</groupId>
       <artifactId>okhttp</artifactId>
       <version>4.9.1</version>
   </dependency>
</dependencies>
```


Java에서 http를 사용하기 위해 okhttp3를 사용해야 하는데 사용하기 위해 maven 라이브러리에 등록한다.&lt;version>의 경우에는 최신버전이 있으면 최신 버전을 사용하는 것이 좋다.


## 코드 작성

Okhttp를 이용하여 http 통신을 하려면 클라이언트가 필요하다.


```
OkHttpClient client = new OkHttpClient();
```


위의 코드를 통해 클라이언트 객체를 생성 할 수 있다.

그 다음에는 http 요청이 필요하다. 이는


```
Request request = new Request.Builder()
```


이 코드를 이용하여 request를 생성 할 수 있는데 이 뒤에 url을 입력하고 build를 이용하여 request를 생성한다.


```
Request request = new Request.Builder()
       .url("https://사용할 http 주소")
       .build();
```


이렇게 되면 사용할 클라이언트와 리퀘스트 생성이 끝난 것이다.

이제 클라이언트에서 요청을 보내야하는데 아래의 코드대로 진행을 해야 한다.


```
client.newCall(request).enqueue(new Callback() {
           @Override
           public void onFailure(Call call, IOException e) {
               e.printStackTrace();
               sender.sendMessage(ChatColor.RED + "http failure" + e);
           }

           @Override
           public void onResponse(Call call, final Response response) throws IOException {
               String jsonstring;
               if (!response.isSuccessful()) {
                   throw new IOException("Unexpected code " + response);
               } else {
                   // do something with the result
                   ResponseBody responseBody = response.body();
                   jsonstring = responseBody.string();
                   sender.sendMessage(ChatColor.GREEN + "response:" + jsonstring);
               }
           }
       });
```


코드를 분석해보면 먼저 클라이언트에서 요청을 보낸다. 이때 newCall메소드에 생성한 request를 담아서 요청을 보낸다. 그리고 queue에 추가하는데 queue를 사용하는 이유는 앞서 http 요청이 있으면 해당 요청이 다 끝날 때까지 대기하기 위함이다.

이때 queue에 Callback함수를 추가해준다. 이 함수의 역할은 요청이 완료되어 다시 결과값이 돌아 올 때 해당 결과를 처리 하기 위해 사용한다.

여기서 Callback 함수를 보면 2개의 메소드가 재정의 된 것을 알 수 있다. onFailure는 http요청이 실패 했을 경우 호출되는 메소드로 왜 실패했는지 로그를 살펴 보려고 추가한다.

그리고 onResponse는 요청이 도착했을 때 확인하는 메소드인데 메소드 내부 재정의된 부분을 보면 응답이 성공했을 경우와 실패 했을 경우가 분리 되어있다.

먼저 실패했을 경우 IOException 을 호출하며 요청이 잘못되었다고 보내준다.

성공했을 경우 같이 도착한 json object를 이용할 수 있도록 꺼내서 String 문자열로 바꾸어주는 함수를 호출해준다.

재정의 된 부분은 하나의 예시이며 필요에 따라 코드를 변경할 수 있다.


## GET과 POST

GET메소드는 http 요청을 통해 필요한 json object를 가져오는 방식이고 POST메소드는 http 요청을 통해 json object를 보내는 방식이다.

위에서 사용한 방식이 GET 메소드 이고 POST 메소드는 단순히 보낼 json object를 만들어 request에 같이 첨부하면 된다.

아래는 예시이다.


```
RequestBody body = RequestBody.create(jsonObject.toString(), JSON);
Request request = new Request.Builder()
       .url("POST할 http 주소")
       .post(body)
       .build();
```


위에서의 작업에 JSON 오브젝트를 생성하고 request에 .post(JSON 오브젝트)를 추가하면 된다.