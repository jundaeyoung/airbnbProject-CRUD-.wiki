<details>
<summary>ComentCounterController</summary>
<div markdown="1">

```java

package com.airbnb.controller;

import java.io.IOException; 
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import com.airbnb.dto.ReplyDTO;
import com.airbnb.dto.UserDTO;
import com.airbnb.service.ComentService;

@WebServlet("/coment")
public class ComentCounterController extends HttpServlet {
	private static final long serialVersionUID = 1L;
	private ComentService comentService;

	public ComentCounterController() {
		comentService = new ComentService();
	}

	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		response.getWriter().append("Served at: ").append(request.getContextPath());
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		doGet(request, response);
		request.setCharacterEncoding("UTF-8");
		String home_id = request.getParameter("home_id");
		ReplyDTO responseDTO = comentService.comentCount(Integer.parseInt(home_id));
		response.sendRedirect("/exer/airbnbHomeLogin.jsp");
	}

}

```

</div>
</details><details>
<summary>ErrorController</summary>
<div markdown="1">

```java

package com.airbnb.controller;

import java.io.IOException;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

@WebServlet("/ErrorController")
public class ErrorController extends HttpServlet {
	private static final long serialVersionUID = 1L;
       
    public ErrorController() {
        super();
    }

	protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		response.sendRedirect("error.jsp");

	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
	}

}

```

</div>
</details>
<details>
<summary>ErrorPageController</summary>
<div markdown="1">

```java

package com.airbnb.controller;

import java.io.IOException;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

@WebServlet("/ErrorPageController")
public class ErrorPageController extends HttpServlet {
	private static final long serialVersionUID = 1L;
       
    public ErrorPageController() {
        super();
    }

	protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		response.sendRedirect("/exer/errorPage.jsp");
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
	}

}


```

</div>
</details><details>
<summary>HomeController</summary>
<div markdown="1">

```java

package com.airbnb.controller;

import java.io.IOException;
import java.util.ArrayList;

import javax.servlet.RequestDispatcher;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import javax.servlet.http.HttpSession;

import com.airbnb.dao.HomeDAO;
import com.airbnb.dto.HomeDTO;
import com.airbnb.utils.DBHelper;

@WebServlet("/homeController")
public class HomeController extends HttpServlet {
	private static final long serialVersionUID = 1L;
	private HomeDAO dao;

	@Override
	public void init() throws ServletException {
		DBHelper dbHelper = new DBHelper();
		dbHelper.getConnection();
	}

	public HomeController() {
		dao = new HomeDAO();
	}

	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		HomeDAO dao = new HomeDAO();
		request.setCharacterEncoding("UTF-8");
		HttpSession session = request.getSession();
		String action = request.getParameter("action");
		String home_id = request.getParameter("id");
		if ("search".equals(action)) {
			ArrayList<HomeDTO> resultlist = dao.select();
//			request.setAttribute("home_id", home_id);
			request.setAttribute("list", resultlist);
			RequestDispatcher dispatcher = request.getRequestDispatcher("airbnbHome.jsp");
			dispatcher.forward(request, response);
		} else {
			ArrayList<HomeDTO> resultlist = dao.select();
//			request.setAttribute("home_id", home_id);
			request.setAttribute("list", resultlist);
			RequestDispatcher dispatcher = request.getRequestDispatcher("airbnbHomeLogin.jsp");
			dispatcher.forward(request, response);

		}
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
	}

}


```

</div>
</details><details>
<summary>HomeInfoController</summary>
<div markdown="1">

