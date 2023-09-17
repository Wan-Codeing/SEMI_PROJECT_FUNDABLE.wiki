<div class="markdown-body">
                <h1><a id="user-content--login" class="anchor" aria-hidden="true" tabindex="-1" href="#-login"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a>📌 Login</h1>
<h3><a id="user-content-️-로그인" class="anchor" aria-hidden="true" tabindex="-1" href="#️-로그인"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a>✔️ 로그인</h3>
<ul>
<li>로그인 시 Ajax를 사용하여 비동기 방식으로 DB에 저장된 ID와 PW를 가져와<br>
사용자가 입력한 값과 비교해서 값이 일치할 때 로그인 허용</li>
<li>아이디 저장 체크 박스를 체크하고 로그인 시 30분 동안 저장하는 Cookie 생성</li>
<li>로그인 성공 시 Session 생성 및 메인 페이지로 이동</li>
</ul>
<h3><a id="user-content--code" class="anchor" aria-hidden="true" tabindex="-1" href="#-code"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a>💻 code</h3>
<details>
<summary> MemberController.java </summary>
<div class="highlight highlight-source-java notranslate position-relative overflow-auto"><pre><span class="pl-c">//로그인 - 회원 가입 컨트롤러</span>
<span class="pl-c1">@</span><span class="pl-c1">RestController</span>(<span class="pl-s">"memberController"</span>)
<span class="pl-c1">@</span><span class="pl-c1">RequestMapping</span>(<span class="pl-s">"/movie"</span>)
<span class="pl-k">public</span> <span class="pl-k">class</span> <span class="pl-smi">MemberController</span> {
		
	
	<span class="pl-c">//얘를 호출하면 MemberServiceImpl이 딸려 들어옴</span>
	<span class="pl-c1">@</span><span class="pl-c1">Resource</span>
	<span class="pl-k">private</span> <span class="pl-smi">MemberService</span> <span class="pl-s1">memberService</span>;
	
	<span class="pl-c">//로그인 화면</span>
	<span class="pl-c">//@RequestMapping(value = "/moviestar/login", method = RequestMethod.GET)</span>
	<span class="pl-c1">@</span><span class="pl-c1">GetMapping</span>(<span class="pl-s">"/login"</span>)
	<span class="pl-k">public</span> <span class="pl-smi">ModelAndView</span> <span class="pl-en">login</span>() <span class="pl-k">throws</span> <span class="pl-smi">Exception</span> {
			
		<span class="pl-smi">ModelAndView</span> <span class="pl-s1">mav</span> = <span class="pl-k">new</span> <span class="pl-smi">ModelAndView</span>();
			
		<span class="pl-c">//mav.setViewName("memberLogin");</span>
		<span class="pl-s1">mav</span>.<span class="pl-en">setViewName</span>(<span class="pl-s">"member/login"</span>);
		
		<span class="pl-k">return</span> <span class="pl-s1">mav</span>;
	}

	<span class="pl-c">//로그인 처리</span>
	<span class="pl-c1">@</span><span class="pl-c1">RequestMapping</span>(<span class="pl-s1">value</span> = <span class="pl-s">"/login_ok"</span>, <span class="pl-s1">method</span> = <span class="pl-smi">RequestMethod</span>.<span class="pl-c1">POST</span>)
	<span class="pl-k">public</span> <span class="pl-smi">ModelAndView</span> <span class="pl-en">login_ok</span>(<span class="pl-smi">HttpSession</span> <span class="pl-s1">session</span>, <span class="pl-smi">boolean</span> <span class="pl-s1">rememberId</span>, <span class="pl-smi">HttpServletResponse</span> <span class="pl-s1">response</span>,
			<span class="pl-smi">HttpServletRequest</span> <span class="pl-s1">request</span>) <span class="pl-k">throws</span> <span class="pl-smi">Exception</span> {
		
		<span class="pl-smi">ModelAndView</span> <span class="pl-s1">mav</span> = <span class="pl-k">new</span> <span class="pl-smi">ModelAndView</span>();
		
		<span class="pl-smi">String</span> <span class="pl-s1">id</span> = <span class="pl-s1">request</span>.<span class="pl-en">getParameter</span>(<span class="pl-s">"id"</span>);
		
		<span class="pl-smi">MemberDTO</span> <span class="pl-s1">dto</span> = <span class="pl-s1">memberService</span>.<span class="pl-en">getReadData</span>(<span class="pl-s1">id</span>); <span class="pl-c">//하나의 User 정보 가져오기</span>
		
		
		<span class="pl-s1">session</span>.<span class="pl-en">setAttribute</span>(<span class="pl-s">"customInfo"</span>, <span class="pl-s1">dto</span>);
        
		<span class="pl-c">//쿠키 시간</span>
		<span class="pl-k">if</span>(<span class="pl-s1">rememberId</span>) {
			<span class="pl-c">//1. 쿠키 생성</span>
			<span class="pl-smi">Cookie</span> <span class="pl-s1">cookie</span> = <span class="pl-k">new</span> <span class="pl-smi">Cookie</span>(<span class="pl-s">"id"</span>, <span class="pl-s1">id</span>);
			<span class="pl-s1">cookie</span>.<span class="pl-en">setMaxAge</span>(<span class="pl-c1">60</span>*<span class="pl-c1">60</span>); <span class="pl-c">// 쿠키 시간을 1시간으로 설정</span>
			<span class="pl-c">// 2. 응답에 저장</span>
			<span class="pl-s1">response</span>.<span class="pl-en">addCookie</span>(<span class="pl-s1">cookie</span>);
		}<span class="pl-k">else</span> {
			<span class="pl-c">//쿠키 삭제</span>
			<span class="pl-smi">Cookie</span> <span class="pl-s1">cookie</span> = <span class="pl-k">new</span> <span class="pl-smi">Cookie</span>(<span class="pl-s">"id"</span>, <span class="pl-c1">null</span>);
			<span class="pl-s1">cookie</span>.<span class="pl-en">setMaxAge</span>(<span class="pl-c1">0</span>); <span class="pl-c">//쿠키 삭제</span>
			<span class="pl-s1">response</span>.<span class="pl-en">addCookie</span>(<span class="pl-s1">cookie</span>);
		}		
		<span class="pl-s1">mav</span>.<span class="pl-en">setViewName</span>(<span class="pl-s">"redirect:/main"</span>);
		
		<span class="pl-k">return</span> <span class="pl-s1">mav</span>;
	}

	<span class="pl-c">//로그인 할 때 DB판별 Ajax</span>
        <span class="pl-c1">@</span><span class="pl-c1">RequestMapping</span>(<span class="pl-s1">value</span> = <span class="pl-s">"/loginAjax"</span>,<span class="pl-s1">method</span> = {<span class="pl-smi">RequestMethod</span>.<span class="pl-c1">GET</span>,<span class="pl-smi">RequestMethod</span>.<span class="pl-c1">POST</span>})
        <span class="pl-c1">@</span><span class="pl-c1">ResponseBody</span>
        <span class="pl-k">public</span> <span class="pl-smi">Map</span>&lt;<span class="pl-smi">Object</span>, <span class="pl-smi">Object</span>&gt; <span class="pl-en">loginAjax</span>(<span class="pl-c1">@</span><span class="pl-c1">RequestBody</span> <span class="pl-smi">MemberDTO</span> <span class="pl-s1">dto</span>) <span class="pl-k">throws</span> <span class="pl-smi">Exception</span> {
		
	      <span class="pl-smi">int</span> <span class="pl-s1">count</span>=<span class="pl-c1">0</span>;
	      <span class="pl-smi">Map</span>&lt;<span class="pl-smi">Object</span>, <span class="pl-smi">Object</span>&gt; <span class="pl-s1">map</span> = <span class="pl-k">new</span> <span class="pl-smi">HashMap</span>&lt;<span class="pl-smi">Object</span>, <span class="pl-smi">Object</span>&gt;();
		
	      <span class="pl-s1">count</span> = <span class="pl-s1">memberService</span>.<span class="pl-en">memberlogin</span>(<span class="pl-s1">dto</span>);
		
	      <span class="pl-s1">map</span>.<span class="pl-en">put</span>(<span class="pl-s">"cnt"</span>, <span class="pl-s1">count</span>);
		
	      <span class="pl-k">return</span> <span class="pl-s1">map</span>;
	}
}</pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    <clipboard-copy aria-label="Copy" class="ClipboardButton btn js-clipboard-copy m-2 p-0 tooltipped-no-delay" data-copy-feedback="Copied!" data-tooltip-direction="w" value="//로그인 - 회원 가입 컨트롤러
@RestController(&quot;memberController&quot;)
@RequestMapping(&quot;/movie&quot;)
public class MemberController {
		
	
	//얘를 호출하면 MemberServiceImpl이 딸려 들어옴
	@Resource
	private MemberService memberService;
	
