---
layout: post
title: "[Go 기초 #0] 완전 초보를 위한 기본 문법·예제 가이드"
description: "[Go 기초 #0] 프로그래밍을 처음 시작하는 분을 위한 Go 기본 문법 가이드. 설치와 Hello World부터 변수·타입·조건문·반복문·함수·슬라이스·맵·구조체·에러 처리까지 11개 절의 짧은 예제와 실행 결과로 정리하고 커피 주문 계산기 미니 예제로 마무리합니다."
date: 2026-12-24 19:51:00 +0900
categories: ["Go"]
tags: ["Go", "기초문법", "문법", "입문", "예제"]
image:
  path: /images/go-basics-00.png
---

Go는 문법이 단순하고 꼭 필요한 기능만 있어서 처음 배우기 좋은 언어입니다. 대신 다른 언어의 습관을 그대로 가져오면 헷갈리는 부분이 몇 가지 있습니다(예: 반복문은 `for` 하나뿐, 쓰지 않은 변수는 컴파일 오류).

이 글은 프로그래밍이 완전 처음이거나 다른 언어를 잠깐 맛본 분을 위해, **Go에서 먼저 알아 두면 좋은 기본 문법**을 11개 절의 짧은 예제와 바로 아래 실행 결과로만 정리했습니다. 모든 예제는 `go1.27.5`에서 실제로 실행해 확인한 결과를 그대로 실었습니다. 읽기만 하지 말고 `go run main.go`로 직접 돌려 보길 권합니다.

## 1. 설치·실행 3줄 & Hello, World!

