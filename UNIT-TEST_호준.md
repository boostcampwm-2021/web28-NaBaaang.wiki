# Unit Test

<aside>
💡 모듈이나 애플리케이션 안에 있는 개별적인 코드 단위가 예상대로 동작하는지 확인하는 반복적인 행위

</aside>

# Unit Test를 작성함으로써 얻는 이점

- 개발 단계 초기에 문제를 발견하게 도와줌.
- 개발자가 나중에 코드를 리팩토링 하거나 라이브러리 업그레이드 등에서 기존 기능이 올바르게 동작하는지 확인할 수 있음.
- 기능에 대한 불확실성을 감소 시킬 수 있음.

# 단위 테스트 도입 하기 전 개발 방식

1. 코드 작성
2. WAS(Tomcat, express) 실행
3. Postman 과 같은 API 테스트 도구로 HTTP 요청
4. 요청 결과를 console 혹은 디버거를 통해 검증
5. 결과가 다르면 다시 서버 (tomcat or express)을 중지하고 코드 수정

# 좋은 테스트의 FIRST 조건

<aside>
💡 단위 테스트는 주의 깊게 사용했을 때 많은 이점을 얻을 수 있다. 하지만 테스트 또한 유지보수 해야하는 코드 이므로 테스트에 다음 문제가 있다면 시간과 수면은 부족해짐.

</aside>

- 테스트를 사용하는 사람에게 어떤 정보도 주지 못하는 테스트
- 산발적으로 실패하는 테스트
- 어떤 가치도 증명하지 못하는 테스트
- 실행하는 데 오래 걸리는 테스트 (DB에 접근하는)
- 코드를 충분히 커버하지 못하는 테스트
- 구현과 강하게 결합되어 있는 테스트, 따라서 작은 변화에도 다수의 테스트가 깨짐 (의존성이 높은 테스트)
- 수많은 설정 고리로 점프하는 난해한 테스트

## FIRST: 좋은 테스트 조건

다음 FIRST 원리를 따르면 단위 테스트 작성자가 흔히 빠지는 위험을 피할 수 있음.

- [F]ast : 빠른
- [I]solated: 고립된
- [R]epeatable: 반복 가능한
- [S]elf-validating: 스스로 검증 가능한
- [T]imely: 적시의

### [F]IRST: 빠르다

- 빠른 테스트와 느린 테스트의 구분선은 다소 자의적.
- 빠른 테스트는 코드만 실행하며 소요시간이 수 밀리초 수준.
- 느린 테스트는 데이터 베이스, 파일, 네트워크 호출 처럼 필요한 외부 자원을 다루는 코드를 호출함. → 실행시간은 수십, 수백, 수천 밀리초가 걸리기도 함.  → 이러한 의존성을 최소화 하는 것 역시 좋은 설계의 목표.

 전형적인 자바 시스템에는 단위 테스트 **수천 개**가 필요함. 
평균 **200ms**가 걸린다면 단위 테스트 2500개를 실행하는 데 **총 8분** 이상 기다려야 함. 
8분이 그다지 끔직한 수준은 아니지만 개발 기간 내내 8분짜리 테스트 수없이 실행하고 싶지 않을 것임.

### F[I]RST: 고립 시키다.

- 테스트 대상 코드는 데이터 베이스를 읽는 다른 코드와 상호 작용 할 수도 있음.
- **데이터 의존성은 많은 문제를 만듬**
    - 데이터베이스가 올바른 데이터를 가지는지?
    - 데이터 소스를 공유한다면 외부 변화도 걱정해야 함.
- 좋은 테스트는 다른 단위 테스트에 의존하지 않음.
    - **여러 테스트**가 값 비싸게 생성된 **데이터를 재사용**하는 방식으로 테스트 순서를 조작하여 실행 속도 높일 경우
        - 의존성의 악순환만 동시에 발생. (선행 테스트에서 데이터를 변경할 경우 후행테스트가 깨짐.)
        - 원인 파악을 위해 의존된 테스트들을 확인하는 긴 시간이 소모됨.
- 각 테스트가 작은 양의 동작에만 집중하면 테스트 코드를 집중적이고, 독립적으로 유지하기 쉬워짐.

### FI[R]ST: 좋은 테스트는 반복 가능해야 함.

- 반복 가능한 테스트는 실행 할때마다 결과가 같아야함.
    - **직접 통제할 수 없는 외부 환경**과 격리 시켜야함.
    

