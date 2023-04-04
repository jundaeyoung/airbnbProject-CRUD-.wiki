<details>
<summary>airbnbHome.jsp</summary>
<div markdown="1">

```java

<%@ page language="java" contentType="text/html; charset=UTF-8"
	pageEncoding="UTF-8"%>
<%@ page errorPage="errorPage.jsp"%>
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c"%>
<%
String id = (String) session.getAttribute("id");
String home_id = (String) session.getAttribute("home_id");
%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>airbnb</title>
<link rel="shortcut icon" sizes="76x76" type="image/x-icon"
	href="https://a0.muscache.com/airbnb/static/logotype_favicon-21cc8e6c6a2cca43f061d2dcabdf6e58.ico">
<style type="text/css">
* {
	background-color: white;
	margin: 0;
	padding: 0;
}

.header {
	display: flex;
	align-items: center;
	justify-content: center;
}

.header div {
	flex: 1;
	margin: 10px;
	display: flex;
}

.air {
	flex: 2;
}

.serch {
	border-radius: 30px;
	padding: 10px;
	display: flex;
	align-items: center;
	justify-content: center;
}

input {
	height: 40px;
	text-align: center;
	justify-content: center;
}

.list form {
	margin-left: 100px;
	display: flex;
}

div {
	flex: 1;
}

.home {
	display: flex;
	align-items: center;
	justify-content: center;
}

.home div {
	max-width: 2000px;
	margin: 10px;
	display: flex;
	flex-wrap: wrap;
	align-items: center;
	justify-content: center;
}

#homeinfo {
	margin: 20px 60px;
	flex-direction: column;
	display: flex;
}

#homeinfo {
	min-width: 450px;
	max-width: 500px;
	display: flex;
	flex-direction: column;
	flex: 0 0 1;
	align-items: flex-start;
	justify-content: flex-start;
}

#homeinfo #id {
	border: none;
}

#homeinfo #id:hover img {
	transform: scale(1.01);
}
</style>
</head>
<body>
	<section class="header">
		<div class="icon">
			<a
				href="http://localhost:8080/exer/homeController?action=search&cid=5"><img
				alt="" src="images/airbnb.jpg"></a>
		</div>
		<div class="air"></div>
		<div>
			<form action="/exer/searchcontroller" method="POST" class="serch">
				<input type="text" name="search"
					style="border-radius: 20px; width: 300px;"
					placeholder="어디든지 | 언제든 일주일 | 게스트추가">
				<button type="submit" style="border: none">
					<img alt="" src="images/search.png" style="height: 45px">
				</button>

			</form>
		</div>
		<div>당신의 공간을 에어비엔비하세요</div>
		<div>
			<a href="/exer/UserSignInController"><img alt="" src="images/myinfo.jpg"></a>
		</div>
	</section>
	<hr>
	<section class="list">
		<form action="" method="GET" class="serch">
			<div>
				<a href="/exer/ErrorController"><img alt="" src="images/list1.jpg"></a>
			</div>
			<div>
				<a href="/exer/ErrorController"><img alt="" src="images/list2.jpg"></a>
			</div>
			<div>
				<a href="/exer/ErrorController"><img alt="" src="images/list3.jpg"></a>
			</div>
			<div>
				<a href="/exer/ErrorController"><img alt="" src="images/list4.jpg"></a>
			</div>
			<div>
				<a href="/exer/ErrorController"><img alt="" src="images/list5.jpg"></a>
			</div>
			<div>
				<a href="/exer/ErrorController"><img alt="" src="images/list6.jpg"></a>
			</div>
			<div>
				<a href="/exer/ErrorController"><img alt="" src="images/list7.jpg"></a>
			</div>
			<div>
				<a href="/exer/ErrorController"><img alt="" src="images/list8.jpg"></a>
			</div>
			<div>
				<a href="/exer/ErrorController"><img alt="" src="images/list9.jpg"></a>
			</div>
		</form>
	</section>
	<section class="home">
		<div>
			<c:forEach var="home" items="${list}">
				<form action="/exer/homeInfoController" name="home_id" method="GET"
					class="serch " id="homeinfo">
					<button type="submit" name="id" value="${home.id}" id="id">
						<img alt="" src="images/home${home.id}.png"
							style="border-radius: 20px">
					</button>
					<p>${home.name}</p>
					<p>${home.view}</p>
					<p>${home.day}</p>
					<p>${home.price}</p>
				</form>
			</c:forEach>
		</div>
	</section>
</body>
</html>

```

</div>
</details><details>
<summary>airbnbHomeLogin.jsp</summary>
<div markdown="1">

