# 마인크래프트 Plugin 생성

  

이 문서는 Intellij를 이용하여 마인크래프트 플러그인을 생성하는 것에 대해 설명한다.

  

## 사전작업

  

Intellij에 필요한 플러그인을 설치한다.

![](https://lh3.googleusercontent.com/eLnSeavVxbAkk5RtN_3-fTuyyg2bGJxXiVoKUmEMe08xQaWebKG5fXcEga6boVrKVEM9yfcRNjViHIyqAxjzsiSPWCD4o_580IX65y871Fmz-Oqlcvp7D2WIhUYL37z7qiQPVfKm)

파일의 설정에 들어가서

![](https://lh5.googleusercontent.com/fh-d6MeDT02u1IuZZZBP8ZNQ8acgAExFKLC_39jlthANW9xfyEsXKvpfGdX0INx5BvTFmS5IZSEPVokbCjDQUtCo3pCBX-DpD9uzo74JpuZM6TL4x0fIKgT0x7ldz40ZDS1HnXBJ)

플러그인에 Minecraft Development를 설치한 후 intellij를 재시작한다.

  

## 마인크래프트 프로젝트 생성

![](https://lh4.googleusercontent.com/jmT0XsUz6MbONHI1sEdwS7lSZ6NFbKcb2HNTzBzmTWrq99fgZ1ZB7mB7OwC6T9Nu8fsUlBKKasT51uFUWhs2qJQrkQgLLeFh_uvFucwFSiCwtwcGPiA-ncEmxLOLrujg8NU_Rrjn)

파일→ 새로 만들기 → 프로젝트를 클릭해서 새 프로젝트를 생성한다.

  

![](https://lh4.googleusercontent.com/O_TBlAo-iyW5Sc_zHAtxUilsoTB73XwqT-3Was-OeNcJAlLJiG7I0qR1LGkHzOlPkObL8AqSN-Eitnd4WAxqBK0MQNtPmYKn5NwykvB9bCiqkjR4me5OaKI78_SRWvIpbiTtH-0J)

이렇게 나오게 되는데 Minecraft를 누르고 본인이 사용할 서버의 종류를 선택한 후 다음을 누른다.

  

![](https://lh6.googleusercontent.com/eIkBpbJGmcANdo7Pvzv67Ceqm6Ts6Y4haKgUdswfEJp0a2GIVRsktYi-aBw0Ki3YczOQK_ilePXlKeulnRw-WV4X9cDAtZ888JUqTvqmW7aHLmANmE2YzNTnLuC2CCXM8zAbjREh)

  

Build Settings가 나오는데 여기서 GroupId와 ArtifactId, Version이 있다.

GroupId는 보통 작성자나 만든 회사, ArtifactId는 해당 플러그인의 이름을 나타낸다.

Version은 현재 개발중인 프로젝트의 버전으로 생성 후에 고칠 수 있으니 초기버전의 버전을 정하면된다.(ex: 0.1.0)

그리고 오른쪽에 Maven인지 Gradle인지를 정하는 것이 있는데 여기서는 Maven을 사용한다.

다음을 선택하면된다.

  

![](https://lh3.googleusercontent.com/kHe1WjuVlgTphGT3MntI1axWrkbOTBrRZeduMTd-p_t0jG1PFU6w8oe_kADwZLW_tatx4mgSQ7TEwE-ZOzXXftiEzlxZNA2C2GrFd_k-YrlM01TqjRebhDaI-J4ZVj606dwxfIAZ)

이렇게 나오게 되는데 Plugin Name이 사용할 메인 클래스의 이름이 된다. 이부분을 정하고 사용할 마인크래프트 버전을 선택 한 후 다음을 누른다.

Optional Settings 부분은 이후에 수정 할 수 있으니 지금 작성할 필요는 없다.

  

![](https://lh4.googleusercontent.com/yh6cYWEMWY5A-GpMAz9jhdJWMcS-PIXLXYEXi2kVQz930BPHyeeSTxPHdYDgqh7IioCI0n24_oaGNPs5UxDuToWw9BPIj9RsH9CPzTFwZ37yJxPCsfJYTrnPe9YCIXi0TQGjTs-f)

그후 직접 저장 할 폴더명과 경로를 정하고 완료를 누르면 프로젝트가 생성된다.