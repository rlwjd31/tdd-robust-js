# TDD이론 및 패턴 소개

테스트 주도 개발(TDD)에서 `단위 테스트`를 많이 볼 수 있다.

- 단위 테스트(유닛 테스트): **_특정 조건에서 어떻게 작동해야 할지 정의한 것_**으로 대게 `함수`로 표현한다. 단위테스는 3단계로 이루어진다.
  1. `준비(Arrange)`: input을 준비하는 단계
  2. `실행(Act)`: input을 전달받아 함수를 실행하는 단계
  3. `단언(Assert)`: 결과를 검증하는 단언하는 단계

위와 같은 테스트를 이용해서 `테스트주도개발(TDD)`를 개발할 수 있다.

# TDD

TDD는 품질 높은 코드를 만들기 위한 방법론이다.

단위 테스트가 TDD의 `1단계`이다. 이후 여러 단계가 있는데 아래와 같다.

- 적색(Red): 실패하는 테스트 코드를 만드는 단계
- 녹색(Green): 함수의 기능 코드를 작성하며 잘 작성할 필요도 없는 `통과`할 정도로 작성한다.
- 파란색(Blue; 리팩터(Refactor)): 적색, 녹색에서 만든 코드의 품질은 좋지 않아 품질을 좋게 만들기 위해 `추상화, 확장 가능, 중복되지 않음, 소프트웨어 공학 원칙`에 맞는 견고한 소프트웨어를 만들기 위해 refactoring단계를 실행한다. 여기서 `기존 로직은 유지`하면서 리팩터링을 해야하기 때문에

개발자들은 대부분 `refactoring`단계에서 기본 로직은 유지하면서 코드를 작성해야하기 때문에 어렵지만 TDD를 하게 되면 테스트 코드의 성공여부에 따라 내가 작성한 리팩터링 코드가 확실하다는 확증을 얻을 수 있다.

> 💡 TDD는 red → green → blue → red → green → blue를 순환하면서 코드의 품질을 높이는 과정이 핵심이다. 이를 통해 자연스럽게 테스트하기 쉬운 코드를 만들어낼 수 있다.

> 💡 TDD를 작성하는 것은 고품질의 코드를 작성하는 것도 있지만 강의를 보면서 느낀 것은 refactoring을 하면서 테스트 코드의 실패, 통과를 통해 리팩터링을 잘 수행했는지에 대한 유무를 알 수 있기 때문인 것 같다.

# Install

대부분의 프로그래밍 언어에서는 테스트할 수 있는 프레임워크가 존재한다.

java의 `JUnit`과 PHP의 `PHPUnit`과 같이 javascript은 `Jasmine`을 많이 사용한다.

⇒ 강의에서는 Jasmine이라 했지만 현재 npm trend를 살펴본 결과 `Mocha, Jest`가 제일 많이 사용된다.

- Mocha: Node.js진영에서 많이 사용
- Jest: React 진영에서 많이 사용
- Vitest
- Playwright
- Cypress

# Jasmine

reference ⇒ https://jasmine.github.io/pages/getting_started.html

jasmine을 설치하는 방법은 두 가지이다.

1. 스탠드얼론(standalone): 모든 `Jasmine코드를 브라우저에 올려서 실행`하는 방법으로 간단하게 실행 결과를 볼 수 있는 반면에 실무에서 많이 사용되지는 않는다.
2. 카르마(karma)와 함께 설치하는 방법(자동화): `카르마 library`와 연계하는 방법으로 수 많은 테스트 코드를 실행하고 결과를 확인하는 자동화를 적용한 방법

강의에서는 `스탠드얼론` 방법으로 진행한다.