```java

<%@ page language="java" contentType="text/html; charset=UTF-8"
	pageEncoding="UTF-8"%>
<%@ page errorPage="errorPage.jsp"%>
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c"%>
<%
String id = (String) session.getAttribute("id");
String home_id = (String) session.getAttribute("home_id");
%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>airbnb</title>
<link rel="shortcut icon" sizes="76x76" type="image/x-icon"
	href="https://a0.muscache.com/airbnb/static/logotype_favicon-21cc8e6c6a2cca43f061d2dcabdf6e58.ico">
<style type="text/css">
* {
	background-color: white;
	margin: 0;
	padding: 0;
}

.header {
	display: flex;
	align-items: center;
	justify-content: center;
}

.header div {
	flex: 1;
	margin: 10px;
	display: flex;
}

.air {
	flex: 2;
}

.serch {
	border-radius: 30px;
	padding: 10px;
	display: flex;
	align-items: center;
	justify-content: center;
}

input {
	height: 40px;
	text-align: center;
	justify-content: center;
}

.list .serch {
	margin-left: 100px;
	display: flex;
}

div {
	flex: 1;
}

.home {
	display: flex;
	align-items: center;
	justify-content: center;
}

.home div {
	max-width: 2000px;
	margin: 10px;
	display: flex;
	flex-wrap: wrap;
	align-items: center;
	justify-content: center;
}

#homeinfo {
	margin: 20px 60px;
	flex-direction: column;
	display: flex;
}

#homeinfo {
	min-width: 450px;
	max-width: 500px;
	display: flex;
	flex-direction: column;
	flex: 0 0 1;
	align-items: flex-start;
	justify-content: flex-start;
}

#homeinfo #id {
	border: none;
}

#homeinfo #id:hover img {
	transform: scale(1.01);
}
</style>

</head>
<body>
	<section class="header">
		<div class="icon">
			<a
				href="http://localhost:8080/exer/homeController?action=select&cid=5"><img
				alt="" src="images/airbnb.jpg"></a>
		</div>
		<div class="air"></div>
		<div>
			<form action="/exer/searchcontroller" method="POST" class="serch">
				<input type="text" name="search"
					style="border-radius: 20px; width: 300px;"
					placeholder="어디든지 | 언제든 일주일 | 게스트추가">
				<button type="submit" style="border: none">
					<img alt="" src="images/search.png" style="height: 45px">
				</button>

			</form>
		</div>
		<div>당신의 공간을 에어비엔비하세요</div>
		<div>
			<a href="/exer/UserInfoController"><img alt=""
				src="images/Login.png" class="login"></a>
		</div>
	</section>
	<hr>
	<section class="list">
		<div class="serch">
			<div>
				<a href="/exer/ErrorPageController"><img alt=""
					src="images/list1.jpg"></a>
			</div>
			<div>
				<a href="/exer/ErrorPageController"><img alt=""
					src="images/list2.jpg"></a>
			</div>
			<div>
				<a href="/exer/ErrorPageController"><img alt=""
					src="images/list3.jpg"></a>
			</div>
			<div>
				<a href="/exer/ErrorPageController"><img alt=""
					src="images/list4.jpg"></a>
			</div>
			<div>
				<a href="/exer/ErrorPageController"><img alt=""
					src="images/list5.jpg"></a>
			</div>
			<div>
				<a href="/exer/ErrorPageController"><img alt=""
					src="images/list6.jpg"></a>
			</div>
			<div>
				<a href="/exer/ErrorPageController"><img alt=""
					src="images/list7.jpg"></a>
			</div>
			<div>
				<a href="/exer/ErrorPageController"><img alt=""
					src="images/list8.jpg"></a>
			</div>
			<div>
				<a href="/exer/ErrorPageController"><img alt=""
					src="images/list9.jpg"></a>
			</div>
		</div>
	</section>
	<section class="home">
		<div>
			<c:forEach var="home" items="${list}">
				<form action="/exer/homeInfoController" name="home_id" method="GET"
					class="serch " id="homeinfo">
					<button type="submit" name="id" value="${home.id}" id="id">
						<img alt="" src="images/home${home.id}.png"
							style="border-radius: 20px">
					</button>
					<p>${home.name}</p>
					<p>${home.view}</p>
					<p>${home.day}</p>
					<p>${home.price}</p>
				</form>
			</c:forEach>
		</div>
	</section>
</body>
</html>

```

</div>
</details><details>
<summary>edite.jsp</summary>
<div markdown="1">

```java

<%@page import="com.airbnb.controller.UserController"%>
<%@page import="com.airbnb.dto.UserDTO"%>
<%@page import="com.airbnb.service.UserService"%>
<%@ page language="java" contentType="text/html; charset=UTF-8"
	pageEncoding="UTF-8"%>
<%
String id = (String)session.getAttribute("id");
String password = (String)session.getAttribute("password");
UserService userService = new UserService();

UserDTO responseDTO = userService.selectByUserId(id, password);
String dbId = responseDTO.getId();
String dbPwd = responseDTO.getPassword();
String dbTel= responseDTO.getTel();
String dbEmail= responseDTO.getEmail();
%>
<%@ page errorPage="errorPage.jsp"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>airbnb</title>
<link rel="shortcut icon" sizes="76x76" type="image/x-icon"
	href="https://a0.muscache.com/airbnb/static/logotype_favicon-21cc8e6c6a2cca43f061d2dcabdf6e58.ico">
<!-- Latest compiled and minified CSS -->
<link rel="stylesheet"
	href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/css/bootstrap.min.css">

<!-- jQuery library -->
<script
	src="https://cdn.jsdelivr.net/npm/jquery@3.6.3/dist/jquery.slim.min.js"></script>

<!-- Popper JS -->
<script
	src="https://cdn.jsdelivr.net/npm/popper.js@1.16.1/dist/umd/popper.min.js"></script>

<!-- Latest compiled JavaScript -->
<script
	src="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/js/bootstrap.bundle.min.js"></script>
<style>
body {
	margin: 20px;
	height: 100vh;
	padding: 10px;
	display: flex;
	flex-direction: column;
	align-items: center;
	justify-content: center;
}

.head {
	width: 200px;
}

input {
	flex: 1;
	border-radius: 10px;
}

.form-group {
	width: 250px;
}

button {
	float: right;
	margin-bottom: 150px;
	margin: 10px;
}
</style>

</head>
<body>
	<section>
		<img alt="" src="images/airbnb.jpg">
	</section>
	<section class="header">
		<div class="icon">
			<h1>회원수정</h1>
		</div>
	</section>
	<section class=content>
		<form action="/exer/userupdatecontroller" method="POST">
			<div class="form-group">
				<label>아이디</label> <input type="text" value=<%= dbId %> name="id"
					id="id" class="form-control" readonly="readonly">
			</div>
			<div class="form-group">
				<label>비밀번호</label> <input type="password" value=<%= dbPwd %>
					name="password" id="password" class="form-control" required>
			</div>
			<div class="form-group">
				<label>전화번호</label> <input type="tel" value=<%= dbTel %> name="tel"
					id="tel" class="form-control" required>
			</div>
			<div class="form-group">
				<label>이메일</label> <input type="email" value=<%= dbEmail %>
					name="email" id="email" class="form-control" required>
			</div>
			<button type="submit" class="btn btn-primary">수정</button>
		</form>
		<form action="/exer/UserInfoController" method="GET">
			<button type="submit" class="btn btn-primary">되돌아가기</button>
		</form>
	</section>
	<%-- 세션 클래스에 사용자 이름이 저장되어 있으면 로그인 상태를 유지합니다. --%>
	<% if(session.getAttribute("id")!=null){ %>


	<%}%>
</body>
</html>

```

</div>
</details><details>
<summary>error.jsp</summary>
<div markdown="1">

```java

<%@page import="java.io.PrintWriter"%>
<%@ page language="java" contentType="text/html; charset=UTF-8"
	pageEncoding="UTF-8"%>
<%
	response.setContentType("text/html; charset=UTF-8");
	PrintWriter writer = response.getWriter();
	writer.println("<script>alert('로그인을 해주세요'); location.href='/exer/signin.jsp';</script>");
	writer.close();
 %>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>airbnb</title>
<link rel="shortcut icon" sizes="76x76" type="image/x-icon"
	href="https://a0.muscache.com/airbnb/static/logotype_favicon-21cc8e6c6a2cca43f061d2dcabdf6e58.ico">
</head>
<body>
</body>
</html>

```

</div>
</details><details>
<summary>errorPage.jsp</summary>
<div markdown="1">

