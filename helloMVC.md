Model(Bean)
Customer.java

View(JSP)
loginform.jsp
loginSuccess.jsp
loginFailed.jsp
registerform.jsp
registerSuccess.jsp


Controller(Servlet)
Home.java
DoLogin.java
DoRegister.java

DB
CustomerService.java


사용자는 registerform.jsp에 접근하여 회원가입을 할 수 있다.
register를 요청하는 경우,
Tomcat은 DoRegister.java에 service를 호출하여,
입력받은 사용자의 정보로 Customer 객체를 생성하여
CustomerService(DB)에 사용자를 추가한다.
사용자에게 registerSuccess.jsp 요청 결과값을 보여준다

후에 사용자의 Login 요청할 경우
Tomcat은 DoLogin.java에 service를 호출하여,
입력받은 사용자의 정보를 가지고,
CustomerService(DB)에 접근하여, 사용자의 회원 여부를 확인한다.
회원 확인 여부에 따라 loginSuccess.jsp 또는 loginFailed.jsp 요청 결과값을 사용자에게 보여준다