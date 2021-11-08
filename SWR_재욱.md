### 요약

- `React`는 UI 라이브러리이기 때문에, `**서버의 상태**`를 동기화하는 방법을 제공하지 않음
    - Redux : saga, toolkit과 같은 라이브러리를 사용할 수 있다
        - 단, boilerplate가 길어진다.
        - 그런데, Redux는 선언형 데이터를 관리하므로 데이터 흐름이 보기 쉬움.
- `SWR`은 API 캐싱을 위한 `React Hooks 라이브러리`
    - 동일한 엔드 포인트에 대해 데이터의 일관성 보장
        - 데이터 변경을 원할 시 임의로 `mutate` 함수를 사용
    - 일정 주기로 서버에 요청을 보내는 옵션이 있음.
    - 다양한 옵션이 존재.
- `Axios` 으로도 API 캐싱을 할 수 있다. 다만 커스텀이 귀찮을 뿐.

## react-query 너, 다음에 보자..

본래 스터디 주제는 `react-qurey` 였다.  
공부하다 보니 공식문서도 아직은 별로이고, 자료도 생각보다 많지 않았음.

한국어 친화(?) 적인 SWR 공식문서이 일단 너무 맘에 들고, 
SWR이 정리된 글이 많아 react-query와 동일하게 Server-State 관리 라이브러리인
`SWR`을 학습하기로 결정!

## SWR

> **React-hooks library for Data fetching
The name “SWR” is derived from `stale-while-revalidate`**
> 
> 
> [GitHub - vercel/swr: React Hooks for data fetching](https://github.com/vercel/swr)
> 

## **stale-while-revalidate ?**

- (1) Cach-Control
    - `Reqeust, Response` 모두에 존재하는 캐시 정책을 정의하는 `HTTP HEADER` 이다.
    Ex) `Cach-Control : max-age=300` 캐시의 유효시간은 300초
- (2) stale-while-revalidate
    - Cach-Control의 확장 기능 중 하나.
    
    <aside>
    💡 **Cache-Control: max-age=<seconds>, stale-while-revalidate=<seconds>**
    
    </aside>
    
    - (1) 0 ~ max-age : 캐시를 별도로 검증하지 않고 그대로 반환하는 최대 시간
    - (2) max-age - max-age + stale-while-revalidate : `max-age ~ max-age + stale-while-revalidate` 시간 동안은 캐싱 된 값을 반환하 되, 백그라운드를 통해 캐시를 검증하기 위한 요청을 보냄
    - (3) max-age + stale-while-revalidate - : 캐시된 값을 사용하지 않고, 다시 서버에 요청을 함.

## 사용 방법

> const { data, error, isValidating, mutate } = useSWR(key, fetcher, options)

### Parameter

```jsx
/api/user 
```