```java

<%@ page language="java" contentType="text/html; charset=UTF-8"
	pageEncoding="UTF-8"%>
<!-- 여기 jsp 파일을 error 전용 페이지로 사용할려면 
    반드시 isErrorPage = true를 선언해주어야한다. -->
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>airbnb</title>
<link rel="shortcut icon" sizes="76x76" type="image/x-icon"
        href="https://a0.muscache.com/airbnb/static/logotype_favicon-21cc8e6c6a2cca43f061d2dcabdf6e58.ico">
<style type="text/css">
	body{
		height:100vh;
		display: flex;
		justify-content: center;
		align-items: center;
		flex-direction: column;
	}
	img{
		width: 630px;
		height: 450px;
	}
	h2{
		color: #88AAF5;
	}
	div{
		display:flex;
		padding: 10px;
	}
	form{
		flex-direction: row;
	}
	input{
		margin: 20px;
		background-color: #88AAF5;
		color:white;
		border-radius: 10px;
		padding: 15px 30px;
		border-style: none;
	}
	input:hover{
		background-color: #628AEF;
		cursor: pointer;
	}
</style>
</head>
<body>
	<img alt="" src="/exer/images/error.jpg">
	<h2>죄송합니다. 현재 찾을 수 없는 페이지를 요청 하셨습니다.</h2>
	<p>
		존재하지 않는 주소를 입력하셨거나,<br> 
		요청하신 페이지의 주소가 변경, 삭제되어 찾을 수 없습니다.<br>
		궁금한 점이 있으시면 언제든 고객센터를 통해 문의해 주시기 바랍니다.<br>
		감사합니다
	</p>
	<div>
	<form action="http://localhost:8080/exer/homeController?action=select&cid=5">
	<input type="submit" value="메인으로">
	</form>
	<form action="http://localhost:8080/exer/homeController?action=select&cid=5">
	<input type="submit" value = "이전페이지">
	</form>
	</div>

</body>
</html>

```

</div>
</details><details>
<summary>homeInfo.jsp</summary>
<div markdown="1">

