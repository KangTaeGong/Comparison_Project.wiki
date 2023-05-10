<br>

## ✅전체 흐름

![interceptor](https://user-images.githubusercontent.com/97094897/235873657-e747119d-8608-430d-9bf4-e1224ad8298b.png)

- 인증되지 않은 사용자가 접근 시 로그인 페이지로 이동

<br>

## ✅Interceptor 설정

![interceptor2](https://user-images.githubusercontent.com/97094897/235873778-2f331ccb-15f2-42b4-a580-7d0239997a8b.png)

- Interceptor와 Session을 통해 페이지 강제 접근 방지
- **WebConfig**
  - 생성한 인터셉터 등록
  - 회원 정보 창과 게시글 작성 및 수정 등은 인증된 사용자만 접근할 수 있어야 하므로 Interceptor 범위에 관련 모든 하위 경로(`/community/**`)를 추가했다.
  - 게시판 메인 화면, 게시글을 읽는 것은 아무나 할 수 있어야 하므로 따로 제외해 주었다.(`.excludePathPatterns()`)
- **LoginCheckInterceptor**
  - Session을 통해서 로그인 된 사용자인지 확인.
  - 인증되지 않은 사용자가 게시글 수정 및 삭제에 강제 접근 시 로그인 화면으로 보내고, 로그인이 되면 이전 페이지(수정, 삭제)로 이동
    - 로그인된 사용자도 다른 사람의 게시글에 비밀번호를 인증하지 않고 강제로 접근할 수 있기 때문에 `check_posting`을 이용해 게시글 비밀번호를 인증하지 않은 회원의 강제 접근을 막는다.
  - 그 밖의 상황은 로그인이 완료되면 직전에 요청한 페이지로 이동한다.
 
<details markdown="1">
<summary>코드 확인</summary>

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

## 📎<a href="https://kangtaegong.github.io/project/Project_Report_7/#logincheckinterceptor">BLOG</a>