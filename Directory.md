#### ✔️ 디렉토리 구조

##### 전체 디렉토리
```
src/
  apis (fetch)
  assets (이미지, 아이콘 등 정적 자원)
  components (모든 컴포넌트)
  pages (템플릿 가져와 최종적으로 뷰로 보여지는 곳)
  utils (문자열 유팅, 배열 유틸 등)
  hooks (비즈니스 로직을 위한 커스텀 훅들(get data))
  types (타입스크립트 인터페이스)
  stores (context api)
```

#### ✔️ 아토믹 디자인 시스템

##### components
```
src/
  components/
        atoms/
        molecules/
        organisms/
        templates/
  pages/
```

##### atoms
- 가장 작은 단위의 컴포넌트
- Label, Input, Button, Select, CheckBox와 같이 기능적, 의미론적으로 가장 작은 단위의 컴포넌트
- 계속 재사용해야 하기 때문에 특정 기능을 수행하는 것이 아닌, 일반적으로 사용할 수 있게 함