```java

<%@page import="com.airbnb.service.HomeInfoService"%>
<%@page import="com.airbnb.dto.HomeInfoDTO"%>
<%@page import="com.airbnb.service.ComentService"%>
<%@page import="com.airbnb.dto.ReplyDTO"%>
<%@ page language="java" contentType="text/html; charset=UTF-8"
	pageEncoding="UTF-8"%>
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c"%>
<%

%>
<%
String id = (String) session.getAttribute("id");
String home_id = (String) request.getAttribute("home_id");
ComentService comentService = new ComentService();
HomeInfoService homeInfoService = new HomeInfoService();

HomeInfoDTO homeInfo = homeInfoService.homeInfoSelect(Integer.parseInt(home_id)); 

ReplyDTO replyDTO = comentService.comentCount(Integer.parseInt(home_id));
ReplyDTO replyDTO1 = comentService.ratingCount(Integer.parseInt(home_id));
int comentCount = replyDTO.getComent();
String rating = replyDTO1.getRating();
if(rating==null){
	rating="0.00";
}
HomeInfoDTO homeInfoDTO = homeInfoService.homeInfoSelect(Integer.parseInt(home_id));
String title = homeInfoDTO.getTitle();
String location = homeInfoDTO.getLocation();
String image1 = homeInfoDTO.getImage1();
String image2 = homeInfoDTO.getImage2();
String image3 = homeInfoDTO.getImage3();
String image4 = homeInfoDTO.getImage4();
String image5 = homeInfoDTO.getImage5();
String host = homeInfoDTO.getHost();
String info = homeInfoDTO.getInfo();
String sideimage1 = homeInfoDTO.getSideimage1();
String sideInfo1 = homeInfoDTO.getSideInfo1();
String sideInfo1_1 = homeInfoDTO.getSideInfo1_1();
String sideimage2 = homeInfoDTO.getSideimage2();
String sideInfo2 = homeInfoDTO.getSideInfo2();
String sideInfo2_1 = homeInfoDTO.getSideInfo2_1();
String sideimage3 = homeInfoDTO.getSideimage3();
String sideInfo3 = homeInfoDTO.getSideInfo3();
String sideInfo3_1 = homeInfoDTO.getSideInfo3_1();
%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>airbnb</title>
<link rel="shortcut icon" sizes="76x76" type="image/x-icon"
	href="https://a0.muscache.com/airbnb/static/logotype_favicon-21cc8e6c6a2cca43f061d2dcabdf6e58.ico">
</head>
<style>
* {
	background-color: white;
	margin: 0;
	padding: 0;
}

.header {
	display: flex;
	align-items: center;
	justify-content: center;
}

.header div {
	flex: 1;
	margin: 10px;
	display: flex;
}

.serch {
	border-radius: 30px;
	padding: 10px;
	display: flex;
	align-items: center;
	justify-content: center;
}

input {
	height: 40px;
	text-align: center;
	justify-content: center;
}

#body {
	display: flex;
	flex-direction: column;
	justify-content: center;
	align-items: center;
}

#title-body {
	display: flex;
	flex-direction: column;
	align-items: flex-start;
}

#title {
	display: felx;
	align-items: flex-start;
	margin-left: 90px;
}

h2, h5 {
	margin: 20px;
}

.home {
	width: 900px;
	margin-left: 100px;
}

.homeImgDiv {
	display: flex;
}

.homeImgDiv section {
	margin-left: 5px;
}

#content {
	margin: 20px;
	width: 500px;
	display: flex;
	flex-direction: column;
}

#content h5 {
	margin-left: 1px;
}

.info div {
	display: flex;
	flex-direction: row;
}

.info div div {
	color: black;
	display: flex;
	flex-direction: column;
	margin: 10px;
}

.info div div h6 {
	color: #7A7979;
}

#explanation {
	display: flex;
	flex: row;
}

#calendar {
	width: 350px;
	height: 300px;
	box-shadow: 2px 3px 5px 0px;
	border: 1px solid #D7D6D6;
	border-radius: 20px;
	justify-content: start;
	display: flex;
	flex-direction: column;
	padding: 20px;
}

#calendar h1 {
	display: flex;
	margin: 10px;
	heigt: 50px;
}

#calendar div {
	display: flex;
	flex-direction: row;
	align-items: center;
}

#calendar div h3 {
	width: 100px;
}

#calendar form {
	display: flex;
	justify-content: center;
	align-items: center;
	margin-right: 130px;
	justify-content: center;
}

.search__box {
	width: 430px;
	display: inline-block;
	padding: 20px 30px;
	background-color: white;
	position: relative;
	top: 10px;
	left: 50px;
	border-radius: 6px;
	box-shadow: 0 2px 2px 0 rgb(214, 214, 214);
}

.search__title {
	padding: 10px 0;
	font-size: 30px;
	font-weight: 800;
	color: rgb(75, 74, 74);
}

table {
	width: 100%;
}

.search__sub__title {
	padding: 10px 0;
	font-size: 12px;
	font-weight: 600;
}

.search__input {
	height: 45px;
	width: 100%;
	color: rgb(100, 98, 98);
	font-size: 15px;
	border: 1px solid rgb(230, 227, 227);
}

.search__button {
	display: grid;
	justify-content: end;
	padding: 20px 0;
}

.search__button button {
	background-color: #FF5A5F;
	color: white;
	width: 70px;
	height: 45px;
	font-size: 15px;
	font-weight: 700; /*굵기*/
	border-radius: 6px;
	border: 0;
	cursor: pointer;
}
</style>
<body>
	<section class="header">
		<div class="icon">
			<a
				href="http://localhost:8080/exer/homeController?action=select&cid=5"><img
				alt="" src="images/airbnb.jpg"></a>
		</div>
		<div class="air"></div>
		<div>
			<form action="/exer/searchcontroller" method="POST" class="serch">
				<input type="text" name="search"
					style="border-radius: 20px; width: 300px;"
					placeholder="어디든지 | 언제든 일주일 | 게스트추가">
				<button type="submit" style="border: none">
					<img alt="" src="images/search.png" style="height: 45px">
				</button>

			</form>
		</div>
		<div>당신의 공간을 에어비엔비하세요</div>
		<div>
			<a href="/exer/UserInfoController"><img alt="" src="images/Login.png"></a>
		</div>
	</section>
	<hr>
	<section id=body>
		<div id=title-body>
			<div id=title>
				<h2><%=title%></h2>
				<form action="/exer/replyController" method="get">
					<input type="text" style="display: none" name="id" value="<%=id%>">
					<input type="text" style="display: none" name="home_id"
						value="<%=home_id%>">
					<h5>
						⭐
						<%=rating%>
						·
						<button type="submit" style="border-style: none; color: #5659C2"
							class="submit">
							<u>후기 <%=comentCount%>개
							</u>
						</button>
						·
						<%=location%>
					</h5>
				</form>
			</div>
			<div class=home>
				<div class=homeImgDiv>
					<section>
						<img alt="" src="<%=image1%>">
					</section>
					<section>
						<img alt="" src="<%=image2%>"> <img alt="" src="<%=image3%>">
					</section>
					<section>
						<img alt="" src="<%=image4%>"> <img alt="" src="<%=image5%>">
					</section>
				</div>
				<div id=explanation>
					<div id=content>
						<h3><%=host%></h3>
						<h5><%=info%></h5>
						<hr>

						<div class=info>
							<div>
								<img alt="" src="images/<%=sideimage1%>">
								<div>
									<%=sideInfo1%>
									<h6><%=sideInfo1_1%></h6>
								</div>
							</div>
							<div>
								<img alt="" src="images/<%=sideimage2%>">
								<div>
									<%=sideInfo2%>
									<h6><%=sideInfo2_1%></h6>
								</div>
							</div>
							<div>
								<img alt="" src="images/<%=sideimage3%>">
								<div>
									<%=sideInfo3%>
									<h6><%=sideInfo3_1%></h6>
								</div>
							</div>
							<hr>
							<h2 style="margin: 20px; color: red">에어커버</h2>
							<p style="margin: 20px">모든 예약에는 호스트가 예약을 취소하거나 숙소 정보가 정확하지 않은
								경우 또는 체크인에 문제가 있는 상황에 대비한 무료 보호 프로그램이 포함됩니다.</p>
						</div>
					</div>
					<section>
						<div class="search__box">
							<div class="search__title">
								특색 있는 숙소와 즐길<br /> 거리를 예약하세요.
							</div>
							<form action="/exer/reservationController" method="post">
								<table>
									<tr>
										<td class="search__sub__title">체크인</td>
										<td class="search__sub__title">체크아웃</td>
									</tr>
									<tr>
										<td><input class="search__input" type="date"
											name="start_date" /></td>
										<td><input class="search__input" type="date"
											name="end_date" /></td>
									</tr>
									<tr>
										<td colspan="2" class="search__sub__title">인원</td>
									</tr>
									<tr>
										<td colspan="2"><select class="search__input"
											name="personNumber">
												<option>2</option>
												<option>3</option>
												<option>4</option>
												<option>5</option>
												<option>6</option>
										</select></td>
									</tr>
								</table>
								<div class="search__button">
									<button type="submit" style="width: 420px">예약하기</button>
								</div>
								<input type="text" style="display: none" name="id"
									value="<%=id%>"> <input type="text"
									style="display: none" name="home_id" value="<%=home_id%>">
							</form>
						</div>
				</div>
	</section>
	</div>


	</div>
	</section>
</body>
</html>

```

</div>
</details><details>
<summary>접기/펼치기</summary>
<div markdown="1">

```java

public class hello {
    public static void main(String[] args) {
        System.out.println("hello java");
    }
}

```

</div>
</details><details>
<summary>접기/펼치기</summary>
<div markdown="1">

```java

public class hello {
    public static void main(String[] args) {
        System.out.println("hello java");
    }
}

```

</div>
</details><details>
<summary>접기/펼치기</summary>
<div markdown="1">

```java

public class hello {
    public static void main(String[] args) {
        System.out.println("hello java");
    }
}

```

</div>
</details><details>
<summary>접기/펼치기</summary>
<div markdown="1">

```java

public class hello {
    public static void main(String[] args) {
        System.out.println("hello java");
    }
}

```

</div>
</details><details>
<summary>접기/펼치기</summary>
<div markdown="1">

```java

public class hello {
    public static void main(String[] args) {
        System.out.println("hello java");
    }
}

```

</div>
</details><details>
<summary>접기/펼치기</summary>
<div markdown="1">

```java

public class hello {
    public static void main(String[] args) {
        System.out.println("hello java");
    }
}

```

</div>
</details><details>
<summary>접기/펼치기</summary>
<div markdown="1">

```java

public class hello {
    public static void main(String[] args) {
        System.out.println("hello java");
    }
}

```

</div>
</details><details>
<summary>접기/펼치기</summary>
<div markdown="1">

```java

public class hello {
    public static void main(String[] args) {
        System.out.println("hello java");
    }
}

```

</div>
</details><details>
<summary>homeInfoUpload.jsp</summary>
<div markdown="1">

