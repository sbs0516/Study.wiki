### Git Flow
---
**1. Git Flow 의 사용 목적**

    - 개발 인원의 증가에 따른 Git 의 효율적인 관리
    - 개발 과정에서 Branch 를 효율적으로 사용하여 코드를 테스트하기에 용이함

**2. Git Repository 구성**

    - Upstream Repository : 최신 소스코드가 저장 되어 개발팀 전원이 공유할 수 있는 원격 저장소
    - Origin Repository : Upstream Repository 를 Fork 한 원격 개인 저장소
    - Local Repository : 개발자 각 개인 컴퓨터에 저장되어 있는 개인 저장소

    - Git Repository 의 업무 흐름
![](https://techblog.woowahan.com/wp-content/uploads/img/2017-10-30/github-flow_repository_structure.png)

**3. Git-Flow 전략**

    - 다섯 가지 종류의 Branch 를 사용

      1. master : 바로 출시될 수 있는 브랜치
      2. develop : 다음 출시 버전의 개발을 위한 브랜치
      3. feature : 기능을 개발하는 브랜치
      4. release : 이번 출시 버전을 준비하는 브랜치
      5. hotfix : 현재 출시된 버전에서 발생한 버그를 수정하는 브랜치

    - Git-Flow 연습(Galaxy 핸드폰 내장 계산기 App)
![](https://pbs.twimg.com/media/FLYGOf4aUAAh_N3?format=png&name=small)