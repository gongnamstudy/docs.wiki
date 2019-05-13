# AOP

## [Decorator 패턴]

## Intent
객체에 동적으로 추가적인 책임을 추가할 때 사용한다. 데코레이터(장식자)는 기능을 확장하는데에 있어서 서브클래싱하는 것 보다 유연한 방법이 될 수 있다.

## Also Known As
Wrapper

## Motivation
개발을 하다보면 전체 클래스가 아닌 개별적인 객체에 책임을 추가하고 싶을 때가 있다. 예를 들어, GUI 툴킷은 사용자가 원하는 유저 인터페이스 컴포넌트에 테두리 추가 혹은 스크롤 추가 등의 기능을 추가할 수 있도록 해야한다. 

책임을 추가하는 방법 중에는 상속(Inheritance)이 있다. 이를 테면, 다른 클래스로부터 상속한 테두리 기능을 모든 서브 클래스 인스턴스에 추가해주는 것이다. 하지만 이런 방법은 유연하지 못하다. 왜냐하면 테두리의 선택이 정적이기 때문이다. 클라이언트는 컴포넌트에 테두리를 언제 어떻게 추가할 지 제어할 수 없게된다.

보다 유연한 접근 방법은 컴포넌트를 테두리를 추가한 다른 객체로 둘러싸는 것이다. 여기서 둘러싸는 역할을 하는 객체를 **데코레이터**(decorator)라고 부른다. 데코레이터는 자신이 꾸미는 컴포넌트의 인터페이스를 따른다. 따라서 데코레이터는 컴포넌트의 클라이언트에게 투명(Transparent)하다. _(Transparent 라는 의미는 클라이언트에게 인터페이스만 알려지고 자세한 구현내용은 숨겨져서 보이지 않는다는 의미. 캡슐화를 떠올리면 된다.)_ 데코레이터는 컴포넌트로 요청을 전달하는데, 전달하기 전에 혹은 후에 테두리 그리기와 같은 추가적인 동작을 수행한다. 투명성은 데코레이터를 반복적으로 중첩시킬 수 있도록 해주며 책임을 무한정 추가할 수 있게 한다.