```java

<%@ page language="java" contentType="text/html; charset=UTF-8"
	pageEncoding="UTF-8"%>

<%
	int insertDTO = (int)request.getAttribute("insertDTO");
	
	%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>airbnb</title>
<link rel="shortcut icon" sizes="76x76" type="image/x-icon"
	href="https://a0.muscache.com/airbnb/static/logotype_favicon-21cc8e6c6a2cca43f061d2dcabdf6e58.ico">
<!-- Latest compiled and minified CSS -->
<link rel="stylesheet"
	href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/css/bootstrap.min.css">

<!-- jQuery library -->
<script
	src="https://cdn.jsdelivr.net/npm/jquery@3.6.3/dist/jquery.slim.min.js"></script>

<!-- Popper JS -->
<script
	src="https://cdn.jsdelivr.net/npm/popper.js@1.16.1/dist/umd/popper.min.js"></script>

<!-- Latest compiled JavaScript -->
<script
	src="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/js/bootstrap.bundle.min.js"></script>
<style>
body {
	margin: 20px;
	padding: 10px;
	display: flex;
	flex-direction: column;
	align-items: center;
	justify-content: center;
}

.head {
	width: 200px;
}

input {
	flex: 1;
	border-radius: 10px;
}

.form-group {
	width: 250px;
}

button {
	float: right;
	margin-bottom: 100px;
}
</style>
</head>
<body>
	<!-- 
	signin.html 요청을 하면 화면을 그리는 담당
	1.요청
	form 태그중 method 속성, action 속성에 대해 알아보고 
	name 값과 password 값을 보낼 수 있는 화면을 구성하시오. 
	
	2. 버튼을 누르면 연산 처리를 할 서블릿 객체를 만들어 주세요.
		method 방식은 post
		서버 콘솔창에 넘겨받은 데이터를 출력하시오
	-->
	<section>
		<img alt="" src="images/airbnb.jpg">
	</section>
	<section class="header">
		<div class="icon">
			<h1>숙소 등록</h1>
		</div>
	</section>
	<section class=content>
		<form action="/exer/HomeInfoUploadController" method="POST">
			<div class="form-group">
				<label>제목</label> <input type="text" placeholder="아쿠아홀릭 이리타하마 B 윙"
					name="title" id="id" class="form-control" required>
			</div>
			<div class="form-group">
				<label>지역</label> <input type="text"
					placeholder=" 시모다, Shizuoka, 일본" name="location" id="password"
					class="form-control" required>
			</div>
			<div class="form-group">
				<label>이미지1</label> <input type="text"
					placeholder="images/home1/home1_1.jpg" name="image1" id="tel"
					class="form-control" required>
			</div>
			<div class="form-group">
				<label>이미지2</label> <input type="text"
					placeholder="images/home1/home1_2.jpg" name="image2" id="email"
					class="form-control" required>
			</div>
			<div class="form-group">
				<label>이미지3</label> <input type="text"
					placeholder="images/home1/home1_3.jpg" name="image3" id="email"
					class="form-control" required>
			</div>
			<div class="form-group">
				<label>이미지4</label> <input type="text"
					placeholder="images/home1/home1_4.jpg" name="image4" id="email"
					class="form-control" required>
			</div>
			<div class="form-group">
				<label>이미지5</label> <input type="text"
					placeholder="images/home1/home1_5.jpg" name="image5" id="email"
					class="form-control" required>
			</div>
			<div class="form-group">
				<label>host소개</label> <input type="text"
					placeholder="Onda 님이 호스팅하는 펜션" name="host" id="email"
					class="form-control" required>
			</div>
			<div class="form-group">
				<label>숙소정보</label> <input type="text"
					placeholder="최대 인원 2명 · 원룸 · 침대 1개 · 욕실 1개" name="info" id="email"
					class="form-control" required>
			</div>
			<div class="form-group">
				<label>숙소정보이미지1</label> <input type="text"
					placeholder="superhost1.png" name="sideimage1" id="email"
					class="form-control" required>
			</div>
			<div class="form-group">
				<label>숙소편의1</label> <input type="text"
					placeholder="그랜드테라스님은 슈퍼호스트입니다" name="sideInfo1" id="email"
					class="form-control" required>
			</div>
			<div class="form-group">
				<label>숙소편의설명1</label> <input type="text"
					placeholder="슈퍼호스트는 풍부한 경험과 높은 평점을 자랑하며 게스트가 숙소에서 편안히 머무를 수 있도록 최선을 다하는 호스트입니다.."
					name="sideInfo1_1" id="email" class="form-control" required>
			</div>
			<div class="form-group">
				<label>숙소정보이미지2</label> <input type="text" placeholder="checkin.png"
					name="sideimage2" id="email" class="form-control" required>
			</div>
			<div class="form-group">
				<label>숙소편의2</label> <input type="text" placeholder="셀프 체크인"
					name="sideInfo2" id="email" class="form-control" required>
			</div>
			<div class="form-group">
				<label>숙소편의설명2</label> <input type="text" placeholder="셀프 체크인"
					name="sideInfo2_1" id="email" class="form-control" required>
			</div>
			<div class="form-group">
				<label>숙소정보이미지3</label> <input type="text" placeholder="key.png"
					name="sideimage3" id="email" class="form-control" required>
			</div>
			<div class="form-group">
				<label>숙소편의3</label> <input type="text" placeholder="순조로운 체크인 과정"
					name="sideInfo3" id="email" class="form-control" required>
			</div>
			<div class="form-group">
				<label>숙소편의설명3</label> <input type="text"
					placeholder="최근 숙박한 게스트 중 100%가 체크인 과정에 별점 5점을 준 숙소입니다."
					name="sideInfo3_1" id="email" class="form-control" required>
			</div>
			<div class="form-group">
				<label></label> <input type="hidden" value="<%=insertDTO%>"
					name="home_id" id="email" class="form-control">
			</div>
			<button type="submit" class="btn btn-primary">등록</button>
		</form>
	</section>
</body>
</html>

```

</div>
</details><details>
<summary>homeUpload.jsp</summary>
<div markdown="1">