```java
 package com.airbnb.controller;

import java.io.IOException; 

import javax.servlet.RequestDispatcher;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import com.airbnb.dao.HomeInfoDAO;
import com.airbnb.dto.HomeInfoDTO;
import com.airbnb.service.HomeInfoService;

@WebServlet("/homeInfoController")
public class HomeInfoController extends HttpServlet {
	private static final long serialVersionUID = 1L;
	private HomeInfoService homeInfoService;

	public HomeInfoController() {
		homeInfoService = new HomeInfoService();
	}

	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		HomeInfoDAO dao = new HomeInfoDAO();
		request.setCharacterEncoding("UTF-8");
		String action = request.getParameter("action");
		String home_id = request.getParameter("id");
		System.out.println(home_id);
		if ("delete".equals(action)) {

		} else {

			HomeInfoDTO responseDTO = dao.select(Integer.parseInt(home_id));
			request.setAttribute("action", action);
			request.setAttribute("home_id", home_id);
			RequestDispatcher dispatcher = request.getRequestDispatcher("homeInfo.jsp");
			dispatcher.forward(request, response);
		}

	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {

	}

}
 class HomeInfoController extends HttpServlet {
	private static final long serialVersionUID = 1L;
	private HomeInfoService homeInfoService;

	public HomeInfoController() {
		homeInfoService = new HomeInfoService();
	}

	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		HomeInfoDAO dao = new HomeInfoDAO();
		request.setCharacterEncoding("UTF-8");
		String action = request.getParameter("action");
		String home_id = request.getParameter("id");
		System.out.println(home_id);
		if ("delete".equals(action)) {

		} else {

			HomeInfoDTO responseDTO = dao.select(Integer.parseInt(home_id));
			request.setAttribute("action", action);
			request.setAttribute("home_id", home_id);
			RequestDispatcher dispatcher = request.getRequestDispatcher("homeInfo.jsp");
			dispatcher.forward(request, response);
		}

	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {

	}

}


```

</div>
</details><details>
<summary>HomeInfoUploadController</summary>
<div markdown="1">

```java
package com.airbnb.controller;

import java.io.IOException;
import java.io.PrintWriter;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import com.airbnb.service.HomeInfoUploadService;
import com.airbnb.service.HomeUploadService;

@WebServlet("/HomeInfoUploadController")
public class HomeInfoUploadController extends HttpServlet {
	private static final long serialVersionUID = 1L;
	private HomeInfoUploadService homeInfoUploadService;
	
	public HomeInfoUploadController() {
		homeInfoUploadService = new HomeInfoUploadService();
	}

	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		request.setCharacterEncoding("UTF-8");
		String title = request.getParameter("title");
		String location = request.getParameter("location");
		String image1 = request.getParameter("image1");
		String image2 = request.getParameter("image2");
		String image3 = request.getParameter("image3");
		String image4 = request.getParameter("image4");
		String image5 = request.getParameter("image5");
		String host = request.getParameter("host");
		String info = request.getParameter("info");
		String sideimage1 = request.getParameter("sideimage1");
		String sideInfo1 = request.getParameter("sideInfo1");
		String sideInfo1_1 = request.getParameter("sideInfo1_1");
		String sideimage2 = request.getParameter("sideimage2");
		String sideInfo2 = request.getParameter("sideInfo2");
		String sideInfo2_1 = request.getParameter("sideInfo2_1");
		String sideimage3 = request.getParameter("sideimage3");
		String sideInfo3 = request.getParameter("sideInfo3");
		String sideInfo3_1 = request.getParameter("sideInfo3_1");
		String home_id = request.getParameter("home_id");
		System.out.println("title:"+title);
		int insertDTO = homeInfoUploadService.insertByHomeInfo(
				title, 
				location, 
				image1, 
				image2, 
				image3, 
				image4, 
				image5, 
				host, 
				info, 
				sideimage1, 
				sideInfo1, 
				sideInfo1_1, 
				sideimage2, 
				sideInfo2, 
				sideInfo2_1, 
				sideimage3, 
				sideInfo3, 
				sideInfo3_1,
				Integer.parseInt(home_id)
		);
		System.out.println(insertDTO);
		if (insertDTO == 0) {
			response.setContentType("text/html; charset=UTF-8");
			PrintWriter writer = response.getWriter();
			writer.println("<script>alert('숙소 등록에 실패하였습니다.'); location.href='/exer/index.jsp';</script>");
			writer.close();
		} else {
			response.setContentType("text/html; charset=UTF-8");
			PrintWriter writer = response.getWriter();
			writer.println(
					"<script>alert('숙소가 등록되었습니다.'); location.href='http://localhost:8080/exer/homeController?action=select&cid=5';</script>");
			writer.close();
		}
	}

}



```

