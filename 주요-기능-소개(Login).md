## 📌Login


### ✔️ 로그인/로그아웃

- 로그인 시 DB에 저장된 ID와 PW를 가져와 사용자가 입력한 값과 비교해서 값이 일치할 때 로그인 허용
- 로그인 성공 시 Session 생성 및 메인 페이지로 이동
- 로그 아웃시 메인페이지로 이동

### 💻 code
<details>
<summary> LoginController.java </summary>

```java
@WebServlet(urlPatterns = "/login.me"/*, name="loginServlet"*/)
public class loginController extends HttpServlet {
	private static final long serialVersionUID = 1L;
       
    public loginController() {
        super();
	protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {

		request.getRequestDispatcher("views/member/login.jsp").forward(request, response);
	
	}
        // 로그인한 값을 POST방식으로 전송
	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		
		request.setCharacterEncoding("UTF-8");
		
		String userId =  request.getParameter("userId");
		String userPwd = request.getParameter("userPwd");
		
		Member loginUser = new MemberService().loginMember(userId,userPwd);
		
		
		
		if(loginUser == null) { // 로그인 실패 => 에러페이지 응답
			
			request.getSession().setAttribute("alertMsg","로그인에 실패하였습니다.");
			response.sendRedirect(request.getContextPath()+"/login.me");
			
		}else { // 로그인 성공시 => index페이지(메인페이지) 응답
			
			Member addressM = new Member(
					loginUser.getUserNo(),
					loginUser.getUserId(),
					loginUser.getUserPwd(),
					loginUser.getUserName(),
					loginUser.getUserNick(),
					loginUser.getUserSsg(),
					loginUser.getEmail(),
					loginUser.getAddress(),
					loginUser.getPhone(),
					loginUser.getEnterDate(),
					loginUser.getUserInterest(),
					loginUser.getUserStatus()
					);
			
			request.getSession().setAttribute("loginUser", loginUser);
			request.getSession().setAttribute("addressM", addressM);
				
			
			request.getSession().setAttribute("alertMsg","로그인이 성공적으로 완료되었습니다.");
			response.sendRedirect(request.getContextPath()+"/main.do");
		}
		
	}

}
```
</details>
<details>
<summary> MemberService.java </summary>

```java
public class MemberService {
	public Member loginMember(String userId, String userPwd) {
		
		Connection conn = getConnection();
		
		Member loginUser = new MemberDao().loginMember(conn,userId,userPwd);
		
		close(conn);
		
		return loginUser;
		
	}
}
```
</details>
<details>
<summary> MemberDao.java </summary>

```java
public class MemberDao {
	
	private Properties prop = new Properties();
	
	public MemberDao() {
		String fileName = MemberDao.class.getResource("/sql/member/member-mapper.xml").getPath();
		
		try {
			prop.loadFromXML(new FileInputStream(fileName));
		} catch (IOException e) {
			e.printStackTrace();
		}
	}
	public Member loginMember(Connection conn, String userId,String userPwd) {
		
		Member m = null;
		
		PreparedStatement pstmt = null;
		
		String sql = prop.getProperty("loginMember");
		
		ResultSet rset = null;
		
		try {
			pstmt = conn.prepareStatement(sql);
			
			pstmt.setString(1, userId);
			pstmt.setString(2, userPwd);
			
			rset = pstmt.executeQuery();
			
			if(rset.next()) {
				m = new Member(
						rset.getInt("USER_NO"),
						rset.getString("USER_ID"),
						rset.getString("USER_PWD"),
						rset.getString("USER_NAME"),
						rset.getString("USER_NICKNAME"),
						rset.getString("USER_SSG"),
						rset.getString("USER_EMAIL"),
						rset.getString("USER_ADDRESS"),
						rset.getString("USER_PHONE"),
						rset.getDate("ENTER_DATE"),
						rset.getString("USER_INTEREST"),
						rset.getString("USER_STATUS")
						);
				
			}
			
		} catch (SQLException e) {
			e.printStackTrace();
		}finally {
			close(rset);
			close(pstmt);
		}
		return m;
		
		
	}
}
```
</details>

### 📷 View
<details>
<summary> PreView </summary>