```java

<%@ page language="java" contentType="text/html; charset=UTF-8"
	pageEncoding="UTF-8"%>
<%@ page errorPage="errorPage.jsp"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>airbnb</title>
<link rel="shortcut icon" sizes="76x76" type="image/x-icon"
	href="https://a0.muscache.com/airbnb/static/logotype_favicon-21cc8e6c6a2cca43f061d2dcabdf6e58.ico">
<link rel="stylesheet"
	href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/css/bootstrap.min.css">
<script
	src="https://cdn.jsdelivr.net/npm/jquery@3.6.3/dist/jquery.slim.min.js"></script>
<script
	src="https://cdn.jsdelivr.net/npm/popper.js@1.16.1/dist/umd/popper.min.js"></script>
<script
	src="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/js/bootstrap.bundle.min.js"></script>
<style>
body {
	margin: 20px;
	padding: 10px;
	display: flex;
	flex-direction: column;
	align-items: center;
	justify-content: center;
}

.head {
	width: 200px;
}

input {
	flex: 1;
	border-radius: 10px;
}

.form-group {
	width: 250px;
}

button {
	float: right;
	margin-bottom: 100px;
	margin: 5px;
}
</style>
</head>
<body>
	<section>
		<img alt="" src="images/airbnb.jpg">
	</section>
	<section class="header">
		<div class="icon">
			<h1>숙소 등록</h1>
		</div>
	</section>
	<section class=content>
		<form action="/exer/homeUploadController" method="POST">
			<div class="form-group">
				<label>가격</label> <input type="text" placeholder="296,800 / 박"
					name="price" id="price" class="form-control" required>
			</div>
			<div class="form-group">
				<label>이름</label> <input type="text"
					placeholder=" 시모다, Shizuoka, 일본" name="name" id="name"
					class="form-control" required>
			</div>
			<div class="form-group">
				<label>날짜</label> <input type="text" placeholder="3월 20일~25일"
					name="day" id="day" class="form-control" required>
			</div>
			<div class="form-group">
				<label>view</label> <input type="text" placeholder="바다 전망"
					name="view" id="view" class="form-control" required>
			</div>

			<button type="submit" class="btn btn-primary">등록</button>
		</form>
		<form action="/exer/homeController?action=select&cid=5">
			<button type="submit" class="btn btn-primary">홈으로</button>
		</form>
	</section>
</body>
</html>
```

</div>
</details><details>
<summary>insertReply.jsp</summary>
<div markdown="1">

```java

<%@page import="javax.print.attribute.HashPrintRequestAttributeSet"%>
<%@ page language="java" contentType="text/html; charset=UTF-8"
	pageEncoding="UTF-8"%>
<%
String id = (String) session.getAttribute("id");
String home_id = request.getParameter("home_id");
%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>airbnb</title>
<style type="text/css">
body {
	display: flex;
	flex-direction: column;
	justify-content: center;
	align-items: center;
}

div {
	display: flex;
	flex-direction: column;
	align-items: flex-end;
}

h1 {
	display: flex;
	justify-content: flex-start;
	align-items: flex-start;
	margin-bottom: 70px;
}

table {
	width: 900px;
	border: 1px solid #F2F2F2;
	border-radius: 20px;
	border-color: #F2F2F2;
	background-color: #F2F2F2;
	margin-bottom: 30px;
	padding: 10px;
}

button {
	background-color: #6690FF;
	border: none;
	padding: 5px;
	border-radius: 10px;
	margin-top: 10px;
}

tr {
	display: flex;
	justify-content: center;
	align-items: center;
}

th {
	font-size: 20px;
}

td {
	text-align: center;
}

a {
	color: white;
	text-decoration: none;
}

.add {
	width: 120px;
	height: 40px;
	margin-bottom: 10px;
	color: white;
	font-size: 20px;
}

form {
	display: flex;
}

.coment {
	width: 800px;
	height: 200px;
	border-radius: 9px;
	justify-content: flex-start;
	align-items: flex-start;
}

.star-rating {
	display: flex;
	flex-direction: row-reverse;
	font-size: 2.25rem;
	line-height: 2.5rem;
	justify-content: space-around;
	padding: 0 0.2em;
	text-align: center;
	width: 5em;
}

.star-rating input {
	display: none;
}

.star-rating label {
	-webkit-text-fill-color: transparent;
	/* Will override color (regardless of order) */
	-webkit-text-stroke-width: 2.3px;
	-webkit-text-stroke-color: #2b2a29;
	cursor: pointer;
}

.star-rating :checked ~ label {
	-webkit-text-fill-color: gold;
}

.star-rating label:hover, .star-rating label:hover ~ label {
	-webkit-text-fill-color: #fff58c;
}

.add:hover {
	cursor: pointer;
	background-color: #3350B7;
}
</style>
</head>
<body>
	<h1>후기</h1>
	<div>
		<form action="/exer/replyController?action=insert" method="post">
			<table>
				<tr>
					<td>후기를 작성해주세요</td>
				</tr>
				<tr>
					<td>
						<h3>
							<input type="text" style="display: none" name="user_id"
								value="<%=id%>"> <input type="text"
								style="display: none" name="home_id" value="<%=home_id%>">
							<input type="text" class="coment" name="content"
								required="required"
								style="background: #F2F2F2; border: 1px solid #747474">
						</h3>
					</td>
				</tr>
				<tr>
					<td>
						<div class="star-rating space-x-4 mx-auto">
							<input type="radio" id="5-stars" name="rating" value="5"
								v-model="ratings" /> <label for="5-stars" class="star pr-4">★</label>
							<input type="radio" id="4-stars" name="rating" value="4"
								v-model="ratings" /> <label for="4-stars" class="star">★</label>
							<input type="radio" id="3-stars" name="rating" value="3"
								v-model="ratings" /> <label for="3-stars" class="star">★</label>
							<input type="radio" id="2-stars" name="rating" value="2"
								v-model="ratings" /> <label for="2-stars" class="star">★</label>
							<input type="radio" id="1-star" name="rating" value="1"
								v-model="ratings" /> <label for="1-star" class="star">★</label>
						</div>
					</td>
				</tr>
				<tr>
					<td>
						<button type="submit" class=add>등록</button>
					</td>
				</tr>
			</table>
		</form>
	</div>
</body>
</html>

```

</div>
</details><details>
<summary>logout.jsp</summary>
<div markdown="1">

```java

<%@page import="java.io.PrintWriter"%>
<%@ page language="java" contentType="text/html; charset=UTF-8"
	pageEncoding="UTF-8"%>
<%
session.invalidate();
PrintWriter writer = response.getWriter();
writer.println("<script>alert('로그아웃 되었습니다'); location.href='http://localhost:8080/exer/homeController?action=search&cid=5';</script>");
writer.close();
%>
```

</div>
</details><details>
<summary>reply.jsp</summary>
<div markdown="1">

