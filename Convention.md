### ✔️ Basic

#### 기본 룰

- `airbnb style guide (eslint)`를 따르며, 개발하면서 필요한 옵션만 따른다.
- 파일 하나당 하나의 컴포넌트만 정의한다.
- 모든 컴포넌트는 기본적으로 함수형 컴포넌트를 사용한다.
- 예시
```jsx
function Listing({ hello }) {
  return <div>{hello}</div>;
}
```