</div>
</details><details>
<summary>homeUploadController</summary>
<div markdown="1">

```java

package com.airbnb.controller;

import java.io.IOException;
import java.io.PrintWriter;

import javax.servlet.RequestDispatcher;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import com.airbnb.service.HomeUploadService;

@WebServlet("/homeUploadController")
public class HomeUploadController extends HttpServlet {
	private static final long serialVersionUID = 1L;
	private HomeUploadService homeUploadService;

	public HomeUploadController() {
		homeUploadService = new HomeUploadService();
	}

	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		response.sendRedirect("/exer/homeUpload.jsp");
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		request.setCharacterEncoding("UTF-8");
		String price = request.getParameter("price");
		String name = request.getParameter("name");
		String day = request.getParameter("day");
		String view = request.getParameter("view");
		String id = request.getParameter("id");
		System.out.println("price" + price);
		System.out.println("name" + name);
		System.out.println("day" + day);
		System.out.println("view" + view);
		System.out.println("id" + id);
		int insertDTO = homeUploadService.insertByHome(price, name, day, view);
		System.out.println(insertDTO + "2222222222222222222222222");

		if (insertDTO == 0) {
			response.setContentType("text/html; charset=UTF-8");
			PrintWriter writer = response.getWriter();
			writer.println("<script>alert('숙소 등록에 실패하였습니다.'); location.href='/exer/index.jsp';</script>");
			writer.close();
		} else {

			request.setAttribute("insertDTO", insertDTO);

			System.out.println((int) request.getAttribute("insertDTO"));
			RequestDispatcher dispatcher = request.getRequestDispatcher("homeInfoUpload.jsp");
			dispatcher.forward(request, response);

			// 웹 브라우저에 와서 URI - 요청
//			response.sendRedirect("/exer/homeInfoUpload.jsp");

//			response.setContentType("text/html; charset=UTF-8");
//			PrintWriter writer = response.getWriter();
//			writer.println(
//					"<script>alert('숙소가 등록되었습니다.'); location.href='/exer/homeInfoUpload.jsp';</script>");
//			writer.close();
		}
	}

}



```

</div>
</details><details>
<summary>InsertReplyController</summary>
<div markdown="1">

```java

package com.airbnb.controller;

import java.io.IOException;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

@WebServlet("/InsertReplyController")
public class InsertReplyController extends HttpServlet {
	private static final long serialVersionUID = 1L;

	public InsertReplyController() {
		super();
	}

	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		String home_id = request.getParameter("home_id");
		System.out.println(home_id);
		response.sendRedirect("insertReply.jsp?home_id=" + home_id + "");
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
	}

}


```

</div>
</details><details>
<summary>ReplyController</summary>
<div markdown="1">