```java

<%@ page language="java" contentType="text/html; charset=UTF-8"
	pageEncoding="UTF-8"%>
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c"%>
<%
String id = (String) session.getAttribute("id");
String home_id = request.getParameter("home_id");
%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
<style type="text/css">
body {
	display: flex;
	flex-direction: column;
	justify-content: center;
	align-items: center;
}

div {
	display: flex;
	flex-direction: column;
	align-items: flex-end;
}

h1 {
	display: flex;
	justify-content: flex-start;
	align-items: flex-start;
	margin-bottom: 70px;
}

table {
	width: 900px;
	border: 1px solid #F2F2F2;
	border-radius: 20px;
	border-color: #F2F2F2;
	background-color: #F2F2F2;
	margin-bottom: 30px;
	padding: 10px;
	border: 1px solid #F2F2F2;
}

button {
	background-color: #6690FF;
	border: none;
	padding: 5px;
	border-radius: 10px;
}

tr {
	display: flex;
	justify-content: flex-start;
	align-items: flex-start;
}

th {
	font-size: 20px;
}

td {
	text-align: center;
}

.add, a {
	color: white;
	text-decoration: none;
}

.add {
	width: 100px;
	margin-bottom: 10px;
}

.star-ratings {
	margin-bottom: 40px;
	color: #aaa9a9;
	position: relative;
	unicode-bidi: bidi-override;
	width: max-content;
	-webkit-text-fill-color: transparent;
	-webkit-text-stroke-width: 1.3px;
	-webkit-text-stroke-color: #2b2a29;
	flex-direction: row;
	color: #aaa9a9;
}

.star-ratings-fill {
	color: #fff58c;
	padding: 0;
	position: absolute;
	z-index: 1;
	display: flex;
	flex-direction: row;
	top: 0;
	left: 0;
	overflow: hidden;
	-webkit-text-fill-color: gold;
}

.star-ratings-base {
	z-index: 0;
	padding: 0;
}
</style>
</head>
<body>

	<h1>후기</h1>
	<div>
		<c:forEach var="reply" items="${list}">
			<table>
				<tr>
					<td>${reply.user_id}</td>
				</tr>
				<tr>
					<td>${reply.date}</td>
				</tr>
				<tr>
					<td><h3>${reply.content}</h3></td>
				</tr>
				<tr>
					<td>
						<div class="star-ratings">
							<div class="star-ratings-fill space-x-2 text-lg"
								:style="{ width: ratingToPercent + '%' }">
								<c:if test="${reply.rating==5}">
									<span>★</span>
									<span>★</span>
									<span>★</span>
									<span>★</span>
									<span>★</span>
								</c:if>
								<c:if test="${reply.rating==4}">
									<span>★</span>
									<span>★</span>
									<span>★</span>
									<span>★</span>
								</c:if>
								<c:if test="${reply.rating==3}">
									<span>★</span>
									<span>★</span>
									<span>★</span>
								</c:if>
								<c:if test="${reply.rating==2}">
									<span>★</span>
									<span>★</span>
								</c:if>
								<c:if test="${reply.rating==1}">
									<span>★</span>
								</c:if>

							</div>
						</div>
					</td>
				</tr>
				<c:if test="${id eq reply.user_id}">
					<tr>
						<td><button>
								<a
									href="/exer/replyController?action=delete&cid=${reply.id}&user_id=${reply.user_id}&home_id=${reply.home_id}">delete</a>
							</button></td>
					</tr>
				</c:if>
			</table>
		</c:forEach>
		<form action="/exer/InsertReplyController" method="get">
			<input type="text" style="display: none" name="home_id"
				value="<%=home_id%>">
			<button type="submit" class=add>추가하기</button>
		</form>
		<button class=add>
			<a
				href="http://localhost:8080/exer/homeController?action=select&cid=5">home
			</a>
		</button>
	</div>
</body>
</html>
```

</div>
</details><details>
<summary>reservation.jsp</summary>
<div markdown="1">

```java

<%@ page language="java" contentType="text/html; charset=UTF-8"
	pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
<link rel="shortcut icon" sizes="76x76" type="image/x-icon"
        href="https://a0.muscache.com/airbnb/static/logotype_favicon-21cc8e6c6a2cca43f061d2dcabdf6e58.ico">
<!-- Latest compiled and minified CSS -->
<link rel="stylesheet"
	href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/css/bootstrap.min.css">

<!-- jQuery library -->
<script
	src="https://cdn.jsdelivr.net/npm/jquery@3.6.3/dist/jquery.slim.min.js"></script>

<!-- Popper JS -->
<script
	src="https://cdn.jsdelivr.net/npm/popper.js@1.16.1/dist/umd/popper.min.js"></script>

<!-- Latest compiled JavaScript -->
<script
	src="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/js/bootstrap.bundle.min.js"></script>
<style type="text/css">
* {
}

body {
height: 100vh;
	display: flex;
	flex-direction: column;
	align-items: center;
	justify-content: center;
}
a{
	margin: 60px;

}
</style>
</head>
<body>
	<img alt="" src="images/airbnbmark.png">
	<h1> 예약이 확정되었습니다.</h1>
	<h2>행복한 여행 되십시오.</h2>
	<a href="http://localhost:8080/exer/homeController?action=select"><button type="submit" class="btn btn-primary">Home</button></a>
</body>
</html>

```

</div>
</details><details>
<summary>signIn.jsp</summary>
<div markdown="1">