![1](https://user-images.githubusercontent.com/47546079/57604205-9402ba00-759e-11e9-921d-430cd93abe73.png)


예를 들어, 창에 텍스트를 띄워주는 TextView 라는 객체가 있다고 해보자. 스크롤이 항상 필요한 것은 아니기 때문에 TextView는 기본적으로 스크롤이 없다. 만약 스크롤이 필요한 순간이 오면 그때 우리는 ScrollDecorator를 추가해주면 된다. 마찬가지로 BorderDecorator도 필요에따라 추가하여 사용할 수 있다. 사용자가 원하는 형태로 TextView를 만들기위해 데코레이터들을 간단하게 구성할 수 있다. 

다음 객체 다이어그램은 TextView 객체와 BorderDecorator 그리고 ScrollDecorator가 어떻게 구성되었는지를 나타낸다.
![2](https://user-images.githubusercontent.com/47546079/57604206-9402ba00-759e-11e9-85db-71d75d0eb4d1.png)

ScrollDecorator와 BorderDecorator 클래스들은 Decorator의 서브클래스이며, Decorator는 시각적 구성요소를 위한 추상클래스로 다른 시각적 구성요소를 꾸며(decorate)준다.

![3](https://user-images.githubusercontent.com/47546079/57604207-949b5080-759e-11e9-97fe-93f78a34f813.png)

> 빈 삼각형과 점선으로 연결된 것은 일반화 관계를 의미
> * 여러 클래스가 가진 공통적인 특징을 추출하여 공통적인 클래스로 일반화시키는 것을 의미


VisualComponent는 시각적 객체들을 위한 추상클래스로써, 드로잉과 이벤트 핸들링 인터페이스를 정의한다. Decorator 클래스가 어떻게 단순히 그리기 연산에 대한 요청을 자신의 컴포넌트들에게 전달하고, 어떻게 Decorator의 서브클래스들이 이 연산을 확장할 수 있는지를 주목해야 한다. 

Decorator의 서브클래스들은 특정 기능 수행을 위해 자유롭게 추가될 수 있다. 예를 들어, ScrollDecorator의 ScrollTo 메소드는 다른 객체들이 인터페이스를 스크롤할 수 있도록한다. 이 패턴에서 중요한 점은 VisualComponent가 이 데코레이터들이 필요한 순간 언제라도 사용할 수 있다는 점이다. 클라이언트는 일반적으로 데코레이트된 컴포넌트와 그렇지 않은 것의 차이점을 알 수 없고, 따라서 클라이언트는 모든 데코레이션에 의존성이 있지는 않다.

## Applicability
데코레이터는 다음 상황에서 사용한다

  * 다른 객체에 영향을 미치지 않고, 개별적인 객체에 동적이고 투명하게 책임을 추가하고자 할 때
  * 부여한 책임에 대한 철회가 가능한 경우
  * 서브클래싱을 통한 확장이 실용적이지 못할 때. 때때로 많은 수의 개별적인 확장이 가능하고 이로 인해 모든 조합에 대해 서브클래스를 작성해야할 때. 또는 클래스 정의가 숨겨져야하거나 서브클래싱이 불가능할 때.


## Structure
![4](https://user-images.githubusercontent.com/47546079/57604208-949b5080-759e-11e9-9e5d-a8a205573686.png)

## Participants
  * Component (VisualComponent)
    * 동적으로 책임을 추가할 수 있는 객체들에 대한 인터페이스를 정의한다
  * ConcreteComponent (TextView)
    * 추가적인 책임이 덧붙여질 수 있는 객체를 정의한다
  * Decorator
    * Component 객체에 대한 참조를 관리하고 Component의 인터페이스를 따르는 인터페이스를 정의한다
  * ConcreteDecorator (BorderDecorator, ScrollDecorator)
    * 컴포넌트에 책임을 추가한다
## Consequences
데코레이터 패턴은 두 가지 주요 이점과 두 가지의 단점(liabilities)이 있다. _(단점이라기보다는 사용함으로써 생기는 비용,  부담등을 뜻함)_

* 이점
    1. 정적인 상속보다 유연하다
    2. 기능이 잔뜩 들어간 클래스들이 깊은 계층 구조를 갖게되는 경우를 방지
* 단점
    1. 데코레이터와 컴포넌트는 동일(identical)하지 않다

    > A decorator and its component aren't identical. A decorator acts as a transparent enclosure. But from an object identity point of view, a decorated component is not identical to the component itself. Hence you shouldn't rely on object identity when you use decorators.

    2. 작은 단위의 객체가 많아진다


## [Proxy 패턴]


## Intent
다른 객체에 대한 접근을 제어하기 위한 대리인역할을 하는 객체를 둔다

## Motivation
객체에 대한 접근을 제어하는 한 가지 이유는 우리가 실제로 특정 객체를 필요로하기 전까지 이 객체의 생성과 초기화에 대한 전체 비용을 미루기 위함이다. 그림 객체를 삽입할 수 있는 문서 에디터가 있다고 해보자. 어떤 그림 객체는 크기가 너무 커서 생성하는데 비용이 클 수도 있다. 그러나 문서를 여는 작업은 빠를수록 좋기때문에, 문서를 열때 한번에 모든 객체들을 생성하진 않을 것이다. 어쨌든 동시에 보지도 않을 문서내에 모든 그림 객체를 불러오는것은 불필요한 짓이다. 

이러한 제약들은 각각 비용이 높은 객체들이 필요할 때 생성하는 것을 제안한다. 그렇다면 문서 내에 그림이 들어갈 자리에 우린 무엇을 넣어둬야할까? 그리고 어떻게 해야 에디터의 구현을 복잡하게 하지 않기 위해 이미지는 필요할 때 생성된다는 사실을 숨길수 있을까? 이때의 최적화는 렌더링을 하고 문서를 서식화하는 작업에 영향을 미치지 않아야한다.

해답은 이미지 프록시라는 다른 객체를 사용하는 것 이다. 이 이미지 프록시는 실제 이미지의 대리인 역할을 한다. 프록시는 단지 이미지 처럼 행동하고 이미지 객체가 필요할 때 인스턴스화하는 역할을 한다.

![5](https://user-images.githubusercontent.com/47546079/57604209-9533e700-759e-11e9-82b9-778a9c8ac13f.png)

문서 에디터가 이미지를 화면에 보여주고자 프록시에게 요청을 할 때, 이미지 프록시는 진짜 이미지 객체를 생성한다. 그리고 프록시는 이미지로 일련의 요청들을 전달한다. 따라서 이미지가 생성되고나서 반드시 이미지에 대한 참조가 유지되어야 한다. 

이미지들이 분리된 파일로 저장되어 있다고 가정해보자. 이 경우 우리는 파일명을 실제 객체로의 참조로 사용할 수 있다. 프록시도 이 객체들의 크기(가로, 세로 길이)를 저장한다. 여기서 이미지의 크기는 프록시가 실제 이미지 인스턴스를 생성하지 않고도 서식자의 이미지 사이즈에 대한 요청에 응답할 수 있도록 한다. 

아래 클래스 다이어그램은 이 예시를 좀 더 자세히 보여준다.

![6](https://user-images.githubusercontent.com/47546079/57604210-9533e700-759e-11e9-841e-8d9118d3a98d.png)

문서 에디터는 추상 Graphic 클래스에 의해 정의된 인터페이스를 통해 삽입된 이미지에 접근한다. ImageProxy는 이미지에 대한 클래스로 필요할 때 생성된다. ImageProxy는 디스크 상에 이미지를 참조하기 위해 파일명을 사용한다. 파일명은 ImageProxy의 생성자의 인자로써 전달된다.

ImageProxy는 이미지의 경계 박스와 실제 이미지 인스턴스의 참조를 저장하고 있다. 이 참조는 프록시가 실제 이미지를 인스턴스화하기전까지는 유효하지 않다. 



## Applicability
프록시는 단순한 포인터보다 좀 더 정교하거나 다방면으로 객체에 참조하고자할 때 활용될 수 있다. 일반적인 프록시 패턴이 활용되는 몇몇 상황을 소개한다.

1. Remote proxy는 다른 주소 공간에 있는 객체를 위한 로컬 대리인을 제공한다.
2. Virtual proxy는 비용이 큰 객체를 필요한 순간에 생성해준다. 위의 ImageProxy가 이 프록시를 설명하는 예제가 된다.
3. Protection  proxy는 원본 객체에 접근을 제어한다. Protection proxy는 객체에 대한 접근권한이 다양할 때 유용하다. 예를 들어, KernelProxies 라는 Choices 운영체제의 프록시는 운영체제의 객체들에 대한 접근을 보호하는 기능을 한다.
4. Smart reference는 포인터의 대체물로써 객체에 접근할 때 추가적인 행동을 수행한다.


## Structure

![7](https://user-images.githubusercontent.com/47546079/57604211-9533e700-759e-11e9-9e28-9900cd30a7e2.png)


## Participants
  * **Proxy** (ImageProxy)
    * 프록시가 실제 subject에 접근할 수 있도록하는 참조를 관리한다.
    * 프록시 실제 subject의 대리인 역할을 수행하기 위해 _Subject_의 인터페이스와 동일한 인터페이스를 제공한다.
    * 실제 subject에 대한 접근을 제어하고 이를 생성하고 삭제하는 책임을 지닌다.
  * **Subject** (Graphic)
    * *Proxy*가 *RealSubject*가 사용되려는 곳 어디에서든 사용될 수 있도록 _RealSubject_와 _Proxy_를 위한 공통 인터페이스를 정의한다.
  * **RealSubject** (Image)
    * 프록시가 표현하는 실제 객체를 정의한다.


## Related Patterns
Decorator 패턴: 데코레이터는 프록시를 구현하는 것과 유사하지만 각각은 사용 목적이 서로 다르다. *데코레이터는 한 객체에 한 가지 혹은 그 이상의 책임을 추가할때 사용되며, 반면에 프록시는 한 객체에 대한 접근을 제어하고자 할 때 사용된다.* 프록시는 데코레이터처럼 구현방법이 다양하다. Protection proxy는 데코레이터와 거의 일치하게 구현되어진다. 반면에 remote proxy는 실제 객체에 대한 직접적인 참조를 포함하지 않으며 대신 간접적으로 접근을 한다. Virtual 프록시는 파일명과 같은 간접 참조와 함께 시작하지만 결국 직접적인 참조를 획득하고 사용한다.

***

## [다이내믹 프록시]
**프록시의 구성과 프록시 작성의 문제점**

프록시는 다음의 두 가지 기능으로 구성된다

  * 타깃과 같은 메소드를 구현하고 있다가 메소드가 호출되면 타깃 오브젝트로 위임한다.
  * 지정된 요청에 대해서는 부가기능을 수행한다.

프록시는 기존 코드에 영향을 주지 않으면서 타깃의 기능을 확장하거나 접근 방법을 제어할 수 있는 유용한 방법이다.

→ 그러나 프록시를 만들기 위해서 매번 새로운 클래스를 정의하고, 인터페이스의 구현해야 할 메소드를 일일히 구현해서 위임하는 코드를 넣어야하기 때문에 귀찮음

→ 일일이 모든 인터페이스를 구현해서 클래스를 새로 정의하지 않고도 편리하게 만들어서 사용할 방법이 없을까?

→ 자바는 java.lang.reflect 패키지 안에 프록시를 쉽게 만들도록 지원하는 클래스를 제공하여 몇 가지 API를 이용해 프록시처럼 동작하는 오브젝트를 다이내믹하게 생성한다.


```java
public class UserServiceTx implements UserSerivce {
    UserService userSerivce; // 타깃 오브젝트
    ...
     
    // 메소드 구현과 위임
    public void add(User user) {
        this.userService.add(user);
    }
 
    public void upgradeLevels() { // 메소드 구현
        TransactionStatus status = this.transactionManager.getTransaction(new DefaultTransactionDefinition()); // 부가기능 수행
        try {
            userService.upgradeLevels(); // 위임
            /** 부가 기능 수행 **/
            this.transactionManager.commit(status);
        }
        catch (RuntimeException e) {
            this.transactionManager.rollback(status);
            throw e;
            /** -------------- **/
        }
    }
 
}
```

위 코드는 UserService 인터페이스를 구현하고 <U>타깃으로 요청을 위임</U>하는 <U>트랜잭션 부가기능을 수행</U>하는 코드로 구분할 수 있다.

프록시가 만들기 번거로운 이유도 역시 두 가지로 볼 수 있는데,
1. 타깃의 인터페이스를 구현하고 위임하는 코드를 작성하기가 번거롭다. 부가기능이 필요 없는 메소드도 구현해서 타깃으로 위임하는 코드를 일일이 만들어줘야 한다.
2. 부가기능 코드가 중복될 가능성이 많다. 

두 번째 문제는 코드 분리를 통해 어떻게든 해결해보면 될 거 같지만, 첫 번째 문제는 간단하지 않다. 따라서 이런 문제를 해결하기 위해 JDK의 다이내믹 프록시를 사용한다.

## 리플렉션
* 다이내믹 프록시는 리플렉션 기능을 이용해서 프록시를 만들어준다. 리플렉션은 자바의 코드 자체를 추상화해서 접근하도록 만든 것이다.
* 자바의 모든 클래스는 그 클래스 자체의 구성정보를 담은 Class 타입의 오브젝트를 하나씩 갖고 있는데, '클래스이름.class'로 하거나 오브젝트의 getClass() 메소드를 호출하여 가져올 수 있다.
* 리플렉션 API 중 메소드를 호출하는 방법
    * Method lengthMethod = String.class.getMethod("length"); // 클래스를 가져온 후, 해당 클래스내의 특정 이름을 가진 메소드를 가져올 수 있다.
* 가져온 메소드를 실행하는 방법
    * invoke() 메소드를 사용 
    * int length = lengthMethod.invoke(name); // int length = name.length();


## 다이내믹 프록시 적용

![8](https://user-images.githubusercontent.com/47546079/57604212-95cc7d80-759e-11e9-9da2-51c4e376ae2e.png)

* 프록시 팩토리는 런타임 시 동적으로 다이내믹 프록시 오브젝트를 생성
  * 다이내믹 프록시는 타깃의 인터페이스와 같은 타입으로 만들어짐
* 클라이언트는 타깃 인터페이스를 통해 다이내믹 프록시를 사용
  * 프록시를 만들 때 인터페이스를 모두 구현해가면서 클래스를 정의하지 않아도 됨
  * 프록시 팩토리에게 인터페이스 정보만 제공해주면 해당 인터페이스를 구현한 클래스의 오브젝트를 자동으로 만들어주기 때문이다
* 프록시로서 필요한 부가기능을 제공하는 코드를 작성하고, 부가기능은 프록시 오브젝트와는 독립적으로 InvocationHandler를 구현한 오브젝트에 담는다
  * InvocationHandler 인터페이스는 다음의 한 가지 메소드만 갖고 있음
    * public Object inovke(Object proxy, Method method, Object[] args)
  * 다이내믹 프록시는 클라이언트로부터 모든 요청을 리플렉션 정보로 변환해서 invoke() 메소드로 넘긴다

![9](https://user-images.githubusercontent.com/47546079/57604213-95cc7d80-759e-11e9-81f4-abb2eb0150a8.png)

```java
public class UppercaseHandler implements InvocationHandler {
    Hello target; // 타깃은 실제로 핵심 기능을 수행하는 오브젝트
 
    public UppercaseHandler(Hello target) {
        this.target = target; // 타깃 오브젝트 주입
    }
 
    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
        String ret = (String)method.invoke(target, args); // 타깃으로 위임. 인터페이스의 메소드 호출에 모두 적용된다.
        return ret.toUpperCase();
    }
}
```

* 다이내믹 프록시로부터 요청을 전달받는 InvocationHandler를 위와 같이 구현
  * 구현할 메소드는 invoke() 한 개
  * 다이내믹 프록시는 클라이언트로부터 받은 요청을 InvocationHandler 에게 전달하고, 리플렉션 API를 이용해 타깃 오브젝트의 메소드를 호출

```java
Hello proxiedHello = (Hello)Proxy.newProxyInstance(
    getClass().getClassLoader(), // 동적 으로 생성되는 다이내믹 프록시 클래스의 로딩에 사용할 클래스 로더
    new Class[] { Hello.class }, // 구현할 인터페이스
    new UppercaseHandler(new HelloTarget()) // 부가기능과 위임 코드를 담은 UppercaseHandler
);
```

* 다이내믹 프록시 생성은 Proxy 클래스의 newProxyInstance() 스태틱 팩토리 메소드를 이용
* 첫 번째 파라미터는 다이내믹 프록시가 정의되는 클래스 로더를 지정
* 두 번째 파라미터는 다이내믹 프록시가 구현해야할 인터페이스
* 세 번째 파라미터는 InvocationHandler 구현 오브젝트

### 다이내믹 프록시의 확장
* 프록시를 직접 클래스로 구현한 경우 인터페이스의 메소드가 늘어남에 따라 매번 코드를 추가해야한다.
* 다이내믹 프록시의 경우, 다이내믹 프록시가 만들어질 때 추가된 메소드가 자동으로 포함될 것이기 때문에 유연성및 확장성이 좋다.


## 다이내믹 프록시를 만들어주는 팩토리 빈
Proxy의 newProxyInstance() 메소드를 통해서만 생성이 가능한 다이내믹 프록시 오브젝트는 일반적인 방법으로는 스프링의 빈으로 등록할 수 없다.

→ 팩토리 빈을 사용하면 다이내믹 프록시 오브젝트를 스프링의 빈으로 만들어줄 수 있다.

→ 팩토리 빈의 getObject() 메소드에 다이내믹 프록시 오브젝트를 만들어주는 코드를 넣으면 된다.

![10](https://user-images.githubusercontent.com/47546079/57604215-95cc7d80-759e-11e9-8cdc-b0671be53ff4.png)

* 스프링 빈에는 팩토리 빈과 타깃 오브젝트인 UserServiceImpl만 등록
  * UserServiceImpl에 대한 레퍼런스를 프로퍼티를 통해 DI 받아둬야 함
  * 다이내믹 프록시와 함께 생성할 Invocation Handler에게 타깃 오브젝트를 전달해줘야 함

```java
public class TxProxyFactoryBean implements FactoryBean<Object> {
    /** TransactionHandler 생성할 때 필요 **/
    Object target;
    PlatformTransactionManager transactionManager;
    String pattern;
     
    Class<?> serviceInterface; // 다이내믹 프록시를 생성할 때 필요
 
    public void setTarget(Object target) {
        this.target = target;
    }
 
    public void setTransactionManager(PlatformTransactionManager transactionManager) {
        this.transactionManager = transactionManager;
    }
 
    public void setPattern(..) {
        ...
    }
 
    public void setServiceInterface(..) {
        ...
    }
 
    // FactoryBean 인터페이스 구현 메소드
    public Object getObject() throws Exception { // DI 받은 정보를 이용해서 TransactionHandler를 사용하는 다이내믹 프록시를 생성
        TransactionHandler txHandler = new TransactionManager();
        txHandler.setTarget(target);
        txHandler.setTransactionManager(transactionManager);
        txHandler.setPattern(pattern);
        return Proxy.newProxyInsatance(getClass().getClassLoader(), new Class[] { serviceInterface }, txHandler);
    }
 
    public Class<?> getObjectType() {
        return serviceInterface; // 팩토리 빈이 생성하는 오브젝트 타입은 DI 받은 인터페이스 타입에 따라 달라진다. 다양한 타입의 프록시 오브젝트 생성에 재사용할 수 있다.
    }
 
    public boolean isSingleton() {
        return false; // 싱글톤 빈이 아님. getObject()가 매번 같은 오브젝트를 리턴하지 않는다.
    }
}
 
UserService에 대한 트랜잭션 프록시 팩토리 빈 설정
<bean id="userService" class="springbook.user.service.TxProxyFactoryBean">
    <property name="target" ref="userServiceImpl" />
    <property name="transactionManager" ref="transactionManager" />
    <property name="pattern" value="upgradeLevels" />
    <property name="serviceInterface" value="springbook.user.service.UserService" />
</bean>
```

**프록시 팩토리 빈 방식의 장점과 한계**
  * 한번 부가기능을 가진 프록시를 생성하는 팩토리 빈을 만들어두면 타깃의 타입에 상관없이 재사용할 수 있음 
    ```java
    <bean id="coreServiceTarget" class="complex.module.CoreServiceImpl">
        <property name="coreDao" ref="coreDao" />
    </bean>
 
    <bean id="coreService" class="springbook.service.TxProxyFactoryBean">
        <property name="target" ref="coreServiceTarget" />
        <property name="transactionManager" ref="transactionManager" />
        <property name="pattern" value="" />
        <property name="serviceInterface" value="complex.module.CoreService" />
    </bean>
    ```
  * 프록시 팩토리 빈의 한계
    * 한 클래스 내에 여러 메소드에 부가기능을 제공하는 것은 쉽지만 여러 클래스에 공통적인 부가기능을 제공할 방법이 없다
    * 하나의 타깃에 여러 개의 부가기능을 적용하려고 할 때도, 부가기능 마다 프록시 팩토리 빈 설정이 붙어줘야하므로 XML 설정이 길어지게된다
    * TransactionHandler 오브젝트가 프록시 팩토리 빈 개수만큼 만들어진다.
    * 과연 이런 중복은 허용할 수 밖에 없는걸까? 중복을 없애고 모든 타깃에 적용 가능한 싱글톤 빈으로 만들어서 적용할수는 없을까?


## 스프링의 프록시 팩토리 빈
스프링에선 위의 문제를 세련되고 깔끔한 방식으로 해결하기 위한 ProxyFactoryBean을 제공한다
```java
@Test
public void proxyFactoryBean() {
    ProxyFactoryBean pfBean = new ProxyFactoryBean();
    pfBean.setTarget(new HelloTarget()); //타깃 설정
    pfBean.addAdvice(new UppercaseAdvice()); // 부가기능을 담은 어드바이스를 추가
     
    Hello proxiedHello = (Hello) pfBean.getObject(); //FactoryBean 이므로 getObject()로 생성된 프록시를 가져온다
     
    assertThat(proxiedHello.sayHello("Toby"), is("HELLO TOBY"));
    ...
}
 
static class UppercaseAdvice implements MethodInterceptor {
    public Object invoke(MethodInvocation invocation) throws Throwable {
        String ret = (String)invocation.proceed(); //리플렉션의 Method와 달리 메소드 실행 시 메소드 정보와 타깃 오브젝트를 알고 있으므로, 타깃 오브젝트를 전달받을 필요 없다.
        return ret.toUpperCase(); //부가기능 적용
    }
}
```
**어드바이스: 타깃이 필요없는 순수한 부가기능**
  * MethodInvocation은 일종의 콜백 오브젝트로, proceed()를 실행하면 타깃 오브젝트의 메소드를 내부적으로 실행
    * 템플릿 역할을 하는 MethodInvocatino을 싱글톤으로 공유 가능

**포인트 컷: 부가기능 적용 대상 메소드 선정 방법**
![11](https://user-images.githubusercontent.com/47546079/57604216-96651400-759e-11e9-91f3-228b4a654213.png)

![12](https://user-images.githubusercontent.com/47546079/57604218-96651400-759e-11e9-8018-35f880bee60a.png)



  * 스프링의 ProxyFactoryBean 방식은 어드바이스와 포인트컷을 각각 확장 기능으로 활용하는 유연한 구조
    * 어드바이스, 포인트컷 각각 여러 메소드에서 공유가능하므로 싱글톤 빈으로 등록 가능
    * 어드바이스가 일종의 템플릿이 되고 타깃을 호출하는 기능을 갖는 MethodInvocatino 오브젝트가 콜백
    * 프록시로부터 어드바이스와 포인트컷을 독립시키고 DI를 사용하게 한 것은 전형적인 전략 패턴 구조
      * 여러 프록시가 어드바이스와 포인트컷을 공유해서 사용 가능
    * OCP를 충족하는 구조 
      ```java
      /* 포인트컷까지 적용한 ProxyFactoryBean */
 
      @Test
      public void pointcutAdvisor() {
          ProxyFactoryBean pfBean = new ProxyFactoryBean();
          pfBean.setTarget(new HelloTarget()); //타깃 설정
 
          NameMachMethodPointcut pointcut = new NameMatchMethodPointcut();
          pointcut.setMappedName("sayH*");
 
          pfBean.addAdvisor(new DefaultPointcutAdvisor(pointcut, new UppercaseAdvice()));
     
          Hello proxiedHello = (Hello) pfBean.getObject(); //FactoryBean 이므로 getObject()로 생성된 프록시를 가져온다
     
          assertThat(proxiedHello.sayHello("Toby"), is("HELLO TOBY"));
          ...
      }      
      ```