어떤 시스템이 불가피하게 통제할 수 없는 요소와 상호작용해야 하는 경우가 있음.

예를 들어 **현재 시간**을 다루어야 한다면 테스트 코드는 **반복 가능한 테스트가 힘들게 됨**. 이때는 테스트 대상 코드의 나머지를 격리하고, **시간 변화에 독립성**을 유지하는 방법으로 **Mock 객체**를 사용할 수 있음.

### FIR[S]T: 스스로 검증 가능하다.(self-validating)

<aside>
💡 테스트는 기대한 것이 무엇인지 **단언(assert)** 하지 않으면 테스트가 아님. 
매번 테스트 결과를 수동으로(console) 검증하는 것은 시간 소모적인 절차고, 리스크가 늘어남.

테스트는 **bool (true,false)**값으로 결과를 내야 함. 테스트가 스스로 성공과 실패를 가늠하지 않는다면 판단은 주관적이되며, 지루한 수작업 평가가 필요하게 됨.

</aside>

- 발전된 테스트 체계의 경우 테스트를 **언제 어떻게 실행 할지도 자동화** 할 수 있음.
    - infinitest 라는 도구가 있음.
    - jenkins나 TeamCity 같은 지속적 통합(CI) 도구를 사용할 수 있음.

### FIRS[T] : 적시에 사용(Timely)

<aside>
💡 테스트는 **양치** 처럼 "이번 한번만" 이라고 하면서 건너 뛰고 싶은 이유를 찾고, 미루기 쉽다. 마찬가지로 단위 테스트로 코드를 검증하는 것을 미룰 수록 (불쾌한)**치석**이 끼고, **충치(결함)**가 늘어날 것임.

</aside>

- 사실 production system에 따라 단위 테스트는 별로 필요 없을 수 있음.
- 레거시에 대한 단위 테스트 보다는 역동적이고, 잔고장이 많은 부분에 수행하는 것이 바람직할 것 같다.
- 단위 테스트는 수행하면 수행할수록 어느 부분에 테스트가 필요한지 명확해지기 때문에 대상 코드가 줄어듬 → 이런 경험이 반복될수록 테스트 작성하기 쉬워짐.

# Mocking

<aside>
💡 실제 객체를 만들어 사용하기에 시간, 비용 등의 Cost가 높거나 혹은 객체 서로간의 의존성이 강해 구현하기 힘들 경우 가짜 객체를 만들어 사용하는 방법

</aside>

javascript 에는 `testdouble` `sinon` 과 같은 mocking 라이브러리가 있고, jest는 기본적으로 제공을 함.

## Mock 함수 기능

- 함수호출 capture (parameter capture)
- Return Value 설정
- 구현 변경

Mock 함수를 생성하는 가장 간단한 방법은 `jest.fn()` 

```jsx
test("mock implementation", () => {
  const mock = jest.fn(() => "bar");

  expect(mock("foo")).toBe("bar");
  expect(mock).toHaveBeenCalledWith("foo"); // parmeter
});

test("also mock implementation", () => {
  const mock = jest.fn().mockImplementation(() => "bar");

  expect(mock("foo")).toBe("bar");
  expect(mock).toHaveBeenCalledWith("foo");
});

test("mock implementation one time", () => {
	// mock 함수 
  const mock = jest.fn().mockImplementationOnce(() => "bar");

  expect(mock("foo")).toBe("bar");
  expect(mock).toHaveBeenCalledWith("foo");

  expect(mock("baz")).toBe(undefined);
  expect(mock).toHaveBeenCalledWith("baz");
});

test("mock return value", () => {
  const mock = jest.fn();
  mock.mockReturnValue("bar"); //return 값 동적으로

  expect(mock("foo")).toBe("bar");
  expect(mock).toHaveBeenCalledWith("foo");
});

test("mock promise resolution", () => {
  const mock = jest.fn();
  mock.mockResolvedValue("bar");

  expect(mock("foo")).resolves.toBe("bar");
  expect(mock).toHaveBeenCalledWith("foo");
});
```

- toHaveBeenCalledWith
- mockImplementation
- mockReturnValue
- mockResolvedValue

## 모듈과 함수를 mocking 하기

Jest 에서 모듈과 함수를 Mocking 하는 3가지 방법

