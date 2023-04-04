<details>
<summary>HomeDAO </summary>
<div markdown="1">

```java

package com.airbnb.dao;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.ArrayList;

import javax.websocket.Session;

import com.airbnb.dto.HomeDTO;
import com.airbnb.utils.DBHelper;

public class HomeDAO implements IHomeDAO {

	private Connection conn;
	private DBHelper dbHelper;

	public HomeDAO() {
		dbHelper = new DBHelper();
		conn = dbHelper.getConnection();
	}

	@Override
	public ArrayList<HomeDTO> select() {
		ArrayList<HomeDTO> list = new ArrayList<>();

		String strQry = " SELECT * FROM home ";
		PreparedStatement pstmt = null;
		ResultSet rs = null;

		try {
			pstmt = conn.prepareStatement(strQry);
			rs = pstmt.executeQuery();
			while (rs.next()) {
				int id = rs.getInt("id");
				String price = rs.getString("price");
				String name = rs.getString("name");
				String day = rs.getString("day");
				String view = rs.getString("view");
				HomeDTO dto = new HomeDTO(id, price, name, day, view);
				list.add(dto);
			}
		} catch (SQLException e) {
			e.printStackTrace();
		} finally {
			try {
				pstmt.close();
			} catch (SQLException e) {
				e.printStackTrace();
			}
		}
		return list;
	}

	@Override
	public ArrayList<HomeDTO> search(String search) {
		ArrayList<HomeDTO> list = new ArrayList<>();

		String strQry = " SELECT * FROM home WHERE name like ?  ";
		PreparedStatement pstmt = null;
		ResultSet rs = null;

		try {
			pstmt = conn.prepareStatement(strQry);
			pstmt.setString(1, "%" + search + "%");
			rs = pstmt.executeQuery();
			while (rs.next()) {
				int id = rs.getInt("id");
				String price = rs.getString("price");
				String name = rs.getString("name");
				String day = rs.getString("day");
				String view = rs.getString("view");
				HomeDTO dto = new HomeDTO(id, price, name, day, view);
				System.out.println(list);
				list.add(dto);
			}
		} catch (SQLException e) {
			e.printStackTrace();
		} finally {
			try {
				pstmt.close();
			} catch (SQLException e) {
				e.printStackTrace();
			}
		}
		return list;
	}

	@Override
	public int insert(String price, String name, String day, String view) {
		int resultRow = 0;
		int homeUpdateId = 0;
		PreparedStatement pstmt = null;
		String sql = " INSERT INTO home(price,name,day,view) " + " VALUES " + "	(?,?,?,?) ";
		try {
			pstmt = conn.prepareStatement(sql);
			pstmt.setString(1, price);
			pstmt.setString(2, name);
			pstmt.setString(3, day);
			pstmt.setString(4, view);
			resultRow = pstmt.executeUpdate();
			HomeDTO resultDTO = select(price, name, day, view);
			System.out.println(price);
			System.out.println(name);
			System.out.println(day);
			System.out.println(view);
			System.out.println(resultDTO.getId());
			homeUpdateId=resultDTO.getId();
			
			
		} catch (SQLException e) {
			System.out.println("여기서 오류");
			e.printStackTrace();
		} finally {
			try {
				pstmt.close();
			} catch (SQLException e) {
				e.printStackTrace();
			}
		}
		return homeUpdateId;
	}

	@Override
	public HomeDTO select(String price, String name, String day, String view) {

		String strQry = " SELECT id FROM home " + " WHERE price= ? AND name= ? AND day= ? AND view= ? ";
		PreparedStatement pstmt = null;
		ResultSet rs = null;
		HomeDTO homeDTO = null;
		homeDTO = new HomeDTO();
		try {
			pstmt = conn.prepareStatement(strQry);
			pstmt.setString(1, price);
			pstmt.setString(2, name);
			pstmt.setString(3, day);
			pstmt.setString(4, view);
			rs = pstmt.executeQuery();

			while (rs.next()) {
				homeDTO.setId(rs.getInt("id"));
			}
		} catch (SQLException e) {
			e.printStackTrace();
		} finally {
			try {
				pstmt.close();
			} catch (SQLException e) {
				e.printStackTrace();
			}
		}
		return homeDTO;

	}

}


```

