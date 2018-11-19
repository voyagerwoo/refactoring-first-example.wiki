# Martin Fowler - Refactoring 첫번째 예제
> 솔직히 내가 보여줄 예제처럼 프로그램이 작고 단순하면 리팩토링해야 할 이유가 별로 와닿지 않는다. 
하지만 이 장의 맛보기 코드가 더 큰 시스템의 일부라면 리팩토링 효과가 매우 크게 다가오기 마련이다.
그러니 이 예제를 대규모 시스템 환경을 구성하는 일부라고 상상하면서 예제를 봐주길 바란다.


## 원래의 프로그램
- 비디오 대여점에서 고객의 대여료 내역을 계산하고 출력하는 간단한 프로그램
- 고객이 대여한 비디오와 대여기간을 표시한 후, 비디오 종류와 대여 기간을 토대로 대여료 계산
- 비디오 종류는 일반물, 아동물, 최신물
- 내역을 바탕으로 적립포인트도 계산, 최신물인지 아닌지에 따라 적립 포인트가 다름

```java
public class Movie {
    public static final int CHILDRENS = 2;
    public static final int REGULAR = 0;
    public static final int NEW_RELEASE = 1;

    private String _title;
    private int _priceCode;

    public Movie(String title, int priceCode) {
        this._title = title;
        this._priceCode = priceCode;
    }

    public String getTitle() {
        return _title;
    }

    public int getPriceCode() {
        return _priceCode;
    }

    public void setPriceCode(int priceCode) {
        this._priceCode = priceCode;
    }
}
```

```java
public class Rental {
    private Movie _movie;
    private int _daysRented;

    public Rental(Movie movie, int daysRented) {
        this._movie = movie;
        this._daysRented = daysRented;
    }

    public Movie getMovie() {
        return _movie;
    }

    public int getDaysRented() {
        return _daysRented;
    }
}
```

```java
import java.util.Enumeration;
import java.util.Vector;

public class Customer {
    private String _name;
    private Vector _rentals = new Vector();

    public Customer(String name) {
        this._name = name;
    }

    public String statement() {
        double totalAmount = 0;
        int frequentRenterPoints = 0;
        Enumeration rentals = _rentals.elements();
        String result = _name + " 고객님의 대여 기록\n";

        while(rentals.hasMoreElements()) {
            double thisAmount = 0;
            Rental each = (Rental) rentals.nextElement();

            // 비디오 종류별로 대여료 계산
            switch (each.getMovie().getPriceCode()) {
                case Movie.REGULAR:
                    thisAmount += 2;
                    if (each.getDaysRented() > 2)
                        thisAmount += (each.getDaysRented() - 2) * 1.5;
                    break;
                case Movie.NEW_RELEASE:
                    thisAmount += each.getDaysRented() * 3;
                    break;
                case Movie.CHILDRENS:
                    thisAmount += 1.5;
                    if (each.getDaysRented() > 3)
                        thisAmount += (each.getDaysRented() - 3) * 1.5;
                    break;
            }

            // 적립 포인트를 1 포인트 증가
            frequentRenterPoints ++;

            // 최신물을 이틀 이상 대여하면 보너스 포인트 지급
            if ((each.getMovie().getPriceCode() == Movie.NEW_RELEASE) && each.getDaysRented() > 1)
                frequentRenterPoints ++;

            // 이번에 대여하는 비디오 정보와 대여료를 출력
            result += "\t" + each.getMovie().getTitle() + "\t" + String.valueOf(thisAmount) + "\n";
            totalAmount += thisAmount;
        }

        //푸터 행 추가
        result += "누적 대여료: " + String.valueOf(totalAmount) + "\n";
        result += "적립 포인트: " + String.valueOf(frequentRenterPoints);
        return result;
    }

    public String getName() {
        return _name;
    }

    public void addRental(Rental rental) {
        _rentals.addElement(rental);
    }
}

```



## 리팩토링을 하는 이유 - 기능 추가 및 수정 발생
- statement 메서드에 지나체게 많은 기능이 있음
- 만약 이 코드가 복잡한 시스템의 일부이고 다른 부분도 이와 같다면...

### 리팩토링 해야하는 이유
- 코드가 잘 돌아가지만 리팩토링을 해야하는 이유는 시스템 수정은 사람이 하기 때문이다.
- 설계(코드)가 복잡한 프로그램은 수정해야할 위치를 찾기 어려워 기능 추가에도 시간이 오래 걸린다.
- 수정할 위치를 찾기 어려우면 프로그래머가 실수할 가능성이 높아져 버그의 가능성도 높아진다.
- 결국 유지보수를 위해서 리팩토링은 필수!

