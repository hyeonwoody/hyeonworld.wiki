# 패키지 구조 개선
기존 레이어별로 폴더를 나누는 패키지 구조에서 도메인별로 폴더를 나누는 패키지 구조로 변경하려고 합니다.

## 기존 패키지 구조
```
├── configuration
│   ├── thread
│   └── web
├── controller
│   ├── GameController.java
│   ├── GameStageController.java
│   ├── HelloController.java
│   ├── HomeController.java
│   ├── InitController.java
│   ├── IPController.java
│   ├── MainController.java
│   ├── MemberController.java
│   ├── PartyController.java
│   ├── RoundController.java
│   ├── sse
│   ├── SubmissionController.java
│   └── WebRestController.java
├── DTO
│   ├── Game
│   ├── Member
│   ├── PartyInitDTO.java
│   ├── ScoreSource
│   └── Submission
├── entity
│   ├── Game.java
│   ├── Member.java
│   ├── Party.java
│   ├── Round.java
│   ├── ScoreSource.java
│   └── Submission.java
├── HyeonworldApplication.java
├── InitRunner.java
├── repository
│   ├── EmitterRepositoryImpl.java
│   ├── EmitterRepository.java
│   ├── game
│   ├── member
│   ├── party
│   ├── round
│   ├── ScoreSourceRepository.java
│   └── submission
└── service
    ├── GameService.java
    ├── HomeService.java
    ├── InitService.java
    ├── MemberService.java
    ├── PartyService.java
    ├── RoundService.java
    ├── SubmissionService.java
    └── ThreadService.java
```


## 이유
도메인별로 폴더를 나누는 패키지 구조로 변경 시 장단점은 다음과 같습니다.  

장점:  
**관심사의 분리**: 각 도메인별로 관련 코드가 모여있어 코드의 응집도가 높아집니다.  
**유지보수성 향상**: 특정 도메인의 변경사항이 있을 때 해당 패키지만 집중적으로 살펴보면 되므로 유지보수가 용이해집니다.  
**확장성**: 새로운 도메인이 추가될 때 기존 구조에 영향을 주지 않고 새로운 패키지를 추가할 수 있습니다.  
**코드 네비게이션 개선**: 특정 도메인과 관련된 모든 컴포넌트를 쉽게 찾을 수 있습니다.  
**도메인 중심 설계**: 비즈니스 로직에 더 집중할 수 있는 구조를 제공합니다

단점:  
**초기 설정의 복잡성**: 기존 구조를 변경하는 데 시간과 노력이 필요합니다.  
**중복 코드 발생 가능성**: 도메인별로 분리하다 보면 유사한 기능의 코드가 중복될 수 있습니다.  
**패키지 간 의존성 관리**: 도메인 간 의존성을 적절히 관리하지 않으면 복잡해질 수 있습니다.   
**오버엔지니어링 위험**: 작은 프로젝트의 경우 불필요하게 복잡해질 수 있습니다.  

> `hyeonworld`는 웹 개발 학습을 목적으로 진행하는 토이 프로젝트로서  
> 작은 프로젝트에서 대형 프로젝트로 발전 시키는 데에 의의를 두고 있습니다.  
> 향후 MSA로의 확장을 위해서는 도메인별로 패키지를 구분 하는 작업이 필요합니다.  

초기 패키지 구조는 클린 아키텍처에 대한 사전 지식 없이 만들어졌습니다.  
클린 아키텍처를 학습하고 이해한 후, 이를 적용 시키며 새롭게 습득한 지식과 기술을 활용하려고 합니다.

구조 개선 과정은 현재 프로젝트를 향상시킬 뿐만 아니라,  
클린 아키텍처 원칙을 실제 시나리오에 적용하는 귀중한 학습 경험이 됩니다.  

결론적으로, 패키지 구조 개선은 향후 프로젝트 확장성 뿐만 아니라
개인 성장에도 도움이 되는 작업이 될 것입니다.

## 개선 패키지 구조