</div>
</details><details>
<summary>IHomeDAO</summary>
<div markdown="1">

```java

package com.airbnb.dao;

import java.util.ArrayList;

import com.airbnb.dto.HomeDTO;


public interface IHomeDAO {
	ArrayList<HomeDTO> select();
	
	ArrayList<HomeDTO> search(String search);
	
	int insert(String price, String name, String day, String view);
	
	HomeDTO select(String price, String name, String day, String view);
}


```

</div>
</details><details>
<summary>HomeInfoDAO</summary>
<div markdown="1">

```java

package com.airbnb.dao;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.ArrayList;

import com.airbnb.dto.HomeDTO;
import com.airbnb.dto.HomeInfoDTO;
import com.airbnb.utils.DBHelper;

public class HomeInfoDAO implements IHomeInfoDAO {

	private Connection conn;
	private DBHelper dbHelper;
	
	
	public HomeInfoDAO() {
		dbHelper = new DBHelper();
		conn= dbHelper.getConnection();
	}

	@Override
	public HomeInfoDTO select(int home_id) {
		HomeInfoDTO homeInfoDTO = null;
		homeInfoDTO = new HomeInfoDTO(); 
		
		String strQry = " SELECT * FROM homeinfo  "
				+ " WHERE home_id =  ?  ";
		
		PreparedStatement pstmt = null;
		ResultSet rs = null;
		
		try {
			pstmt = conn.prepareStatement(strQry);
			pstmt.setInt(1, home_id);
			rs = pstmt.executeQuery();
			while(rs.next()) {
				homeInfoDTO.setTitle(rs.getString("title"));
				homeInfoDTO.setLocation(rs.getString("location"));
				homeInfoDTO.setImage1(rs.getString("image1"));
				homeInfoDTO.setImage2(rs.getString("image2"));
				homeInfoDTO.setImage3(rs.getString("image3"));
				homeInfoDTO.setImage4(rs.getString("image4"));
				homeInfoDTO.setImage5(rs.getString("image5"));
				homeInfoDTO.setHost(rs.getString("host"));
				homeInfoDTO.setInfo(rs.getString("info"));
				homeInfoDTO.setSideimage1(rs.getString("sideimage1"));
				homeInfoDTO.setSideInfo1(rs.getString("sideInfo1"));
				homeInfoDTO.setSideInfo1_1(rs.getString("sideInfo1_1"));
				homeInfoDTO.setSideimage2(rs.getString("sideimage2"));
				homeInfoDTO.setSideInfo2(rs.getString("sideInfo2"));
				homeInfoDTO.setSideInfo2_1(rs.getString("sideInfo2_1"));
				homeInfoDTO.setSideimage3(rs.getString("sideimage3"));
				homeInfoDTO.setSideInfo3(rs.getString("sideInfo3"));
				homeInfoDTO.setSideInfo3_1(rs.getString("sideInfo3_1"));
			}
		} catch (SQLException e) {
			System.out.println("homeinfo select 에러 발생");
			e.printStackTrace();
		}finally {
			try {
				pstmt.close();
			} catch (SQLException e) {
				e.printStackTrace();
			}
		}
		
		return homeInfoDTO;
	}

	@Override
	public int insert(String title, String location, String image1, String image2, String image3, String image4,
			String image5, String host, String info, String sideimage1, String sideInfo1, String sideInfo1_1,
			String sideimage2, String sideInfo2, String sideInfo2_1, String sideimage3, String sideInfo3,
			String sideInfo3_1, int home_id) {
		int resultRow = 0;
		String sql =" insert into homeinfo "
				+ " values "
				+ "	(?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?,?) ";
		PreparedStatement pstmt = null;
		ResultSet rs = null;
		try {
			pstmt = conn.prepareStatement(sql);
			pstmt.setString(1, title);
			pstmt.setString(2, location);
			pstmt.setString(3, image1);
			pstmt.setString(4, image2);
			pstmt.setString(5, image3);
			pstmt.setString(6, image4);
			pstmt.setString(7, image5);
			pstmt.setString(8, host);
			pstmt.setString(9, info);
			pstmt.setString(10, sideimage1);
			pstmt.setString(11, sideInfo1);
			pstmt.setString(12, sideInfo1_1);
			pstmt.setString(13, sideimage2);
			pstmt.setString(14, sideInfo2);
			pstmt.setString(15, sideInfo2_1);
			pstmt.setString(16, sideimage3);
			pstmt.setString(17, sideInfo3);
			pstmt.setString(18, sideInfo3_1);
			pstmt.setInt(19, home_id);
			resultRow = pstmt.executeUpdate();

		} catch (SQLException e) {
			e.printStackTrace();
		}
		return resultRow;
	}

}


```

