# Welcome to the helloMVC wiki!

-MVC Model
MVC(Model View Controller)의 약자로 에플리케이션을 세가지의 역할로 구분한 개발 방법론이다. 

Model = 데이터의 구조를 표현
View - 사용자에게 보여질 부분
Controller - business Logic 수행 

사용자는 View(JSP)를 통해, request를 요청 
->컨테이너(Tomcat)는 Controller(Servlet) service() 메소드를 호출
->Business Logic 수행 (+DB 접근)->
->결과값 Bean을 저장
->View(jsp) 결과값 Bean을 가져옴
->결과값을 사용자에게 보여줌
