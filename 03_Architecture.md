## 📁 Architecture
```
├── pages
│   ├── HomePage.tsx
│   ├── NotFoundPage.tsx
│   └── PostDetailPage.tsx
├── components
│    └── common
│    └── Button     
│        └── index.tsx
│        └── Button.stories.tsx
└── container
     └── ProductContainer     
         └── index.tsx
``` 

## 📁 Directory
- 디렉토리명은 `Camel Case`로 생성한다.

|구분|컨벤션|예시|
|------|---|---|
|Components|camelCase|- components|
|Storybook|camelCase|- components|

## 📄 Files
- 파일명은 `Pascal Case`로 생성한다.
- Page외 Component는 `디렉토리 & index.tsx`로 생성한다. (이 경우, 디렉토리가 파일 생성 규칙에 따름)
- 컴포넌트와 스토리 파일은 반드시 1:1 구조를 가져야한다.

|구분|컨벤션|예시|
|------|---|---|
|Components|PascalCase|- Button/index.tsx|
|Stories|PascalCase|- Button/Button.stories.tsx|