</div>
</details><details>
<summary>IHomeInfoDAO </summary>
<div markdown="1">

```java

package com.airbnb.dao;

import java.util.ArrayList;

import com.airbnb.dto.HomeInfoDTO;

public interface IHomeInfoDAO {

	HomeInfoDTO select(int home_id);

	int insert(String title, String location, String image1, String image2, String image3, String image4,
			String image5, String host, String info, String sideimage1, String sideInfo1, String sideInfo1_1,
			String sideimage2, String sideInfo2, String sideInfo2_1, String sideimage3, String sideInfo3,
			String sideInfo3_1, int home_id);
}


```

</div>
</details><details>
<summary>ReplyDAO </summary>
<div markdown="1">

```java

package com.airbnb.dao;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.ArrayList;

import com.airbnb.dto.ReplyDTO;
import com.airbnb.utils.DBHelper;

public class ReplyDAO implements IReplyDAO{

	private Connection conn;
	private DBHelper dbHelper;
	
	public ReplyDAO() {
		dbHelper= new DBHelper();
		conn = dbHelper.getConnection();
	}
	
	@Override
	public ArrayList<ReplyDTO> select(int home_id) {
		ArrayList<ReplyDTO> list = new ArrayList();
		
		String strQry = "SELECT * FROM reply WHERE home_id = ? ORDER BY date DESC ";
		PreparedStatement pstmt = null;
		ResultSet rs = null;
		
		try {
			pstmt=conn.prepareStatement(strQry);
			pstmt.setInt(1, home_id);
			rs = pstmt.executeQuery();
			while(rs.next()) {
				int id = rs.getInt("id");
				String user_id = rs.getString("user_id");
				String content = rs.getString("content");
				String date = rs.getString("date");
				String rating = rs.getString("rating");
				ReplyDTO dto = new ReplyDTO(id,user_id,home_id,content,date,rating);
				list.add(dto);
				
			}
		} catch (SQLException e) {
			e.printStackTrace();
		}finally {
			try {
				rs.close();
				pstmt.close();
			} catch (SQLException e) {
				e.printStackTrace();
			}
		}
		return list;
	}

	@Override
	public int insert(String user_id, int home_id, String content,int rating) {
		int resultCount = 0;
		String quertStr = " INSERT INTO reply(user_id, home_id, content, rating) "
				+ " VALUES "
				+ "	( ? , ? , ? , ?  ) ";
		PreparedStatement pstmt = null;
		try {
			pstmt = conn.prepareStatement(quertStr);
			pstmt.setString(1, user_id);
			pstmt.setInt(2, home_id);
			pstmt.setString(3, content);
			pstmt.setInt(4, rating);
			resultCount = pstmt.executeUpdate();
		} catch (SQLException e) {
			e.printStackTrace();
		}finally {
			try {
				pstmt.close();
			} catch (SQLException e) {
				e.printStackTrace();
			}
		}
		return resultCount;
	}

	@Override
	public int update(int id, String user_id, int home_id, String content) {
		int resultRowCount = 0;
		String queryStr = " UPDATE reply "
				+ " SET id= ? , "
				+ "	user_id = ? , "
				+ " home_id = ? , "
				+ " content = ? ";
		PreparedStatement pstmt = null;

		try {
			pstmt = conn.prepareStatement(queryStr);
			pstmt.setInt(1, id);
			pstmt.setString(2, user_id);
			pstmt.setInt(3, home_id);
			pstmt.setString(4, content);
			resultRowCount = pstmt.executeUpdate();

		} catch (SQLException e) {
			e.printStackTrace();
		} finally {
			try {
				pstmt.close();
			} catch (SQLException e) {
				e.printStackTrace();
			}

		}

		return resultRowCount;
	}

	@Override
	public int delete(String user_id,int id) {
		int resultRowCount = 0;
		String queryStr = "  DELETE FROM reply WHERE user_id= ? AND id= ?  ";
		PreparedStatement pstmt = null;
		try {
			pstmt = conn.prepareStatement(queryStr);
			pstmt.setString(1, user_id);
			pstmt.setInt(2, id);
			resultRowCount = pstmt.executeUpdate();
			System.out.println("삭제: "+ resultRowCount);
		} catch (SQLException e) {
			e.printStackTrace();
		}finally {
			try {
				pstmt.close();
			} catch (SQLException e) {
				e.printStackTrace();
			}
			
		}
		return resultRowCount;
	}

	@Override
	public ReplyDTO count(int home_id) {
		ReplyDTO replyDTO = null;
		replyDTO = new ReplyDTO();
		
		String qryStr=" SELECT count(*) AS coment FROM reply "
				+ " WHERE home_id= ? ";
		PreparedStatement pstmt = null;
		ResultSet rs = null;
		try {
			pstmt=conn.prepareStatement(qryStr);
			pstmt.setInt(1, home_id);
			rs = pstmt.executeQuery();
			
			while(rs.next()) {
				replyDTO.setComent(rs.getInt("coment"));
			}
		} catch (SQLException e) {
			e.printStackTrace();
		}
		return replyDTO;
	}

	@Override
	public ReplyDTO rating(int home_id) {
		ReplyDTO replyDTO = null;
		replyDTO = new ReplyDTO();
		
		String qryStr=" SELECT format(avg(rating),2)AS rating FROM reply "
				+ "	WHERE home_id= ?  ";
		PreparedStatement pstmt = null;
		ResultSet rs = null;
		try {
			pstmt=conn.prepareStatement(qryStr);
			pstmt.setInt(1, home_id);
			rs = pstmt.executeQuery();
			
			while(rs.next()) {
				replyDTO.setRating(rs.getString("rating"));
			}
		} catch (SQLException e) {
			e.printStackTrace();
		}
		return replyDTO;
	}

	

	
}


```

