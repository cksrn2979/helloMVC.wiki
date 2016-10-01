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
사용자는  registerform.jsp에 접근하여 회원가입을 할 수 있다.<br>
register를 요청하는 경우,<br>
Tomcat은 DoRegister.java에 service를 호출하여,<br>
입력받은 사용자의 정보로 Customer 객체를 생성하여<br>
CustomerService클래스(가상의 DB)의 HashMap 자료구조내에 사용자를 추가한다.<br>
사용자에게 registerSuccess.jsp 요청 결과값을 보여준다<br>
<br>
후에 사용자의 Login 요청할 경우<br>
Tomcat은 DoLogin.java에 service를 호출하여,<br>
입력받은 사용자의 정보를 가지고,<br>
CustomerService(가상의 DB)클래스에 접근하여, 사용자의 회원 여부를 확인한다.<br>
회원 확인 여부에 따라 loginSuccess.jsp 또는 loginFail.jsp 요청 결가값을 사용자에게 보여준다<br>



 