	//로그인 화면
	//@RequestMapping(value = &quot;/moviestar/login&quot;, method = RequestMethod.GET)
	@GetMapping(&quot;/login&quot;)
	public ModelAndView login() throws Exception {
			
		ModelAndView mav = new ModelAndView();
			
		//mav.setViewName(&quot;memberLogin&quot;);
		mav.setViewName(&quot;member/login&quot;);
		
		return mav;
	}

	//로그인 처리
	@RequestMapping(value = &quot;/login_ok&quot;, method = RequestMethod.POST)
	public ModelAndView login_ok(HttpSession session, boolean rememberId, HttpServletResponse response,
			HttpServletRequest request) throws Exception {
		
		ModelAndView mav = new ModelAndView();
		
		String id = request.getParameter(&quot;id&quot;);
		
		MemberDTO dto = memberService.getReadData(id); //하나의 User 정보 가져오기
		
		
		session.setAttribute(&quot;customInfo&quot;, dto);
        
		//쿠키 시간
		if(rememberId) {
			//1. 쿠키 생성
			Cookie cookie = new Cookie(&quot;id&quot;, id);
			cookie.setMaxAge(60*60); // 쿠키 시간을 1시간으로 설정
			// 2. 응답에 저장
			response.addCookie(cookie);
		}else {
			//쿠키 삭제
			Cookie cookie = new Cookie(&quot;id&quot;, null);
			cookie.setMaxAge(0); //쿠키 삭제
			response.addCookie(cookie);
		}		
		mav.setViewName(&quot;redirect:/main&quot;);
		
		return mav;
	}

	//로그인 할 때 DB판별 Ajax
        @RequestMapping(value = &quot;/loginAjax&quot;,method = {RequestMethod.GET,RequestMethod.POST})
        @ResponseBody
        public Map<Object, Object> loginAjax(@RequestBody MemberDTO dto) throws Exception {
		
	      int count=0;
	      Map<Object, Object> map = new HashMap<Object, Object>();
		
	      count = memberService.memberlogin(dto);
		
	      map.put(&quot;cnt&quot;, count);
		
	      return map;
	}
}" tabindex="0" role="button">
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-copy js-clipboard-copy-icon m-2">
    <path d="M0 6.75C0 5.784.784 5 1.75 5h1.5a.75.75 0 0 1 0 1.5h-1.5a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-1.5a.75.75 0 0 1 1.5 0v1.5A1.75 1.75 0 0 1 9.25 16h-7.5A1.75 1.75 0 0 1 0 14.25Z"></path><path d="M5 1.75C5 .784 5.784 0 6.75 0h7.5C15.216 0 16 .784 16 1.75v7.5A1.75 1.75 0 0 1 14.25 11h-7.5A1.75 1.75 0 0 1 5 9.25Zm1.75-.25a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-7.5a.25.25 0 0 0-.25-.25Z"></path>
</svg>
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-check js-clipboard-check-icon color-fg-success d-none m-2">
    <path d="M13.78 4.22a.75.75 0 0 1 0 1.06l-7.25 7.25a.75.75 0 0 1-1.06 0L2.22 9.28a.751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018L6 10.94l6.72-6.72a.75.75 0 0 1 1.06 0Z"></path>
</svg>
    </clipboard-copy>
  </div></div>
</details>
<details>
<summary> MemberServiceImpl.java </summary>
<div class="highlight highlight-source-java notranslate position-relative overflow-auto"><pre><span class="pl-c">//MemberService 인터페이스를 구현한 Class</span>
<span class="pl-c1">@</span><span class="pl-c1">Service</span>(<span class="pl-s">"memberService"</span>) <span class="pl-c">//객체 생성</span>
<span class="pl-k">public</span> <span class="pl-k">class</span> <span class="pl-smi">MemberServiceImpl</span> <span class="pl-k">implements</span> <span class="pl-smi">MemberService</span> {
	
	<span class="pl-c1">@</span><span class="pl-c1">Autowired</span> <span class="pl-c">////memberMapper에 있는 sql문을 MemberServiceImpl로 읽어와서 의존성 주입하여 객체 생성한 것.</span>
	<span class="pl-k">private</span> <span class="pl-smi">MemberMapper</span> <span class="pl-s1">memberMapper</span>; <span class="pl-c">//의존성 주입</span>
	
	<span class="pl-c">//경로 : MemberController -&gt; MemberService(I) -&gt; MemberServiceImpl(C) -&gt;</span>
	<span class="pl-c">//		 MemberMapper(I) -&gt; MemberMapper.xml</span>
		
	<span class="pl-c">//로그인 할 때 Ajax를 사용해서 사용자가 입력한 값과 DB에 저장된 값 비교</span>
	<span class="pl-c1">@</span><span class="pl-c1">Override</span>
	<span class="pl-k">public</span> <span class="pl-smi">int</span> <span class="pl-en">memberlogin</span>(<span class="pl-smi">MemberDTO</span> <span class="pl-s1">dto</span>) <span class="pl-k">throws</span> <span class="pl-smi">Exception</span> {
		<span class="pl-smi">int</span> <span class="pl-s1">count</span> = <span class="pl-s1">memberMapper</span>.<span class="pl-en">memberlogin</span>(<span class="pl-s1">dto</span>);
		
		<span class="pl-k">return</span> <span class="pl-s1">count</span>;
	}

	<span class="pl-c">//하나의 User 정보 가져오기(로그인 시 Session)</span>
	<span class="pl-c1">@</span><span class="pl-c1">Override</span>
	<span class="pl-k">public</span> <span class="pl-smi">MemberDTO</span> <span class="pl-en">getReadData</span>(<span class="pl-smi">String</span> <span class="pl-s1">id</span>) <span class="pl-k">throws</span> <span class="pl-smi">Exception</span> {
		
		<span class="pl-smi">MemberDTO</span> <span class="pl-s1">dto</span> = <span class="pl-s1">memberMapper</span>.<span class="pl-en">getReadData</span>(<span class="pl-s1">id</span>);
		
		<span class="pl-k">return</span> <span class="pl-s1">dto</span>;
	}
}</pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    <clipboard-copy aria-label="Copy" class="ClipboardButton btn js-clipboard-copy m-2 p-0 tooltipped-no-delay" data-copy-feedback="Copied!" data-tooltip-direction="w" value="//MemberService 인터페이스를 구현한 Class
@Service(&quot;memberService&quot;) //객체 생성
public class MemberServiceImpl implements MemberService {
	
