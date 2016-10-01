# Welcome to the helloMVC wiki!

-MVC Model
MVC(Model View Controller)의 약자로 에플리케이션을 세가지의 역할로 구분한 개발 방법론이다. 

Model - 데이터의 구조를 표현<br>
View - 사용자에게 보여질 부분<br>
Controller - business Logic 수행<br>

![](https://github.com/cksrn2979/helloMVC/blob/master/MVC.jpg?raw=true)

사용자는 View(JSP)를 통해, request를 요청<br><br>
->컨테이너(Tomcat)는 Controller(Servlet) service() 메소드를 호출<br><br>
->Business Logic 수행 (+DB 접근)<br><br>
->결과값 Bean을 저장<br><br>
->View(jsp) 결과값 Bean을 가져옴<br><br>
->결과값을 사용자에게 보여줌<br><br>

---

Model(Bean)<br>
Customer.java<br>
<br>
View(JSP)<br>
loginform.jsp<br>
loginSuccess.jsp<br>
loginfailed.jsp<br>
registerform.jsp<br>
registerSuccess.jsp<br>

<br>
Controller(Servlet)<br>
Home.java<br>
DoLogin.java<br>
DoRegister.java<br>
<br>
DB<br>
CustomerService.java<br>

<br>
<br>
사용자는  registerform.jsp에 접근하여 회원가입을 할 수 있다.
회원가입을 하는 경우 , CustomerService클래스의 HashMap 자료구조를 통하여, 사용자의 정보가 등록된다.

후에 Login request가 있는 경우,  

 