### 두가지 요구사항
1. 기존에 텍스트로 출력되던 내용을 html로 출력하는 기능을 추가 
    - 현재 statement 메서드의 기능을 재사용하기 어려움
    - statement 메서드를 복제한 후 필요한 부분만 수정 -> 계속 이렇게 한다면...
2. 대여료 정책의 수정이다. 
    - 기존에 텍스트로 출력하는 부분(statement 메서드)과 html 메서드 부분을 동시에 수정해줘야함
    - 번거롭고 에러 가능성이 높음

### 결론
> 긁어 부스럼 만들지 말라?

당장은 괜찮을지 모르지만 나중엔 사용자가 요구한 기능을 수정하기가 매우 어려워짐

***기술부채***   


<br>
<br>
<br>

# 리팩토링 목차
- 도구 : Intelli J
- 주로 사용할 Refactor 기능 : Rename, Extract Method, Move, Inline  

## 리펙토링 첫단계 
### [테스트 작성](https://github.com/voyagerwoo/refactoring-first-example/commit/aedbcf7e705df6066d270a7714a8f4074b8b8101)
- 리팩토링할 코드 부분에 대한 신뢰도 높은 각종 테스트 작성
- `statement` 메서드에 대한 테스트 작성

<br>
<br>

## Statement 메서드 분해와 기능 재분배
### [비디오 종류별 대여료 계산 부분 메서드 추출](https://github.com/voyagerwoo/refactoring-first-example/commit/52f5c22aee9fb1481f9ffef00a0b374d019b5402)
- 논리적 코드 뭉치를 찾아 메서드 추출 -> `switch` 문
- :warning: 조심해야할 부분 : 메서드 내에서 효력이 있는 지역변수와 매개변수가 변경되는 변수인지 아닌지 확인 필요
- intelliJ의 메서드 추출 기능 사용 

### [의미에 맞게 변수명 수정](https://github.com/voyagerwoo/refactoring-first-example/commit/3ea57d0e0073fea2cea14d1642e39049383b1e33)
- 좋은 코드는 그것이 무슨 기능을 하는지 분명히 드러나야 하는데, 그렇게 하는 방법 중 하나가 직관적인 변수명
- intelliJ의 Rename 기능 사용
 
### [역할에 맞게 메서드 이동](https://github.com/voyagerwoo/refactoring-first-example/commit/320a78d37e54053d9a3cf5af0625df0ab926a01f)
- 메서드는 대체로 자신이 사용하는 데이터와 같은 객체에 들어 있어야 함
- 메서드 이동 기법
- intelliJ의 Move 기능 사용

### [불필요한 임시변수를 메서드 호출로 전환](https://github.com/voyagerwoo/refactoring-first-example/commit/914cf68fe692a2d8b10dfa311a11e2f45c044f59)
- 불필요한 임시변수는 코드를 이해를 방해함
- 임시 변수가 많으면 불필요하게 많은 매개변수를 전달하게 되는 문제가 흔히 생김

### [적립 포인트 계산 메서드 추출 후 메서드 이동](https://github.com/voyagerwoo/refactoring-first-example/commit/9c1e9f7734a2ea43c7da0a394c8a326a3289b45c)
- 적립 포인트 계산도 대여료 계산과 마찬가지로 메서드 추출 후 이동

### [대여료 총합 계산 메서드 추출](https://github.com/voyagerwoo/refactoring-first-example/commit/4019568c05e7f6acda8e8b06c94d33be6ea836d8)
- 임시 변수를 없애기 위해서 대여료 총합 계산 메서드를 추출하고 임시변수를 질의 메서드로 변경

### [적립포인트 총합 계산 메서드 추출](https://github.com/voyagerwoo/refactoring-first-example/commit/f52be174283719bb79b2305a37133cb7e71b39e7)
- 임시 변수를 없애기 위해서 적립 포인트 총합 계산 메서드를 추출하고 임시변수를 질의 메서드로 변경

> #### 성능 이슈
> 수정 전 코드는 `while` 문 루프를 1회만 실행했는데 리팩토링 이후에는 3회를 실시한다. 당연히 성능이 저하된다.
많은 프로그래머들이 이런 이유로 리팩토링을 꺼린다. 그러나 이런 성능 이슈는 최적화 단계에서 걱정해도 늦지 않다. 
최적화 단계가 성능 해결의 적기이며 효과적인 최적화를 위한 더 많은 선택지가 있다.
> 
> 만약 이렇게 하지 않고 유지보수를 한다면 어땠을까? 대여료 정보를 알아내고 루프 안에서 계산하는 코드를 여러 다른 메서드에 넣어야 할 것이다.
복잡한 시스템에서 그렇게 할 경우 작성할 코드도 많아지고 유지보수도 힘들어진다.