```java

package com.airbnb.controller;

import java.io.IOException; 
import java.io.PrintWriter;
import java.util.ArrayList;

import javax.servlet.RequestDispatcher;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import com.airbnb.dao.ReplyDAO;
import com.airbnb.dto.ReplyDTO;
import com.airbnb.utils.DBHelper;


@WebServlet("/replyController")
public class ReplyController extends HttpServlet {
	private static final long serialVersionUID = 1L;

	@Override
	public void init() throws ServletException {
		DBHelper dbHelper = new DBHelper();
		dbHelper.getConnection(); // DB 연결
	}

	public ReplyController() {
		super();
	}

	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		ReplyDAO dao = new ReplyDAO();
		String home_id = request.getParameter("home_id");
		String action = request.getParameter("action");
		request.setAttribute("home_id", home_id);
		System.out.println("home_iddff" + home_id);
		if ("delete".equals(action)) {
			String user_id = request.getParameter("user_id");
			String cid = request.getParameter("cid");
			System.out.println("user_id" + user_id);
			System.out.println("cid"+cid);
			dao.delete(user_id,Integer.parseInt(cid));
			ArrayList<ReplyDTO> resultlist = dao.select(Integer.parseInt(home_id));
			request.setAttribute("list", resultlist);
			RequestDispatcher dispatcher = request.getRequestDispatcher("reply.jsp");
			dispatcher.forward(request, response);
		} else{
			ArrayList<ReplyDTO> resultlist = dao.select(Integer.parseInt(home_id));
			request.setAttribute("list", resultlist);
			RequestDispatcher dispatcher = request.getRequestDispatcher("reply.jsp");
			dispatcher.forward(request, response);
		}
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		ReplyDAO replyDAO = new ReplyDAO();
		request.setCharacterEncoding("UTF-8");
		String action = request.getParameter("action");
		int responseCount = 0;
		String user_id = request.getParameter("user_id");
		String home_id = request.getParameter("home_id");
		System.out.println("여기는 replyController doPost"+home_id);
		
		String content = request.getParameter("content");
		String date = request.getParameter("date");
		String rating = request.getParameter("rating");
		if(action.equals("update")) {
			String id = request.getParameter("id");
			responseCount = replyDAO.update(Integer.parseInt(id),user_id, Integer.parseInt(home_id),content);
		}else if(action.equals("insert")) {
			responseCount = replyDAO.insert(user_id,Integer.parseInt(home_id), content , Integer.parseInt(rating));	
			ArrayList<ReplyDTO> resultlist = replyDAO.select(Integer.parseInt(home_id));
			request.setAttribute("list", resultlist);
			RequestDispatcher dispatcher = request.getRequestDispatcher("reply.jsp");
			dispatcher.forward(request, response);
		}
		response.setCharacterEncoding("UTF-8");
		response.setContentType("text/plain");
		PrintWriter out = response.getWriter();
		out.print("저장된 갯수 확인 : " + responseCount);
	
	}

}


```

</div>
</details><details>
<summary>ReservationController</summary>
<div markdown="1">

```java

package com.airbnb.controller;

import java.io.IOException;
import java.io.PrintWriter;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import com.airbnb.dto.UserDTO;
import com.airbnb.service.ReservationService;
import com.airbnb.service.UserService;

@WebServlet("/reservationController")
public class ReservationController extends HttpServlet {
	private static final long serialVersionUID = 1L;
	private ReservationService homeService;

	public ReservationController() {
		homeService = new ReservationService();
	}

	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		request.setCharacterEncoding("UTF-8");
		String start_date = request.getParameter("start_date");
		String end_date = request.getParameter("end_date");
		String personNumber = request.getParameter("personNumber");
		String user_id = request.getParameter("id");
		String home_id = request.getParameter("home_id");

		System.out.println("start_date : " + start_date);
		System.out.println("end_date : " + end_date);
		System.out.println("personNumber : " + personNumber);
		System.out.println("user_id : " + user_id);
		System.out.println("home_id : " + home_id);
//		// 다른곳으로 한번 더 돌림
		int insertDTO = homeService.insertByReservation(start_date, end_date, Integer.parseInt(personNumber), user_id,
				Integer.parseInt(home_id));
		System.out.println("insertDTO" + insertDTO);
		if (insertDTO == 0) {
			response.setContentType("text/html; charset=UTF-8");
			PrintWriter writer = response.getWriter();
			writer.println("<script>alert('예약에 실패하였습니다.'); location.href='http://localhost:8080/exer/homeController?action=select&cid=5';</script>");
			writer.close();
		} else {
			response.sendRedirect("/exer/reservation.jsp");
		}
	}
}


```

