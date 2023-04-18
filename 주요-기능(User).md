# 📌 User

### 🚩 회원가입

- 회원가입 Form에서 Bean Validation을 통해 입력 값을 검증하여 형식에 맞지 않으면 화면에 Text를 뿌려준다.
  - `@GroupSequence`를 이용해서 검증 우선순위 설정
- 회원 ID를 통해서 이미 존재하는 회원인지 확인
- `BCryptPasswordEncoder`를 통해 비밀번호를 암호화 시켜서 저장

### 📑 Code

<details markdown="1">
<summary>JoinForm.java</summary>

```java
@Getter
public class JoinForm {

    @NotBlank(groups = ValidationGroups.NotEmptyGroup.class)
    @Pattern(regexp = "^[가-힣a-zA-Z]{2,10}$", groups = ValidationGroups.PatternCheckGroup.class)
    private String userName;

    @NotBlank(groups = ValidationGroups.NotEmptyGroup.class)
    @Pattern(regexp = "[a-z0-9]{5,9}", groups = ValidationGroups.PatternCheckGroup.class)
    private String userId;

    @NotBlank(groups = ValidationGroups.NotEmptyGroup.class)
    @Pattern(regexp = "(?=.*[0-9])(?=.*[a-zA-Z])(?=.*\\W)(?=\\S+$).{8,16}", groups = ValidationGroups.PatternCheckGroup.class)
    private String password;

    @NotBlank(groups = ValidationGroups.NotEmptyGroup.class)
    @Pattern(regexp = "(?=.*[0-9])(?=.*[a-zA-Z])(?=.*\\W)(?=\\S+$).{8,16}", groups = ValidationGroups.PatternCheckGroup.class)
    private String check_password;  // 2차 비밀번호

    public JoinForm(String userName, String userId, String password, String check_password) {
        this.userName = userName;
        this.userId = userId;
        this.password = password;
        this.check_password = check_password;
    }
}
```
</details>

<details markdown="1">
<summary>Validation 관련</summary>

**ValidationGroups**
```java
public class ValidationGroups {
    public interface NotEmptyGroup {};
    public interface PatternCheckGroup {};
}
```

**ValidationSequence**
```java
@GroupSequence({NotEmptyGroup.class, PatternCheckGroup.class})
public interface ValidationSequence {
}
```
</details>

<details markdown="1">
<summary>JoinController.java</summary>

```java
@Controller
@RequiredArgsConstructor
public class JoinController {

    private final UserService userService;

    @GetMapping("/join")
    public String joinForm(@ModelAttribute("joinForm") JoinForm form) {
        return "login/joinPage";
    }

    @PostMapping("/join")
    public String join(@Validated(ValidationSequence.class) @ModelAttribute("joinForm") JoinForm form, BindingResult bindingResult,
                       Model model) {

        if(!form.getPassword().equals(form.getCheck_password())) {
            bindingResult.rejectValue("password", "NotEquals");
            bindingResult.rejectValue("check_password", "NotEquals");
            return "login/joinPage";
        }

        if(bindingResult.hasErrors()) {
            return "login/joinPage";
        }

        // 회원 가입
        try {
            userService.join(form);
        } catch(JoinFailException e) {
            model.addAttribute("data", new Message("이미 존재하는 회원입니다.", "/join"));
            return "alert/message";
        }

        model.addAttribute("data", new Message("회원 가입이 완료되었습니다.", "/login"));
        return "alert/message";
    }
}
```
</details>

<details markdown="1">
<summary>UserService.java</summary>

