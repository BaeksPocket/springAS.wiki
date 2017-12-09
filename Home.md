# Spring 과제

* ) 웹페이지 접속시 인증 유무를 체크한다. 인증된 경우, 아래 3)번 작업을 수행하고 미인증시 인
증을 위한 로그인 폼(username, password)을 출력한다 

`	<security:intercept-url pattern="/" access="isAuthenticated()" />`


security 를 통해서 / 경로를 login 을 통해서 접속 



* 어랴웠던점 