</div>
</details><details>
<summary>IReplyDAO</summary>
<div markdown="1">

```java

package com.airbnb.dao;

import java.util.ArrayList;

import com.airbnb.dto.ReplyDTO;

public interface IReplyDAO {
	ArrayList<ReplyDTO> select(int home_id);
	int insert(String user_id, int home_id,String content, int rating);
	int update(int id, String user_id, int home_id,String content);
	int delete(String user_id, int id);
	ReplyDTO count(int home_id);
	ReplyDTO rating(int home_id);
}


```

</div>
</details><details>
<summary>ReservationDAO </summary>
<div markdown="1">

```java

package com.airbnb.dao;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

import com.airbnb.dto.ReservationDTO;
import com.airbnb.dto.UserDTO;
import com.airbnb.utils.DBHelper;

public class ReservationDAO implements IReservationDAO{

	private Connection conn;
	private PreparedStatement pstmt;
	private ResultSet rs;
	
	public ReservationDAO() {
		conn = DBHelper.getInstance().getConnection();
	}
	
	@Override
	public ReservationDTO select(String user_id) {
		ReservationDTO homeDTO = null;
		homeDTO = new ReservationDTO();
		
		String query = " SELECT * FROM reservation "
				+ " WHERE user_id = ? ";
		try {
			pstmt=conn.prepareStatement(query);
			pstmt.setString(1, user_id);
			rs = pstmt.executeQuery();
			
			while(rs.next()) {
				homeDTO.setId(rs.getInt("id"));
				homeDTO.setStart_date(rs.getString("start_date"));
				homeDTO.setEnd_date(rs.getString("end_date"));
				homeDTO.setPersonNumber(rs.getInt("personNumber"));
				homeDTO.setUser_id(rs.getString("user_id"));
				homeDTO.setHome_id(rs.getInt("home_id"));
			}
		} catch (SQLException e) {
			System.out.println("select 에러 발생");
			e.printStackTrace();
		}
		return homeDTO;
	}
	@Override
	public int insert(String start_date,String end_date,int personNumber,String user_id,int home_id){
		int resultRow = 0 ; 
		String sql = " INSERT INTO reservation(start_date,end_date,personNumber,user_id,home_id) "
				+ " VALUES "
				+ "	( ? , ? , ? , ? , ? ) ";
		try {
			pstmt=conn.prepareStatement(sql);
			pstmt.setString(1, start_date);
			pstmt.setString(2, end_date);
			pstmt.setInt(3, personNumber);
			pstmt.setString(4, user_id);
			pstmt.setInt(5, home_id);
			resultRow = pstmt.executeUpdate();
		} catch (SQLException e) {
			e.printStackTrace();
		}
		
		return resultRow;
	}

	@Override
	public int delete() {
		return 0;
	}


}


```

