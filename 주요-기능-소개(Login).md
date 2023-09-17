📌 Login
✔️ 로그인
로그인 시 Ajax를 사용하여 비동기 방식으로 DB에 저장된 ID와 PW를 가져와
사용자가 입력한 값과 비교해서 값이 일치할 때 로그인 허용
아이디 저장 체크 박스를 체크하고 로그인 시 30분 동안 저장하는 Cookie 생성
로그인 성공 시 Session 생성 및 메인 페이지로 이동
💻 code
MemberController.java
MemberServiceImpl.java
memberMapper.xml
📷 View
Image
✔️ ID 찾기
회원 가입할 때 작성한 이름과 이메일을 DB에서 가져와서 사용자가 입력한 값과 비교를 해서 값이 일치할 때 사용자의 ID를 보여준다.
💻 code
MemberController.java
MemberServiceImpl.java
memberMapper.xml
📷 View
Image
✔️ PW 찾기
회원 가입할 때 작성한 이름과 이메일을 DB에서 가져와서 사용자가 입력한 값과 비교를 해서 값이 일치할 때 사용자의 ID를 보여준다.
💻 code
MemberController.java
MemberServiceImpl.java
memberMapper.xml
📷 View
Image