</div>
</details><details>
<summary>SearchController</summary>
<div markdown="1">

```java

package com.airbnb.controller;

import java.io.IOException;
import java.util.ArrayList;

import javax.servlet.RequestDispatcher;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import javax.servlet.http.HttpSession;
import javax.websocket.Session;

import com.airbnb.dao.HomeDAO;
import com.airbnb.dto.HomeDTO;

/**
 * Servlet implementation class UserController
 */
@WebServlet("/searchcontroller")
public class SearchController extends HttpServlet {
	private static final long serialVersionUID = 1L;

	public SearchController() {
		super();
	}

	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		HomeDAO dao = new HomeDAO();
		request.setCharacterEncoding("UTF-8");
		HttpSession session = request.getSession();
		String action = request.getParameter("action");
		String search = request.getParameter("search");
		System.out.println("search : " + search);
		if("delete".equals(action)) {
		}else {
			
		ArrayList<HomeDTO> resultlist = dao.search(search);
		System.out.println(resultlist+"resultliset");
		request.setAttribute("list", resultlist);
		RequestDispatcher dispatcher = request.getRequestDispatcher("airbnbHomeLogin.jsp");
		dispatcher.forward(request, response);
		}
//		if(request.getSession().getAttribute("id").equals("jdy1787") && request.getSession().getAttribute("password").equals("1234")) {
//		}else {
//			response.sendRedirect("airbnbHome.jsp");
//			
//		}
	}

}


```

</div>
</details><details>
<summary>UserController</summary>
<div markdown="1">

```java

package com.airbnb.controller;

import java.io.IOException;
import java.io.PrintWriter;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import com.airbnb.dto.UserDTO;
import com.airbnb.service.UserService;

/**
 * Servlet implementation class UserController
 */
@WebServlet("/usercontroller")
public class UserController extends HttpServlet {
	private static final long serialVersionUID = 1L;
	private UserService userService;

	public UserController() {
		userService = new UserService();
	}

	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		request.setCharacterEncoding("UTF-8");
		String id = request.getParameter("id");
		String password = request.getParameter("password");
		UserDTO responseDTO = userService.selectByUserId(id, password);


		if (responseDTO.getId() != null) {
			response.sendRedirect("/exer/airbnbHomeLogin.jsp");
		}else{
			
		}
	}

}

```

</div>
</details>
<details>
<summary>UserEditorController</summary>
<div markdown="1">

```java

package com.airbnb.controller;

import java.io.IOException;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

@WebServlet("/UserEditorController")
public class UserEditorController extends HttpServlet {
	private static final long serialVersionUID = 1L;

	public UserEditorController() {
		super();
	}

	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		response.sendRedirect("/exer/edite.jsp");
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
	}

}


```

</div>
</details><details>
<summary>UserInfoController</summary>
<div markdown="1">

```java

package com.airbnb.controller;

import java.io.IOException;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

@WebServlet("/UserInfoController")
public class UserInfoController extends HttpServlet {
	private static final long serialVersionUID = 1L;
       
    public UserInfoController() {
        super();
    }

	protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		response.sendRedirect("/exer/userInfo.jsp");
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
	}

}


```

</div>
</details><details>
<summary>UserLogoutController</summary>
<div markdown="1">

```java

package com.airbnb.controller;

import java.io.IOException;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

@WebServlet("/UserLogoutController")
public class UserLogoutController extends HttpServlet {
	private static final long serialVersionUID = 1L;

	public UserLogoutController() {
		super();
	}

	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		response.sendRedirect("/exer/logout.jsp");
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
	}

}


```

</div>
</details><details>
<summary>UserSignInController</summary>
<div markdown="1">

