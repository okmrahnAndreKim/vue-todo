# vue-todo

## 개발환경설정

- vue-todo 프로젝트 폴더 생성후 열기(프로젝트 상위폴더에 빈칸, 특수문자 없어야함)

- nodejs v18이상, 터미널(vscode 하단에서 위로 드래그) node -v로 확인

- 크롬익스텐션: Vue devtools 설치

- npm create vite@latest ./ 끝에 ./ 찍으면 현재폴더에 템플릿 세팅

- Select a framework: Vue, Select a variant: JavaScript

- npm i - package.json의 의존성 패키지 설치

- npm run dev -  로컬웹서버실행후 ctrl + 로컬주소클릭

- vscode익스텐션: Vue - Official 설치 - .vue파일 보기

- vscode익스텐션: Vetur 설치(css 코드힌트 안뜨는경우)

- assets -> images로 변경후 common이미지 복사

- style.css가 공통 css이므로 공통 css 복사, ../images/common -> ./images/common css 배경 경로 변경

---

## vue 기본구조

- body 하단에서 main.js 모듈 연결하여 시작

```html
// index.html
<body>
    <div id="app"></div>
    <script type="module" src="/src/main.js"></script>
  </body>
```

```js
// main.js
import { createApp } from 'vue';
import './style.css';
import App from './App.vue';

// createApp 함수에 App 컴포넌트 전달하여 루트컴포넌트로 사용
createApp(App).mount('#app');
```

## App.vue

- 모듈이며 메인페이지 역할

- `<script setup>` - 자바스크립트 작성

- `<template>` - 뷰템플릿으로 html과 데이터 바인딩, 뷰 디렉티브등 사용

- `<style scoped>` - data-속성을 이용한 해시생성으로 모듈별 클래스명이 같아도 따로 적용됨
  부모컴포넌트의 css 클래스명은 상속되므로 자식컴포넌트에서 사용불가

- 컴포넌트 파일명은 파스칼 케이스(첫단어 대문자)

- 임시데이터로 화면구성후 임시데이터 삭제

- vue dev툴 활용하여 배열데이터 추가여부등 확인

```js
// App.vue
<script setup>
// 객체구조분해로 함수 불러오기


// 반응성 주입된 객체의 값이 변경되면 <template>만 다시 렌더링되어 화면 업데이트(리액트와 다른 부분)
const data = reactive({
  newItem: '',
  items: [
    {id:1, text:'임시 데이터1', completed:false},
    {id:2, text:'임시 데이터2', completed:false},
    {id:3, text:'임시 데이터3', completed:false},
  ],
});

/// computed(): 템플릿에 연결할 데이터인 data.items가 변경되면 실행
const totalItems = computed(() => data.items.length);

// 할일 배열에서 할일의 완료가 true인 요소의 배열 길이 리턴ㅉ
// item.completed가 변경되면 실행
const isComplete = computed(
  () => data.items.filter((item) => item.completed).length
);

// 할일추가: data.newItem은 입력필드와 연결되있으므로 빈값이 아닐경우 추가
// 추가된 데이터 마다 고유 id 추가하여 데이터 구분 가능하도록 해줌
// 할일추가후 입력필드 빈칸으로 초기화
function addItem() {
  // 값이 있을 경우만 배열요소 추가
  if (data.newItem.trim()) {
    data.items.push({
      id: Date.now(),
      text: data.newItem,
      completed: false,
    });
    data.newItem = '';
  }
};

function deleteItem(id) {
  // 삭제클릭시 전달된 id의 순서값 찾아서 삭제
  const idx = data.items.findIndex((item) => item.id === id);

  // splice(시작위치, 삭제갯수)
  data.items.splice(idx, 1);
};
</script>
<template>
  <main class="app">
    <h1>Simple todo list</h1>
    <div class="todo_count">
      <!-- 템플릿 내부에 데이터 표현시 {{ }} 사용 -->
      완료: {{ isComplete }} / 할 일: {{ totalItems }}
    </div>
    <div class="todo_add">
      <!-- v-model 디렉티브는 폼요소와 데이터를 양방향으로 연결 -->
      <!-- v-on:이벤트명으로 이벤트 연결 -->
      <input
        type="text"
        v-model="data.newItem"
        v-on:keyup.enter="addItem()"
        placeholder="할 일을 입력하세요"
        title="할 일을 입력하세요"
      />
      <button type="button" class="add_btn" v-on:click="addItem()">Add</button>
    </div>
    <ul class="todo_list">
      <!-- v-model은 데이터와 템플릿(html)을 양방향 연결
      v-bind는 데이터를 속성에 단방향 연결 -->
      <li
        v-for="(item, index) in data.items"
        v-bind:key="item.id"
        v-bind:class="{ completed: item.completed }"
      >
        <label class="checkbox">
          <!-- 체크박스 value와 데이터를 양방향 연결 -->
          <input type="checkbox" class="blind" v-model="item.completed" />
          {{ item.text }}
        </label>>
        <button
          type="button"
          v-on:click="deleteItem(item.id)"
          class="remove_btn"
        >
          Remove
        </button>
      </li>
    </ul>
  </main>
</template>
<style scoped>
.app {
  padding: 40px;
}
.app h1 {
  font-size: 30px;
  font-weight: 700;
  margin-bottom: 20px;
}
.todo_count {
  margin-bottom: 10px;
}
.todo_add {
  display: flex;
  gap: 0 10px;
}
.todo_add input[type='text'] {
  width: calc(100% - 60px);
  border: 1px solid #ddd;
  border-radius: 4px;
  height: 40px;
}
.todo_add .add_btn {
  width: 50px;
  border: none;
  background: #333;
  border-radius: 4px;
  color: #fff;
}

.todo_list {
  margin-top: 20px;
}
.todo_list li {
  margin-bottom: 10px;
  display: flex;
  gap: 0 20px;
}
.todo_list li.completed label {
  text-decoration: line-through;
  color: #ddd;
}
.todo_list label {
  flex-grow: 1;
}
.todo_list .remove_btn {
  border: 1px solid var(--point-color1);
  border-radius: 4px;
  height: 32px;
  padding: 0 5px;
  background: none;
  color: var(--point-color1);
}
</style>
```

## npm run build

- 기본설정은 서버루트가 기준이며 서버 base폴더 변경가능

```js
// vite.config.js
import { defineConfig } from 'vite';
import vue from '@vitejs/plugin-vue';

// https://vitejs.dev/config/
export default defineConfig({
  plugins: [vue()],
  base: '/vue-todo/',
});
```