	@Autowired ////memberMapper에 있는 sql문을 MemberServiceImpl로 읽어와서 의존성 주입하여 객체 생성한 것.
	private MemberMapper memberMapper; //의존성 주입
	
	//경로 : MemberController -> MemberService(I) -> MemberServiceImpl(C) ->
	//		 MemberMapper(I) -> MemberMapper.xml
		
	//로그인 할 때 Ajax를 사용해서 사용자가 입력한 값과 DB에 저장된 값 비교
	@Override
	public int memberlogin(MemberDTO dto) throws Exception {
		int count = memberMapper.memberlogin(dto);
		
		return count;
	}

	//하나의 User 정보 가져오기(로그인 시 Session)
	@Override
	public MemberDTO getReadData(String id) throws Exception {
		
		MemberDTO dto = memberMapper.getReadData(id);
		
		return dto;
	}
}" tabindex="0" role="button">
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-copy js-clipboard-copy-icon m-2">
    <path d="M0 6.75C0 5.784.784 5 1.75 5h1.5a.75.75 0 0 1 0 1.5h-1.5a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-1.5a.75.75 0 0 1 1.5 0v1.5A1.75 1.75 0 0 1 9.25 16h-7.5A1.75 1.75 0 0 1 0 14.25Z"></path><path d="M5 1.75C5 .784 5.784 0 6.75 0h7.5C15.216 0 16 .784 16 1.75v7.5A1.75 1.75 0 0 1 14.25 11h-7.5A1.75 1.75 0 0 1 5 9.25Zm1.75-.25a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-7.5a.25.25 0 0 0-.25-.25Z"></path>
</svg>
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-check js-clipboard-check-icon color-fg-success d-none m-2">
    <path d="M13.78 4.22a.75.75 0 0 1 0 1.06l-7.25 7.25a.75.75 0 0 1-1.06 0L2.22 9.28a.751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018L6 10.94l6.72-6.72a.75.75 0 0 1 1.06 0Z"></path>
</svg>
    </clipboard-copy>
  </div></div>
</details>
<details>
<summary> memberMapper.xml </summary>
<div class="highlight highlight-text-xml notranslate position-relative overflow-auto"><pre>&lt;?<span class="pl-ent">xml</span><span class="pl-e"> version</span>=<span class="pl-s"><span class="pl-pds">"</span>1.0<span class="pl-pds">"</span></span><span class="pl-e"> encoding</span>=<span class="pl-s"><span class="pl-pds">"</span>UTF-8<span class="pl-pds">"</span></span>?&gt;
&lt;!<span class="pl-ent">DOCTYPE</span> <span class="pl-e">mapper</span>
PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
"http://mybatis.org/dtd/mybatis-3-mapper.dtd"&gt;

&lt;<span class="pl-ent">mapper</span> <span class="pl-e">namespace</span>=<span class="pl-s"><span class="pl-pds">"</span>com.finalProject.mapper.MemberMapper<span class="pl-pds">"</span></span>&gt;

<span class="pl-c"><span class="pl-c">&lt;!--</span> 로그인(loginChk)- ID, PW 검증 <span class="pl-c">--&gt;</span></span>
&lt;<span class="pl-ent">select</span> <span class="pl-e">id</span>=<span class="pl-s"><span class="pl-pds">"</span>memberlogin<span class="pl-pds">"</span></span> <span class="pl-e">parameterType</span>=<span class="pl-s"><span class="pl-pds">"</span>com.finalProject.dto.MemberDTO<span class="pl-pds">"</span></span> <span class="pl-e">resultType</span>=<span class="pl-s"><span class="pl-pds">"</span>Integer<span class="pl-pds">"</span></span>&gt;
	select count(*) from moviemember
	where id=#{id} and pwd = #{pwd}
&lt;/<span class="pl-ent">select</span>&gt;
&lt;/<span class="pl-ent">mapper</span>&gt;</pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    <clipboard-copy aria-label="Copy" class="ClipboardButton btn js-clipboard-copy m-2 p-0 tooltipped-no-delay" data-copy-feedback="Copied!" data-tooltip-direction="w" value="<?xml version=&quot;1.0&quot; encoding=&quot;UTF-8&quot;?>
<!DOCTYPE mapper
PUBLIC &quot;-//mybatis.org//DTD Mapper 3.0//EN&quot;
&quot;http://mybatis.org/dtd/mybatis-3-mapper.dtd&quot;>

<mapper namespace=&quot;com.finalProject.mapper.MemberMapper&quot;>

<!-- 로그인(loginChk)- ID, PW 검증 -->
<select id=&quot;memberlogin&quot; parameterType=&quot;com.finalProject.dto.MemberDTO&quot; resultType=&quot;Integer&quot;>
	select count(*) from moviemember
	where id=#{id} and pwd = #{pwd}
</select>
</mapper>" tabindex="0" role="button">
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-copy js-clipboard-copy-icon m-2">
    <path d="M0 6.75C0 5.784.784 5 1.75 5h1.5a.75.75 0 0 1 0 1.5h-1.5a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-1.5a.75.75 0 0 1 1.5 0v1.5A1.75 1.75 0 0 1 9.25 16h-7.5A1.75 1.75 0 0 1 0 14.25Z"></path><path d="M5 1.75C5 .784 5.784 0 6.75 0h7.5C15.216 0 16 .784 16 1.75v7.5A1.75 1.75 0 0 1 14.25 11h-7.5A1.75 1.75 0 0 1 5 9.25Zm1.75-.25a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-7.5a.25.25 0 0 0-.25-.25Z"></path>
</svg>
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-check js-clipboard-check-icon color-fg-success d-none m-2">
    <path d="M13.78 4.22a.75.75 0 0 1 0 1.06l-7.25 7.25a.75.75 0 0 1-1.06 0L2.22 9.28a.751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018L6 10.94l6.72-6.72a.75.75 0 0 1 1.06 0Z"></path>
</svg>
    </clipboard-copy>
  </div></div>