![로그인](https://github.com/Wan-Codeing/SEMI_PROJECT_FUNDABLE/blob/master/%EB%AF%B8%EB%A6%AC%EB%B3%B4%EA%B8%B0/%EB%A1%9C%EA%B7%B8%EC%9D%B8%20%ED%8E%98%EC%9D%B4%EC%A7%80.png)
</details>

***
### ✔️ 회원가입
- ID를 UNIQUE로 설정하여 중복 가입을 막기 위해 Ajax를 사용하여 사용자가 ID를 입력 시 이미 가입된 아이디인지를 Alert창을 통해서 알려줌
- 주소 API를 연동하여 사용자의 주소를 입력할 수 있게 해줌
- 이메일을 입력받아 입력받은 이메일로 랜덤한 인증키를 보내서 받은값을 인증코드 입력란에 받아서 인증 가능하도록 만들었음

### 💻 회원가입code
<details>
<summary> MemberInsert.java </summary>

```java
protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		String userId = request.getParameter("userid");
		String userPwd = request.getParameter("userPwd");
		String userName = request.getParameter("userName");
		String userNick = request.getParameter("userNick");
		String userSsg1 = request.getParameter("userSsg1");
		String userSsg2 = request.getParameter("userSsg2");
		String userSsg = userSsg1 + " - " + userSsg2;
		String email = request.getParameter("email");
		String address1 = request.getParameter("address1");
		String address2 = request.getParameter("address2");
		String address3 = request.getParameter("address3");
		String address4 = request.getParameter("address4");
		String address = address1 + "," + address2 +"," + address3 +"," + address4;
		String phone = request.getParameter("phone");
		String[] interestArr = request.getParameterValues("interest");
		
		String interest = "";
		
		if(interestArr != null) {
			interest = String.join(", ", interestArr);
		}
		Member m = new Member(userId, userPwd, userName, userNick, userSsg, email, address, phone, interest);
		int result = new MemberService().insertMember(m);

		if(result > 0) { // 성공 -> 메인페이지로 url재요청보내기
			request.getSession().setAttribute("alertMsg", "회원가입에 성공했습니다.");
			response.sendRedirect(request.getContextPath()+"/main.do");
		}else { // 에러페이지로 포워딩
			request.getSession().setAttribute("alertMsg", "회원가입에 실패했습니다.");
			response.sendRedirect(request.getContextPath()+"/main.do");
		}
	}
```
</details>
<details>
<summary> MemberService.java </summary>

```java
public int insertMember(Member m) {
		Connection conn = getConnection();
		int result = new MemberDao().insertMember(conn, m);
		try {
			conn.setAutoCommit(false);
			if(result > 0) {
				commit(conn);
			}else {
				rollback(conn);
			}
			
		} catch (SQLException e) {
			e.printStackTrace();
		}
		
		close(conn);
		
		return result;
	}
```
</details>
<details>
<summary> MemberDao.java </summary>

```java
public int insertMember(Connection conn, Member m) {
		
		int result = 0;
		
		PreparedStatement pstmt = null;
		
		String sql = prop.getProperty("insertMember");
		
		try {
			pstmt = conn.prepareStatement(sql);
			
			pstmt.setString(1, m.getUserId());
			pstmt.setString(2, m.getUserPwd());
			pstmt.setString(3, m.getUserName());
			pstmt.setString(4, m.getUserNick());
			pstmt.setString(5, m.getUserSsg());
			pstmt.setString(6, m.getEmail());
			pstmt.setString(7, m.getAddress());
			pstmt.setString(8, m.getPhone());
			pstmt.setString(9, m.getUserInterest());
			
			result = pstmt.executeUpdate();
			
		} catch (SQLException e) {
			e.printStackTrace();
		} finally {
			close(pstmt);
		}
		return result;
	}
```
</details>

### 💻 Id중복체크code
<details>
<summary> IdCheck.java </summary>

```java
protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		String userId = request.getParameter("checkId");
		int result = new MemberService().idCheck(userId);
		response.getWriter().print(result);
	}

```
</details>
<details>
<summary> MemberService.java </summary>

```java
public int idCheck(String userId) {
		Connection conn = getConnection();
		int result = new MemberDao().idCheck(conn,userId);
		close(conn);
		return result;
	}
```
</details>
<details>
<summary> MemberDao.java </summary>

```java
public int idCheck(Connection conn, String userId) {
		int result = 0;
		PreparedStatement pstmt = null;
		ResultSet rset = null;
		String sql = prop.getProperty("idCheck");
		
		try {
			pstmt = conn.prepareStatement(sql);
			pstmt.setString(1, userId);
			rset = pstmt.executeQuery();
			if(rset.next()) {
				result = 1;
			}else {
				result = 0;
			}
		} catch (SQLException e) {
			e.printStackTrace();
		} finally {
			close(pstmt);
		}
		
		return result;
	}
```
</details>

### 💻 이메일인증code
<details>
<summary> mailSend.java </summary>

```java
protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		String email = request.getParameter("email");

		// mail server 설정
		String host = "smtp.naver.com";
		String user = "jwan9415@naver.com"; // 자신의 네이버 계정
		String password = "H7R1GV7JJ8XW";// 자신의 네이버 패스워드

		// 메일 받을 주소
		String to_email = email;
		

		// SMTP 서버 정보를 설정한다.
		Properties props = new Properties();
		props.put("mail.smtp.host", host);
		props.put("mail.smtp.port", 465);
		props.put("mail.smtp.auth", "true");
		props.put("mail.smtp.ssl.enable", "true");
		props.put("mail.smtp.starttls.enable", "true");
		props.put("mail.debug", "true");

		// 인증 번호 생성기
		StringBuffer temp = new StringBuffer();
		Random rnd = new Random();
		for (int i = 0; i < 10; i++) {
			int rIndex = rnd.nextInt(3);
			switch (rIndex) {
			case 0:
				// a-z
				temp.append((char) ((int) (rnd.nextInt(26)) + 97));
				break;
			case 1:
				// A-Z
				temp.append((char) ((int) (rnd.nextInt(26)) + 65));
				break;
			case 2:
				// 0-9
				temp.append((rnd.nextInt(10)));
				break;
			}
		}
		String AuthenticationKey = temp.toString();
		System.out.println(AuthenticationKey);

		Session session = Session.getDefaultInstance(props, new javax.mail.Authenticator() {
			protected PasswordAuthentication getPasswordAuthentication() {
				return new PasswordAuthentication(user, password);
			}
		});

		// email 전송
		try {
			MimeMessage msg = new MimeMessage(session);
			msg.setFrom(new InternetAddress(user, "이정완", "UTF-8"));
			msg.addRecipient(Message.RecipientType.TO, new InternetAddress(to_email));

			// 메일 제목
			msg.setSubject("안녕하세요 귀살대 인증 메일입니다.");
			// 메일 내용
			msg.setText("인증 번호는 : " + temp);

			Transport.send(msg);
			System.out.println("이메일 전송");

		} catch (Exception e) {
			e.printStackTrace();// TODO: handle exception
		}
		HttpSession saveKey = request.getSession();
		saveKey.setAttribute("AuthenticationKey", AuthenticationKey);
		response.getWriter().print(AuthenticationKey);
	}
```
</details>

### 📷 View
<details>
<summary> PreView(회원가입) </summary>

![회원가입](https://github.com/Wan-Codeing/SEMI_PROJECT_FUNDABLE/blob/master/%EB%AF%B8%EB%A6%AC%EB%B3%B4%EA%B8%B0/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85%20%ED%8E%98%EC%9D%B4%EC%A7%801.png)
![회원가입](https://github.com/Wan-Codeing/SEMI_PROJECT_FUNDABLE/blob/master/%EB%AF%B8%EB%A6%AC%EB%B3%B4%EA%B8%B0/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85%20%ED%8E%98%EC%9D%B4%EC%A7%802.png)


</details>
<details>
<summary> PreView(아이디중복체크) </summary>

![아이디중복](https://github.com/Wan-Codeing/SEMI_PROJECT_FUNDABLE/blob/master/%EB%AF%B8%EB%A6%AC%EB%B3%B4%EA%B8%B0/%EC%95%84%EC%9D%B4%EB%94%94%EC%A4%91%EB%B3%B5%EC%B2%B4%ED%81%AC.png)

</details>
<details>
<summary> PreView(이메일인증) </summary>

![이메일인증](https://github.com/Wan-Codeing/SEMI_PROJECT_FUNDABLE/blob/master/%EB%AF%B8%EB%A6%AC%EB%B3%B4%EA%B8%B0/%EC%9D%B4%EB%A9%94%EC%9D%BC%EC%9D%B8%EC%A6%9D.png)

</details>