```java
@Service
@RequiredArgsConstructor
@Transactional
public class UserService {

    private final UserRepository userRepository;
    private final BCryptPasswordEncoder bCryptPasswordEncoder;
    
    /*
    * 회원 가입
    * 회원 가입시 중복 확인하고, 문제가 없다면 Repository에 넘겨서 DB에 저장.
    * */
    public Long join(JoinForm form) throws JoinFailException{

        validateDuplicateUser(form);    // 중복 회원 검증

        /*
        * 중복 확인이 끝나면, User Entity로 변환해서 DB에 저장
        * 회원으로 가입하기 때문에 ROLE_USER
        * 패스워드 암호화
        * */
        String encodePassword = bCryptPasswordEncoder.encode(form.getPassword());

        User user = new User(form.getUserName(), form.getUserId(), encodePassword, Role.ROLE_USER);
        userRepository.save(user);
        return user.getId();
    }

    // 회원가입시 입력한 아이디와 DB에 입력된 아이디 값을 비교해서 중복 회원가입인지 확인
    private void validateDuplicateUser(JoinForm form) throws JoinFailException {
        Optional<FindUserDto> findUser = userRepository.findByUserId(form.getUserId());
        if(!findUser.isEmpty()) {
            throw new JoinFailException("이미 존재하는 회원입니다.");
        }
    }

   (...)
}
```
</details>

<details markdown="1">
<summary>UserRepository.java</summary>

**UserRepository**
```java
public interface UserRepository {

    void save(User user_info);

    User findById(Long id);

    User loadUserByUserId(String userId);

    Optional<FindUserDto> findByUserId(String userId);

    List<FindUserDto> findAll();

    void deleteUser(User user);
}
```

**UserRepositoryImpl**
```java
@Slf4j
@Repository
@RequiredArgsConstructor
public class UserRepositoryImpl implements UserRepository {

    private final EntityManager em;

    @Override
    public void save(User user_info) {
        em.persist(user_info);
    }

    @Override
    public User findById(Long id) {
        return em.find(User.class, id);
    }


    /*
    * 회원 아이디로 회원 엔티티 조회
    * Session을 통해 유저 정보를 가져올 때 id값이 없기 때문에 새로 조회하기 위해 사용
    * */
    @Override
    public User loadUserByUserId(String userId) {
        return (User) em.createQuery("select u from User u where u.userId =: userId")
                .setParameter("userId", userId)
                .getSingleResult();
    }


    // 회원 아이디로 회원 검색(회원가입 / 로그인시 확인용으로 사용)
    @Override
    public Optional<FindUserDto> findByUserId(String userId) {
        return findAll().stream()
                .filter(findUserDto -> findUserDto.getUserId().equals(userId))
                .findFirst();
    }


    // 전체 회원 조회
    @Override
    public List<FindUserDto> findAll() {
        return em.createQuery(
                "select new project.reviews.dto.FindUserDto(u.userId, u.userName, u.password)" +
                " from User u", FindUserDto.class)
                .getResultList();
    }

    @Override
    public void deleteUser(User user) {
        em.remove(user);
    }
}
```

</details>

### 🎞️ View

<details markdown="1">
<summary>JoinPage</summary>

