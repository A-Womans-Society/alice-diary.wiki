# Thymeleaf란?
화면을 동적으로 만드는 템플릿 엔진(JSP, Groovy, Mustache 등이 있음)이다.
![templateEngine](https://user-images.githubusercontent.com/83754224/177708653-b173821a-1713-4c54-9ca8-e8e71000c9d4.JPG)

스프링에서는 **Thymeleaf**를 권장한다.

요청이 올 때마다 서버에서 새로운 HTML 페이지를 만들어 주기 때문에 서버 사이드 렌더링 방식이라고 한다.

Thymeleaf의 확장자명은 `.html` 이며 Thymeleaf 문법은 html 태그의 **속성**으로 사용된다.

resources/templates 폴더 안에 thymeleafEx 폴더를 만든 후 해당 폴더에 html 파일을 생성한다.
(그러면 기존 방식과 다르게 WEB-INF - views 폴더를 생성하지 않아도 된다. -> prefix property만 설정 바꾸면 될듯)

<br/>
<br/>

# Spring Boot Devtools
우리는 프로젝트를 생성할 때 Dependency를 추가했기 때문에 추가적인 과정이 필요없다.

* 대표적인 기능
  1. Automatic Restart : classpath에 있는 파일이 변경될 때마다 자동으로 애플리케이션을 재시작한다.
  2. Live Reload : 정적 자원(html, css, js) 수정 시 새로 고침 없이 바로 적용한다.
  3. Property Defaults : Thymeleaf는 기본적으로 성능 향상을 위해 캐싱 기능을 사용하는데 개발하는 과정에서 캐싱 기능을 사용한다면 수정한 소스가 제대로 반영되지 않을 수 있어서 cache의 기본값을 false로 설정할 수 있다.

<br/>
<br/>

# Thymeleaf 사용 방법
`pom.xml`에 thymeleaf 의존을 추가한다.
```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-thymeleaf</artifactId>
</dependency>
```

view로 사용할 **모든 html 태그**에 `<html xmlns:th="http://www.thymeleaf.org">`를 설정해야 한다.

Controller를 통해 화면을 연결한다.
```java
@Controller
public class TestController {
	@RequestMapping("/")
	public String index() {
		return "index";
	}
}
```

<br/>
<br/>

# Thymeleaf 사용하기
* `th:text="${출력할 값}"`
  * 해당 태그에 값을 출력한다.
    ```html
    <span th:text="${hi}"></span>
    ```
* `th:each="${리스트}"`
  * jstl의 반복문과 동일한 역할을 한다.(status도 존재함)
  * 해당 태그에 변수 값을 출력한다.
    ```html
     <tr th:each="product : ${productList}">
      <td th:text="${product.seq}"></td>
      <td th:text="${product.name}"></td>
      <td th:text="${product.price}"></td>
      <td th:text="${product.quantity}"></td>
    </tr>
    ```
  * status 변수는 기본적으로 **반복대상 오브젝트명 + Stat** 변수명으로 접근할 수 있으며 직접 명명할 수 있다.
    ```html
     기본적인 형태
     <tr th:each="product : ${productList}">
      <td th:text="${productStat.index}"></td>
      <td th:text="${product.name}"></td>
      <td th:text="${product.price}"></td>
      <td th:text="${product.quantity}"></td>
    </tr>

     개발자가 명명
     <tr th:each="product, status : ${productList}">
      <td th:text="${status.index}"></td>
      <td th:text="${product.name}"></td>
      <td th:text="${product.price}"></td>
      <td th:text="${product.quantity}"></td>
    </tr>
    ```
  * status 변수의 기능  
    |이름|기능|
    |:---:|---|
    |index|현재 반복 인덱스(0부터 시작)|
    |count|현재 반복 인덱스(1부터 시작)|
    |size|총 요소 수|
    |current|현재 요소|
    |even|현재 반복이 짝수인지 여부(boolean)|
    |odd|현재 반복이 홀수인지 여부(boolean)|
    |first|현재 반복이 첫번째인지 여부(boolean)|
    |last|현재 반복이 마지막인지 여부(boolean)|
* `th:if="${boolean값}"`, `th:unless="${boolean값}"`
  * 조건문 역할을 한다.(unless = else)
    ```html
    현재 인덱스가 짝수면 "짝수", 홀수면 "홀수" 출력하기
     <tr th:each="product, status : ${productList}">
      <td th:if="${status.even}" th:text="짝수"></td>
      <td th:unless="${status.even}" th:text="홀수"></td>
      <td th:text="${product.name}"></td>
      <td th:text="${product.price}"></td>
      <td th:text="${product.quantity}"></td>
    </tr>
    ```
* `th:switch="${변수}"`, `th:case="${변수의 조건 값}"`
  * 조건문 역할을 한다.
    ```html
    현재 인덱스가 짝수면 "짝수", 홀수면 "홀수" 출력하기
     <tr th:each="product, status : ${productList}">
      <td th:switch="${status.even}">
        <span th:case=true>짝수</span>
        <span th:case=false>홀수</span>
      </td>
      <td th:text="${product.name}"></td>
      <td th:text="${product.price}"></td>
      <td th:text="${product.quantity}"></td>
    </tr>
    ```
* `th:href="@{url}"`
  * 링크를 추가하는 역할을 한다.
  * Absolute URL고 Context-relative URL으로 구분할 수 있다.
    * Absolute URL : `http://` 또는 `https://`로 시작하는 URL
    * Context-relative URL : 애플리케이션 서버 내부를 이동하는 방법이라고 생각하면 된다.
  * 링크 이동 시 파라미터값을 전달할 경우 함께 작성한다.(Get 방식으로 전달된다)
    ```html
    <a th:href="@{/ex01}">예제 1로 이동합니다.</a>
    <a th:href="@{/ex02(param1="파라미터1", param2="파라미터2"}">예제 2로 파라미터와 함께 이동합니다.</a>
    <a th:href="@{https://www.naver.com/}">NAVER로 이동합니다.</a>
    ```

<br/>
<br/>

# Thymeleaf 페이지 레이아웃
pom.xml에 의존을 추가한다.
```xml
<dependency>
    <groupId>nz.net.ultraq.thymeleaf</groupId>
    <artifactId>thymeleaf-layout-dialect</artifactId>
</dependency>
```
<br/>
<br/>

# Thymeleaf에서 javascript 사용하기
```html
<script th:inline="javascript">   
  script 내부에서 사용 할 수 있습니다. 
</script>
```

```properties
# WEB
spring.thymeleaf.mode=HTML

# thymeleaf
#spring.thymeleaf.prefix=classpath:templates/
#spring.thymeleaf.suffix=.html
#spring.thymeleaf.cache=false
이거 차이 다시 찾아보기
```