</div>
</details><details>
<summary>IReservationDAO</summary>
<div markdown="1">

```java

package com.airbnb.dao;

import com.airbnb.dto.ReservationDTO;

public interface IReservationDAO {

	ReservationDTO select(String user_id);
	int insert(String start_date,String end_date,int personNumber,String user_id,int home_id);
	int delete();
}


```

</div>
</details><details>
<summary>UserDAO </summary>
<div markdown="1">

```java

package com.airbnb.dao;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

import com.airbnb.dto.UserDTO;
import com.airbnb.utils.DBHelper;

public class UserDAO implements IUserDAO {

	private Connection conn;
	private PreparedStatement pstmt;
	private ResultSet rs;

	public UserDAO() {
		conn = DBHelper.getInstance().getConnection();
	}

	@Override
	public UserDTO select(String id, String password) {
		UserDTO userDTO = null;
		userDTO = new UserDTO();

		String query = " SELECT * FROM user " + " WHERE id = ? AND password= ? ";

		try {
			pstmt = conn.prepareStatement(query);
			pstmt.setString(1, id);
			pstmt.setString(2, password);
			rs = pstmt.executeQuery();

			while (rs.next()) {
				userDTO.setId(rs.getString("id"));
				userDTO.setPassword(rs.getString("password"));
				userDTO.setTel(rs.getString("tel"));
				userDTO.setEmail(rs.getString("email"));
			}
		} catch (SQLException e) {
			System.out.println("cafeDAO select 에러 발생");
			e.printStackTrace();
		}
		return userDTO;

	}

	@Override
	public int insert(String id, String password, String tel, String email) {
		int resultRow = 0;
		String sql = " INSERT INTO user " + " VALUES " + "	(? , ? , ? ,? ) ";

		try {
			pstmt = conn.prepareStatement(sql);
			pstmt.setString(1, id);
			pstmt.setString(2, password);
			pstmt.setString(3, tel);
			pstmt.setString(4, email);
			resultRow = pstmt.executeUpdate();

		} catch (SQLException e) {
			e.printStackTrace();
		}

		return resultRow;
	}

	@Override
	public UserDTO select(String id) {
		UserDTO userDTO = null;
		userDTO = new UserDTO();

		String query = " SELECT * FROM user " + " WHERE id = ?";

		try {
			pstmt = conn.prepareStatement(query);
			pstmt.setString(1, id);
			rs = pstmt.executeQuery();

			while (rs.next()) {
				userDTO.setId(rs.getString("id"));
			}
		} catch (SQLException e) {
			System.out.println("cafeDAO select 에러 발생");
			e.printStackTrace();
		}
		return userDTO;
	}

	@Override
	public int update(String id, String password,String tel, String email, String targetId) {
		int resultRow = 0;

		String sql=" UPDATE user "
				+ " SET id = ? , "
				+ "	password= ? , "
				+ "    tel= ? , "
				+ "    email= ?  "
				+ " WHERE id = ? ";
		try {
			pstmt = conn.prepareStatement(sql);
			pstmt.setString(1, id);
			pstmt.setString(2, password);
			pstmt.setString(3, tel);
			pstmt.setString(4, email);
			pstmt.setString(5, targetId);
			resultRow = pstmt.executeUpdate();

		} catch (SQLException e) {
			System.out.println("update실행 에러 발생");
			e.printStackTrace();
		}
		return resultRow;
	}

}

```

</div>
</details><details>
<summary>IUserDAO</summary>
<div markdown="1">

```java

package com.airbnb.dao;

import com.airbnb.dto.UserDTO;

public interface IUserDAO {

	UserDTO select(String id, String password);
	
	UserDTO select(String id);
	
	int insert(String id, String password,String tel, String email);
	
	int update(String id, String password,String tel, String email, String targetId);
	
}

```

</div>
</details>