- `jest.fn` : Mock a function
- `jest.mock` : Mock a module
- `jest.spyOn` : Spy Or Mock a function

## jest.fn

가장 기본적인 전략은 mock 함수로 재 할당하는 것.

```jsx
import * as app from "./app";
import * as math from "./math";

math.add = jest.fn();
math.subtract = jest.fn();

test("calls math.add", () => {
  app.doAdd(1, 2);
  expect(math.add).toHaveBeenCalledWith(1, 2);
});

test("calls math.subtract", () => {
  app.doSubtract(1, 2);
  expect(math.subtract).toHaveBeenCalledWith(1, 2);
});
```

## jest.mock

- 모듈이 exports하는 모든 것들을 Mocking 해줌.

`jest.mock('./math.js')` 를 해주면 본질적으로 math.js를 다음 처럼 설정하는 것과 같음

```jsx
export const add      = jest.fn();
export const subtract = jest.fn();
export const multiply = jest.fn();
export const divide   = jest.fn();
```

```jsx
import * as app from "./app";
import * as math from "./math";

// Set all module functions to jest.fn
jest.mock("./math.js");

test("calls math.add", () => {
  app.doAdd(1, 2);
  expect(math.add).toHaveBeenCalledWith(1, 2);
});

test("calls math.subtract", () => {
  app.doSubtract(1, 2);
  expect(math.subtract).toHaveBeenCalledWith(1, 2);
});
```

이러한 방식이 가장 쉽고, 일반 적인 Mocking 방법임.

이 전략의 유일한 단점은 모듈의 원래 구현에 접근하기 어렵다는 것... 이런 경우를 대비해 `spyOn` 이 있음.

## jest.spyOn으로 Spy 혹은 Mocking 하기

<aside>
💡 때로 우리는 메소드가 실행되는 것을 지켜보길 원할뿐만 아니라, **기존의 구현은 보존**하길 바랍니다. 구현을 Mocking하고 차후에 테스트구문에서 원본을 복원할 수 있음.
이 경우에 `jest.spyOn`을 쓸수 있음.

</aside>

```jsx
import * as app from "./app";
import * as math from "./math";

test("calls math.add", () => {
  const addMock = jest.spyOn(math, "add");

  // calls the original implementation
  expect(app.doAdd(1, 2)).toEqual(3);

  // and the spy stores the calls to add
  expect(addMock).toHaveBeenCalledWith(1, 2);
});
```

- 함수를 대체하지 않고, 특정 사이드 이펙트가 발생하는지 테스트하는 몇몇 시나리오 유용

함수를 Mocking 하고 다시 원래 구현을 복원할 수도 있음.

```jsx
import * as app from "./app";
import * as math from "./math";

test("calls math.add", () => {
  const addMock = jest.spyOn(math, "add");

  // override the implementation
  addMock.mockImplementation(() => "mock");
  expect(app.doAdd(1, 2)).toEqual("mock");

  // restore the original implementation
  addMock.mockRestore();
  expect(app.doAdd(1, 2)).toEqual(3);
});
```

jest.spyOn는 기본적으로 jest.fn()의 사용에 대한 Syntactic Sugar 임.

기존 구현을 저장하고, Mocking 했다가, 기존 구현을 재할당하는 방식으로 방식으로 똑같은 목표를 달성할 수 있음.

```jsx
import * as app from "./app";
import * as math from "./math";

test("calls math.add", () => {
  // store the original implementation
  const originalAdd = math.add;

  // mock add with the original implementation
  math.add = jest.fn(originalAdd);

  // spy the calls to add
  expect(app.doAdd(1, 2)).toEqual(3);
  expect(math.add).toHaveBeenCalledWith(1, 2);

  // override the implementation
  math.add.mockImplementation(() => "mock");
  expect(app.doAdd(1, 2)).toEqual("mock");
  expect(math.add).toHaveBeenCalledWith(1, 2);

  // restore the original implementation
  math.add = originalAdd;
  expect(app.doAdd(1, 2)).toEqual(3);
});
```

- 위 코드가 실제로 `jest.spyOn` 이 구현된 방식

[](https://velog.io/@modolee/jest-user-guide-06)

[Mock Functions · Jest](https://jestjs.io/docs/mock-function-api)

[Understanding Jest Mocks](https://medium.com/@rickhanlonii/understanding-jest-mocks-f0046c68e53c)