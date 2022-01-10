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

7. 도착시 npc 삭제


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
