# Command 사용하기

마인크래프트 내부에서 커맨드를 사용하려면 몇가지 준비가 필요하다.


## Command Class 생성


![alt_text](https://user-images.githubusercontent.com/71301248/156583308-246c7968-0e86-4031-9ddc-f5bc0c139c7e.png)


이런식으로 새롭게 커맨드를 작성할 클래스를 생성하고


```
public class getItemList implements CommandExecutor {
```


이렇게 뒤에 implements CommandExecutor를 이용하여 인터페이스인 CommandExecutor를 추가한다. CommandExecutor는 마인크래프트에서 사용하는 커맨드 처리 클래스이다.

그런 다음 추상 메소드를 구현을 해야 하는데 해당 커맨드는 이렇게 생겼다


```
@Override
public boolean onCommand(@NotNull CommandSender sender, @NotNull Command command, @NotNull String label, @NotNull String[] args) {
```


여기서 매개변수를 설명하면

sender는 커맨드를 사용한 사용자를 반환하고, command는 커맨드 객체를 label은 커맨드를 args는 인자를 반환한다.


![drawing](https://user-images.githubusercontent.com/71301248/156583322-a9188d6d-8ab5-401e-8caa-4c5ce7a08013.png)

label과 args가 이해가 안될텐데 예를들어 /letter help 2 라는 커맨드가 있다고 하자

여기서 /뒤의 단어 letter가 label이 되고 그뒤의 help가 String타입의 배열 args의 0번째 인자가 된다. 이어서 help 뒤의 2는 args의 1번째 인자가 된다. 뒤에 단어가 추가되면 그것은 계속해서 args뒤의 2번째, 3번째 인자가 되는 것이다.

이제 여기서 주어진 매개변수들 args와 label sender를 이용하여 해당 커맨드에 맞는 메소드를 작성하면 된다.


## 커맨드 등록

만든 커맨드를 사용하려면 커맨드를 등록해야 한다.


### 플러그인에 등록하기


```
getCommand("letter").setExecutor(new getItemList());
```


위의 코드를 실행해 플러그인에 커맨드를 등록해야 한다.

여기서는 letter를 커맨드(label)로 하여 Executor를 등록하는 코드인데 getItemList()라는 커맨드를 등록한다.


### yaml파일에 등록하기

또한 커맨드를 사용하려면 플러그인 뿐만 아니라 yaml파일에도 등록을 해야하는데 plugin.yml파일을 찾아서 열어야 한다. resources 폴더 안에 있다.


![alt_text](https://user-images.githubusercontent.com/71301248/156583329-28d1279d-7d5f-4bd3-a996-113131c7a857.png)



```
name: Letterbuild
version: '${project.version}'
main: lkc.letterbuild.Letterbuild
api-version: 1.18
commands:
 letter:
   usage: /<command> <option> <instance>
   description: <option> -> (list, help, build) / <instance> -> help참조
```


기본적으로는 name 부터 api-version까지가 플러그인을 생성하면 자동적으로 만들어졌을 것이다.

이제 아래에 commands를 추가하고 그 하위에 사용할 커맨드 그리고 나머지 옵션들을 설정해준다.

usage는 커맨드를 입력할 때 오류가 나면 어떻게 입력하라고 알려주는 가이드 이다.

description은 커맨드를 입력할 때 어떤 커맨드인지 알 수 있는 설명이다.

이런식으로 만들고 빌드하면 해당 커맨드를 사용 할 수 있다.