</details>
<h3><a id="user-content--view" class="anchor" aria-hidden="true" tabindex="-1" href="#-view"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a>📷 View</h3>
<details>
<summary> Image </summary>
<p><img src="https://github.com/chaehyuenwoo/SpringBoot-Project-MEGABOX/raw/main/%ED%99%94%EB%A9%B4%20%EC%BA%A1%EC%B3%90/%ED%9A%8C%EC%9B%90%EA%B4%80%EB%A6%AC/%EB%A1%9C%EA%B7%B8%EC%9D%B8.png" alt="Login 화면"></p>
</details>
<hr>
<h3><a id="user-content-️-id-찾기" class="anchor" aria-hidden="true" tabindex="-1" href="#️-id-찾기"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a>✔️ ID 찾기</h3>
<ul>
<li>회원 가입할 때 작성한 이름과 이메일을 DB에서 가져와서 사용자가 입력한 값과 비교를 해서 값이 일치할 때 사용자의 ID를 보여준다.</li>
</ul>
<h3><a id="user-content--code-1" class="anchor" aria-hidden="true" tabindex="-1" href="#-code-1"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a>💻 code</h3>
<details>
<summary> MemberController.java </summary>
<div class="highlight highlight-source-java notranslate position-relative overflow-auto"><pre><span class="pl-c">//로그인 - 회원 가입 컨트롤러</span>
<span class="pl-c1">@</span><span class="pl-c1">RestController</span>(<span class="pl-s">"memberController"</span>)
<span class="pl-c1">@</span><span class="pl-c1">RequestMapping</span>(<span class="pl-s">"/movie"</span>)
<span class="pl-k">public</span> <span class="pl-k">class</span> <span class="pl-smi">MemberController</span> {
		
	<span class="pl-c">//얘를 호출하면 MemberServiceImpl이 딸려 들어옴</span>
	<span class="pl-c1">@</span><span class="pl-c1">Resource</span>
	<span class="pl-k">private</span> <span class="pl-smi">MemberService</span> <span class="pl-s1">memberService</span>;

	<span class="pl-c">// ID 찾기 화면</span>
	<span class="pl-c1">@</span><span class="pl-c1">RequestMapping</span>(<span class="pl-s1">value</span> = <span class="pl-s">"/searchId"</span>, <span class="pl-s1">method</span> = {<span class="pl-smi">RequestMethod</span>.<span class="pl-c1">POST</span>, <span class="pl-smi">RequestMethod</span>.<span class="pl-c1">GET</span>})
	<span class="pl-k">public</span> <span class="pl-smi">ModelAndView</span> <span class="pl-en">searchId</span>(<span class="pl-smi">HttpServletRequest</span> <span class="pl-s1">request</span>, <span class="pl-smi">HttpServletResponse</span> <span class="pl-s1">response</span>) {
		
		<span class="pl-smi">ModelAndView</span> <span class="pl-s1">mav</span> = <span class="pl-k">new</span> <span class="pl-smi">ModelAndView</span>();
		
		<span class="pl-s1">mav</span>.<span class="pl-en">setViewName</span>(<span class="pl-s">"member/searchId"</span>);
		
		<span class="pl-k">return</span> <span class="pl-s1">mav</span>;
	}
	
	<span class="pl-c">// ID찾기 화면 처리</span>
	<span class="pl-c1">@</span><span class="pl-c1">RequestMapping</span>(<span class="pl-s1">value</span> = <span class="pl-s">"/searchId_ok"</span>, <span class="pl-s1">method</span> = {<span class="pl-smi">RequestMethod</span>.<span class="pl-c1">POST</span>, <span class="pl-smi">RequestMethod</span>.<span class="pl-c1">GET</span>})
	<span class="pl-k">public</span> <span class="pl-smi">ModelAndView</span> <span class="pl-en">searchId_ok</span>(<span class="pl-smi">MemberDTO</span> <span class="pl-s1">dto</span>, <span class="pl-smi">HttpServletRequest</span> <span class="pl-s1">request</span>, <span class="pl-smi">HttpServletResponse</span> <span class="pl-s1">response</span>) <span class="pl-k">throws</span> <span class="pl-smi">Exception</span> {
		
		<span class="pl-smi">ModelAndView</span> <span class="pl-s1">mav</span> = <span class="pl-k">new</span> <span class="pl-smi">ModelAndView</span>();
		<span class="pl-s1">dto</span>.<span class="pl-en">getEmail1</span>();
		<span class="pl-smi">String</span> <span class="pl-s1">id</span> = <span class="pl-s1">memberService</span>.<span class="pl-en">findId</span>(<span class="pl-s1">dto</span>);
		<span class="pl-s1">request</span>.<span class="pl-en">setAttribute</span>(<span class="pl-s">"id"</span>, <span class="pl-s1">id</span>);
		
		<span class="pl-s1">mav</span>.<span class="pl-en">setViewName</span>(<span class="pl-s">"member/searchId_com"</span>);
		
		<span class="pl-k">return</span> <span class="pl-s1">mav</span>;
	}
	
	<span class="pl-c">//Id 찾기 DB판별 Ajax</span>
	<span class="pl-c1">@</span><span class="pl-c1">RequestMapping</span>(<span class="pl-s1">value</span> = <span class="pl-s">"/idAjax"</span>,<span class="pl-s1">method</span> = {<span class="pl-smi">RequestMethod</span>.<span class="pl-c1">GET</span>,<span class="pl-smi">RequestMethod</span>.<span class="pl-c1">POST</span>})
        <span class="pl-c1">@</span><span class="pl-c1">ResponseBody</span>
        <span class="pl-k">public</span> <span class="pl-smi">Map</span>&lt;<span class="pl-smi">Object</span>, <span class="pl-smi">Object</span>&gt; <span class="pl-en">idAjax</span>(<span class="pl-c1">@</span><span class="pl-c1">RequestBody</span> <span class="pl-smi">MemberDTO</span> <span class="pl-s1">dto</span> ) <span class="pl-k">throws</span> <span class="pl-smi">Exception</span> {
        
            <span class="pl-smi">String</span> <span class="pl-s1">id</span>=<span class="pl-s">""</span>;
            <span class="pl-smi">Map</span>&lt;<span class="pl-smi">Object</span>, <span class="pl-smi">Object</span>&gt; <span class="pl-s1">map</span> = <span class="pl-k">new</span> <span class="pl-smi">HashMap</span>&lt;<span class="pl-smi">Object</span>, <span class="pl-smi">Object</span>&gt;();
 
            <span class="pl-s1">id</span> = <span class="pl-s1">memberService</span>.<span class="pl-en">findId</span>(<span class="pl-s1">dto</span>);
        
            <span class="pl-s1">map</span>.<span class="pl-en">put</span>(<span class="pl-s">"cnt"</span>, <span class="pl-s1">id</span>);
 
            <span class="pl-k">return</span> <span class="pl-s1">map</span>;
        }
}</pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    <clipboard-copy aria-label="Copy" class="ClipboardButton btn js-clipboard-copy m-2 p-0 tooltipped-no-delay" data-copy-feedback="Copied!" data-tooltip-direction="w" value="//로그인 - 회원 가입 컨트롤러
@RestController(&quot;memberController&quot;)
@RequestMapping(&quot;/movie&quot;)
public class MemberController {
		
	//얘를 호출하면 MemberServiceImpl이 딸려 들어옴
	@Resource
	private MemberService memberService;

	// ID 찾기 화면
	@RequestMapping(value = &quot;/searchId&quot;, method = {RequestMethod.POST, RequestMethod.GET})
	public ModelAndView searchId(HttpServletRequest request, HttpServletResponse response) {
		
		ModelAndView mav = new ModelAndView();
		
		mav.setViewName(&quot;member/searchId&quot;);
		
		return mav;
	}
	
