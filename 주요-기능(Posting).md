# 📌 Community

### 🚩 게시판 메인 화면

- 전체 게시글을 DB에서 가져와 List 형식으로 뿌려주는 형태
- 페이징 기능을 통해 일부분만 출력되고, 나머지는 다음 페이지로 넘어가도록 제작.
- 검색어를 통해 게시글 검색

### 📑 Code

<details markdown="1">
<summary>PostingController.java</summary>

```java
@Controller
@RequiredArgsConstructor
@RequestMapping("/community")
public class PostingController {

    private final PostingService postingService;
    public static PostingResponseDto check_posting; // 게시글 수정/삭제 전에 패스워드 인증
    /*
     * 게시판 메인 리스트 화면
     * postingInfo : 사용자가 입력한 검색어
     * */
    @GetMapping("/list")
    public String postingList(Model model, HttpServletRequest request,
                              @PageableDefault(page = 0, size = 15)Pageable pageable, String postingInfo) {

        Page<PostingResponseDto> postingList = postingService.getPosting_paging(pageable, postingInfo);
        int currentPage = postingList.getPageable().getPageNumber()+1;
        int startPage = 1;
        int endPage = postingList.getTotalPages();

        Long totalPostingCount = postingService.getPostingCount();

        // header.html 로그인 정보 유지
        LoginSessionCheck.check_loginUser(request, model);

        model.addAttribute("postingList", postingList);
        model.addAttribute("currentPage", currentPage);
        model.addAttribute("startPage", startPage);
        model.addAttribute("endPage", endPage);
        model.addAttribute("totalPostingCount", totalPostingCount); // 전체 게시글 수

        return "community/communityPage";
    }

    (...)
}
```

</details>

<details markdown="1">
<summary>PostingService.java</summary>

```java
@Service
@Transactional
@RequiredArgsConstructor
public class PostingService {

    private final PostingRepository postingRepository;
    private final UserRepository userRepository;

    (...)
    
    /*
    * 전체 게시글 조회(페이징)
    * 커뮤니티 메인 페이지에 정렬(최대 15개)
    * */
    public Page<PostingResponseDto> getPosting_paging(Pageable pageable, String postingInfo) {
        return postingRepository.getListPaging(pageable, postingInfo);
    }

    /*
    * 게시글 개수 조회
    * 게시글 번호 지정시 사용
    * */
    public Long getPostingCount() {
        return postingRepository.getPostingCount();
    }
 
    (...)
}
```

</details>

<details markdown="1">
<summary>PostingRepository.java</summary>

```java
public interface PostingRepository {

    Page<PostingResponseDto> getListPaging(Pageable pageable, String postingInfo);

    Long getPostingCount();

    (...)
}
```

```java
@Repository
public class PostingRepositoryImpl implements PostingRepository {

    private final EntityManager em;
    private final JPAQueryFactory queryFactory;

    public PostingRepositoryImpl(EntityManager em) {
        this.em = em;
        this.queryFactory = new JPAQueryFactory(em);
    }

    QPosting qPosting = posting;

    // 커뮤니티 전체 글 페이징 추가해서 받아오기
    @Override
    public Page<PostingResponseDto> getListPaging(Pageable pageable, String postingSearch) {
        List<PostingResponseDto> pagingList = queryFactory
                .select(Projections.constructor(PostingResponseDto.class,
                        posting.id,
                        posting.title,
                        posting.content,
                        posting.writer,
                        posting.password,
                        posting.hits,
                        posting.createdDate))
                .from(posting)
                .where(
                        postingInfoLike(postingSearch))
                .orderBy(posting.id.desc())
                .offset(pageable.getOffset())
                .limit(pageable.getPageSize())
                .fetch();

        JPAQuery<Long> countQuery = queryFactory
                .select(posting.count())
                .from(posting);

        return PageableExecutionUtils.getPage(pagingList, pageable, countQuery::fetchOne);
    }

    /*
    * 게시글 검색시 넘겨받은 값을 통해 일치하는 값이 있는지 확인
    * 해당 text를 포함하는 값이 있다면 where문에 넣어 반환
    * 해당 값이 없다면 null 반환
    * null을 반환하게 되면 where문은 자동으로 동작하지 않는다.
    * */
    private BooleanExpression postingInfoLike(String postingInfo) {
        return StringUtils.hasText(postingInfo) ? posting.title.contains(postingInfo)
                .or(posting.writer.contains(postingInfo)) : null;
    }

    // 게시글 개수 카운팅
    public Long getPostingCount() {
        return queryFactory
                .select(posting.count())
                .from(posting)
                .fetchOne();
    }

    (...)
}
```

