<details>
<summary>HomeDTO </summary>
<div markdown="1">

```java

package com.airbnb.dto;

public class HomeDTO {
	int id;
	String price;
	String name;
	String day;
	String view;
	
	public HomeDTO() {
	}
	
	public String getName() {
		return name;
	}
	public void setName(String name) {
		this.name = name;
	}
	public String getDay() {
		return day;
	}
	public void setDay(String day) {
		this.day = day;
	}
	public String getView() {
		return view;
	}
	public void setView(String view) {
		this.view = view;
	}
	public int getId() {
		return id;
	}
	public void setId(int id) {
		this.id = id;
	}
	public String getPrice() {
		return price;
	}
	public void setPrice(String price) {
		this.price = price;
	}
	public HomeDTO(int id, String price, String name, String day, String view) {
		super();
		this.id = id;
		this.price = price;
		this.name = name;
		this.day = day;
		this.view = view;
	}
	@Override
	public String toString() {
		return "HomeDTO [id=" + id + ", price=" + price + ", name=" + name + ", day=" + day + ", view=" + view + "]";
	}

	public HomeDTO(int id) {
		super();
		this.id = id;
	}
	
	
	
	
}

```

</div>
</details><details>
<summary>HomeInfoDTO </summary>
<div markdown="1">

```java

package com.airbnb.dto;

public class HomeInfoDTO {

	String title;
	String location;
	String image1;
	String image2;
	String image3;
	String image4;
	String image5;
	String host;
	String info;
	String sideimage1;
	String sideInfo1;
	String sideInfo1_1;
	String sideimage2;
	String sideInfo2;
	String sideInfo2_1;
	String sideimage3;
	String sideInfo3;
	String sideInfo3_1;
	int home_id;

	
	
	public int getHome_id() {
		return home_id;
	}

	public void setHome_id(int home_id) {
		this.home_id = home_id;
	}

	public String getSideInfo1_1() {
		return sideInfo1_1;
	}

	public void setSideInfo1_1(String sideInfo1_1) {
		this.sideInfo1_1 = sideInfo1_1;
	}

	public String getSideInfo2_1() {
		return sideInfo2_1;
	}

	public void setSideInfo2_1(String sideInfo2_1) {
		this.sideInfo2_1 = sideInfo2_1;
	}

	public String getSideInfo3_1() {
		return sideInfo3_1;
	}

	public void setSideInfo3_1(String sideInfo3_1) {
		this.sideInfo3_1 = sideInfo3_1;
	}

	public String getTitle() {
		return title;
	}

	public void setTitle(String title) {
		this.title = title;
	}

	public String getLocation() {
		return location;
	}

	public void setLocation(String location) {
		this.location = location;
	}

	public String getImage1() {
		return image1;
	}

	public void setImage1(String image1) {
		this.image1 = image1;
	}

	public String getImage2() {
		return image2;
	}

	public void setImage2(String image2) {
		this.image2 = image2;
	}

	public String getImage3() {
		return image3;
	}

	public void setImage3(String image3) {
		this.image3 = image3;
	}

	public String getImage4() {
		return image4;
	}

	public void setImage4(String image4) {
		this.image4 = image4;
	}

	public String getImage5() {
		return image5;
	}

	public void setImage5(String image5) {
		this.image5 = image5;
	}

	public String getHost() {
		return host;
	}

	public void setHost(String host) {
		this.host = host;
	}

	public String getInfo() {
		return info;
	}

	public void setInfo(String info) {
		this.info = info;
	}

	public String getSideimage1() {
		return sideimage1;
	}

	public void setSideimage1(String sideimage1) {
		this.sideimage1 = sideimage1;
	}

	public String getSideInfo1() {
		return sideInfo1;
	}

	public void setSideInfo1(String sideInfo1) {
		this.sideInfo1 = sideInfo1;
	}

	public String getSideimage2() {
		return sideimage2;
	}

	public void setSideimage2(String sideimage2) {
		this.sideimage2 = sideimage2;
	}

	public String getSideInfo2() {
		return sideInfo2;
	}

	public void setSideInfo2(String sideInfo2) {
		this.sideInfo2 = sideInfo2;
	}

	public String getSideimage3() {
		return sideimage3;
	}

	public void setSideimage3(String sideimage3) {
		this.sideimage3 = sideimage3;
	}

	public String getSideInfo3() {
		return sideInfo3;
	}

	public void setSideInfo3(String sideInfo3) {
		this.sideInfo3 = sideInfo3;
	}


	public HomeInfoDTO(String title, String location, String image1, String image2, String image3, String image4,
			String image5, String host, String info, String sideimage1, String sideInfo1, String sideInfo1_1,
			String sideimage2, String sideInfo2, String sideInfo2_1, String sideimage3, String sideInfo3,
			String sideInfo3_1, int home_id) {
		super();
		this.title = title;
		this.location = location;
		this.image1 = image1;
		this.image2 = image2;
		this.image3 = image3;
		this.image4 = image4;
		this.image5 = image5;
		this.host = host;
		this.info = info;
		this.sideimage1 = sideimage1;
		this.sideInfo1 = sideInfo1;
		this.sideInfo1_1 = sideInfo1_1;
		this.sideimage2 = sideimage2;
		this.sideInfo2 = sideInfo2;
		this.sideInfo2_1 = sideInfo2_1;
		this.sideimage3 = sideimage3;
		this.sideInfo3 = sideInfo3;
		this.sideInfo3_1 = sideInfo3_1;
		this.home_id = home_id;
	}
	
	
	@Override
	public String toString() {
		return "HomeInfoDTO [title=" + title + ", location=" + location + ", image1=" + image1 + ", image2=" + image2
				+ ", image3=" + image3 + ", image4=" + image4 + ", image5=" + image5 + ", host=" + host + ", info="
				+ info + ", sideimage1=" + sideimage1 + ", sideInfo1=" + sideInfo1 + ", sideInfo1_1=" + sideInfo1_1
				+ ", sideimage2=" + sideimage2 + ", sideInfo2=" + sideInfo2 + ", sideInfo2_1=" + sideInfo2_1
				+ ", sideimage3=" + sideimage3 + ", sideInfo3=" + sideInfo3 + ", sideInfo3_1=" + sideInfo3_1
				+ ", home_id=" + home_id + "]";
	}

	public HomeInfoDTO() {
		// TODO Auto-generated constructor stub
	}

	

}

```