- `key`: 요청을 위한 고유한 키 문자열(또는 함수 / 배열 / null) [(고급 사용법)](https://swr.vercel.app/docs/conditional-fetching)
- `fetcher`: (*옵션*) 데이터를 가져오기 위한 함수를 반환하는 Promise [(상세내용)](https://swr.vercel.app/docs/data-fetching)
- `options`: (*옵션*) SWR hook을 위한 옵션 객체
    - `revalidateOnFocus` : 페이지를 다시 포커스 하거나, 탭을 전환할 때 다시 요청
    - `refreshInterval` : 임의의 시간을 주기로 데이터를 요청

### Return Data

- `data` : 해당 엔드포인트에 대한 결과
- `error`: `fetch` 에 대한 결과 반환
- `mutate` : 엔드포인트의 데이터를 수동으로 변경 가능

```jsx
const { data, error } = useSWR(URL, fetcher, {
	refreshInterval : 1000 // 1초 간격으로 데이터를 요청
});
```

### 간단한 예시

```jsx
import axios from 'axios';
import React from 'react';
import useSWR from 'swr';
import { Box } from '@mui/material';

const URL = 'https://jsonplaceholder.typicode.com/todos';
const fetcher = url => axios.get(url).then(res => res.data);

export default function Todo() {  
	const { data, error } = useSWR(URL, fetcher);
	if (error) return <div>failed to load</div>;
	if (!data) return <div>loading...</div>;

	// 데이터 렌더링
	return <Box sx={{ flex: 1, border: 1 }}>todo_length : {data.length}!</Box>;
}
```

## 서버의 요청을 기다리지 않고 로컬에서 데이터 업데이트를 먼저 해보자.

> **mutate(key, data, shouldRevalidate)**
> 
- `key` : endpoint
- `data` : `key`에 해당하는 data
- `shouldRevalidate` : 갱신 여부
    - `false` : `setState()` : Client의 상태만 반영
    - `true` : `setState()` + `fetch()`  : Client 상태 변경 + 추가 fetch
    

### 예시) 사용자의 이름 업데이트

```jsx
import useSWR, { useSWRConfig } from 'swr'

// 사용자 이름 변경 예제
function Profile () {
  const { mutate } = useSWRConfig()
  const { data } = useSWR('/api/user', fetcher)
 
	const handlButtonClick = () => {
					mutate('/api/user', { ...data, name: newName }, false 
		      await requestUpdateUsername(newName)
	        mutate('/api/user')
	}        
}
```

## 불변하는 데이터를 관리할 수도 있다!

[screen-capture (5).webm](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f01a73f2-62a9-4a50-85ae-db2366a3a4a7/screen-capture_(5).webm)

```jsx
import React from 'react';
import axios from 'axios';
import useSWRImmutable from 'swr/immutable';

const URL = 'https://jsonplaceholder.typicode.com/todos';
const fetcher = url => axios.get(url).then(res => res.data);

export default function Page({ page }) {
	const { data, error } = useSWRImmutable(URL + `/${page}`, fetcher);
	if (error) return <div>failed to load</div>;
	if (!data) return <div>loading...</div>;

	return (
		<div>
			{data.id} : {data.title}
		</div>
	);
}
```

## 서버 상태를  전역 상태(store, redux)에  서버 상태를 관리를 하면 안됨??

- 만약 Store에 데이터가 저장되어 있지 않는데, 데이터를 요청하는 경우라면?
- 데이터는 사용하는 시점에 호출하는 것이 맞지 않나?

## 우리 프로젝트의 적용할 수 있을려나..?

### (1) 스트리밍 이용자 정보

스트리밍 정보는 아주 짧은 간격(ms) 단위로 데이터가 변경될 수 있다. 
그렇기에 `API`를 캐싱하는 의미가 없다. 어차피 재요청해서 새로운 데이터를 받아와야 하기 때문

다른 사이트

- Chrome network tab에서 확인
- `Youtube` : 별도로 캐싱하지 않음. 실시간성을 보장하기 위해 매번 Http Request
- `Twitch` : Yotube와 동일(graph ql 사용하네욥..)
    
  

[screen-capture (4).webm](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/81ca06f3-a570-4939-be79-c8427c0a899a/screen-capture_(4).webm)

### (2) 로그인 인증

- 백엔드와 프론트 서버의 포트가 다르면 Cookie 전달 불가 이슈
    - `HTTP Header`에 ``withCredentials=true` 옵션 추가
- 로그인 상태를 어느 시점에 갱신할 것 인가?
    - 라우팅 시점
        - 로그인 정보가 필요한데, 보안 상 이슈가 없는 라우팅에서도 갱신 요청?
        - 최초에 로그인 처리 이후, 정말 보안상으로 이슈가 될 부분 라우팅에서만 요청?
- 아니면, 쿠키 만료시간이 지나면 바로 로그아웃 시켜 버리기?
    - 너무 무지성인데.. 사용자가 계속 화면을 보고 있을 수 있잖아..

## 레퍼런스

[리액트 리얼타임 상태관리 SWR](https://min9nim.vercel.app/2020-09-04-react-swr/)

[axios 외길인생, swr을 만나다.](https://velog.io/@silver2473/axios-%EC%99%B8%EA%B8%B8%EC%9D%B8%EC%83%9D-swr%EC%9D%84-%EB%A7%8C%EB%82%98%EB%8B%A4)

[stale-while-revalidate](https://jooonho.com/web/2021-05-16-stale-while-revalidate/)

[[웹개발] [React] React 개발자라면 꼭 알아야하는 SWR](https://www.youtube.com/watch?v=b7Uqx7NZpHw&t=35s)