</details>

<details markdown="1">
<summary>communityPage.html</summary>

```html
<!doctype html>
<html xmlns:th="http://www.thymeleaf.org">
<html lang="ko">
    <head>
        <link rel="stylesheet" type="text/css" href="/css/community_style.css">
        <link rel="stylesheet" type="text/css" href="/css/common.css">
    </head>
    <body>
        <div th:replace="~{header :: header}">
        </div>
        <div class = "community_page">
            <div class = "community_form">
                <div class = "intro_text">자유게시판</div>
                <div class = "function_form">
                    <form th:action method="get">
                        <div class = "create_btn" th:onclick="|location.href = '@{/community/write}'|">
                            글 쓰기
                        </div>
                        <ul class="function">
                            <li><input type="text" id="search_text" name="postingInfo"></li>
                            <li><input type="submit" id="search_button" value="검색"></li>
                        </ul>
                    </form>
                </div>
                <div class = "table_form">
                <table>
                    <colgroup>
                        <col style="width:5%">
                        <col style="width:40%">
                        <col style="width:10%">
                        <col style="width:8%">
                        <col style="width:5%">
                    </colgroup>

                    <thead>
                    <tr>
                        <th>No.</th>
                        <th>제목</th>
                        <th>글쓴이</th>
                        <th>작성일</th>
                        <th>조회수</th>
                    </tr>
                    </thead>
                    <tbody>
                    <tr th:each="posting : ${postingList}">
                        <td th:text="${posting.id}"></td>
                        <td class="table_title">
                            <a th:text="${posting.title}" th:href="@{/community/read/{id} (id=${posting.id})}"></a>
                        </td>
                        <td th:text="${posting.writer}"></td>
                        <td th:text="${posting.createdDate}"></td>
                        <td th:text="${posting.hits}"></td>
                    </tr>
                    </tbody>
                </table>
                </div>
                <div class = "number">
                    <th:block th:each="page:${#numbers.sequence(startPage, endPage)}">
                        <a th:if="${page != currentPage}" th:href="@{/community/list(page=${page -1})}"
                           th:text="${page}"></a>
                        <strong th:if="${page == currentPage}" th:text="${page}" style="color:red"></strong>
                    </th:block>
                </div>
            </div>  
        </div>
    </body>
</html>
```

</details>

### 🎞️ View

<details markdown="1">
<summary>communityPage</summary>

