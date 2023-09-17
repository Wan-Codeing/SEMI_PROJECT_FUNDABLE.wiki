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
<figure>
    <img src="C:/Users/wan94/OneDrive/Desktop/SEMI_WorkSpace/미리보기/로그인 페이지.png">
</figure>
</details>

***
