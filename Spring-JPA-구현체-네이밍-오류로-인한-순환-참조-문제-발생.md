### ⚠️ 문제 발생

Spring Data JPA를 사용하면서 NotiJpaRepositoryImpl 이라는 이름으로 JPA Repository 의 커스텀 구현체를 생성하였으나, 아래와 같은 순환 참조 오류 발생

```
***************************
APPLICATION FAILED TO START
***************************

Description:

The dependencies of some of the beans in the application context form a cycle:

   notificationServiceImpl defined in file [/Users/ohyemin/sparta-team/4IRBNB/notification/build/classes/java/main/com/fouribnb/notification/applicatoin/service/NotificationServiceImpl.class]
┌─────┐
|  notificationJpaRepositoryImpl defined in file [/Users/ohyemin/sparta-team/4IRBNB/notification/build/classes/java/main/com/fouribnb/notification/infrastructure/jpa/NotificationJpaRepositoryImpl.class]
└─────┘


Action:

Relying upon circular references is discouraged and they are prohibited by default. Update your application to remove the dependency cycle between beans. As a last resort, it may be possible to break the cycle automatically by setting spring.main.allow-circular-references to true.
```

### 📌 원인

![스크린샷 2025-05-01 오전 10 27 37](https://github.com/user-attachments/assets/a8ac3375-a10b-4ebd-ab03-0a720d9fd03f)

`NotiJpaRepository` 는 `JpaRepositroy` 를 상속한 인터페이스 입니다. Spring은 자동으로 `JpaRepository`의 구현체 (Auto-Generated Impl)를 생성 합니다. 

하지만 `NotiJpaRepositoryImpl` 커스텀 구현체의 이름 때문에 Spring은 이를 `NotiRepository` 의 구현체가 아닌 `NotiJpaRepository` 의 자동 구현체로 받아들이는 문제가 발생했습니다.

즉, `NotiJpaRepositoryImpl` 에서 `NotiJpaRepository`를 주입받도록 되어 있는데, 이로 인해 자기 자신을 주입하려는 모양이 되어 순환 참조가 발생했습니다.


### 💡 해결

기존의 `NotiJpaRepositoryImpl` 이라고 이름 지었던 커스텀 구현체를 Spring이 `JpaRepository`의 자동 생성 구현체로 혼동하는 문제가 발생하였기 때문에, 커스텀 구현체의 이름을 명확하게 구분시키는`NotificationJpaRepositoryAdapter` 라고 변경 시켰습니다.