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
<summary>접기/펼치기</summary>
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


```

</div>
</details><details>
<summary>접기/펼치기</summary>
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


```

</div>
</details><details>
<summary>접기/펼치기</summary>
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
</details>