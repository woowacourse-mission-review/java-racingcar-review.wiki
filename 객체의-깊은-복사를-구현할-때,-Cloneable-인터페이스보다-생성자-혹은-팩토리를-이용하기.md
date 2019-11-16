자동차 경기의 History를 보관하기 위해서 객체의 깊은 복사를 시도했습니다.  

객체의 clone를 위해서는 Cloneable 인터페이스를 받아서 Object의 clone()을 override해야 합니다. 그런데 Cloneable 인터페이스는 사실 명세가 없는 비어있는 마커 인터페이스입니다.  

강력추천하는 아주 좋은 플러그인 [SonarLint](https://www.sonarlint.org/)가 제게 경고를 날려주길래 뭐지 하고 봤는데, 알고 보니 이펙티브 자바에 있는 내용이더군요.

[이펙티브 자바 - 조슈아 블로크 인터뷰(?)](https://www.artima.com/intv/bloch.html#part13)  

[부연 설명](https://sjh836.tistory.com/169)

clone()을 오버라이딩해서 사용하는 것은 여러모로 귀찮고 위험한 일이 많습니다. 허술한 API 설계 상 개발자가 실수할 수 있는 여지가 많고, checkedException도 있어요.  

그래서 추천하는대로 생성자 혹은 팩토리를 이용하면, 깊은 복사를 한다는 것을 명시적으로 보여줄 수 있지 않나 싶습니다. `new` 키워드를 사용하므로!