해당 링크(https://github.com/jasmine/jasmine/releases?page=6)에서 zip을 다운로드 받고 `jasmine-standalone-2.7.9.zip`을 다운 받고 `SpecRunner.html`를 살펴보자. 여기서 `샘플 테스트`와 `테스트를 한 결과 화면`을 볼 수 있다.

```html
<!-- 자스민 라이브러리 파일: jasmine library를 loading하는 부분 -->
<script src="lib/jasmine-2.7.0/jasmine.js"></script>
<script src="lib/jasmine-2.7.0/jasmine-html.js"></script>
<script src="lib/jasmine-2.7.0/boot.js"></script>

<!-- 소스 코드: 실제 Application code -->
<script src="src/Player.js"></script>
<script src="src/Song.js"></script>

<!-- 테스트 코드: 소스 코드를 테스트하는 코드 -->
<script src="spec/SpecHelper.js"></script>
<script src="spec/PlayerSpec.js"></script>
```

위에서 jasmine release에서 다운 받은 내용.

```plaintext
📦jasmine
 ┣ 📂lib
 ┃ ┗ 📂jasmine-2.7.0
 ┃ ┃ ┣ 📜boot.js
 ┃ ┃ ┣ 📜console.js
 ┃ ┃ ┣ 📜jasmine-html.js
 ┃ ┃ ┣ 📜jasmine.css
 ┃ ┃ ┣ 📜jasmine.js
 ┃ ┃ ┗ 📜jasmine_favicon.png
 ┣ 📂spec
 ┃ ┣ 📜PlayerSpec.js
 ┃ ┗ 📜SpecHelper.js
 ┣ 📂src
 ┃ ┣ 📜Player.js
 ┃ ┗ 📜Song.js
 ┣ 📜MIT.LICENSE
 ┗ 📜SpecRunner.html
```

# Jasmine 기본 시작

```html
<html>
  <head>
    <meta charset="UTF-8" />

    <link
      rel="shortcut icon"
      type="image/png"
      href="../jasmine/lib/jasmine-2.6.4/jasmine_favicon.png"
    />
    <link
      rel="stylesheet"
      type="text/css"
      href="../jasmine/lib/jasmine-2.6.4/jasmine.css"
    />

    <script
      type="text/javascript"
      src="../jasmine/lib/jasmine-2.6.4/jasmine.js"
    ></script>
    <script
      type="text/javascript"
      src="../jasmine/lib/jasmine-2.6.4/jasmine-html.js"
    ></script>
    <script
      type="text/javascript"
      src="../jasmine/lib/jasmine-2.6.4/boot.js"
    ></script>
  </head>
  <body>
    <script>
      describe("hello world", () => {
        // 테스트 스윗: 테스트 유닛들의 모음
        it("true is true", () => {
          // 테스트 유닛: 테스트 단위
          expect(true).toBe(true); // 매쳐: 검증자
        });
      });
    </script>
  </body>
</html>
```

- `describe`: `테스트 꾸러미(테스트케이스 모음)를 만들 때 사용`하며 보통 함수 하나하나를 테스트할 때 describe를 사용한다.
- `it`: `테스트 케이스를 만들 때 사용`하며 **_함수의 기능을 테스트_**할 때 사용한다.

> 💡 즉, describe내에 여러 TC(Test Case)를 만들 수 있다.

위의 코드에서 사용된 code를 설명하면 아래와 같이 된다.

- 테스트 꾸러미(Test Suite): `describe( 테스트 설명, 테스트 구현 함수 )`
- 테스트 스펙(Test Spec): `it( 테스트 설명, 기대식을 가진 테스트 구현 함수 )`
- 기대식과 매쳐: `expect(결과 값).toBe(기대하는 값)`
- 스파이: `spyOn(감시할 객체, 감시할 메서드)`

# 테스트할 수 없는 코드

아래는 기본적인 counter application이다.

아래는 테스트 하기 어려운 구조로 단점들을 찾아보자.

```html
<button onclick="counter++; countDisplay()">증가</button>
<span id="counter-display">0</span>

<script>
  var count = 0;

  function countDisplay() {
    var el = document.getElementById("counter-display");
    el.innerHTML = counter;
  }
</script>
```

## **_단점_**

- 관심사의 미분리
  **_클릭 이벤트 처리기를 인라인 형태로 정의한 점_**
  ⇒ 코드는 한 줄이지만 `여러가지 역할을 수행`하고 있다. 이는 소프트웨어 공학 원칙 중 `단일 책임 원칙`에 어긋난다. 따라서, 하나의 코드에 `여러 가지 관심사를 가지고 있는 점`이 문제가 된다.
  - 증가 버튼을 생성
  - 클릭 이벤트 동작하는 코드를 가짐
  - 출력하는 함수도 실행
  ```html
  <button onclick="counter++; countDisplay()">증가</button>
  ```
- 전역변수의 충돌
  **_counter로 전역 공간을 어지럽힌 점_**
  ⇒ 전역변수의 사용은 전형적인 `안티 패턴`이며 `다른 모듈 또는 코드와 충돌할 수 있는 여지`가 존재한다.
  ```jsx
  var counter = 0;
  ```
- 재사용이 어려움
  **_횟수를 표시하는 span id를 displayCount함수에서 하드코딩한 점_**
  - counter-display라는 id가 달라질 수 있음
  - getElementById가 아닌 다른 selector를 사용하면 전혀 사용할 수 없다.
  ⇒ 이런 경우는 `함수 코드 자체를 수정`하여 소프트웨어 공학 중 `open-close원칙`을 만족하도록 해야한다.
  ```jsx
  var el = document.getElementById("counter-display");
  ```
  > 💡 open-close원칙
  >
  > - `확장에는 열려있고 변경에는 닫혀`있어야 한다는 소프트웨어 공학 원칙
  > - e.g.) 함수의 `변경은 쉽게 변경되면 안 되며`, 기능을 추가할 때는 새로운 함수를 만드는 것이 아닌 `기존 함수를 확장`해서 만들어야 한다.