![new_community_page](https://user-images.githubusercontent.com/97094897/232726758-df2bf9ca-dfe2-4be1-88ec-78c1c4e3b3ce.png)

</details>

---

### 🚩 게시글 CRUD

- 기본적인 CRUD 기능 제공
- Session에 저장된 회원의 정보를 통해 글 작성 시 작성자 자동 입력
- 글 수정/삭제 시 게시글 비밀번호를 통해 검증

### 📑 Code

<details markdown="1">
<summary>PostingController.java</summary>

```java
@Controller
@RequiredArgsConstructor
@RequestMapping("/community")
public class PostingController {

    private final PostingService postingService;
    public static PostingResponseDto check_posting; // 게시글 수정/삭제 전에 패스워드 인증

    (...)

    @GetMapping("/write")
    public String writePosting_form(@ModelAttribute("postingForm") PostingForm form, Model model, HttpServletRequest request) {
        LoginSessionCheck.check_loginUser(request, model);
        return "community/communityWritePage";
    }

    @PostMapping("/write")
    public String writePosting(@Valid @ModelAttribute("postingForm") PostingForm form, BindingResult bindingResult,
                               HttpServletRequest request){

        if(bindingResult.hasErrors()) {
            return "community/communityWritePage";
        }


        // 문제 없을 시 request, session을 통해서 회원 이름을 조회하고 저장 메소드로 값을 넘겨줌
        User session_user = LoginSessionCheck.check_loginUser(request);
        String userName = session_user.getUserName();

        // PostingForm에 Session에서 가져온 작성자 입력
        form.setWriter(userName);

        Long postingId = postingService.create_posting(form, session_user.getUserId());

        // 글 생성이 완료되면 읽기 페이지로 이동
        String redirectUrl = "/community/read/" + postingId;
        return "redirect:" + redirectUrl;
    }

    /*
     * 게시글 읽어오기
     * */
    @GetMapping("/read/{postingId}")
    public String readPostingForm(@PathVariable("postingId") Long postingId, @ModelAttribute("postingPasswordForm") CheckPasswordDto checkPasswordDto, Model model
            , HttpServletRequest request) {

        // postingId를 통해서 posting 조회 후 html에 posting 정보를 뿌려준다.
        PostingResponseDto posting = postingService.get_posting(postingId);
        model.addAttribute("posting", posting);

        // 게시글 읽어올 때 조회수 + 1
        postingService.update_hits(postingId);

        LoginSessionCheck.check_loginUser(request, model);
        return "community/communityReadPage";
    }

    // 글 수정 및 삭제 화면 이동시 게시글 비밀번호 인증
    @PostMapping("/read/{postingId}")
    public String readPosting(@PathVariable("postingId") Long postingId, @Validated @ModelAttribute("postingPasswordForm") CheckPasswordDto checkPasswordDto, BindingResult bindingResult
            , Model model, HttpServletRequest request) {
        PostingResponseDto posting = postingService.get_posting(postingId);

        if(bindingResult.hasErrors()) {
            model.addAttribute("posting", posting);
            return "community/communityReadPage";
        }

        /*
         * 필드에 오류가 없을 시
         * getPosting_password()에 패스워드를 보내서 Service 로직에서 비교 후 게시글 정보 결과 반환
         * */
        check_posting = postingService.getPosting_password(postingId, checkPasswordDto.getPassword());
        if(check_posting == null) {
            bindingResult.reject("modifyFail", "비밀번호가 일치하지 않습니다.");
            model.addAttribute("posting", posting);
            LoginSessionCheck.check_loginUser(request, model);
            return "community/communityReadPage";
        }

        // 글 수정/삭제 화면으로 이동
        return "redirect:/community/modify/" + postingId;
    }

    /*
     * 게시글 수정, 삭제 form
     * 수정 관련 로직
     * */
    @GetMapping("/modify/{postingId}")
    public String modifyPostingForm(@PathVariable("postingId") Long postingId, Model model, HttpServletRequest request) {
        check_posting = null; // check_posting을 초기화 해주어 강제로 접속하는 것을 방지

        PostingResponseDto posting = postingService.get_posting(postingId);
        model.addAttribute("posting", posting);
        LoginSessionCheck.check_loginUser(request, model);
        /*
         * 글 내용만 model에 따로 담아서 전달
         * @PostMapping의 @ModelAttribute와 이름 동일
         * */
        PostingModifyForm postingModifyForm = new PostingModifyForm(postingId, posting.getContent());
        model.addAttribute("postingModifyForm", postingModifyForm);

        return "community/communityModifyPage";
    }

    @PostMapping("/modify/{postingId}")
    public String modifyPosting(@PathVariable("postingId") Long postingId, @Valid @ModelAttribute("postingModifyForm") PostingModifyForm postingModifyForm,
                                BindingResult bindingResult, Model model) {
        /*
         * 수정 중에 문제 발생 시 오류 코드를 출력하고, 다시 입력
         * get_posting()을 통해서 posting정보를 가져와 model에 담아서 다시 수정 페이지로 보내준다.
         * (기존 작성되어 있던 제목, 작성자를 유지하기 위해)
         * */
        if(bindingResult.hasErrors()) {
            PostingResponseDto posting = postingService.get_posting(postingId);
            model.addAttribute("posting", posting);
            return "community/communityModifyPage";
        }

        /*
         * 수정 성공시 결과를 DB에 반영하고 포스팅 읽기 페이지로 리다이렉트
         * PostingModifyForm에 id값을 넣어서 비즈니스 로직으로 전달
         * */
        PostingModifyForm modifyForm = new PostingModifyForm(postingId, postingModifyForm.getContent());
        postingService.update_posting(modifyForm);

        String redirectUrl = "/community/read/" + postingId;

        return "redirect:" + redirectUrl;
    }

    // 게시글 삭제
    @GetMapping("/delete/{postingId}")
    public String deletePosting(@PathVariable("postingId") Long postingId, Model model) {

        postingService.delete_posting(postingId);

        model.addAttribute("data", new Message("게시글이 삭제되었습니다.", "/community/list"));

        // 삭제 후 alert를 통해 사용자에게 완료 알림
        return "alert/message";
    }
}
```

</details>

<details markdown="1">
<summary>PostingService.java</summary>

```java
@Service
@Transactional
@RequiredArgsConstructor
public class PostingService {

    private final PostingRepository postingRepository;
    private final UserRepository userRepository;

    (...)

    /*
    * 게시글 최초 저장
    * 생성된 id를 Controller로 반환
    * */
    public Long create_posting(PostingForm form, String userId) {
        Posting posting = new Posting(form.getTitle(), form.getContent(), form.getWriter(), form.getPassword(), 1, userRepository.loadUserByUserId(userId));
        return postingRepository.create(posting);
    }

    // 전체 게시글 조회
    public List<PostingResponseDto> get_postingList() {
        return postingRepository.getList();
    }

    /*
    * 하나의 게시글 조회
    * 게시글에 들어갈 때 사용
    * */
    public PostingResponseDto get_posting(Long postingId) {
        return postingRepository.getPosting(postingId).orElseThrow(PostingNotFoundException::new);
    }

    /*
    * 사용자가 게시글 조회시 사용
    * 조회수 +1
    * */
    public void update_hits(Long postingId) {
        Posting findPosting = postingRepository.findPostingById(postingId);
        int hits = findPosting.getHits() + 1;
        findPosting.setHits(hits);
    }

    /*
    * ID로 게시글 조회 후 입력한 패스워드와 비교
    * 수정/삭제시 사용
    * 패스워드가 일치하지 않으면 null 반환
    * */
    public PostingResponseDto getPosting_password(Long postingId, String password) {
        PostingResponseDto findPosting = get_posting(postingId);
        if (!findPosting.getPassword().equals(password)) {
            return null;
        }
        return findPosting;
    }

    /*
    * ID로 게시글을 조회해서 가져온 뒤 수정
    * Dirty Checking
    * */
    public void update_posting(PostingModifyForm modifyForm) {
        Posting findPosting = postingRepository.findPostingById(modifyForm.getId());
        findPosting.updateContent(modifyForm.getContent());
    }

    // 게시글 삭제(PostingRequestDto)
    public void delete_posting(Long postingId) {
        postingRepository.delete_Posting(postingId);
    }
}
```

</details>

<details markdown="1">
<summary>PostingRepository.java</summary>

```java
public interface PostingRepository {

    Long create(Posting posting);

    List<PostingResponseDto> getList();

    Optional<PostingResponseDto> getPosting(Long postingId);

    Posting findPostingById(Long postingId);

    void delete_Posting(Long postingId);

    (...)
}
```

```java
@Repository
public class PostingRepositoryImpl implements PostingRepository {

    private final EntityManager em;
    private final JPAQueryFactory queryFactory;

    public PostingRepositoryImpl(EntityManager em) {
        this.em = em;
        this.queryFactory = new JPAQueryFactory(em);
    }

    QPosting qPosting = posting;

    @Override
    public Long create(Posting posting) {
        em.persist(posting);
        return posting.getId();
    }

    (...)

    // 커뮤니티 글 전체 리스트 가져오는 메소드
    public List<PostingResponseDto> getList() {
        return queryFactory
                .select(Projections.constructor(PostingResponseDto.class,
                        posting.id,
                        posting.title,
                        posting.content,
                        posting.writer,
                        posting.password,
                        posting.hits))
                .from(posting)
                .fetch();
    }
    
    /*
    * 하나의 글 조회시 글의 정보를 가져오는 메소드
    * getList() 리턴값에서 id 값을 이용해 필요한 포스팅 정보만 필터링
    * */
    public Optional<PostingResponseDto> getPosting(Long postingId) {
        return getList().stream()
                .filter(postingResponseDto -> postingResponseDto.getId().equals(postingId))
                .findFirst();
    }

    /*
    * Id로 조회하여 Entity 반환, 값이 없으면 null 반환
    * 게시글 수정시에 사용
    * Dirty Checking 용도
    * */
    public Posting findPostingById(Long postingId) {
        return em.find(Posting.class, postingId);
    }

    // 게시글 삭제
    @Override
    public void delete_Posting(Long postingId) {
        queryFactory
                .delete(posting)
                .where(posting.id.eq(postingId))
                .execute();
    }
}
```

</details>

### 🎞️ View

<details markdown="1">
<summary>communityRead</summary>

![new_community_read](https://user-images.githubusercontent.com/97094897/232745460-16b58f3b-7f0c-4db2-9a87-4ae06b321aca.png)

</details>

<details markdown="1">
<summary>communityWrite</summary>

![new_community_write](https://user-images.githubusercontent.com/97094897/232745473-ce75bb0a-67a8-4cb3-9475-e989f06b3e41.png)

</details>

<details markdown="1">
<summary>communityModify</summary>

![new_community_modify](https://user-images.githubusercontent.com/97094897/232746122-dad5ef90-a9d4-4aa3-8b10-efc732b3d73a.png)

</details>

