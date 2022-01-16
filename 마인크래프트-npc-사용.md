# 마인크래프트 npc 사용


## 사전작업

npc plugin은 기존의 Citizens2 plugin을 이용하여 만든다. 따라서 API를 이용하려면 간단한 사전작업이 필요하다.


### POM에 repository 추가


```
    <repository>
        <id>everything</id>
        <url>https://repo.citizensnpcs.co/</url>
    </repository>
```


이 코드를 생성한 마인크래프트 플러그인 프로젝트의 pom.xml파일의 repositories안에 추가하면 된다.


![alt_text](https://user-images.githubusercontent.com/71301248/148763237-8a4a3c52-67ed-40c6-b16e-eaec67f5109f.png "image_tooltip")


기존에 있던 것이 있으니 아래에 넣어두면 된다.


### POM에 dependency 추가

위에서 repository를 추가한 pom 파일을 보면 dependencies가 있을 텐데 그곳에 아래의 코드를 추가하면 된다. 없으면 추가해서 만든다.


```
    <dependency>
        <groupId>net.citizensnpcs</groupId>
        <artifactId>citizens-main</artifactId>
        <version>VERSION</version>
        <type>jar</type>
        <scope>provided</scope>
    </dependency>
```



![alt_text](https://user-images.githubusercontent.com/71301248/148763226-e0213902-45ba-4673-8178-893223209ac8.png "image_tooltip")



### plugin.yml에 depend 추가


```
depend: [ Citizens ]
```


을 plugin.yml 파일에 추가한다.


![alt_text](https://user-images.githubusercontent.com/71301248/148763213-77aa1c4f-1d1f-4b6b-97fc-17cb1252918f.png "image_tooltip")



### 서버에 plugin 추가하기

위에서 POM에 API를 사용하는 것을 추가하고 yml에서 외부 플러그인을 사용하겠다 추가 하였으니 실제로 사용할 API를 다운 받아 서버에 추가해야 한다.

[해당링크](https://ci.citizensnpcs.co/job/Citizens2/)로 접속해서 다운로드


![alt_text](https://user-images.githubusercontent.com/71301248/148763210-4d96e0e2-a7c5-42a1-8832-c62d9bdb7aae.png "image_tooltip")


Citizens-x.x.xxxxxxx.jar 버튼 클릭후 다운로드


![alt_text](https://user-images.githubusercontent.com/71301248/148763202-5dad4fb1-2c85-440b-9e80-c4090f189649.png "image_tooltip")


다운 받은 jar 파일을


![alt_text](https://user-images.githubusercontent.com/71301248/148763228-41d6f2a3-3641-43e7-a476-22d3b95ff30b.png "image_tooltip")


서버 폴더의 plugins 폴더에 넣고 서버를 실행하면 설치완료


## 플러그인 개발

개발할 플러그인의 순서들은 이렇다.

1. 로그인 시에 특정 npc 생성

2. 서버 열때 특정 위치에 npc 생성

3. npc 생성되었는지 확인

4. npc 대화

5. npc 이동

6. 주변에 없을 경우 멈춤


### 1. 로그인 시에 특정 npc 생성


```
public class PlayerEvent implements Listener {
   @EventHandler
   public static void onPlayerJoin(PlayerJoinEvent event) throws IOException {
       Player player = event.getPlayer();
       NPC npc = CitizensAPI.getNPCRegistry().createNPC(EntityType.PLAYER, "fullwall");
       npc.spawn(player.getLocation());
       player.sendMessage(ChatColor.LIGHT_PURPLE + "Welcome to the Server! :)");
      
   }
}
```


이벤트 핸들러를 이용하여 onPlyaerJoin 이벤트가 발생하면 NPC를 생성해서 현재 플레이어의 위치에 스폰한다.


```
@Override
public void onEnable() {
   // Plugin startup logic
   getServer().getPluginManager().registerEvents(new PlayerEvent(), this);       
   getServer().getConsoleSender().sendMessage(ChatColor.GREEN + "[NPCPlugin]: Plugin is enabled!");
}
```


메인 클래스에 이벤트를 등록한다.


![alt_text](https://user-images.githubusercontent.com/71301248/148763193-b9e92027-289e-4472-bfd3-e3d8c69f319a.png "image_tooltip")


접속시 이렇게 플레이어의 위치에 NPC가 생성됨을 확인 할 수 있다.


![alt_text](https://user-images.githubusercontent.com/71301248/148763236-f2bef574-a38a-44a3-954c-42169d413185.png "image_tooltip")



### 2. 서버 열때 특정 위치에 npc 생성


```
@Override
public void onEnable() {
   // Plugin startup logic
   getServer().getPluginManager().registerEvents(new PlayerEvent(), this);
   NPC npc = CitizensAPI.getNPCRegistry().createNPC(EntityType.PLAYER, "CreateOnServerLoad");
   npc.spawn(new Location(getServer().getWorld("world"),-36,65,160));
   getServer().getConsoleSender().sendMessage(ChatColor.GREEN + "[NPCPlugin]: Plugin is enabled!");
}
```


서버가 실행 될때 임의의 좌표에 NPC가 생성되도록 하는 코드이다. npc를 spawn하려면 생성되는 월드의 이름과 생성할 좌표가 필요한데 여기서 좌표는 임의의 지점을 선택하였고 여기서 월드의 이름을 찾아야하는데 월드를 찾는 메소드는


<table>
  <tr>
   <td>
<img src="https://user-images.githubusercontent.com/71301248/148763212-ad386582-63a0-4b1e-ba34-5876f11e72d3.png" width="" alt="alt_text" title="image_tooltip">

   </td>
   <td>
<img src="https://user-images.githubusercontent.com/71301248/148763204-3192fb2d-be01-4d28-8dc0-b981a5fe8f43.png" width="" alt="alt_text" title="image_tooltip">

   </td>
  </tr>
  <tr>
   <td>
<img src="https://user-images.githubusercontent.com/71301248/148763247-bba94625-59f0-4f7e-8dbb-c6ce0fdbf265.png" width="" alt="alt_text" title="image_tooltip">

   </td>
   <td>
   </td>
  </tr>
</table>


이렇게 3가지가 있는데 여기서는 가장 간단한 String 객체를 통해 찾는 이름을 사용하여 찾는 방식을 사용한다. 그러려면 현재 월드의 이름을 찾아야한다.


```
@EventHandler
public static void onPlayerJoin(PlayerJoinEvent event) throws IOException {
   Player player = event.getPlayer();
   NPC npc = CitizensAPI.getNPCRegistry().createNPC(EntityType.PLAYER, "fullwall");
   npc.spawn(player.getLocation());
   player.sendMessage(ChatColor.LIGHT_PURPLE + "Welcome to the Server! :)");
   getServer().getConsoleSender().sendMessage(ChatColor.LIGHT_PURPLE + "key : " + player.getLocation().getWorld().getName());
}
```


바로 전에서 유저가 접속한 위치에서 특정 npc를 스폰하도록 하였는데 그 과정에서 현재 유저의 위치를 받아왔다. 그 위치에서 월드정보만 따로 빼낸뒤 월드의 이름을 출력하면 월드 이름을 알아 낼 수 있다.

onPlayerJoin 이벤트를 수정해서 플레이어 접속시 서버 콘솔에 해당 플레이어의 위치를 찾아 그 위치의 월드 이름을 출력하도록 만들었다.


![alt_text](https://user-images.githubusercontent.com/71301248/148763197-4022cdf7-435f-4846-9318-e09ae88f16e8.png "image_tooltip")


이렇게 출력이 되었고 

해당 이름을 입력하고 서버를 실행하였다.


![alt_text](https://user-images.githubusercontent.com/71301248/148763235-5b5cf924-3807-45d5-b87b-278638c52a56.png "image_tooltip")


이렇게 지정한 좌표에 npc가 생성되었다.


### 3. npc 생성되었는지 확인

이제 npc가 생성되었는지를 확인해야하는데 이걸 하는 이유는


![alt_text](https://user-images.githubusercontent.com/71301248/148763205-6a3b7237-bceb-403c-b34e-a15bdcde9da7.png "image_tooltip")


서버를 재시작하면 계속해서 중복 생성되기 때문이다.


![alt_text](https://user-images.githubusercontent.com/71301248/148763219-82ae43f5-9d1a-4d56-98c9-da3c052c4528.png "image_tooltip")



![alt_text](https://user-images.githubusercontent.com/71301248/148763217-23d4fa29-6fa9-4973-bce8-038fe3f8a5ee.png "image_tooltip")



```
@Override
public void onEnable() {
   // Plugin startup logic
   getServer().getPluginManager().registerEvents(new PlayerEvent(), this);
   NPC npc = CitizensAPI.getNPCRegistry().createNPC(EntityType.PLAYER, "CreateOnServerLoad");
   NPCRegistry npcs = CitizensAPI.getNPCRegistry();
   npc.spawn(new Location(getServer().getWorld("world"), -36, 65, 160));
   getServer().getConsoleSender().sendMessage(ChatColor.GREEN + "[NPCPlugin]: Plugin is enabled!");
}
```



```
@EventHandler
public static void onPlayerJoin(PlayerJoinEvent event) throws IOException {
   Player player = event.getPlayer();
   NPC npc = CitizensAPI.getNPCRegistry().createNPC(EntityType.PLAYER, "fullwall");
   npc.spawn(player.getLocation());
   player.sendMessage(ChatColor.LIGHT_PURPLE + "Welcome to the Server! :)");
   NPCRegistry npcs = CitizensAPI.getNPCRegistry();
   getServer().getConsoleSender().sendMessage(ChatColor.LIGHT_PURPLE + "npc name : " + CitizensAPI.getNPCRegistry().getName());
   getServer().getConsoleSender().sendMessage(ChatColor.LIGHT_PURPLE + "key : " + player.getLocation().getWorld().getName());
}
```


위의 코드를 바탕으로 플러그인이 실행되었을 때와 플레이어가 접속했을 때 npc 리스트를 불러들였는데 플러그인이 시작되었을 때는


![alt_text](https://user-images.githubusercontent.com/71301248/148763223-62e4181e-59a7-4a33-a6c0-85768c799e3a.png "image_tooltip")


이렇게 방금 생성된 npc 하나 밖에 잡지 못했는데


![alt_text](https://user-images.githubusercontent.com/71301248/148763220-14daec4f-749f-4847-bfbf-375cd63af842.png "image_tooltip")


플레이어가 접속했을 때는 모든 npc의 리스트를 불러왔다.


![alt_text](https://user-images.githubusercontent.com/71301248/148763199-ecd7b589-b358-4523-a83f-84f3283726b3.png "image_tooltip")


실제 게임 내에서도 확인한 결과 9개가 똑같이 생성된 것을 알 수 있다.

정확한 원인은 모르지만 추측해 본다면 서버가 시작될 때 여러 플러그인이 동시에 실행되는데 이 플러그인이 npc 리스트를 제공하는 Citizens2 플러그인보다 먼저 로딩 완료가 된거라서 이 플러그인이 시작될 때 실행하는 onEnable에서는 npc 리스트가 제대로 생성되지 않았다고 추측할 수 있다.

이렇게 된다면 플러그인이 시작될 때 npc리스트를 확인 할 수 없어 서버가 시작되자마자 npc확인 후 없으면 생성을 할 수가 없다. 

생각을 해본결과 어차피 npc는 한번만 생성하면되니 명령어를 만들어 서버에 필요한 npc들을 전부 확인하여 없도록 스폰하도록 만드는 것이 더 좋아 보인다.

커맨드를 이용해서 npc를 확인하고 없으면 소환하도록 만드는 코드이다.


```
@Override
public void onEnable() {
   // Plugin startup logic
   NPCCheckAndSpawn settingnpc = new NPCCheckAndSpawn();//npc 확인후 소환
   getServer().getPluginManager().registerEvents(new PlayerEvent(), this);//  PlayerJoinEvent
   getCommand("settingnpc").setExecutor(settingnpc);//npc 확인후 소환 등록
   getServer().getConsoleSender().sendMessage(ChatColor.GREEN + "[NPCPlugin]: Plugin is enabled!");
}
```



```
public class NPCCheckAndSpawn implements CommandExecutor {

   @Override
   public boolean onCommand(@NotNull CommandSender sender, @NotNull Command command, @NotNull String label, @NotNull String[] args) {
       if (!sender.isOp()){
           sender.sendMessage("Only Operators can use that command");
           return true;
       }
       Iterator<NPC> npcs = CitizensAPI.getNPCRegistry().iterator();
       NPCChecker(npcs, "qwer");
       return true;
   }

   public boolean NPCChecker (Iterator<NPC> npcs, String name){
       boolean flag = false;
       while(npcs.hasNext()) {
           if (npcs.next().getName() == name) {
               flag = true;
               break;
           }
       }
       if(!flag){
           NPC npc = CitizensAPI.getNPCRegistry().createNPC(EntityType.PLAYER,name);
           npc.spawn(new Location(getServer().getWorld("world"), -36, 65, 160));
           return false;
       }
           return true;
   }
}
```



<table>
  <tr>
   <td>
<img src="https://user-images.githubusercontent.com/71301248/148763233-7ee46e22-7741-412f-a0e8-eaebf8a01b64.png" width="" alt="alt_text" title="image_tooltip">

   </td>
   <td>
<img src="https://user-images.githubusercontent.com/71301248/148763242-f016e677-3789-4542-a239-89a781cf49d4.png" width="" alt="alt_text" title="image_tooltip">

   </td>
  </tr>
  <tr>
   <td>
<img src="https://user-images.githubusercontent.com/71301248/148763243-6d3a4746-5eb5-461f-b9e0-5ede6bb54881.png" width="" alt="alt_text" title="image_tooltip">

   </td>
   <td>
<img src="https://user-images.githubusercontent.com/71301248/148763245-d5ec055e-ba68-48b7-a313-a9682e849294.png" width="" alt="alt_text" title="image_tooltip">

   </td>
  </tr>
  <tr>
   <td>
<img src="https://user-images.githubusercontent.com/71301248/148763224-892d3b64-373b-4e68-8d91-9493af1ba9c8.png" width="" alt="alt_text" title="image_tooltip">

   </td>
   <td>
<img src="https://user-images.githubusercontent.com/71301248/148763230-d2bb85b5-6086-4c77-8c50-fa917871596d.png" width="" alt="alt_text" title="image_tooltip">

   </td>
  </tr>
</table>


npc가 존재하면 npc를 더이상 만들지 않는다.


### 4. npc 대화

npc 대화의 경우 대화하면 채팅창에 출력하는 것이 아닌 머리위로 띄우는 것을 구현하려고 한다. 우선 기본적으로 대화를 출력하기 위한 코드는 이것이다.


```
npc.getDefaultSpeechController().speak(new SpeechContext((String)"hi"));
```


npc 객체를 통해 대화를 출력하도록 하는 코드인데 이 코드가 실행되면


```
NPCSpeechEvent
```


를 호출한다.

여기서는 이 이벤트를 이용하여 이이벤트가 호출되면 출력된 대화를 받아 머리위에 띄우는 코드를 구현하려한다.

기본적으로 Citizen2의 npc가 말하는 대화를 따로 머리 위로 띄우는 플러그인을 찾지 못하였다. 따라서 기존에 존재하는 다른 플러그인을 따서 사용하기로 하였다.

[플러그인](https://dev.bukkit.org/projects/light-chat-bubbles)은 다른 것도 종류가 많았지만 이 플러그인이 가장 가볍고 수정하기도 용이해서 이 플러그인을 선택하였다.

이 플러그인의 [깃헙](https://github.com/atesin/LightChatBubbles)을 보면


![alt_text](https://user-images.githubusercontent.com/71301248/149659319-0108b25a-66a1-4045-ad32-2465a11b671a.png "image_tooltip")


이렇게 메인에 이벤트리스너와 플러그인 실행시 초기화 시켜주는 코드가 같이 있다. 여기서 봐야될 코드는 onEnable의 registerEvents 부분인데 이부분에서 이벤트를 받아서 실행하는 것으로 보여진다. 아래의 등록된 이벤트를 보면 AsyncPlayerChatEvent e를 확인 할 수 있는데 이것으로 이 이벤트가 플레이어가 대화를 하면 호출되는 이벤트인 것을 알 수 있다.

여기서는 불려지면 chatBuffer라는 클래스를 불려서 해당 발언을 한 플레이어와 메시지를 전달하여 해당 플레이어 위로 띄우는 것으로 보여진다.

[chatBuffer](https://github.com/atesin/LightChatBubbles/blob/master/src/cl/netgamer/lightchatbubbles/ChatBuffer.java)클래스를 확인해 보니 머리 위로 띄우는 문자열을 쪼개고 큐잉 하는 코드가 전부이고 중요한 머리위로 대화를 띄우는 코드는 가장 아래의


![alt_text](https://user-images.githubusercontent.com/71301248/149659321-d340ce69-db40-449b-9ed1-d40b14335285.png "image_tooltip")


이 코드를 통해 [chatbubble](https://github.com/atesin/LightChatBubbles/blob/master/src/cl/netgamer/lightchatbubbles/ChatBubbles.java) 클래스로 플레이어 정보, 플레이어 Id, 대화내용을 보내서 출력하는 것을 알 수 있다.

이 클래스의


![alt_text](https://user-images.githubusercontent.com/71301248/149659323-dce1c69f-5c0f-48c2-a852-5583012e9263.png "image_tooltip")


이 부분을 보면 전달받은 Entity 위에 nameTag 형식으로 대화를 띄운다고 할 수 있다.

즉, 해당 플러그인이 실행되는 AsyncPlayerChatEvent 부분과 여기서 전달되는 Player, PlayerId 부분만 npc에 맞도록 수정만 하면 npc 채팅 이벤트가 발생하였을 때 npc 머리위로 글자를 띄우는 것이 가능하다.


### 5. npc 이동

npc 이동은 


```
Location loc = new Location(getServer().getWorld("world"),-26.0, 64.0, 170.0);
npc.getNavigator().setTarget(loc);
```


이 코드를 통해서 동작한다.

그런데 npc 이동 중 3가지 문제점이 발견되었다.



1. npc 최초 소환 후 이동 명령 실행시 해당 위치로 이동하지 않고 순간이동함
2. npc 이동거리가 일정 거리를 초과하면 해당위치로 순간이동 함
3. npc 이동 중 일정 시간이 지나면 도중에 자동으로 정지함

1번 문제의 경우 스케줄링을 이용하여 소환 후 5초동안 대기한 후 이동 하도록 하여 해결 하였다.

2번 문제는 


```
npc.getNavigator().getLocalParameters().range(255f);
```


이 코드를 통해 해결 하는데

npc의 네비게이터를 찾아 해당 npc의 파라메터 값 중 인식 범위를 늘려 순간이동 하지 않도록 만들었다. 기본적으로 값은 64이다.

3번 문제는 또 다시 스케줄링을 통해 1초마다 반복하며


```
if (!npc.getNavigator().isNavigating()) {//움직이지 않을 경우
pathto(npc, loc);
```


이 코드를 실행해 npc의 네비게이터가 길 안내를 멈췄을 경우 다시 길안내를 실행하도록 하였다.


### 6. 주변에 없을 경우 멈춤


```
if(isDistanceOverNum(npc.getEntity().getLocation(), player.getLocation(), 10))
```


이런 함수를 만들어 실행 하면 인풋의 2위치를 입력된 거리만큼 떨어져 있는지 여부를 반환하게 하였다.

그리고 입력된 거리 이상 떨어져있으면 npc는 이동을 정지하고 플레이어를 바라보면서 특정한 대사를 출력하도록 만들었다.


```
npc.getNavigator().cancelNavigation();
npc.faceLocation(player.getLocation());
npc.getDefaultSpeechController().speak(new SpeechContext((String) "얼른 이리로와"));
```


이렇게 코드를 이용하여  npc를 강제로 정지하게 하면 때때로  npc 이동을 실행해도 움직이지 않고 먹통이 되는 현상이 발생하였다. 그래서 npc를 다시 리스폰 시키도록 하여 움직일 때 오류가 없도록 만들었다.


```
Location temp = npc.getEntity().getLocation();
npc.despawn();
npc.spawn(temp);
```


이렇게 문제를 해결 했는데 이럴경우 npc와 대사가 분리 되어 npc는 이동하는데 대사만 둥둥 떠다니는 현상이 발견되었다. 자주 발생하는 현상도 아닌데 대사와 npc가 계속해서 분리되면 겉 보기에 좋지 않은 것 같아 조건문을 통해 해당 현상이 발생 할 때만 npc를 재생성 하도록 하였다.

이럴 경우 또 다시 문제가 생기게 되었는데 왜인지 모르겠지만 기존에 잘 가던 npc가 플레이어와 자신의 위치를 확인하는 중 플레이어가 해당 거리 안으로 들어올경우 조건이 꼬여 npc가 멈추는 현상이 발생하였다.

해당 문제는 flag를 통해 반복 실행되면 다시 삭제후 재 소환 하도록 코드를 수정했다.

그 후에도 계속 npc가 끼이는 현상을 발견했는데 npc의 y좌표를 약간 증가시켜 재소환을 하니 npc가 끼이지 않게 되어 문제를 해결 하였다.