	// ID찾기 화면 처리
	@RequestMapping(value = &quot;/searchId_ok&quot;, method = {RequestMethod.POST, RequestMethod.GET})
	public ModelAndView searchId_ok(MemberDTO dto, HttpServletRequest request, HttpServletResponse response) throws Exception {
		
		ModelAndView mav = new ModelAndView();
		dto.getEmail1();
		String id = memberService.findId(dto);
		request.setAttribute(&quot;id&quot;, id);
		
		mav.setViewName(&quot;member/searchId_com&quot;);
		
		return mav;
	}
	
	//Id 찾기 DB판별 Ajax
	@RequestMapping(value = &quot;/idAjax&quot;,method = {RequestMethod.GET,RequestMethod.POST})
        @ResponseBody
        public Map<Object, Object> idAjax(@RequestBody MemberDTO dto ) throws Exception {
        
            String id=&quot;&quot;;
            Map<Object, Object> map = new HashMap<Object, Object>();
 
            id = memberService.findId(dto);
        
            map.put(&quot;cnt&quot;, id);
 
            return map;
        }
}" tabindex="0" role="button">
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-copy js-clipboard-copy-icon m-2">
    <path d="M0 6.75C0 5.784.784 5 1.75 5h1.5a.75.75 0 0 1 0 1.5h-1.5a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-1.5a.75.75 0 0 1 1.5 0v1.5A1.75 1.75 0 0 1 9.25 16h-7.5A1.75 1.75 0 0 1 0 14.25Z"></path><path d="M5 1.75C5 .784 5.784 0 6.75 0h7.5C15.216 0 16 .784 16 1.75v7.5A1.75 1.75 0 0 1 14.25 11h-7.5A1.75 1.75 0 0 1 5 9.25Zm1.75-.25a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-7.5a.25.25 0 0 0-.25-.25Z"></path>
</svg>
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-check js-clipboard-check-icon color-fg-success d-none m-2">
    <path d="M13.78 4.22a.75.75 0 0 1 0 1.06l-7.25 7.25a.75.75 0 0 1-1.06 0L2.22 9.28a.751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018L6 10.94l6.72-6.72a.75.75 0 0 1 1.06 0Z"></path>
</svg>
    </clipboard-copy>
  </div></div>
</details>
<details>
<summary> MemberServiceImpl.java </summary>
<div class="highlight highlight-source-java notranslate position-relative overflow-auto"><pre><span class="pl-c">//MemberService 인터페이스를 구현한 Class</span>
<span class="pl-c1">@</span><span class="pl-c1">Service</span>(<span class="pl-s">"memberService"</span>) <span class="pl-c">//객체 생성</span>
<span class="pl-k">public</span> <span class="pl-k">class</span> <span class="pl-smi">MemberServiceImpl</span> <span class="pl-k">implements</span> <span class="pl-smi">MemberService</span> {
	
	<span class="pl-c1">@</span><span class="pl-c1">Autowired</span> <span class="pl-c">////memberMapper에 있는 sql문을 MemberServiceImpl로 읽어와서 의존성 주입하여 객체 생성한 것.</span>
	<span class="pl-k">private</span> <span class="pl-smi">MemberMapper</span> <span class="pl-s1">memberMapper</span>; <span class="pl-c">//의존성 주입</span>
		
	<span class="pl-c">// ID 찾기</span>
	<span class="pl-c1">@</span><span class="pl-c1">Override</span>
	<span class="pl-k">public</span> <span class="pl-smi">String</span> <span class="pl-en">findId</span>(<span class="pl-smi">MemberDTO</span> <span class="pl-s1">dto</span>) <span class="pl-k">throws</span> <span class="pl-smi">Exception</span> {
		
		<span class="pl-smi">String</span> <span class="pl-s1">id</span> = <span class="pl-s1">memberMapper</span>.<span class="pl-en">findId</span>(<span class="pl-s1">dto</span>);
		
		<span class="pl-k">return</span> <span class="pl-s1">id</span>;
	}
}</pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    <clipboard-copy aria-label="Copy" class="ClipboardButton btn js-clipboard-copy m-2 p-0 tooltipped-no-delay" data-copy-feedback="Copied!" data-tooltip-direction="w" value="//MemberService 인터페이스를 구현한 Class
@Service(&quot;memberService&quot;) //객체 생성
public class MemberServiceImpl implements MemberService {
	
	@Autowired ////memberMapper에 있는 sql문을 MemberServiceImpl로 읽어와서 의존성 주입하여 객체 생성한 것.
	private MemberMapper memberMapper; //의존성 주입
		
	// ID 찾기
	@Override
	public String findId(MemberDTO dto) throws Exception {
		
		String id = memberMapper.findId(dto);
		
		return id;
	}
}" tabindex="0" role="button">
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-copy js-clipboard-copy-icon m-2">
    <path d="M0 6.75C0 5.784.784 5 1.75 5h1.5a.75.75 0 0 1 0 1.5h-1.5a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-1.5a.75.75 0 0 1 1.5 0v1.5A1.75 1.75 0 0 1 9.25 16h-7.5A1.75 1.75 0 0 1 0 14.25Z"></path><path d="M5 1.75C5 .784 5.784 0 6.75 0h7.5C15.216 0 16 .784 16 1.75v7.5A1.75 1.75 0 0 1 14.25 11h-7.5A1.75 1.75 0 0 1 5 9.25Zm1.75-.25a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-7.5a.25.25 0 0 0-.25-.25Z"></path>
</svg>
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-check js-clipboard-check-icon color-fg-success d-none m-2">
    <path d="M13.78 4.22a.75.75 0 0 1 0 1.06l-7.25 7.25a.75.75 0 0 1-1.06 0L2.22 9.28a.751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018L6 10.94l6.72-6.72a.75.75 0 0 1 1.06 0Z"></path>
</svg>
    </clipboard-copy>
  </div></div>
</details>
<details>
<summary> memberMapper.xml </summary>
<div class="highlight highlight-text-xml notranslate position-relative overflow-auto"><pre>&lt;?<span class="pl-ent">xml</span><span class="pl-e"> version</span>=<span class="pl-s"><span class="pl-pds">"</span>1.0<span class="pl-pds">"</span></span><span class="pl-e"> encoding</span>=<span class="pl-s"><span class="pl-pds">"</span>UTF-8<span class="pl-pds">"</span></span>?&gt;
&lt;!<span class="pl-ent">DOCTYPE</span> <span class="pl-e">mapper</span>
PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
"http://mybatis.org/dtd/mybatis-3-mapper.dtd"&gt;

&lt;<span class="pl-ent">mapper</span> <span class="pl-e">namespace</span>=<span class="pl-s"><span class="pl-pds">"</span>com.finalProject.mapper.MemberMapper<span class="pl-pds">"</span></span>&gt;

<span class="pl-c"><span class="pl-c">&lt;!--</span> ID 찾기 <span class="pl-c">--&gt;</span></span>
&lt;<span class="pl-ent">select</span> <span class="pl-e">id</span>=<span class="pl-s"><span class="pl-pds">"</span>findId<span class="pl-pds">"</span></span> <span class="pl-e">parameterType</span>=<span class="pl-s"><span class="pl-pds">"</span>com.finalProject.dto.MemberDTO<span class="pl-pds">"</span></span> <span class="pl-e">resultType</span>=<span class="pl-s"><span class="pl-pds">"</span>String<span class="pl-pds">"</span></span>&gt;
     select id from moviemember
     where name = #{name} and email1=#{email1}
