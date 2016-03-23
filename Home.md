Welcome to the bammmmmmmmm.JSP_MVC_Basic_001 wiki!

bammmmmmmmm.JSP_MVC_Basic_001 is a simple JSP MVC example, in a Dynamic Web Project, demonstrating an MVC pattern. The project takes login details in a User 'Login Form' of the Default View JSP (login.jsp), and, via a 'LoginController' Controller Servlet, checks an ArrayList of a 'User' object (Model) for a match (within a 'ValidUser' Business Service) and returning the appropriate one to another View JSP (welcome.jsp), if applicable. If the ArrayList doesn't contain the object the Login View is returned again.

An alternate route on the Same View is the 'Create User Form' (login.jsp), which, via a 'CreateLoginController' Controller Servlet, checks the same ArrayList of a 'User' objects (Model) for a match (within a 'ValidUser' Business Service), adding the User, if not presently in existence, and returning this new User Bean Model object to the login.jsp View, where the Bean's userLoginId property is retrieved and set as the default in the 'Login Form' of the View (login.jsp).

##NOTE that software Prerequsites here are:
i) Eclipse, with preconfigured Tomcat server in target space, and JUnit plugin
