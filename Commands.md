/reset  
Mqtt를 통해 증가한 레드스톤 리셋

/buildblcok  
레드스톤 블록1개 추가

/tpblock  
레드스톤 블록 위치로 텔레포트

/gethttp  
httpget 메소드 테스트

/posthttp  
httppost 메소드 테스트

/subscribe <topic>  
<topic>을 구독

/unsubscribe <topic>  
<topic>을 구독 해제

/letter <option> <instance>  
{\<option> -> (list, help, build)  
list : 건설할 블록 종류를 사용자에게 보여줍니다.  
\<instance> : x  
  
help : 사용방법을 알려줍니다.  
\<instance> : x  
  
build : 문자를 입력하면 해당 문자에 해당하는 5*5 블럭을 건설합니다.  
\<instance> : \<X> \<Y> \<Z> \<letter> \<MainBlockType> \<BackgroundBlockType>  
위의 instance들을 순서대로 입력  
  
\<X> : 글자를 건설 할 왼쪽 아래의 블럭의 X좌표  
\<Y> : 글자를 건설 할 왼쪽 아래의 블럭의 Y좌표  
\<Z> : 글자를 건설 할 왼쪽 아래의 블럭의 Z좌표  
\<letter> : 건설할 글자의 종류 숫자,알파벳 대소문자 사용가능  
\<MainBlockType> : 글자의 블록 종류  
\<BackgroundBlockType> : 배경의 블록 종류}