&lt;/<span class="pl-ent">select</span>&gt;
&lt;/<span class="pl-ent">mapper</span>&gt;</pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    <clipboard-copy aria-label="Copy" class="ClipboardButton btn js-clipboard-copy m-2 p-0 tooltipped-no-delay" data-copy-feedback="Copied!" data-tooltip-direction="w" value="<?xml version=&quot;1.0&quot; encoding=&quot;UTF-8&quot;?>
<!DOCTYPE mapper
PUBLIC &quot;-//mybatis.org//DTD Mapper 3.0//EN&quot;
&quot;http://mybatis.org/dtd/mybatis-3-mapper.dtd&quot;>

<mapper namespace=&quot;com.finalProject.mapper.MemberMapper&quot;>

<!-- ID 찾기 -->
<select id=&quot;findId&quot; parameterType=&quot;com.finalProject.dto.MemberDTO&quot; resultType=&quot;String&quot;>
     select id from moviemember
     where name = #{name} and email1=#{email1}
</select>
</mapper>" tabindex="0" role="button">
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-copy js-clipboard-copy-icon m-2">
    <path d="M0 6.75C0 5.784.784 5 1.75 5h1.5a.75.75 0 0 1 0 1.5h-1.5a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-1.5a.75.75 0 0 1 1.5 0v1.5A1.75 1.75 0 0 1 9.25 16h-7.5A1.75 1.75 0 0 1 0 14.25Z"></path><path d="M5 1.75C5 .784 5.784 0 6.75 0h7.5C15.216 0 16 .784 16 1.75v7.5A1.75 1.75 0 0 1 14.25 11h-7.5A1.75 1.75 0 0 1 5 9.25Zm1.75-.25a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-7.5a.25.25 0 0 0-.25-.25Z"></path>
</svg>
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-check js-clipboard-check-icon color-fg-success d-none m-2">
    <path d="M13.78 4.22a.75.75 0 0 1 0 1.06l-7.25 7.25a.75.75 0 0 1-1.06 0L2.22 9.28a.751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018L6 10.94l6.72-6.72a.75.75 0 0 1 1.06 0Z"></path>
</svg>
    </clipboard-copy>
  </div></div>
</details>
<h3><a id="user-content--view-1" class="anchor" aria-hidden="true" tabindex="-1" href="#-view-1"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a>📷 View</h3>
<details>
<summary> Image </summary>
<p><img src="https://github.com/chaehyuenwoo/SpringBoot-Project-MEGABOX/raw/main/%ED%99%94%EB%A9%B4%20%EC%BA%A1%EC%B3%90/%ED%9A%8C%EC%9B%90%EA%B4%80%EB%A6%AC/ID%EC%B0%BE%EA%B8%B0.png" alt="ID 찾기 화면">
<img src="https://github.com/chaehyuenwoo/SpringBoot-Project-MEGABOX/raw/main/%ED%99%94%EB%A9%B4%20%EC%BA%A1%EC%B3%90/%ED%9A%8C%EC%9B%90%EA%B4%80%EB%A6%AC/ID%EC%B0%BE%EA%B8%B0%20%EA%B2%B0%EA%B3%BC%ED%99%94%EB%A9%B4.png" alt="ID 찾기 결과"></p>
</details>
<hr>
<h3><a id="user-content-️-pw-찾기" class="anchor" aria-hidden="true" tabindex="-1" href="#️-pw-찾기"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a>✔️ PW 찾기</h3>
<ul>
<li>회원 가입할 때 작성한 이름과 이메일을 DB에서 가져와서 사용자가 입력한 값과 비교를 해서 값이 일치할 때 사용자의 ID를 보여준다.</li>
</ul>
<h3><a id="user-content--code-2" class="anchor" aria-hidden="true" tabindex="-1" href="#-code-2"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a>💻 code</h3>
<details>
<summary> MemberController.java </summary>
<div class="highlight highlight-source-java notranslate position-relative overflow-auto"><pre><span class="pl-c">//로그인 - 회원 가입 컨트롤러</span>
<span class="pl-c1">@</span><span class="pl-c1">RestController</span>(<span class="pl-s">"memberController"</span>)
<span class="pl-c1">@</span><span class="pl-c1">RequestMapping</span>(<span class="pl-s">"/movie"</span>)
<span class="pl-k">public</span> <span class="pl-k">class</span> <span class="pl-smi">MemberController</span> {
		
	<span class="pl-c">//얘를 호출하면 MemberServiceImpl이 딸려 들어옴</span>
	<span class="pl-c1">@</span><span class="pl-c1">Resource</span>
	<span class="pl-k">private</span> <span class="pl-smi">MemberService</span> <span class="pl-s1">memberService</span>;

	<span class="pl-c">// PW 찾기 화면</span>
	<span class="pl-c1">@</span><span class="pl-c1">RequestMapping</span>(<span class="pl-s1">value</span> = <span class="pl-s">"/searchPw"</span>, <span class="pl-s1">method</span> = {<span class="pl-smi">RequestMethod</span>.<span class="pl-c1">POST</span>, <span class="pl-smi">RequestMethod</span>.<span class="pl-c1">GET</span>})
	<span class="pl-k">public</span> <span class="pl-smi">ModelAndView</span> <span class="pl-en">searchPw</span>(<span class="pl-smi">HttpServletRequest</span> <span class="pl-s1">request</span>, <span class="pl-smi">HttpServletResponse</span> <span class="pl-s1">response</span>) {
		
		<span class="pl-smi">ModelAndView</span> <span class="pl-s1">mav</span> = <span class="pl-k">new</span> <span class="pl-smi">ModelAndView</span>();
		
		<span class="pl-s1">mav</span>.<span class="pl-en">setViewName</span>(<span class="pl-s">"member/searchPw"</span>);
		
		<span class="pl-k">return</span> <span class="pl-s1">mav</span>;
	}
	
	<span class="pl-c">// PW 찾기 화면 처리</span>
	<span class="pl-c1">@</span><span class="pl-c1">RequestMapping</span>(<span class="pl-s1">value</span> = <span class="pl-s">"/searchPw_ok"</span>, <span class="pl-s1">method</span> = {<span class="pl-smi">RequestMethod</span>.<span class="pl-c1">POST</span>, <span class="pl-smi">RequestMethod</span>.<span class="pl-c1">GET</span>})
	<span class="pl-k">public</span> <span class="pl-smi">ModelAndView</span> <span class="pl-en">searchPw_ok</span>(<span class="pl-smi">MemberDTO</span> <span class="pl-s1">dto</span>, <span class="pl-smi">HttpServletRequest</span> <span class="pl-s1">request</span>, <span class="pl-smi">HttpServletResponse</span> <span class="pl-s1">response</span>) <span class="pl-k">throws</span> <span class="pl-smi">Exception</span> {
		
		<span class="pl-smi">ModelAndView</span> <span class="pl-s1">mav</span> = <span class="pl-k">new</span> <span class="pl-smi">ModelAndView</span>();
		<span class="pl-c">//dto.getEmail1();</span>
		<span class="pl-c">//String id = memberService.findId(dto);</span>
		<span class="pl-c">//request.setAttribute("id", id);</span>
		
		<span class="pl-s1">dto</span>.<span class="pl-en">getName</span>();
		<span class="pl-smi">String</span> <span class="pl-s1">pw</span> = <span class="pl-s1">memberService</span>.<span class="pl-en">findPw</span>(<span class="pl-s1">dto</span>);
		<span class="pl-s1">request</span>.<span class="pl-en">setAttribute</span>(<span class="pl-s">"pw"</span>, <span class="pl-s1">pw</span>);
		
		
		<span class="pl-s1">mav</span>.<span class="pl-en">setViewName</span>(<span class="pl-s">"member/searchPw_com"</span>);
		
		<span class="pl-k">return</span> <span class="pl-s1">mav</span>;
	}	
	
	<span class="pl-c">// PW 찾기 DB 판별 Ajax</span>
	<span class="pl-c1">@</span><span class="pl-c1">RequestMapping</span>(<span class="pl-s1">value</span> = <span class="pl-s">"/pwAjax"</span>,<span class="pl-s1">method</span> = {<span class="pl-smi">RequestMethod</span>.<span class="pl-c1">GET</span>,<span class="pl-smi">RequestMethod</span>.<span class="pl-c1">POST</span>})
        <span class="pl-c1">@</span><span class="pl-c1">ResponseBody</span>
        <span class="pl-k">public</span> <span class="pl-smi">Map</span>&lt;<span class="pl-smi">Object</span>, <span class="pl-smi">Object</span>&gt; <span class="pl-en">pwAjax</span>(<span class="pl-c1">@</span><span class="pl-c1">RequestBody</span> <span class="pl-smi">MemberDTO</span> <span class="pl-s1">dto</span> ) <span class="pl-k">throws</span> <span class="pl-smi">Exception</span> {
        
		<span class="pl-smi">String</span> <span class="pl-s1">pw</span>=<span class="pl-s">""</span>;
		<span class="pl-smi">Map</span>&lt;<span class="pl-smi">Object</span>, <span class="pl-smi">Object</span>&gt; <span class="pl-s1">map</span> = <span class="pl-k">new</span> <span class="pl-smi">HashMap</span>&lt;<span class="pl-smi">Object</span>, <span class="pl-smi">Object</span>&gt;();
		<span class="pl-s1">pw</span> = <span class="pl-s1">memberService</span>.<span class="pl-en">findPw</span>(<span class="pl-s1">dto</span>);
		<span class="pl-s1">map</span>.<span class="pl-en">put</span>(<span class="pl-s">"cnt"</span>, <span class="pl-s1">pw</span>);
 
        <span class="pl-k">return</span> <span class="pl-s1">map</span>;
    }		

}</pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    <clipboard-copy aria-label="Copy" class="ClipboardButton btn js-clipboard-copy m-2 p-0 tooltipped-no-delay" data-copy-feedback="Copied!" data-tooltip-direction="w" value="//로그인 - 회원 가입 컨트롤러
@RestController(&quot;memberController&quot;)
@RequestMapping(&quot;/movie&quot;)
public class MemberController {
		