Go는 [go.dev/dl](https://go.dev/dl/)에서 운영체제에 맞는 설치 파일을 받아 설치합니다. 설치가 끝나면 터미널에서 버전을 확인합니다.

```bash
go version
```

```text
go version go1.27.5 linux/amd64
```

OS 이름 부분은 각자 환경에 맞게 표시됩니다. 이제 `main.go` 파일을 만들고 아래처럼 씁니다.

```go
package main

import "fmt"

func main() {
	fmt.Println("Hello, World!")
}
```

Go 프로그램은 `package main`으로 시작하고, `func main()`이 실행 시작점입니다. 화면에 찍을 때는 `fmt` 패키지를 가져와 `fmt.Println`을 씁니다. 프로젝트를 시작할 때는 폴더를 만들고 모듈을 초기화한 뒤 실행합니다.

```bash
mkdir hello && cd hello
go mod init hello
go run main.go
```

```text
go: creating new go.mod: module hello
go: to add module requirements and sums:
	go mod tidy
Hello, World!
```

`go: to add ...` 줄은 의존성이 아직 없다는 안내이고, `go mod tidy`는 나중에 외부 패키지를 추가했을 때 실행하면 됩니다. 실행 파일로 만들어 배포하고 싶다면 `go build`를 씁니다.

```bash
go build -o hello .
./hello
```

```text
Hello, World!
```

## 2. 변수와 상수 (`var`, `:=` 짧은 선언, `const`)

```go
package main

import "fmt"

func main() {
	var name string = "지민" // var: 타입을 적어서 선언
	var age = 30            // 타입은 자동으로 추론 (int)
	city := "서울"           // := 짧은 선언 (함수 안에서만)

	const maxScore = 100 // 상수: 바꿀 수 없다
	const appName string = "점수판"

	var a, b int = 1, 2
	c, d := 3, "넷"

	// 선언만 하면 타입의 기본값(zero value)이 들어간다
	var count int
	var title string

	fmt.Println(name, age, city)
	fmt.Println(appName, maxScore)
	fmt.Println(a, b, c, d)
	fmt.Printf("count=%d title=%q\n", count, title)
}
```

```text
지민 30 서울
점수판 100
1 2 3 넷
count=0 title=""
```

- `var name string = "지민"` — 타입을 직접 적는 가장 기본적인 선언입니다.
- `age := 30` — `:=`는 타입을 적지 않고 선언과 대입을 한 번에 합니다. 함수 안에서만 쓸 수 있습니다.
- `const`는 상수입니다. 선언한 뒤에는 값을 바꿀 수 없습니다.
- 선언만 하고 값을 넣지 않으면 숫자는 `0`, 문자열은 `""`, 참/거짓은 `false`가 들어갑니다(제로 값).
- 선언만 하고 끝까지 쓰지 않으면 Go는 컴파일 오류(`declared and not used`)로 막아 줍니다. 오타로 생긴 쓸모없는 변수를 빨리 찾게 해 줍니다.

## 3. 자주 쓰는 기본 타입 (`int`, `float64`, `bool`, `string`)

```go
package main

import "fmt"

func main() {
	var i int = 42
	var u uint = 7
	var f float64 = 3.14
	var flag bool = true
	var s string = "Go"
	var r rune = '가' // 문자 하나 (int32의 별칭)
	var b byte = 'A'  // 바이트 하나 (uint8의 별칭)

	fmt.Println(i, u, f, flag, s)
	fmt.Printf("rune: %c, byte: %c\n", r, b)
	fmt.Printf("타입: %T %T %T %T %T\n", i, f, flag, s, r)

	// 서로 다른 숫자 타입은 자동으로 변환되지 않는다 → 직접 변환
	var n int = 3
	var half float64 = float64(n) / 2
	fmt.Println("half =", half)
}
```

```text
42 7 3.14 true Go
rune: 가, byte: A
타입: int float64 bool string int32
half = 1.5
```

<div class="table-wrap" markdown="1">

| 타입 | 의미 | 예 |
| --- | --- | --- |
| `int` | 정수 (보통 64비트 환경에서 64비트) | `42` |
| `uint` | 음수가 없는 정수 | `7` |
| `float64` | 실수 | `3.14` |
| `bool` | 참 / 거짓 | `true`, `false` |
| `string` | 문자열 (큰따옴표) | `"Go"` |
| `rune` | 문자 하나 (작은따옴표, `int32`의 별칭) | `'가'` |
| `byte` | 1바이트 (`uint8`의 별칭) | `'A'` |

</div>

정수 `int`와 실수 `float64`는 서로 다른 타입이라 저절로 섞이지 않습니다. `float64(n)`처럼 `타입(값)` 형태로 직접 변환해 줍니다.

## 4. 출력과 포맷팅 (`fmt.Println`, `fmt.Printf`, `%d` / `%s` / `%v`)

```go
package main

import "fmt"

func main() {
	name := "지민"
	age := 30
	pi := 3.14159
	ok := true
	items := []string{"사과", "바나나"}

	fmt.Println("이름:", name)      // 값 사이에 공백이 자동으로 들어간다
	fmt.Println("나이:", age, "살")
	fmt.Printf("이름: %s, 나이: %d\n", name, age)
	fmt.Printf("파이: %.2f\n", pi)
	fmt.Printf("통과: %v\n", ok)
	fmt.Printf("목록: %v\n", items)
	fmt.Printf("타입: %s는 %T\n", name, name)

	// %v는 어떤 타입이든 기본 형태로 출력
	fmt.Printf("%v / %v / %v / %v\n", age, pi, ok, items)

	// Sprintf: 화면에 찍지 않고 문자열로 만들어 담는다
	line := fmt.Sprintf("%s(%d세)", name, age)
	fmt.Println(line)
}
```

```text
이름: 지민
나이: 30 살
이름: 지민, 나이: 30
파이: 3.14
통과: true
목록: [사과 바나나]
타입: 지민는 string
30 / 3.14159 / true / [사과 바나나]
지민(30세)
```

- `fmt.Println`은 값을 차례로 찍고 마지막에 줄을 바꿉니다. 값 사이에 공백이 자동으로 들어갑니다.
- `fmt.Printf`는 서식(`%d`, `%s` 등)에 맞춰 찍습니다. 줄을 바꾸려면 끝에 `\n`을 적습니다.
- `%d`는 정수, `%s`는 문자열, `%.2f`는 소수점 둘째 자리까지, `%v`는 타입에 상관없이 기본 형태, `%T`는 타입 이름을 출력합니다.
- `fmt.Sprintf`는 화면에 찍지 않고 문자열만 만들어 돌려줍니다. 로그 한 줄을 조립할 때 자주 씁니다.

## 5. 조건문 (`if / else if / else`, `switch` — break 안 써도 됨!)

```go
package main

import "fmt"

func main() {
	score := 85

	if score >= 90 {
		fmt.Println("A")
	} else if score >= 80 {
		fmt.Println("B")
	} else {
		fmt.Println("C")
	}

	// if 안에서 변수를 선언하면 그 if 블록 안에서만 쓴다
	if n := 10; n%2 == 0 {
		fmt.Printf("%d는 짝수\n", n)
	}

	// switch: break를 쓰지 않아도 해당 case만 실행하고 빠져나온다
	switch grade := 2; grade {
	case 1:
		fmt.Println("신입")
	case 2:
		fmt.Println("주니어")
	default:
		fmt.Println("기타")
	}

	// 조건만 있는 switch로 if / else if 대신 쓸 수도 있다
	temp := 28
	switch {
	case temp >= 30:
		fmt.Println("더움")
	case temp >= 20:
		fmt.Println("따뜻함")
	default:
		fmt.Println("선선함")
	}
}
```

```text
B
10는 짝수
주니어
따뜻함
```

- `if` 뒤의 조건에는 괄호를 쓰지 않습니다. 중괄호 `{`는 반드시 같은 줄에 둡니다.
- `if n := 10; n%2 == 0 { ... }`처럼 조건 앞에 짧은 선언을 넣을 수 있습니다. 이 변수는 그 `if` 블록 안에서만 씁니다.
- `switch`는 일치하는 `case` 하나만 실행하고 자동으로 빠져나옵니다. C처럼 `break`를 적지 않아도 됩니다. 다음 `case`로 이어 가고 싶을 때만 `fallthrough`를 씁니다.
- `switch {`처럼 조건 없이 쓰면 각 `case`에 조건식을 적어 `if / else if` 대신 쓸 수 있습니다.

## 6. 반복문 (Go는 `for` 하나뿐! 기본형·while처럼·`range`)

```go
package main

import "fmt"

func main() {
	// 1) 기본형: 초기값; 조건; 증감
	for i := 1; i <= 5; i++ {
		fmt.Print(i, " ")
	}
	fmt.Println()

	// 2) while처럼: 조건만 적는다
	countdown := 3
	for countdown > 0 {
		fmt.Println("카운트다운", countdown)
		countdown--
	}

	// 3) 무한 반복: break로 빠져나온다
	n := 0
	for {
		n++
		if n == 3 {
			break
		}
	}
	fmt.Println("loop 결과:", n)

	// 4) range: 슬라이스의 인덱스와 값을 하나씩 꺼낸다
	fruits := []string{"사과", "바나나", "포도"}
	for i, fruit := range fruits {
		fmt.Printf("%d: %s\n", i, fruit)
	}

	// 인덱스가 필요 없으면 _로 버린다
	sum := 0
	for _, v := range []int{10, 20, 30} {
		sum += v
	}
	fmt.Println("합계:", sum)

	// Go에는 while도 do-while도 없이 for 하나만 쓴다
	total := 0
	for i := 1; i <= 100; i++ {
		total += i
	}
	fmt.Println("1~100 합계:", total)
}
```

```text
1 2 3 4 5 
카운트다운 3
카운트다운 2
카운트다운 1
loop 결과: 3
0: 사과
1: 바나나
2: 포도
합계: 60
1~100 합계: 5050
```

- Go에는 `for`만 있고 `while`, `do-while` 키워드는 없습니다. `for 조건 { ... }`이 while 역할을 합니다.
- `for { ... }`는 무한 반복이고 `break`로 빠져나옵니다. 이번 차례만 건너뛰려면 `continue`를 씁니다.
- `for i, v := range 슬라이스`는 인덱스와 값을 하나씩 꺼냅니다. 인덱스가 필요 없으면 `_`로 버립니다.

## 7. 함수 (`func`, 다중 반환값 `(int, error)`)

```go
package main

import (
	"fmt"
	"strconv"
)

func main() {
	sayHello()

	sum := add(3, 5)
	fmt.Println("3 + 5 =", sum)

	area := rectangleArea(4.0, 2.5)
	fmt.Println("넓이 =", area)

	// 다중 반환값: 한 번에 두 값을 받는다
	q, r := divmod(17, 5)
	fmt.Printf("17 / 5 = 몫 %d, 나머지 %d\n", q, r)

	// 실패할 수 있는 함수는 두 번째 값으로 error를 돌려준다
	num, err := strconv.Atoi("42")
	if err == nil {
		fmt.Println("변환 성공:", num)
	}

	total, avg := sumAndAvg(80, 90, 100)
	fmt.Printf("합계 %d, 평균 %.1f\n", total, avg)
}

func sayHello() {
	fmt.Println("안녕! 함수야")
}

func add(a int, b int) int {
	return a + b
}

// 같은 타입 매개변수는 width, height float64처럼 묶어 쓸 수 있다
func rectangleArea(width, height float64) float64 {
	return width * height
}

func divmod(a, b int) (int, int) {
	return a / b, a % b
}

// scores ...int: 개수가 정해지지 않은 여러 값을 받는다
func sumAndAvg(scores ...int) (int, float64) {
	total := 0
	for _, s := range scores {
		total += s
	}
	return total, float64(total) / float64(len(scores))
}
```

```text
안녕! 함수야
3 + 5 = 8
넓이 = 10
17 / 5 = 몫 3, 나머지 2
변환 성공: 42
합계 270, 평균 90.0
```

- 함수는 `func 이름(매개변수 타입) 반환타입 { ... }` 형태입니다. 같은 타입의 매개변수는 `width, height float64`처럼 묶어 쓸 수 있습니다.
- 괄호로 묶어 `(int, error)`처럼 반환값을 여러 개 돌려줄 수 있습니다. 받을 때도 `q, r := divmod(17, 5)`처럼 개수만큼 받습니다.
- `scores ...int`처럼 `...`을 붙이면 개수가 정해지지 않은 여러 값을 받습니다. 인자 없이도 호출할 수 있습니다.

## 8. 슬라이스와 맵 (`[]string`, `append`, `map[string]int`, `val, ok`)

```go
package main

import "fmt"

func main() {
	// 슬라이스: 크기가 변하는 배열
	fruits := []string{"사과", "바나나"}
	fruits = append(fruits, "포도")
	fmt.Println(fruits)
	fmt.Println("개수:", len(fruits))
	fmt.Println("0번째:", fruits[0])

	for i, fruit := range fruits {
		fmt.Printf("%d: %s\n", i, fruit)
	}

	// make(슬라이스, 길이, 용량)으로 미리 자리를 잡을 수도 있다
	nums := make([]int, 0, 3)
	nums = append(nums, 10, 20)
	fmt.Println(nums, "길이:", len(nums), "용량:", cap(nums))

	// 맵: key -> value
	ages := map[string]int{
		"지민": 30,
		"수아": 27,
	}
	ages["호준"] = 35
	fmt.Println("지민:", ages["지민"])
	fmt.Println("전체:", ages)
	fmt.Println("개수:", len(ages))

	// val, ok: 키가 있는지 함께 확인
	age, ok := ages["수아"]
	fmt.Println("수아:", age, ok)
	missing, ok := ages["없는사람"]
	fmt.Println("없는사람:", missing, ok)

	// 키가 없을 때 기본값을 넣고 싶으면 이렇게
	if age, ok := ages["용진"]; !ok {
		fmt.Println("용진 없음 → 기본값:", age)
	}

	delete(ages, "호준")
	fmt.Println("삭제 후:", ages)
}
```

```text
[사과 바나나 포도]
개수: 3
0번째: 사과
0: 사과
1: 바나나
2: 포도
[10 20] 길이: 2 용량: 3
지민: 30
전체: map[수아:27 지민:30 호준:35]
개수: 3
수아: 27 true
없는사람: 0 false
용진 없음 → 기본값: 0
삭제 후: map[수아:27 지민:30]
```

- 슬라이스는 `[]타입{...}`으로 만들고 `append`로 요소를 붙입니다. `append`는 새 슬라이스를 돌려주므로 `fruits = append(fruits, "포도")`처럼 꼭 다시 받아야 합니다.
- `make([]int, 0, 3)`은 길이 0, 용량 3짜리 슬라이스를 만듭니다. 길이(`len`)와 용량(`cap`)이 다르다는 점만 알고 있으면 됩니다.
- 맵은 `map[키타입]값타입{...}`으로 만들고 `ages["호준"] = 35`처럼 넣습니다.
- 맵에서 키를 읽을 때 `age, ok := ages["수아"]`처럼 두 값을 받으면 키가 있는지(`ok`)를 함께 알 수 있습니다. 없는 키를 그냥 읽으면 `0`(제로 값)이 나와서 "없는 것"과 "값이 0인 것"을 구분할 수 없기 때문입니다.
- `fmt.Println`으로 맵을 찍으면 키 순서대로 정렬되어 보입니다.

## 9. 구조체와 메서드 (`type User struct`, 리시버 함수)

```go
package main

import "fmt"

type User struct {
	Name string
	Age  int
}

// 리시버 함수: (u User)는 복사본을 받아 읽기만 한다
func (u User) Introduce() string {
	return fmt.Sprintf("%s (%d세)", u.Name, u.Age)
}

// (u *User)는 원본을 가리켜 값을 바꿀 수 있다
func (u *User) Birthday() {
	u.Age++
}

func main() {
	u := User{Name: "지민", Age: 30}
	fmt.Println(u.Introduce())
	fmt.Println(u.Name, u.Age)

	u.Birthday()
	fmt.Println(u.Introduce())

	// 위치만으로도 만들 수 있지만 필드 이름을 적는 편이 읽기 좋다
	v := User{"수아", 27}
	fmt.Println(v.Introduce())

	p := &User{Name: "호준", Age: 35}
	p.Birthday()
	fmt.Println(p.Introduce())
}
```

```text
지민 (30세)
지민 30
지민 (31세)
수아 (27세)
호준 (36세)
```

- `type User struct { ... }`로 관련 있는 필드를 묶습니다. 필드 이름은 대문자로 시작하고, 만들 때는 `User{Name: "지민", Age: 30}`처럼 필드 이름을 적습니다.
- 메서드는 `func (u User) Introduce() ...`처럼 함수 이름 앞에 리시버를 적습니다.
- `(u User)`는 값을 복사해 받으므로 안에서 읽기만 합니다. 원본을 바꾸려면 `(u *User)`처럼 포인터 리시버를 쓰고, 그 메서드를 부르는 변수는 `u.Birthday()`처럼 그대로 부르면 됩니다(Go가 주소를 자동으로 넘깁니다).

## 10. 에러 처리 기본 패턴 (`if err != nil`)

```go
package main

import (
	"errors"
	"fmt"
	"strconv"
)

var ErrEmpty = errors.New("값이 비어 있습니다")

func main() {
	// 1) 실패할 수 있는 함수는 (결과, error)를 돌려준다
	age, err := parseAge("27")
	if err != nil {
		fmt.Println("오류:", err)
	} else {
		fmt.Println("나이:", age)
	}

	age, err = parseAge("-5")
	if err != nil {
		fmt.Println("오류:", err)
	} else {
		fmt.Println("나이:", age)
	}

	age, err = parseAge("스물일곱")
	if err != nil {
		fmt.Println("오류:", err)
	} else {
		fmt.Println("나이:", age)
	}

	// errors.Is로 어떤 오류인지 구분할 수 있다
	_, err = parseAge("")
	if errors.Is(err, ErrEmpty) {
		fmt.Println("빈 값이 들어왔습니다")
	}
}

func parseAge(text string) (int, error) {
	if text == "" {
		return 0, ErrEmpty
	}
	age, err := strconv.Atoi(text)
	if err != nil {
		return 0, fmt.Errorf("숫자가 아닙니다: %q", text)
	}
	if age < 0 {
		return 0, fmt.Errorf("나이는 0 이상이어야 합니다: %d", age)
	}
	return age, nil
}
```

```text
나이: 27
오류: 나이는 0 이상이어야 합니다: -5
오류: 숫자가 아닙니다: "스물일곱"
빈 값이 들어왔습니다
```

- Go에는 예외(exception)를 던지고 잡는 문법이 없습니다. 대신 실패할 수 있는 함수가 마지막 반환값으로 `error`를 돌려줍니다. 성공하면 `nil`, 실패하면 오류 내용이 들어 있습니다.
- 부르는 쪽은 `if err != nil { ... }`로 실패를 먼저 처리합니다. 이 패턴이 Go 에러 처리의 기본입니다.
- `fmt.Errorf`로 실패 이유를 덧붙여 새 오류를 만들 수 있습니다. `errors.New`로 만든 오류(예: `ErrEmpty`)는 `errors.Is(err, ErrEmpty)`로 특정 오류인지 확인합니다.

## 11. 한 번에 따라 치는 미니 예제 — 커피 주문·영수증 계산기

앞에서 배운 구조체, 슬라이스, 맵, `for`, `if`, 함수, 에러 처리를 한 파일에 모았습니다. `main.go`에 통째로 붙여 넣고 `go run main.go`로 실행해 보세요.

```go
package main

import "fmt"

type OrderLine struct {
	Key string
	Qty int
}

type ReceiptLine struct {
	Name   string
	Qty    int
	Price  int
	Amount int
}

func main() {
	order := []OrderLine{
		{Key: "americano", Qty: 4},
		{Key: "latte", Qty: 3},
		{Key: "vanilla", Qty: 2},
		{Key: "cake", Qty: 2},
		{Key: "tea", Qty: 1},
	}

	menu := map[string]int{
		"americano": 4500,
		"latte":     5000,
		"vanilla":   5500,
		"cake":      6000,
	}
	names := map[string]string{
		"americano": "아메리카노",
		"latte":     "카페라떼",
		"vanilla":   "바닐라라떼",
		"cake":      "치즈케이크",
	}

	var lines []ReceiptLine
	subtotal := 0
	for _, o := range order {
		price, ok := menu[o.Key]
		if !ok {
			fmt.Printf("[안내] %q는 메뉴에 없어 건너뜁니다\n", o.Key)
			continue
		}
		amount := price * o.Qty
		lines = append(lines, ReceiptLine{
			Name:   names[o.Key],
			Qty:    o.Qty,
			Price:  price,
			Amount: amount,
		})
		subtotal += amount
	}

	// 5만 원 이상이면 10% 할인
	discount := 0
	if subtotal >= 50000 {
		discount = subtotal / 10
	}
	total := subtotal - discount

	fmt.Println("===== 영수증 =====")
	for _, l := range lines {
		fmt.Printf("%s %d개 x %d원 = %d원\n", l.Name, l.Qty, l.Price, l.Amount)
	}
	fmt.Println("------------------")
	fmt.Printf("합계:       %d원\n", subtotal)
	fmt.Printf("할인(10%%):  %d원\n", discount)
	fmt.Printf("결제 금액:  %d원\n", total)
}
```

```text
[안내] "tea"는 메뉴에 없어 건너뜁니다
===== 영수증 =====
아메리카노 4개 x 4500원 = 18000원
카페라떼 3개 x 5000원 = 15000원
바닐라라떼 2개 x 5500원 = 11000원
치즈케이크 2개 x 6000원 = 12000원
------------------
합계:       56000원
할인(10%):  5600원
결제 금액:  50400원
```

주문 목록을 슬라이스로 둔 이유는 맵을 `range`로 돌면 순서가 매번 달라 영수증 순서가 바뀌기 때문입니다. 메뉴에 없는 주문(`tea`)은 `price, ok := menu[o.Key]`에서 `ok`가 `false`여서 안내를 찍고 `continue`로 건너뜁니다. `Qty`나 메뉴 가격을 바꿔 보며 할인 금액이 어떻게 달라지는지 확인해 보세요.

## 12. 다음 단계 안내

여기까지 왔다면 Go 문법의 뼈대는 다 만져 본 것입니다. Go의 진짜 매력은 다음 편에서 이어지는 **고루틴(Goroutine) · 채널(Channel) · select**로 여러 일을 동시에 처리하는 부분입니다. 이 글의 커피 주문 예제에서 주문을 하나씩 슬라이스로 돌았던 부분을, 다음 편에서는 고루틴과 채널로 동시에 처리하는 방법을 다룹니다.

→ [Go 입문 #1 고루틴(Goroutine) · 채널(Channel) · select로 동시성 한 번에 감 잡기](/go-goroutine-channel-01/)

### 오늘의 체크리스트

1. 변수는 `var` 또는 `:=`(함수 안에서만), 상수는 `const`. 쓰지 않은 변수는 컴파일 오류다.
2. 출력은 `fmt.Println`과 `fmt.Printf`(`%d`, `%s`, `%v`, `%T`).
3. 조건문은 `if`와 `switch`(`break` 불필요), 반복문은 `for` 하나뿐이다.
4. 함수는 값 여러 개를 돌려줄 수 있고, 실패는 마지막 `error` 값으로 돌려준다.
5. 슬라이스는 `append`로 늘리고, 맵에서 값을 꺼낼 때는 `val, ok`로 키가 있는지 함께 확인한다.

### 공식 문서 링크

- [Get Started with Go](https://go.dev/doc/tutorial/getting-started) — 설치와 첫 프로그램
- [A Tour of Go](https://go.dev/tour/welcome/1) — 브라우저에서 바로 따라 하는 공식 튜토리얼
- [Go by Example](https://gobyexample.com/) — 예제로 익히는 Go
- [Effective Go](https://go.dev/doc/effective_go) — Go 공식 스타일 안내
- [Go Slices: usage and internals](https://go.dev/blog/slices-intro) — 슬라이스의 길이와 용량
- [Package fmt](https://pkg.go.dev/fmt) — 출력 서식(`%d`, `%s`, `%v`, `%T`)
- [Package errors](https://pkg.go.dev/errors) / [Package strconv](https://pkg.go.dev/strconv) — `errors.New`, `errors.Is`, `strconv.Atoi`
- [go.dev/dl](https://go.dev/dl/) — Go 설치 파일 다운로드