</div>
</details><details>
<summary>ReplyDTO </summary>
<div markdown="1">

```java

package com.airbnb.dto;

public class ReplyDTO {
	int id;
	String user_id;
	int home_id;
	String content;
	String date;
	int coment;
	String rating;

	public ReplyDTO(int id, String user_id, int home_id, String content, String date, String rating) {
		super();
		this.id = id;
		this.user_id = user_id;
		this.home_id = home_id;
		this.content = content;
		this.date = date;
		this.rating = rating;
	}

	@Override
	public String toString() {
		return "ReplyDTO [id=" + id + ", user_id=" + user_id + ", home_id=" + home_id + ", content=" + content
				+ ", date=" + date + ", coment=" + coment + ", rating=" + rating + "]";
	}

	public String getRating() {
		return rating;
	}

	public void setRating(String rating) {
		this.rating = rating;
	}

	public int getComent() {
		return coment;
	}

	public void setComent(int coment) {
		this.coment = coment;
	}

	public int getId() {
		return id;
	}

	public void setId(int id) {
		this.id = id;
	}

	public String getUser_id() {
		return user_id;
	}

	public void setUser_id(String user_id) {
		this.user_id = user_id;
	}

	public int getHome_id() {
		return home_id;
	}

	public void setHome_id(int home_id) {
		this.home_id = home_id;
	}

	public String getContent() {
		return content;
	}

	public void setContent(String content) {
		this.content = content;
	}

	public String getDate() {
		return date;
	}

	public void setDate(String date) {
		this.date = date;
	}

	public ReplyDTO() {

	}

}

```

</div>
</details><details>
<summary>UserDTO </summary>
<div markdown="1">

```java

package com.airbnb.dto;

public class UserDTO {

	private String id;
	private	String password;
	private	String tel;
	private	String email;
	
	public UserDTO() {
		// TODO Auto-generated constructor stub
	}

	@Override
	public String toString() {
		return "UserDTO [id=" + id + ", password=" + password + "]";
	}

	public String getId() {
		return id;
	}

	public void setId(String id) {
		this.id = id;
	}

	public String getPassword() {
		return password;
	}

	public void setPassword(String password) {
		this.password = password;
	}

	public String getTel() {
		return tel;
	}

	public void setTel(String tel) {
		this.tel = tel;
	}

	public String getEmail() {
		return email;
	}

	public void setEmail(String email) {
		this.email = email;
	}
	
	
	
}


```

</div>
</details><details>
<summary>ReservationDTO </summary>
<div markdown="1">

```java

package com.airbnb.dto;

public class ReservationDTO {

	private int id;
	private String start_date;
	private String end_date;
	private int personNumber;
	private String user_id;
	private int home_id;

	public int getId() {
		return id;
	}

	public void setId(int id) {
		this.id = id;
	}

	public String getUser_id() {
		return user_id;
	}

	public void setUser_id(String user_id) {
		this.user_id = user_id;
	}

	public String getStart_date() {
		return start_date;
	}

	public void setStart_date(String start_date) {
		this.start_date = start_date;
	}

	public String getEnd_date() {
		return end_date;
	}

	public void setEnd_date(String end_date) {
		this.end_date = end_date;
	}

	public int getPersonNumber() {
		return personNumber;
	}

	public void setPersonNumber(int personNumber) {
		this.personNumber = personNumber;
	}

	public int getHome_id() {
		return home_id;
	}

	public void setHome_id(int home_id) {
		this.home_id = home_id;
	}

	@Override
	public String toString() {
		return "HomeDTO [id=" + id + ", start_date=" + start_date + ", end_date=" + end_date + ", personNumber="
				+ personNumber + ", user_id=" + user_id + ", home_id=" + home_id + "]";
	}

	public ReservationDTO() {
	}
}


```

</div>
</details>