	//얘를 호출하면 MemberServiceImpl이 딸려 들어옴
	@Resource
	private MemberService memberService;

	// PW 찾기 화면
	@RequestMapping(value = &quot;/searchPw&quot;, method = {RequestMethod.POST, RequestMethod.GET})
	public ModelAndView searchPw(HttpServletRequest request, HttpServletResponse response) {
		
		ModelAndView mav = new ModelAndView();
		
		mav.setViewName(&quot;member/searchPw&quot;);
		
		return mav;
	}
	
	// PW 찾기 화면 처리
	@RequestMapping(value = &quot;/searchPw_ok&quot;, method = {RequestMethod.POST, RequestMethod.GET})
	public ModelAndView searchPw_ok(MemberDTO dto, HttpServletRequest request, HttpServletResponse response) throws Exception {
		
		ModelAndView mav = new ModelAndView();
		//dto.getEmail1();
		//String id = memberService.findId(dto);
		//request.setAttribute(&quot;id&quot;, id);
		
		dto.getName();
		String pw = memberService.findPw(dto);
		request.setAttribute(&quot;pw&quot;, pw);
		
		
		mav.setViewName(&quot;member/searchPw_com&quot;);
		
		return mav;
	}	
	
	// PW 찾기 DB 판별 Ajax
	@RequestMapping(value = &quot;/pwAjax&quot;,method = {RequestMethod.GET,RequestMethod.POST})
        @ResponseBody
        public Map<Object, Object> pwAjax(@RequestBody MemberDTO dto ) throws Exception {
        
		String pw=&quot;&quot;;
		Map<Object, Object> map = new HashMap<Object, Object>();
		pw = memberService.findPw(dto);
		map.put(&quot;cnt&quot;, pw);
 
        return map;
    }		

}" tabindex="0" role="button">
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-copy js-clipboard-copy-icon m-2">
    <path d="M0 6.75C0 5.784.784 5 1.75 5h1.5a.75.75 0 0 1 0 1.5h-1.5a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-1.5a.75.75 0 0 1 1.5 0v1.5A1.75 1.75 0 0 1 9.25 16h-7.5A1.75 1.75 0 0 1 0 14.25Z"></path><path d="M5 1.75C5 .784 5.784 0 6.75 0h7.5C15.216 0 16 .784 16 1.75v7.5A1.75 1.75 0 0 1 14.25 11h-7.5A1.75 1.75 0 0 1 5 9.25Zm1.75-.25a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-7.5a.25.25 0 0 0-.25-.25Z"></path>
</svg>
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-check js-clipboard-check-icon color-fg-success d-none m-2">
    <path d="M13.78 4.22a.75.75 0 0 1 0 1.06l-7.25 7.25a.75.75 0 0 1-1.06 0L2.22 9.28a.751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018L6 10.94l6.72-6.72a.75.75 0 0 1 1.06 0Z"></path>
</svg>
    </clipboard-copy>
  </div></div>
</details>
<details>
<summary> MemberServiceImpl.java </summary>
<div class="highlight highlight-source-java notranslate position-relative overflow-auto"><pre><span class="pl-c">//MemberService 인터페이스를 구현한 Class</span>
<span class="pl-c1">@</span><span class="pl-c1">Service</span>(<span class="pl-s">"memberService"</span>) <span class="pl-c">//객체 생성</span>
<span class="pl-k">public</span> <span class="pl-k">class</span> <span class="pl-smi">MemberServiceImpl</span> <span class="pl-k">implements</span> <span class="pl-smi">MemberService</span> {
	
	<span class="pl-c1">@</span><span class="pl-c1">Autowired</span> <span class="pl-c">////memberMapper에 있는 sql문을 MemberServiceImpl로 읽어와서 의존성 주입하여 객체 생성한 것.</span>
	<span class="pl-k">private</span> <span class="pl-smi">MemberMapper</span> <span class="pl-s1">memberMapper</span>; <span class="pl-c">//의존성 주입</span>
		
	<span class="pl-c">// PW 찾기</span>
	<span class="pl-c1">@</span><span class="pl-c1">Override</span>
	<span class="pl-k">public</span> <span class="pl-smi">String</span> <span class="pl-en">findPw</span>(<span class="pl-smi">MemberDTO</span> <span class="pl-s1">dto</span>) <span class="pl-k">throws</span> <span class="pl-smi">Exception</span> {
		
		<span class="pl-smi">String</span> <span class="pl-s1">pw</span> = <span class="pl-s1">memberMapper</span>.<span class="pl-en">findPw</span>(<span class="pl-s1">dto</span>);
		
		<span class="pl-k">return</span> <span class="pl-s1">pw</span>;
	}
}</pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    <clipboard-copy aria-label="Copy" class="ClipboardButton btn js-clipboard-copy m-2 p-0 tooltipped-no-delay" data-copy-feedback="Copied!" data-tooltip-direction="w" value="//MemberService 인터페이스를 구현한 Class
@Service(&quot;memberService&quot;) //객체 생성
public class MemberServiceImpl implements MemberService {
	