### [`htmlStatement` 메서드 추가](https://github.com/voyagerwoo/refactoring-first-example/commit/c2ddd9a5bd6fbca8d9fab4364185448695b71d68)
- 드디어 추가 요구사항 코드 작성
- 비교적 쉽게 기능 추가

### [`htmlStatement` 메서드에 대한 테스트 추가](https://github.com/voyagerwoo/refactoring-first-example/commit/03ac78d0c83899ed8867e801e18a5da5d109736c)
- 새로 작성한 기능은 잘 동작하는지 자동화된 테스트 추가

<br>
<br>

## 가격 책정 부분의 조건문을 재정의로 교체

### [가격 계산 메서드를 `Movie`로 이동](https://github.com/voyagerwoo/refactoring-first-example/commit/baadbbde373b12d51a0f45d6c6062137c7955112)
- 타 객체의 속성을 `switch` 문의 인자로 사용하는 것은 나쁜 방법
- `getCharge` 메서드를 Movie 클래스로 이동
- 비디오 종류에 대한 수정의 영향이 최소화 되도록 대여료 계산을 `Movie` 클래스로 이동

### [적립 포인트 계산 메서드를 `Movie`로 이동](https://github.com/voyagerwoo/refactoring-first-example/commit/7f2bcf93d3263fbc071bbf6380cab84bcc5d91c8)
- 대여료 계산과 마찬가지로 이동

### [본격적인 시작 전, 상속 구조와 상태 패턴]
- `Movie` 클래스는 비디오 종류에 따라 같은 메서드 호출에 다른 값 반환
- 상속 구조를 통해서 비디오 종류에 해당하는 3개의 하위 클래스를 작성하고 비디오 종류별 대여료 계산을 각 하위클래스 위임하고 switch 문을 삭제할 수 있음
- 그러나, 수명주기 동안 비디오는 언제든 분류가 바뀔 수 있지만 객체는 수정일 불가하므로 불일치 발생
- 예) `어벤저스 4` 최근 까지 최신작이었지만, 몇개월 후면 일반 영화가 됨
- 그래서 `Price`란 클래스를 통해서 상태 패턴(State Pattern)을 적용하여 switch 문 삭제

> #### 상태 패턴 vs 전략 패턴
> - `Price` 클래스가 나타내는 것이 계산 알고리즘이라면 전략패턴
> - `Price` 클래스가 나태내는 것이 비디오의 상태(어벤저스4는 최신인가?)라면 상태패턴

### [상태 패턴으로 리팩토링하기 전 가격 코드 설정 부분을 쓰기 메서드로 변경](https://github.com/voyagerwoo/refactoring-first-example/commit/02b3af8aebdd9d9c208a127bd6d9955dad13544f)
- 분류 부호(Type Code -> PriceCode)를 상태/전략 패턴으로 전환 기법
- 분류 부호에 대한 자체 캡슐화 기법 적용

### [가격 상태 클래스들을 추가하고 그에 맞게 `Movie` 수정](https://github.com/voyagerwoo/refactoring-first-example/commit/b88bff729060e5aebdbd3a023a3da621786f61bf)
- `Price`를 추상클래스로 작성하고 하위 클래스들을 작성
- `Movie`의 `setPriceCode`, `getPriceCode` 부분을 Price 구현체를 사용하도록 수정

### [가격 계산 메서드를 `Price` 클래스로 이동](https://github.com/voyagerwoo/refactoring-first-example/commit/dec66a83e21f504740f997226a237f8d84992d28)

### [가격 계산 메서드를 조건문에서 재정의로 전환](https://github.com/voyagerwoo/refactoring-first-example/commit/74f0aaba54572da39cbedd682f94059f88b55879)
- 각 구현체들이 가격 계산을 하도록 수정

### [적립포인트 계산 메서드를 조건문에서 재정의로 전환](https://github.com/voyagerwoo/refactoring-first-example/commit/885299f9024dc60b02b673c5e29d7a313fc1bfa0)
- 가격 계산 메서드와 마찬가지로 적립포인트 계산 메서드도 Price 구현체들을 사용하도록 수정