```java

package com.airbnb.controller;

import java.io.IOException;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

@WebServlet("/UserSignInController")
public class UserSignInController extends HttpServlet {
	private static final long serialVersionUID = 1L;
       
    public UserSignInController() {
        super();
    }

	protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		response.sendRedirect("signin.jsp");
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
	}

}


```

</div>
</details><details>
<summary>UserSignUpController </summary>
<div markdown="1">

```java

package com.airbnb.controller;

import java.io.IOException;
import java.io.PrintWriter;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import com.airbnb.dto.UserDTO;
import com.airbnb.service.UserService;

/**
 * Servlet implementation class UserController
 */
@WebServlet("/usersignupcontroller")
public class UserSignUpController extends HttpServlet {
	private static final long serialVersionUID = 1L;
	private UserService userService;

	public UserSignUpController() {
		userService = new UserService();
	}

	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		request.setCharacterEncoding("UTF-8");
		String id = request.getParameter("id");
		String password = request.getParameter("password");
		String tel = request.getParameter("tel");
		String email = request.getParameter("email");
		UserDTO responseDTO = userService.selectByUserId(id, password);

		System.out.println("id : " + id);
		System.out.println("password : " + password);
		System.out.println("tel : " + tel);
		System.out.println("email : " + email);
		// 다른곳으로 한번 더 돌림

		int insertDTO = userService.insertByUser(id, password, tel, email);
		System.out.println("insertDTO" + insertDTO);
		if (insertDTO == 0) {
			response.setContentType("text/html; charset=UTF-8");
			PrintWriter writer = response.getWriter();
			writer.println("<script>alert('이미 회원가입된 아이디입니다.'); location.href='/exer/signin.jsp';</script>");	
			writer.close();
		} else {
			response.setContentType("text/html; charset=UTF-8");
			PrintWriter writer = response.getWriter();
			writer.println("<script>alert('회원가입 되었습니다.'); location.href='/exer/signin.jsp';</script>");	
			writer.close();
			response.sendRedirect("/exer/signin.jsp");
		}
	}
}


```

</div>
</details><details>
<summary>UserUpdateController </summary>
<div markdown="1">

```java

package com.airbnb.controller;

import java.io.IOException;
import java.io.PrintWriter;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import com.airbnb.dto.UserDTO;
import com.airbnb.service.UserService;

/**
 * Servlet implementation class UserController
 */
@WebServlet("/userupdatecontroller")
public class UserUpdateController extends HttpServlet {
	private static final long serialVersionUID = 1L;
	private UserService userService;

	public UserUpdateController() {
		userService = new UserService();
	}

	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		request.setCharacterEncoding("UTF-8");
		String id = request.getParameter("id");
		String password = request.getParameter("password");
		String tel = request.getParameter("tel");
		String email = request.getParameter("email");
		UserDTO responseDTO = userService.selectByUserId((String) request.getSession().getAttribute("id"));
		String targetId = responseDTO.getId();

		System.out.println("id : " + id);
		System.out.println("password : " + password);
		System.out.println("tel : " + tel);
		System.out.println("email : " + email);
		System.out.println("targetId : " + targetId);
		// 다른곳으로 한번 더 돌림

		int updateDTO = userService.updateByUser(id, password, tel, email,targetId);
			System.out.println("updateDTO : " + updateDTO);
			if(updateDTO == 0) {
				response.setContentType("text/html; charset=UTF-8");
				PrintWriter writer = response.getWriter();
				writer.println("<script>alert('정보수정이 실패하였습니다.'); location.href='/exer/edite.jsp';</script>");
				writer.close();
			}else {
				response.setContentType("text/html; charset=UTF-8");
				PrintWriter writer = response.getWriter();
				writer.println("<script>alert('정보수정이 성공하였습니다.'); location.href='http://localhost:8080/exer/homeController?action=select&cid=5';</script>");
				writer.close();
			}
		}
	}



```

</div>
</details>