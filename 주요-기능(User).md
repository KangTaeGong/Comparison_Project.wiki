# 📌 회원가입

## 전체 흐름

![join_all](https://user-images.githubusercontent.com/97094897/235624452-c1e6a84d-726b-499d-9c76-d708084917e4.png)

<br>

## Controller

![join_controller](https://user-images.githubusercontent.com/97094897/235624705-bb779d30-c345-44f9-b9bf-235d1260b3ff.png)

- **요청 처리 및 결과 응답**
  - Controller는 Service 계층에 로직 처리를 위임하고, 최종적으로 도출된 결과를 Front단에 넘겨줍니다.

<details markdown="1">
<summary>코드 확인</summary>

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

<br>

## 회원 가입 Form

![join_form](https://user-images.githubusercontent.com/97094897/235624855-35baaa13-9b92-45c5-b732-9f6c5201972d.png)
![join_validation](https://user-images.githubusercontent.com/97094897/235625139-e94f6341-43cb-4e2b-9b9e-8b3f3640f46a.png)

- **유효성 검사**
  - 회원가입 Form에서 Bean Validation을 통해 입력 값을 검증하여 형식에 맞지 않으면 화면에 Text 출력.
  - `@GroupSequence`를 이용해서 검증 우선순위 설정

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

## Service

![join_service](https://user-images.githubusercontent.com/97094897/235629786-ea48ffcd-0d36-4204-9076-38297ad6522f.png)

- 회원 ID를 통해서 이미 존재하는 회원인지 확인
  - DB에서 가져온 회원 정보(findUser)가 빈 값이 아니라면 이미 동일한 ID로 가입된 회원이 있다는 것을 의미.
- `BCryptPasswordEncoder`를 통해 비밀번호를 암호화 시켜서 저장

<details markdown="1">
<summary>코드 확인</summary>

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

## Repository

![join_repository](https://user-images.githubusercontent.com/97094897/235630728-ab708cc7-2e90-4da4-b3d5-3287c3bac3b8.png)

- **DB에 회원 저장**
- 확장성을 위해 구현 클래스와 인터페이스를 분리
  - OCP(Open/Close Principle)
  - DIP(Dependency Inversion Principle)
  - JPA 사용

<details markdown="1">
<summary>코드 확인</summary>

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

<br>

## 🎞️ View

<details markdown="1">
<summary>회원가입 Form</summary>

![new_joinPage](https://user-images.githubusercontent.com/97094897/232433062-98357e44-0bc0-45bc-b8f8-178796572c91.png)

</details>

<details markdown="1">
<summary>Test 회원 저장 DB</summary>

![user_db](https://user-images.githubusercontent.com/97094897/232433593-3fbc0ca9-62af-407f-9882-9e33af34a196.png)

</details>