## 마이그레이션 하는 이유
- **성능 향상** 

	`JPA`는 추상화 계층을 추가하여 데이터 접근 시 성능이 저하 될 수 있습니다.

	`JDBC`는 쿼리를 직접 제어할 수 있어 높은 성능을 달성할 수 있습니다.
- **더 낮은 레벨의 접근**

	`JPA`는 제한적인 기능을 제공하며, 특정 상황에서 제어가 어려울 수 있습니다.

	`JDBC`는 DB와의 상호 작용에 대한 더 많은 기능을 제공하며, 요구사항에 맞게 코드를 조정할 수 있습니다.

## 해결
### 소스코드 수정
![20240418_010417](https://github.com/hyeonwoody/hyeonworld/assets/75844701/e1981707-065a-4bf6-a0ab-88cc34d7a8cd)
![20240418_010424](https://github.com/hyeonwoody/hyeonworld/assets/75844701/27a29c13-7608-4c67-977b-b27e99c04521)
![20240420_152047](https://github.com/hyeonwoody/hyeonworld/assets/75844701/da91452f-f91d-4c94-8601-cb92b25ad5fe)

## 관련 커밋
> [🚨BREAKINGCHANGE: Refactor Repository using JDBC Template](https://github.com/hyeonwoody/hyeonworld/commit/fa2e17c90dd4839068af2638e57be512ba6b3286)
