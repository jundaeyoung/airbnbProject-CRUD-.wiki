<details>
<summary>ComentService</summary>
<div markdown="1">

```java

package com.airbnb.service;

import com.airbnb.dao.ReplyDAO;
import com.airbnb.dto.ReplyDTO;

public class ComentService {

	private ReplyDAO replyDAO;
	public ComentService() {
		replyDAO = new ReplyDAO();
		
	}
	public ReplyDTO comentCount(int home_id) {
		ReplyDTO resultDTO = replyDAO.count(home_id);
		return resultDTO;
	}
	public ReplyDTO ratingCount(int home_id) {
		ReplyDTO resultDTO = replyDAO.rating(home_id);
		return resultDTO;
	}
}


```

</div>
</details><details>
<summary>HomeInfoService</summary>
<div markdown="1">

```java

package com.airbnb.service;

import com.airbnb.dao.HomeInfoDAO;
import com.airbnb.dto.HomeInfoDTO;

public class HomeInfoService {

	private HomeInfoDAO homeInfoDAO;

	public HomeInfoService() {
		homeInfoDAO = new HomeInfoDAO();
	}

	public HomeInfoDTO homeInfoSelect(int home_id) {
		HomeInfoDTO resultDTO = homeInfoDAO.select(home_id);
		return resultDTO;
	}

}


```

</div>
</details><details>
<summary>HomeInfoUploadService</summary>
<div markdown="1">

```java

package com.airbnb.service;

import com.airbnb.dao.HomeDAO;
import com.airbnb.dao.HomeInfoDAO;

public class HomeInfoUploadService {

	private HomeInfoDAO homeInfoDAO;
	
	public HomeInfoUploadService() {
		homeInfoDAO = new HomeInfoDAO();
	}
	public int insertByHomeInfo(String title, String location, String image1, String image2, String image3, String image4,
			String image5, String host, String info, String sideimage1, String sideInfo1, String sideInfo1_1,
			String sideimage2, String sideInfo2, String sideInfo2_1, String sideimage3, String sideInfo3,
			String sideInfo3_1, int home_id) {
	int resultRow =0;
	
	resultRow = homeInfoDAO.insert(title, location, image1, image2, image3, image4, image5, host, info, sideimage1, sideInfo1, sideInfo1_1, sideimage2, sideInfo2, sideInfo2_1, sideimage3, sideInfo3, sideInfo3_1, home_id);
	return resultRow;
	}
}


```

</div>
</details><details>
<summary>HomeUploadService</summary>
<div markdown="1">

```java

package com.airbnb.service;

import com.airbnb.dao.HomeDAO;
import com.airbnb.dto.HomeDTO;

public class HomeUploadService {
	
	
	private HomeDAO homeDAO;
	public HomeUploadService() {
		homeDAO = new HomeDAO();
		
	}
	
	
	public int insertByHome(String price, String name, String day, String view) {
		int resultRow = 0;
		resultRow = homeDAO.insert(price, name, day, view);
		return resultRow;
	}
	
	

}


```

</div>
</details><details>
<summary>ReservationService</summary>
<div markdown="1">

```java

package com.airbnb.service;

import com.airbnb.dao.ReservationDAO;
import com.airbnb.dto.ReservationDTO;

public class ReservationService {

	private ReservationDAO reservationDAO;
	private ReservationDTO reservationDTO;

	public ReservationService() {
		reservationDAO = new ReservationDAO();
	}

	public ReservationDTO selectByReservation(String user_id) {
		ReservationDTO resultDTO = reservationDAO.select(user_id);
		return resultDTO;
	}

	public int insertByReservation(String start_date, String end_date, int personNumber, String user_id, int home_id) {
		int resultRow = 0;

		resultRow = reservationDAO.insert(start_date, end_date, personNumber, user_id, home_id);

		return resultRow;
	}

}


```

</div>
</details><details>
<summary>UserService </summary>
<div markdown="1">

```java

package com.airbnb.service;

import com.airbnb.dao.UserDAO;
import com.airbnb.dto.UserDTO;

public class UserService {

	private UserDAO userDAO;

	public UserService() {
		userDAO = new UserDAO();
	}

	public UserDTO selectByUserId(String id) {
		UserDTO resultDTO = userDAO.select(id);
		return resultDTO;
	}

	public UserDTO selectByUserId(String id, String password) {
		UserDTO resultDTO = userDAO.select(id, password);
		return resultDTO;
	}

	public int insertByUser(String id, String password, String tel, String email) {
		int resultRow = 0;

		UserDTO userDTO = userDAO.select(id);

		if (userDTO != null) {
			String userWriterId = userDTO.getId();
		if(id.equals(userWriterId)) {
			System.out.println("해당 아이디가 존재합니다.");
		}else {
			resultRow = userDAO.insert(id, password, tel, email);
		}
		}
		return resultRow;

	}

	public int updateByUser(String id, String password, String tel, String email, String targetId) {
		int resultRow = 0;
		resultRow = userDAO.update(id, password, tel, email, targetId);
		return resultRow;
	}

}

```

</div>
</details>