## 어떻게 하면 `테스트 할 수`있을까?

1. **_코드를 UI에서 완전히 분리_**

   ⇒ HTML에서 JS 코드를 떼어내면 비즈니스 로직만 테스트할 수 있음

2. 자바스크립트를 별도 파일로 분리

   ⇒ 다른 곳에서도 재사용할 수 있고 테스트성도 좋아짐

# 모듈 패턴

개발자들이 문제를 해결할 때 자주 쓰는 해결방법을 `패턴`이라고 한다. javascript의 경우는 문제 해결에 가장 많이 사용되는 패턴은 `모듈 패턴`이다.

## 모듈 패턴이란?

<u><i>함수로 데이터를 감추고, 모듈 API를 담고 있는 객체를 반환하는 형태</i></u>

아래 두 가지 방법이 있다.

1. 임의 함수를 호출하여 생성하는 모듈
2. 즉시 실행 함수(IIFE) 기반의 모듈이 있다.

### 임의 모듈 패턴(Namespace)

```jsx
// 이름 공간으로 활용한다. => App이라는 namespace를 만든다.
var App = App || {};

// 이름 공간에 함수를 추가한다. 의존성있는 God함수를 주입한다.
App.Person = function (God) {
  var name = God.makeName();

  // API를 노출한다.
  return {
    getName: function () {
      return name;
    },
    setName: function (newName) {
      name = newName;
    },
  };
};

// 사용
const person = App.Person(God);
person.getName();

// 여러 객체를 만듬
const p1 = App.Person(God);
const p2 = App.Person(God);

p1.setName("A");

console.log(p1.getName()); // 'A'
console.log(p2.getName()); // (서로 다른 클로저라) p2는 여전히 God.makeName() 결과
```

> 💡 namespace란?  
> 전역 오염을 피하려고 <u><i>이름 공간을 묶는 관용</i></u>. JS 자체엔 키워드가 없고, 보통 객체/IIFE로 흉내 냄


### 즉시 실행 함수(IIFE) 모듈 패턴 (싱글톤 인스턴스가 됨)

모듈 패턴과 유사하지만 모듈을 정의한 직후에 바로 객체를 생성한다는 점이 다르다.

⇒ 객체가 여러 개 필요하다면 `임의 모듈 패턴`을 사용하지만, `단 하나의 객체만 필요할 때는 싱글톤`을 사용한다.

```jsx
var App = App || {};
App.Person = (function () {
  let name = "";

  return {
    getName(God) {
      name = name || God.makeName();

      return name;
    },
    setName(newName) {
      name = newName;
    },
  };
})(); // 함수 선언 즉시 실행하므로 싱글톤이다.
// 모듈 정의 직후 바로 실행해서 단 하나의 객체만 App.Person에 담기게 된다.
// 임의 모듈 패턴과 달리 하나의 closure를 갖게 되므로 주입하는 god 메서드에 따라 name이 변경된다.

// 사용
App.Person.getName(God);
```

> 💡 싱글톤이란?  
> 앱 전역에서 단 <span style="color:orange;">하나의 인스턴스만 존재</span>하고, 모든 코드가 그 <span style="color:orange;">하나를 공유</span>해서 쓰는 패턴



## 지켜야할 원칙

이러한 패턴들을 잘 지키기 위해선 원칙을 준수해야 한다.

- `단일 책임 원칙` 에 따라 모듈은 한 가지 역할만 한다.
  ⇒ 그 역할만 집중함으로서 모듈을 더욱 튼튼하게 만들며 테스트하기 쉽게 된다.(기능이 하나이므로 당연히 테스트하기 쉬워짐)
- 모듈 자신이 사용할 객체가 있다면 `의존성 주입` 형태로 제공한다.
  ⇒ 또는 팩토리 주입형태로 제공해야하며 테스트하기도 쉽게 된다. 모듈 하나로만 로직을 다 작성할 수는 없으며, 역할에 따라서 여러 개의 모듈을 만들어야하는데 이 때 모듈 간에 의존관계가 생기기 마련이다. 따라서 의존성을 주입받는 형태가 적절하다.
