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

#### 네이밍

- 컴포넌트의 확장자는 항상 `.tsx`를 사용한다.
- 디렉토리 명은 항상 파스칼 케이스를 사용한다. (`ReservationCard.tsx`)
- 디렉토리 명과 컴포넌트의 이름을 일치시킨다.

#### 디렉토리 구조

```
src/
  api (fetch)
  assets (이미지, 아이콘 등 정적 자원)
  components (모든 컴포넌트)
  layout (컴포넌트들을 감싸 페이지의 레이아웃을 정의하는 곳)
  pages (레이아웃을 가져와 최종적으로 뷰로 보여지는 곳)
  helpers (문자열 유팅, 배열 유틸 등)
  hooks (비즈니스 로직을 위한 커스텀 훅들(dispatch to redux, get data))
  models (타입스크립트 인터페이스)
  store (리덕스 store)
  [slices (createSlice for redux toolkit)]
```