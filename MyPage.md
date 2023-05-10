<br>

## ✅전체 흐름

![myPage](https://user-images.githubusercontent.com/97094897/235878485-efc6da6b-e31a-42f8-87be-2396f43e43e5.png)

<br>

## ✅Controller

![myPage_controller](https://user-images.githubusercontent.com/97094897/235878635-06c30dc4-7469-4f74-9734-439dbf0366c2.png)

- **요청 처리 및 결과 응답**
  - Controller는 Service 계층에 로직 처리를 위임하고, 최종적으로 도출된 결과를 Front단에 넘겨줍니다.
    - 여기서 결과는 회원 정보, 영화 검색어, 작성한 게시글 목록

<details markdown="1">
<summary>코드 확인</summary>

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

    (...)
}
```
</details>

## 📎<a href="https://kangtaegong.github.io/project/Project_Report_17/#memberinfocontroller">Blog</a>
<br>

## ✅Service

![myPage_recordService](https://user-images.githubusercontent.com/97094897/235878963-15c3c438-cba4-45d4-8227-895bff8c3b71.png)

- 요청 결과 Controller로 반환
  - 게시글은 limit 5로 설정해 두어서 5개만 가져오도록 설정
  - 영화 검색 목록은 5개 가져오지만 중복된 검색 목록이 있다면 제외.

<details markdown="1">
<summary>코드 확인</summary>

```java
@Service
@Transactional
@RequiredArgsConstructor
public class RecordService {

    private final RecordRepository recordRepository;
    private final UserRepository userRepository;

    (...)
    
    /*
    * 사용자가 검색한 영화 정보 기록을 가져온다.
    * 영화의 제목만 화면에 뿌려줄 예정이기 때문에 List에 제목만 담아서 반환
    * */
    public List<String> getMovieList(User user) {

        User findUser = userRepository.loadUserByUserId(user.getUserId());
        List<Movie> movies = recordRepository.searchMovieList(findUser.getId(), 0, 10);
        
        List<String> list = new ArrayList<>();
        // 검색 목록에서 중복되는 영화 제목은 하나만 출력
        for (Movie movie : movies) {
            if (!list.contains(movie.getMovie_title()))
                list.add(movie.getMovie_title());

            if (list.size() > 4)
                break;
        }

        return list;
    }

    /*
     * 사용자가 작성한 게시글 정보 기록을 가져온다.
     * 게시글의 제목과, 게시글의 id만 담아서 리턴
     * 게시글의 id는 사용자 정보에서 게시글로 href를 통해 바로 이동할 때 사용
     * */
    public List<RecordPostingDto> getPostingList(User user) {

        User findUser = userRepository.loadUserByUserId(user.getUserId());

        List<Posting> postings = recordRepository.searchPostingList(findUser.getId(), 0, 5);

        return postings.stream().map(p -> new RecordPostingDto(p.getId(), p.getTitle())).collect(Collectors.toList());

    }
}
```
</details>

## 📎<a href="https://kangtaegong.github.io/project/Project_Report_17/#recordservice">Blog</a>

<br>

## ✅Repository

![myPage_repository](https://user-images.githubusercontent.com/97094897/235878972-67e46dde-960c-49d1-8889-626e3fecce95.png)

- 확장성을 위해 구현 클래스와 인터페이스를 분리
  - DIP(Dependency Inversion Principle)
- Spring Data JPA 사용
- Service로 부터 offset, limit를 파라미터로 받아 정해진 수 만큼 DB에서 조회 후 반환
- Spring Data JPA에 사용자 정의 인터페이스를 추가.

<details markdown="1">
<summary>코드 확인</summary>

**RecordRepository**
```java
public interface RecordRepository extends JpaRepository<Movie, Long>, RecordRepositoryCustom {

}
```

**RecordRepositoryCustom**
```java
public interface RecordRepositoryCustom {

    List<Movie> searchMovieList(Long userId, int offset, int limit);
    List<Posting> searchPostingList(Long userId, int offset, int limit);
}
```

**RecordRepositoryCustomImpl**
```java
@RequiredArgsConstructor
public class RecordRepositoryCustomImpl implements RecordRepositoryCustom{

    private final EntityManager em;

    @Override
    public List<Movie> searchMovieList(Long userId, int offset, int limit) {
        return em.createQuery("select m from Movie m" +
                               " where m.user.id =: userId" +
                               " order by m.createdDate desc", Movie.class)
                .setParameter("userId", userId)
                .setFirstResult(offset)
                .setMaxResults(limit)
                .getResultList();
    }

    @Override
    public List<Posting> searchPostingList(Long userId, int offset, int limit) {
        return em.createQuery("select p from Posting p" +
                                " where p.user.id =: userId" +
                                " order by p.createdDate desc", Posting.class)
                .setParameter("userId", userId)
                .setFirstResult(offset)
                .setMaxResults(limit)
                .getResultList();
    }
}
```

</details>

## 📎<a href="https://kangtaegong.github.io/project/Project_Report_16/#recordrepository">Blog</a>

<br>

## 🎞️ View

<details markdown="1">
<summary>MyPage</summary>

![memberInfoPage](https://user-images.githubusercontent.com/97094897/235888222-d904705b-cf90-49bb-8850-4cd0c42af49e.png)

</details>