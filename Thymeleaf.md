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

# Thymeleaf 문법 설명
```
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-thymeleaf</artifactId>
</dependency>
```






