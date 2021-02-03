```typescript
// A 타입(서브)이 B 타입(슈퍼)의 서브 타입을 경우,
// B 타입(슈퍼)이 들어갈 수 있는 곳에는 A 타입(서브) 대입 가능
class Animal {

}

class Dog extends Animal {
  foo () {}
}

class Jindo extends Dog {
  bar () {}
}

// A 가 B 이고, B가 C 이면, A는 C 이다.

function test (fn: (args: Dog) => Dog) {

}

// 인자는 서브 타입 -> 슈퍼 타입
// 반환타입 서브 타입을 -> 슈퍼 타입
function a (fn: Jindo): Jindo {
  return fn;
}
// 공변인데, 터짐 Why 모름
// test(a);

// 인자는 서브 타입 -> 슈퍼 타입
// 반환타입 슈퍼 타입을 -> 서브 타입
function b (fn: Jindo): Animal {
  return fn;
}
test(b);

// 인자는 슈퍼 타입 -> 서브 타입
// 반환타입 슈퍼 타입을 -> 서브 타입
function c (fn: Animal): Animal {
  return fn;
}
test(c);

// 함수 아규먼트 타입은 반공변이 되어야함
// 반환은 공변이 되어야함

// 인자는 슈퍼 타입 -> 서브 타입 (반공변)
// 반환타입 서브 타입을 -> 슈퍼 타입 (공변)
function d (fn: Animal): Jindo {
  return new Jindo();
}

test(d);
```