```java

<%@page import="java.io.PrintWriter"%>
<%@page import="com.airbnb.service.UserService"%>
<%@page import="com.airbnb.dto.UserDTO"%>
<%@ page errorPage="errorPage.jsp"%>
<%@ page language="java" contentType="text/html; charset=UTF-8"
	pageEncoding="UTF-8"%>
<%
String id = request.getParameter("id");
String password = request.getParameter("password");
UserService userService = new UserService();

UserDTO responseDTO = userService.selectByUserId(id, password);
String dbId = responseDTO.getId();
String dbPwd = responseDTO.getPassword();

if (id != null && password != null) {
	if (id.equals(dbId) && password.equals(dbPwd)) {
		session.setAttribute("id", id);
		session.setAttribute("password", password);
		PrintWriter writer = response.getWriter();
		writer.println("<script>alert('로그인 되었습니다'); location.href='http://localhost:8080/exer/homeController?action=select&cid=5';</script>");	
		writer.close();
		response.sendRedirect("airbnbHomeLogin.jsp");
	} else {
		PrintWriter writer = response.getWriter();
		writer.println("<script>alert('아이디,비밀번호가 일치하지 않습니다 확인해주세요'); location.href='/exer/UserSignInController';</script>");	
		writer.close();
	}
}
		
%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>airbnb</title>
<link rel="shortcut icon" sizes="76x76" type="image/x-icon"
	href="https://a0.muscache.com/airbnb/static/logotype_favicon-21cc8e6c6a2cca43f061d2dcabdf6e58.ico">
<!-- Latest compiled and minified CSS -->
<link rel="stylesheet"
	href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/css/bootstrap.min.css">

<!-- jQuery library -->
<script
	src="https://cdn.jsdelivr.net/npm/jquery@3.6.3/dist/jquery.slim.min.js"></script>

<!-- Popper JS -->
<script
	src="https://cdn.jsdelivr.net/npm/popper.js@1.16.1/dist/umd/popper.min.js"></script>

<!-- Latest compiled JavaScript -->
<script
	src="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/js/bootstrap.bundle.min.js"></script>
<style>
body {
	height: 100vh;
	padding: 10px;
	display: flex;
	flex-direction: column;
	align-items: center;
	justify-content: center;
}

.head {
	width: 200px;
}

input {
	flex: 1;
	border-radius: 10px;
}

.form-group {
	width: 250px;
}

button {
	float: right;
	margin: 1px;
	margin-bottom: 150px;
}
</style>

</head>
<body>
	<!-- 
	signin.html 요청을 하면 화면을 그리는 담당
	1.요청
	form 태그중 method 속성, action 속성에 대해 알아보고 
	name 값과 password 값을 보낼 수 있는 화면을 구성하시오. 
	
	2. 버튼을 누르면 연산 처리를 할 서블릿 객체를 만들어 주세요.
		method 방식은 post
		서버 콘솔창에 넘겨받은 데이터를 출력하시오
	-->
	<section>
		<img alt="" src="images/airbnb.jpg">
	</section>
	<section class="header">
		<div class="icon">
			<h1>Login</h1>
		</div>
	</section>
	<section class=content>
		<form action="/exer/signin.jsp" method="POST">
			<div class="form-group">
				<input type="text" placeholder=id name="id" id="id"
					class="form-control" required>
			</div>
			<div class="form-group">
				<input type="password" placeholder=pw name="password" id="password"
					class="form-control" required>
			</div>
			<a href="/exer/usercontroller"><button type="submit"
					class="btn btn-primary">로그인</button></a> <a href="/exer/signup.jsp"><button
					type="button" class="btn btn-primary" style="text-color: white">
					회원가입</button></a>
		</form>
	</section>
	<%-- 세션 클래스에 사용자 이름이 저장되어 있으면 로그인 상태를 유지합니다. --%>
	<% if(session.getAttribute("id")!=null){ %>


	<%}%>
</body>
</html>
```

</div>
</details><details>
<summary>signUp.jsp</summary>
<div markdown="1">

```java

<%@ page language="java" contentType="text/html; charset=UTF-8"
	pageEncoding="UTF-8"%>
<%@ page errorPage="errorPage.jsp"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>airbnb</title>
<link rel="shortcut icon" sizes="76x76" type="image/x-icon"
	href="https://a0.muscache.com/airbnb/static/logotype_favicon-21cc8e6c6a2cca43f061d2dcabdf6e58.ico">
<link rel="stylesheet"
	href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/css/bootstrap.min.css">

<script
	src="https://cdn.jsdelivr.net/npm/jquery@3.6.3/dist/jquery.slim.min.js"></script>

<script
	src="https://cdn.jsdelivr.net/npm/popper.js@1.16.1/dist/umd/popper.min.js"></script>

<script
	src="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/js/bootstrap.bundle.min.js"></script>
<style>
body {
	margin: 20px;
	height: 100vh;
	padding: 10px;
	display: flex;
	flex-direction: column;
	align-items: center;
	justify-content: center;
}

.head {
	width: 200px;
}

input {
	flex: 1;
	border-radius: 10px;
}

.form-group {
	width: 250px;
}

button {
	float: right;
	margin-bottom: 100px;
}
</style>
</head>
<body>
	<section>
		<img alt="" src="images/airbnb.jpg">
	</section>
	<section class="header">
		<div class="icon">
			<h1>회원가입</h1>
		</div>
	</section>
	<section class=content>
		<form action="/exer/usersignupcontroller" method="POST">
			<div class="form-group">
				<label>아이디</label> <input type="text" placeholder=id name="id"
					id="id" class="form-control" required>
			</div>
			<div class="form-group">
				<label>비밀번호</label> <input type="password" placeholder="password"
					name="password" id="password" class="form-control" required>
			</div>
			<div class="form-group">
				<label>전화번호</label> <input type="tel" placeholder="tel" name="tel"
					id="tel" class="form-control" required>
			</div>
			<div class="form-group">
				<label>이메일</label> <input type="email" placeholder=email
					name="email" id="email" class="form-control" required>
			</div>
			<button type="submit" class="btn btn-primary">회원가입</button>
		</form>
	</section>
</body>
</html>

```

</div>
</details><details>
<summary>userInfo.jsp</summary>
<div markdown="1">

```java

<%@ page language="java" contentType="text/html; charset=UTF-8"
	pageEncoding="UTF-8"%>
<%@ page errorPage="errorPage.jsp"%>

<%
	// 세션을 꺼내는 방법 확인
	String id = (String)session.getAttribute("id");
	if(id==null){
		response.sendRedirect("signin.jsp");
	}
%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>airbnb</title>
<link rel="shortcut icon" sizes="76x76" type="image/x-icon"
	href="https://a0.muscache.com/airbnb/static/logotype_favicon-21cc8e6c6a2cca43f061d2dcabdf6e58.ico">
<link rel="stylesheet"
	href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/css/bootstrap.min.css">
<script
	src="https://cdn.jsdelivr.net/npm/jquery@3.6.3/dist/jquery.slim.min.js"></script>
<script
	src="https://cdn.jsdelivr.net/npm/popper.js@1.16.1/dist/umd/popper.min.js"></script>
<script
	src="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/js/bootstrap.bundle.min.js"></script>
<style>
body {
	display: flex;
	flex-direction: column;
	justify-content: center;
	align-items: center;
}

h1 {
	flex: 1;
	margin-top: 250px;
	margin-bottom: 50px;
}

form {
	flex: 1;
}

button {
	margin: 10px;
	width: 150px;
}
</style>

</head>
<body>
	<h1>
		반갑습니다 <br>
		<%= id %>
		님
	</h1>
	<form action="/exer/UserEditorController">
		<button type="submit" class="btn btn-primary">정보수정</button>
	</form>
	<form action="/exer/homeUploadController">
		<button type="submit" class="btn btn-primary">숙소등록</button>
	</form>
	<form action="/exer/UserLogoutController">
		<button type="submit" class="btn btn-primary">Logout</button>
	</form>
	<form
		action="http://localhost:8080/exer/homeController?action=select&cid=5">
		<button type="submit" class="btn btn-primary">Home</button>
	</form>
</body>
</html>

```

</div>
</details>