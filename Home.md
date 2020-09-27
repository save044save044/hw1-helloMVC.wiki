웹프레임워크 1차과제 
1692009 김동규

[DoRegister.java]
package controller;

import java.io.IOException;

import javax.servlet.RequestDispatcher;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import model.Customer;
import service.CustomerService;

/**
 * Servlet implementation class DoRegister
 */
@WebServlet("/doRegister")
public class DoRegister extends HttpServlet {
	private static final long serialVersionUID = 1L;
       
    /**
     * @see HttpServlet#HttpServlet()
     */
    public DoRegister() {
        super();
        // TODO Auto-generated constructor stub
    }

	/**
	 * @see HttpServlet#doPost(HttpServletRequest request, HttpServletResponse response)
	 */
	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		String name = request.getParameter("name");
		String id = request.getParameter("id");
		String password = request.getParameter("password");
		String email = request.getParameter("email");
		String sex = request.getParameter("sex");
		
		CustomerService service = (CustomerService) CustomerService.getInstance();
		Customer customer = service.register(name, id, password, email, sex);
		
		String page;
		
		page = "/view/registerSuccess.jsp";
		request.setAttribute("customer", customer);
		
		RequestDispatcher dispatcher = request.getRequestDispatcher(page);
		dispatcher.forward(request, response);
	}

}

[registerForm.jsp]
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>회원가입</title>
<style>
    div.ex {
	text-align: center;
	width: 35%;
	padding: 10px;
	border: 5px solid grey;
	margin: 0px;
}
</style>

</head>
<body>
    <h1>Register Form</h1>
   <form action="registerSuccess.jsp" method="post" name="f">
        <fieldset>
           
            이름 : <input type="text" name= "name"><br><br>
            아이디 : <input type="text" name= "id"><br><br>
            패스워드 : <input type="text" name= "pw"><br><br>
            이메일 : <input type="email" name="email"><br><br>
            성별 : <input type="checkbox" name="sex" value="남자"> 남자
            <input type="checkbox" name="sex" value="게임"> 여자
          
            <input type="submit" value="회원가입" onclick="register">
            <input type="reset" value="취소">
        </fieldset>
    </form>
</body>
</html>

[registerSuccess.jsp]
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
 
<%
    
    String name = request.getParameter("name");
    String id = request.getParameter("id");
    String pw = request.getParameter("pw");
    String email = request.getParameter("email");
    String[] sex = request.getParameterValues("sex"); 
 
%>
 
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>회원가입 정보</title>
</head>
<body>
    <h1>회원가입 정보</h1>
    
    <ul>
        <li>이름 : <%=name %></li>
        <li>ID : <%=id %></li>
        <li>PW : <%=pw %></li>
        <li>이메일 : <%=email %></li>
        <li>성별 : <%=sex %></li>
      
    </ul>
 
</body>
</html>

이상입니다. 프로젝트도 올려놓았습니다.