## C++98 코드 컨벤션 가이드

### 클래스
1. **클래스 명명 규칙**
   - 클래스 이름은 항상 **PascalCase**로 작성합니다.

2. **클래스 파일 구조**
   - 각 클래스는 다음 세 가지 파일을 가져야 합니다:
     - `ClassName.h`: 클래스의 구현에 필요한 다른 모든 것들을 작성합니다. 
	     - example. `#define` , `#include`, `enum`, `struct`
     - `ClassName.hpp`: 클래스의 명세(specification)만 작성합니다.
     - `ClassName.cpp`: 클래스의 실제 구현을 작성합니다.

3. **파일 위치**
   - 클래스를 구현하는 세가지 파일은 동일한 폴더에 위치해야 합니다.

4. **Private 변수명 규칙**
   - 클래스 내의 private한 변수 이름에는 `_` (underline) **접두사**를 붙입니다.

5. **Protected 변수명 규칙**
   - 클래스 내의 protected 변수 이름에는 `_` (underline) **접미사**를 붙입니다.

6. **Static 메서드 호출**
   - Static 메서드를 호출할 때에는 해당 클래스의 이름을 명시합니다.
```
Parser::parseConf
```

7. **일반 메서드 호출**
   - General 메서드를 호출할 때에는 해당 클래스의 인스턴스를 chaining합니다.
```
parse pm; pm.parserConf
```

8. **OCF(Orthodox Canonical Form) 준수**
   - 반드시 OCF를 준수합니다.

9. **추상화 인터페이스**
   - 추상화한 인터페이스를 먼저 정의하고 클래스를 구현합니다.
   - 예시 interface class IParser 를 먼저 정의하고 Concrete Parser를 정의.

10. **this를 명시하지 않음**
    - 객체 내부 변수나 메서드에 접근할 때  `this`를 명시하지 않습니다. 

### 코드
1. **Early Return 사용**
   - [Early return](https://jheloper.github.io/2019/06/write-early-return-code/) 하는 코드를 작성합니다.

2. **if 문에서 `!` 사용 금지**
   - if 문에서 `!`를 사용하지 않고 해당 falsy 값(falsy value)을 명시합니다.
`if (boolean == false)`

3. **참조형 함수 매개변수**
   - int, char, uint64 등과 같은 기본 데이터 형식(primitive) 대신 모든 변수를 참조형(reference)으로 함수 매개변수로 설정합니다.
`ServerManager::ServerManager(int ac, char**& av)`

4. **const 키워드 사용**
   - 코드 또는 함수에서 변경되지 않는 값이라면 반드시 `const` 키워드를 사용하여 선언합니다

5. **변수와 함수 이름 명명 규칙**
	- 변수와 함수 이름은 항상 **camelCase**로 작성합니다.

6.  **상수 변수 이름 명명 규칙**
	- 상수 변수 이름은 모두 대문자로 작성하며, 단어 사이를 `_` (underline)로 구분합니다.

7.  **네임스페이스**
	- 네임스페이스 이름은 모두 소문자로 작성하며, 최상위 네임스페이스와 하위 네임스페이스를 명확히 구분합니다.

8. **using 지시문**
	- 전역 `using namespace` 문을 사용하지 않고 네임스페이스 내에서 필요한 경우만 사용합니다.

9. return
	- return 값은 가능한 단순하게 유지합니다. 

```
return someFunction(someAnotherFunction(someStuff)); // x

return someResult; // o
```

10. 값을 비교할 대는 비교되는 변수를 좌항에 둔다. 
```
if (42 > some) // x
	return ;

if (some < 42) // o
	return ;
```

<details>  
<summary>Reference</summary>  
<a href="https://github.com/YeonSeong-Lee/42_c_style_guide_for_team">42_c_style_guide_for_team</a>

</details>