	@Autowired ////memberMapper에 있는 sql문을 MemberServiceImpl로 읽어와서 의존성 주입하여 객체 생성한 것.
	private MemberMapper memberMapper; //의존성 주입
		
	// PW 찾기
	@Override
	public String findPw(MemberDTO dto) throws Exception {
		
		String pw = memberMapper.findPw(dto);
		
		return pw;
	}
}" tabindex="0" role="button">
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-copy js-clipboard-copy-icon m-2">
    <path d="M0 6.75C0 5.784.784 5 1.75 5h1.5a.75.75 0 0 1 0 1.5h-1.5a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-1.5a.75.75 0 0 1 1.5 0v1.5A1.75 1.75 0 0 1 9.25 16h-7.5A1.75 1.75 0 0 1 0 14.25Z"></path><path d="M5 1.75C5 .784 5.784 0 6.75 0h7.5C15.216 0 16 .784 16 1.75v7.5A1.75 1.75 0 0 1 14.25 11h-7.5A1.75 1.75 0 0 1 5 9.25Zm1.75-.25a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-7.5a.25.25 0 0 0-.25-.25Z"></path>
</svg>
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-check js-clipboard-check-icon color-fg-success d-none m-2">
    <path d="M13.78 4.22a.75.75 0 0 1 0 1.06l-7.25 7.25a.75.75 0 0 1-1.06 0L2.22 9.28a.751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018L6 10.94l6.72-6.72a.75.75 0 0 1 1.06 0Z"></path>
</svg>
    </clipboard-copy>
  </div></div>
</details>
<details>
<summary> memberMapper.xml </summary>
<div class="highlight highlight-text-xml notranslate position-relative overflow-auto"><pre>&lt;?<span class="pl-ent">xml</span><span class="pl-e"> version</span>=<span class="pl-s"><span class="pl-pds">"</span>1.0<span class="pl-pds">"</span></span><span class="pl-e"> encoding</span>=<span class="pl-s"><span class="pl-pds">"</span>UTF-8<span class="pl-pds">"</span></span>?&gt;
&lt;!<span class="pl-ent">DOCTYPE</span> <span class="pl-e">mapper</span>
PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
"http://mybatis.org/dtd/mybatis-3-mapper.dtd"&gt;

&lt;<span class="pl-ent">mapper</span> <span class="pl-e">namespace</span>=<span class="pl-s"><span class="pl-pds">"</span>com.finalProject.mapper.MemberMapper<span class="pl-pds">"</span></span>&gt;

<span class="pl-c"><span class="pl-c">&lt;!--</span> PW 찾기 <span class="pl-c">--&gt;</span></span>
&lt;<span class="pl-ent">select</span> <span class="pl-e">id</span>=<span class="pl-s"><span class="pl-pds">"</span>findPw<span class="pl-pds">"</span></span> <span class="pl-e">parameterType</span>=<span class="pl-s"><span class="pl-pds">"</span>com.finalProject.dto.MemberDTO<span class="pl-pds">"</span></span> <span class="pl-e">resultType</span>=<span class="pl-s"><span class="pl-pds">"</span>String<span class="pl-pds">"</span></span>&gt;
     select pwd from moviemember
     where id = #{id} and name=#{name}
&lt;/<span class="pl-ent">select</span>&gt;
&lt;/<span class="pl-ent">mapper</span>&gt;</pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    <clipboard-copy aria-label="Copy" class="ClipboardButton btn js-clipboard-copy m-2 p-0 tooltipped-no-delay" data-copy-feedback="Copied!" data-tooltip-direction="w" value="<?xml version=&quot;1.0&quot; encoding=&quot;UTF-8&quot;?>
<!DOCTYPE mapper
PUBLIC &quot;-//mybatis.org//DTD Mapper 3.0//EN&quot;
&quot;http://mybatis.org/dtd/mybatis-3-mapper.dtd&quot;>

<mapper namespace=&quot;com.finalProject.mapper.MemberMapper&quot;>

<!-- PW 찾기 -->
<select id=&quot;findPw&quot; parameterType=&quot;com.finalProject.dto.MemberDTO&quot; resultType=&quot;String&quot;>
     select pwd from moviemember
     where id = #{id} and name=#{name}
</select>
</mapper>" tabindex="0" role="button">
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-copy js-clipboard-copy-icon m-2">
    <path d="M0 6.75C0 5.784.784 5 1.75 5h1.5a.75.75 0 0 1 0 1.5h-1.5a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-1.5a.75.75 0 0 1 1.5 0v1.5A1.75 1.75 0 0 1 9.25 16h-7.5A1.75 1.75 0 0 1 0 14.25Z"></path><path d="M5 1.75C5 .784 5.784 0 6.75 0h7.5C15.216 0 16 .784 16 1.75v7.5A1.75 1.75 0 0 1 14.25 11h-7.5A1.75 1.75 0 0 1 5 9.25Zm1.75-.25a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-7.5a.25.25 0 0 0-.25-.25Z"></path>
</svg>
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-check js-clipboard-check-icon color-fg-success d-none m-2">
    <path d="M13.78 4.22a.75.75 0 0 1 0 1.06l-7.25 7.25a.75.75 0 0 1-1.06 0L2.22 9.28a.751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018L6 10.94l6.72-6.72a.75.75 0 0 1 1.06 0Z"></path>
</svg>
    </clipboard-copy>
  </div></div>
</details>
<h3><a id="user-content--view-2" class="anchor" aria-hidden="true" tabindex="-1" href="#-view-2"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a>📷 View</h3>
<details>
<summary> Image </summary>
<p><img src="https://github.com/chaehyuenwoo/SpringBoot-Project-MEGABOX/raw/main/%ED%99%94%EB%A9%B4%20%EC%BA%A1%EC%B3%90/%ED%9A%8C%EC%9B%90%EA%B4%80%EB%A6%AC/%EB%B9%84%EB%B0%80%EB%B2%88%ED%98%B8%20%EC%B0%BE%EA%B8%B0.png" alt="PW 찾기 화면">
<img src="https://github.com/chaehyuenwoo/SpringBoot-Project-MEGABOX/raw/main/%ED%99%94%EB%A9%B4%20%EC%BA%A1%EC%B3%90/%ED%9A%8C%EC%9B%90%EA%B4%80%EB%A6%AC/PW%EC%B0%BE%EA%B8%B0%20%EA%B2%B0%EA%B3%BC%ED%99%94%EB%A9%B4.png" alt="PW 찾기 결과"></p>
</details>

              </div>