![new_joinPage](https://user-images.githubusercontent.com/97094897/232433062-98357e44-0bc0-45bc-b8f8-178796572c91.png)

</details>

<details markdown="1">
<summary>DB</summary>

![user_db](https://user-images.githubusercontent.com/97094897/232433593-3fbc0ca9-62af-407f-9882-9e33af34a196.png)

</details>

---

### 🚩 로그인

- 로그인 Form에서 Bean Validation을 통해 입력 값을 검증하여 형식에 맞지 않으면 화면에 Text를 뿌려준다.
- 입력한 Id값을 통해 DB에서 비밀번호를 가져와 `BCryptPasswordEncoder`를 통해 일치하는지 확인
- 로그인 성공 시 Session을 생성하고, 지정된 페이지로 이동
- Interceptor와 Session을 통해 페이지 강제 접근 방지
  - 인증되지 않은 사용자가 접근 시 로그인 페이지로 이동

### 📑 Code

<details markdown="1">
<summary>LoginForm.java</summary>

```java
@Getter
public class LoginForm {

    @NotEmpty(message = "아이디를 입력해주세요.")
    private String loginId;

    @NotEmpty(message = "비밀번호를 입력해주세요.")
    private String password;

    public LoginForm(String loginId, String password) {
        this.loginId = loginId;
        this.password = password;
    }
}
```

</details>

<details markdown="1">
<summary>LoginController.java</summary>

```java
@Controller
@RequiredArgsConstructor
public class LoginController {

    private final LoginService loginService;

    @GetMapping("/login")
    public String loginForm(@ModelAttribute("loginForm") LoginForm form) {
        return "login/loginPage";
    }

    @PostMapping("/login")
    public String login(@Valid @ModelAttribute("loginForm") LoginForm form, BindingResult bindingResult,
                        @RequestParam(defaultValue = "/") String redirectURI, HttpServletRequest request) {

        if(bindingResult.hasErrors()) {
            return "login/loginPage";
        }

        FindUserDto loginUser;

        try {
            loginUser = loginService.login(form.getLoginId(), form.getPassword());
        } catch(UserNotFoundException e) {
            bindingResult.reject("loginFail", "아이디 또는 비밀번호가 일치하지 않습니다.");
            return "login/loginPage";
        }

        /*
        * 로그인 성공 로직
        * 세션이 있으면 세션 반환, 없으면 신규 세션 생성
        * */
        HttpSession session = request.getSession();
        User loginUser_entity = new User(loginUser.getUserName(), loginUser.getUserId(), loginUser.getPassword());

        // 세션에 로그인 회원 정보 보관
        session.setAttribute(SessionConst.LOGIN_USER, loginUser_entity);

        return "redirect:" + redirectURI;
    }

    @PostMapping("/logout")
    public String logout(HttpServletRequest request) {
        HttpSession session = request.getSession(false);
        if(session != null) {
            session.invalidate();
        }

        return "redirect:/";
    }
}
```

</details>

<details markdown="1">
<summary>LoginService.java</summary>

```java
@Service
@RequiredArgsConstructor
@Transactional
public class LoginService {
    
    private final UserRepository userRepository;

    public FindUserDto login(String userId, String password) throws UserNotFoundException {

        FindUserDto findUser = userRepository.findByUserId(userId).orElseThrow(UserNotFoundException::new);

        BCryptPasswordEncoder encoder = new BCryptPasswordEncoder();
        if(encoder.matches(password, findUser.getPassword())) {
            return findUser;
        } else {
            throw new UserNotFoundException("비밀번호가 일치하지 않습니다.");
        }
    }
}
```

</details>

<details markdown="1">
<summary>Interceptor 관련</summary>

**LoginCheckInterceptor**
```java
public class LoginCheckInterceptor implements HandlerInterceptor {
    
    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        String requestURI = request.getRequestURI();

        HttpSession session = request.getSession(false);
        
        if(session == null || session.getAttribute(SessionConst.LOGIN_USER) == null) {

            /*
            * 인증이 필요한 페이지를 URL로 직접 접근시 LoginForm으로 이동
            * requestURI를 넘겨줌으로 써 로그인이 완료되면 직전에 보고 있던 화면으로 redirect
            * 게시글 수정, 삭제를 강제로 접근시 LoginForm으로 이동하고, 인증이 완료되면 게시판 list로 이동
            * */
            if(requestURI.contains("/modify") || requestURI.contains("/delete")) {
                response.sendRedirect("/login?redirectURI=" + "/community/list");
                return false;
            }
            response.sendRedirect("/login?redirectURI=" + requestURI);
            return false;
        }

        // 로그인 이후에 강제로 접속 시 list화면으로 내보냄
        if(requestURI.contains("/modify") || requestURI.contains("/delete")) {
            if (PostingController.check_posting == null) {
                response.sendRedirect("/community/list");
                return false;
            }

        }
        return true;
    }
}
```

**WebConfig**
```java
@Configuration
public class WebConfig implements WebMvcConfigurer {

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(new LoginCheckInterceptor())
                .order(1)
                .addPathPatterns("/community/**", "/memberInfo/**")
                .excludePathPatterns("/community/list", "/community/read/*");
    }
}
```

</details>

### 🎞️ View

<details markdown="1">
<summary>LoginPage</summary>

![new_login](https://user-images.githubusercontent.com/97094897/232442160-9ce031de-05c2-4fb0-ae26-4803ffbb8493.png)

</details>

---

### 🚩 MyPage(회원 탈퇴)

- 회원 탈퇴가 가능하며, 로그인 시 생성한 Session에 저장된 정보를 토대로 회원 정보를 가져온다.
  - `window.open()` 메서드를 통해 팝업창을 열어 회원 탈퇴 진행
  - 팝업창에서 입력한 비밀번호와 DB에서 가져온 비밀번호가 일치하는지 `BCryptPasswordEncoder`를 통해 확인.
- 사용자의 게시글, 영화 검색어 정보를 연관관계 매핑으로 가져와 화면에 뿌려준다.

### 📑 Code

<details markdown="1">
<summary>Relational Mapping</summary>

**User**
```java
@Entity
@Getter
@NoArgsConstructor
public class User extends BaseTimeEntity{

    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "USER_PK")
    private Long id;
    private String userName;
    private String userId;
    private String password;

    @Enumerated(EnumType.STRING)
    @Setter
    private Role role;

    // 회원 정보가 삭제되면 작성한 게시글과 영화 정보도 같이 삭제
    @OneToMany(mappedBy = "user", orphanRemoval = true)
    List<Movie> movies = new ArrayList<>();

    @OneToMany(mappedBy = "user", orphanRemoval = true)
    List<Posting> postings = new ArrayList<>();

    (...Constructor)
}
```

**Posting**
```java
@Entity
@Getter
@NoArgsConstructor
public class Posting extends BaseTimeEntity {

    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "posting_id")
    private Long id;

    private String title;   // 제목
    private String content; // 내용
    private String writer; //글쓴이
    private int hits; // 조회수

    private String password; // 수정, 삭제시 사용할 패스워드

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "USER_PK")
    private User user;

    (...Constructor)

    // 조회수 ++
    public void setHits(int hits) {
        this.hits = hits;
    }

    // 게시글 수정시 사용
    public void updateContent(String content) {
        this.content = content;
    }
}
```

**Movie**
```java
@Entity
@Getter
@NoArgsConstructor
public class Movie extends CreatedTimeEntity {

    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String movie_title;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "USER_PK")
    private User user;

    (...Constructor)
}
```

</details>


<details markdown="1">
<summary>MemberInfoController.java</summary>

```java
@Controller
@RequiredArgsConstructor
@RequestMapping("/memberInfo")
public class MemberInfoController {

    private final RecordService recordService;
    private final UserService userService;

    /*
     * 회원 정보 화면
     * 넘겨주는 model 값
     *   - Session에서 가져온 회원 정보
     *   - 사용자가 검색한 영화 제목 List
     *   - 사용자가 작성한 게시글 List
     * */
    @GetMapping
    public String memberInfoPage(Model model, HttpServletRequest request) {

        User session_user = LoginSessionCheck.check_loginUser(request);

        List<String> movieList = recordService.getMovieList(session_user);
        List<RecordPostingDto> postingList = recordService.getPostingList(session_user);

        model.addAttribute("user", session_user);
        model.addAttribute("movies", movieList);
        model.addAttribute("postings", postingList);

        return "main/memberInfoPage";
    }

    @GetMapping("/popup")
    public String deletePopup(@ModelAttribute("checkPassword")CheckPasswordDto dto) {
        return "alert/deleteMember_popUp_Page";
    }

    /*
    * 팝업창에서 진행하는 회원탈퇴 처리 로직
    * */
    @DeleteMapping("/popup/withdrawal_member")
    public String membership_withdrawal(@ModelAttribute("checkPassword") CheckPasswordDto passwordDto, HttpServletRequest request,
                                        BindingResult bindingResult, Model model) {
        User session_user = LoginSessionCheck.check_loginUser(request);


        // 회원 탈퇴 로직(성공 여부 : true/false)
        Boolean check_password = userService.membership_withdrawal_checkPw(session_user, passwordDto.getPassword());

        if (check_password) {
            HttpSession session = request.getSession(false);
            session.invalidate(); // 세션의 정보를 모두 삭제(로그인 회원 정보)
            
            model.addAttribute("data", new Message("회원 탈퇴가 완료되었습니다.", "/"));
            return "alert/message";
        }

        bindingResult.reject("withdrawFail", "비밀번호가 일치하지 않습니다.");
        model.addAttribute("checkPassword", passwordDto);
        return "alert/deleteMember_popUp_Page";
    }
}
```

</details>

<details markdown="1">
<summary>memberInfoPage.html</summary>

```html
<!doctype html>
<html lang="ko">
<html xmlns:th="http://www.thymeleaf.org">
<head>
    <link rel="stylesheet" type="text/css" href="/css/member_info_style.css">
    <link rel="stylesheet" type="text/css" href="/css/common.css">
</head>
<body>
<div class="center">
    <div class="image_box">
        <img class="logo_img" th:src="@{/img/memberInfo_logo.png}">
    </div>

    <div class="title">
        회원 정보
    </div>

    <div class="txt_field">
        <div class="info_tag">
            이름
        </div>
        <div class="info_txt">
            <p th:text="${user.userName}"></p>
        </div>
    </div>

    <div class="txt_field">
        <div class="info_tag">
            ID
        </div>
        <div class="info_txt">
            <p th:text="${user.userId}">
        </div>
    </div>

    <button class="button" onclick="button_click();">회원탈퇴</button>

    <script>
        let popupWidth = 460;
        let popupHeight = 510;

        let popupX = (window.screen.width / 2) - (popupWidth / 2);
        let popupY = (window.screen.height / 2) - (popupHeight / 2) - 150;

        function button_click() {
            window.open('/memberInfo/popup', '회원탈퇴', 'width=' + popupWidth + ', height=' + popupHeight +
            ', left=' + popupX + ', top=' + popupY);
        }
    </script>
</div>

<div class="user_record">
    <div class="community_record">
        <div class="record_title">
            <p>게시글 작성 목록</p>
        </div>

        <div class="record_contents" th:if="${not #lists.isEmpty(postings)}" th:each="posting : ${postings}">
            <a th:text="${posting.postingTitle}" th:href="@{/community/read/{postingId} (postingId = ${posting.postingId})}"></a>
        </div>
    </div>

    <div class="search_record">
        <div class="record_title">
            <p>검색 목록</p>
        </div>

        <div class="record_contents" th:if="${not #lists.isEmpty(movies)}" th:each="movie : ${movies}">
            <p th:text=${movie}></p>
        </div>
    </div>
</div>
</body>
</html>
```
</details>

<details markdown="1">
<summary>UserService.java</summary>

```java
@Service
@RequiredArgsConstructor
@Transactional
@Slf4j
public class UserService {

    private final UserRepository userRepository;
    private final BCryptPasswordEncoder bCryptPasswordEncoder;

    (...생략)

    // 회원 탈퇴시 패스워드 확인 - 인코딩된 패스워드가 입력한 패스워드와 일치하는지 확인
    public Boolean membership_withdrawal_checkPw(User sessionUser, String input_password) {

        if(bCryptPasswordEncoder.matches(input_password, sessionUser.getPassword())) {
            /*
             * session에서 찾은 sessionUser는 id(PK)값이 없다.
             * 그래서 sessionUser.getUserId()를 통해서 다시 값을 조회해서 PK값이 포함된 완전한 user의 값을 가져온다.
             * */
            User user = userRepository.loadUserByUserId(sessionUser.getUserId());
            userRepository.deleteUser(user);
            return true;
        }
        return false;
    }
}
```

</details>

### 🎞️ View

<details markdown="1">
<summary>MyPage</summary>

![memberInfoPage](https://user-images.githubusercontent.com/97094897/232719603-88cde3ca-cdf5-4269-ace7-853075e9420a.png)

<br>

![memberInfoPage_popup](https://user-images.githubusercontent.com/97094897/232719687-ac38436a-e39d-42ba-a8b7-c3f91e74a438.png)

</details>

