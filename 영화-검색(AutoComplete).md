<br>

## ✅전체 흐름

![main](https://user-images.githubusercontent.com/97094897/237063304-f6ec6033-a4bc-4b2b-9ee9-01a11576191f.png)

<br>

## ✅Controller

![controller](https://user-images.githubusercontent.com/97094897/237063371-3ce7cbc3-4d2f-41a2-8f2e-00dc81ff2c80.png)

- **요청 처리 및 결과 응답**
  - Front단에서 실시간으로 넘어오는 파라미터 값을 저장(영화 제목)
  - 사용자가 입력한 영화 제목을 통해 검색하기 위해 `MainService`에 넘겨준다.

<details markdown="1">
<summary>코드 확인</summary>

```java
@Controller
@RequiredArgsConstructor
public class MainServiceController {

    private final MainService mainService;
    private final RecordService recordService;

    /*
    * AutoComplete 기능 관련 메소드
    * 사용자가 입력한 값에 따른 결과값(AutoComplete 기능)을 화면단에 보여주는 메소드
    * */
    @GetMapping(value = "/autoSearch", produces = "application/json; charset=UTF-8")
    @ResponseBody
    public void searchItem(HttpServletRequest request, HttpServletResponse response) {

        String searchItem = request.getParameter("searchValue");

        try{
            JSONArray jsonArray = mainService.autoSearchService(searchItem);

            response.setCharacterEncoding("UTF-8");
            PrintWriter pw = response.getWriter();
            pw.print(jsonArray);
            pw.flush();
            pw.close();

        } catch (IOException e) {
            // encoding error
            e.printStackTrace();
        }
    }

    (...)
}
```
</details>

## 📎<a href="https://kangtaegong.github.io/project/Project_Report_10/#mainservicecontroller---searchitem">BLOG</a>

<br>

## ✅MainService 

![service](https://user-images.githubusercontent.com/97094897/237063384-b3f9a4c3-05ec-4cc2-b56c-f86e565dd241.png)

- 가져오고 싶은 정보 설정(제목, 이미지, 링크)
- `URLEncoder`로 검색어를 인코딩해서 `NaverMovieApiService`로 넘겨줌
- 받은 결과를 `JsonObject`에 넣은 뒤, `JsonArray`로 한번 더 감싸 반환.(많은 결과 값 처리)

<details markdown="1">
<summary>코드 확인</summary>

```java
@Service
@RequiredArgsConstructor
public class MainService {

    private final NaverMovieApiService naverMovieApiService;

    public JSONArray autoSearchService(String searchItem) {
        // 가져오고 싶은 정보
        String[] fields = {"title", "image", "link"};

        List<Map<String, Object>> items = getMovieApiResult(searchItem, fields);

        JSONArray jsonArray = new JSONArray();
        JSONObject jsonObject = null;
        // 메인화면에서 검색시 autocomplete에서 사용할 값 가공
        for (Map<String, Object> item : items) {
            jsonObject = new JSONObject();

            /*
             * 제목 값만 가져온 뒤 필요하지 않은 문자 제거
             * 제목과 일치한 부분은 강조(<b>, </b>)표시가 같이 출력되기 때문에 제거
             * */
            String title = replace_Title(item);

            // 수정된 제목과 이미지를 받아와서 jsonObject에 넣은 뒤 jsonArray에 추가
            jsonObject.put("title", title);
            jsonObject.put("img", item.get("image"));
            jsonObject.put("link", item.get("link"));

            jsonArray.add(jsonObject);
        }
        return jsonArray;
    }

    /*
    * 사용자가 입력한 검색어에 대해 NaverMovieApiService에서 영화를 검색하고, 그 결과를 필요한 정보만 매핑해서 리턴
    * searchItem : 사용자가 입력한 검색어
    * fields : 필요한 정보를 매핑할 때 사용할 key값
    * */
    private List<Map<String, Object>> getMovieApiResult(String searchItem, String[] fields) {

        String url;
        List<Map<String, Object>> items = null;
        try {
            url = URLEncoder.encode(searchItem, "UTF-8");
            String result = naverMovieApiService.searchNaverMovie(url);
            // 가져오고 싶은 정보 매핑
            Map<String, Object> mappingResult = naverMovieApiService.getResultMapping(result, fields);

            items = (List<Map<String, Object>>) mappingResult.get("result");
        } catch (UnsupportedEncodingException e) {
            e.printStackTrace();
        }

        return items;
    }

   (...)
}
```
</details>

## 📎<a href="https://kangtaegong.github.io/project/Project_Report_10/#mainservicejava---autosearchservice">BLOG</a>

<br>

## ✅NaverMovieApiService

![naverMovieApiService](https://user-images.githubusercontent.com/97094897/237063412-b64ca74c-e67e-49b4-9d5d-70a7116f3714.png)

- **Naver API를 이용한 검색**
- `MainService`에서 넘어온 URL 파라미터를 API의 Base URL과 합쳐서 최종적인 URL 제작
- 발급 받은 id, secret을 통해 Connection 연결
- `json-simple` 라이브러리를 이용해 API를 통해 받아오는 문자열 값을 Json 형태로 변경
- `MainService`에서 지정한 `fields[]` 값을 통해 원하는 정보 추출 후 매핑하여 반환

<details markdown="1">
<summary>코드 확인</summary>

```java
@Service
public class NaverMovieApiService {

    final String baseUrl = "https://openapi.naver.com/v1/search/movie.json?query=";

    // 네이버 영화 검색 API를 통해서 검색어에 따른 결과 검색
    public String searchNaverMovie(String _url) {
        HttpURLConnection con = null;
        String result = "";
        int display = 100; // 한번에 표시할 검색 결과의 수
        
        try{
            URL url = new URL(baseUrl + _url + "&display=" + display);
            con = (HttpURLConnection) url.openConnection();

            con.setRequestMethod("GET");
            con.setRequestProperty("X-Naver-Client-Id", NaverApiClientInfo.client_id);
            con.setRequestProperty("X-Naver-Client-Secret", NaverApiClientInfo.client_secret);

            int responseCode = con.getResponseCode();
            if(responseCode == HttpURLConnection.HTTP_OK)
                result = readBody(con.getInputStream());
            else
                result = readBody(con.getErrorStream());
        } catch (MalformedURLException e) {
            e.printStackTrace();
        } catch (IOException e) {
            e.printStackTrace();
        }

        return result;
    }

    /*
    * 검색 결과 값을 읽어오는 메소드
    * */
    private String readBody(InputStream inputStream) {

        try(BufferedReader lineReader = new BufferedReader(new InputStreamReader(inputStream))){
            StringBuilder stringBuilder = new StringBuilder();
            String line;
            while((line = lineReader.readLine()) != null) {
                stringBuilder.append(line).append("\n");
            }
            return stringBuilder.toString();
        } catch (IOException e) {
            throw new RuntimeException("API 응답을 읽는데 실패했습니다.", e);
        }
    }
    
    /*
    * 필요한 필드만(제목, 평점 등) 매핑해서 반환해주는 메소드
    * readBody에서 받아온 값과 필요한 값만 필터링하기 위한 fields가 파라미터로 들어간다.
    * */
    public Map<String, Object> getResultMapping(String response, String[] fields) {

        Map<String, Object> rtnObj = new HashMap<>();

        try{
            JSONParser parser = new JSONParser();
            JSONObject result = (JSONObject) parser.parse(response);
            rtnObj.put("total", result.get("total"));

            JSONArray items = (JSONArray) result.get("items");
            List<Map<String, Object>> itemList = new ArrayList<>();

            for(int i = 0; i < items.size(); i++) {
                JSONObject item = (JSONObject) items.get(i);
                Map<String, Object> itemMap = new HashMap<>();

                for(String field : fields) {
                    itemMap.put(field, item.get(field));
                }
                itemList.add(itemMap);
            }
            rtnObj.put("result", itemList);
        } catch (ParseException e) {
            e.printStackTrace();
        }
        return rtnObj;
    }
}
```
</details>

## 📎<a href="https://kangtaegong.github.io/project/Project_Report_9/#navermovieapiservice">BLOG</a>

<br>

## ✅결과

![fin](https://user-images.githubusercontent.com/97094897/237063518-61289f86-7c36-431a-8657-bbeb617aba30.png)

- `JsonArray`로 넘어온 결과 값을 `PrintWriter`를 통해 Front단에 넘겨준다.
- `JQuery`의 `Ajax()`메서드를 통해 Controller로 부터 넘어온 Json값을 토대로 검색할 수 있도록 모양을 갖춰서 출력해준다.

<details markdown="1">
<summary>코드 확인</summary>

```html
<!doctype html>
<html xmlns:th="http://www.thymeleaf.org">
<html lang="ko">
    <head>
        <meta charset="utf-8">
        <link rel="stylesheet" type="text/css" href="/css/main_style.css">
        <link rel="stylesheet" type="text/css" href="/css/common.css">
        <link rel="stylesheet" href="//code.jquery.com/ui/1.12.1/themes/base/jquery-ui.css">
        <script src="https://code.jquery.com/jquery-1.12.4.js"></script>
        <script src="https://code.jquery.com/ui/1.12.1/jquery-ui.js"></script>

        <style>
            #autocomplete-image {
                width: 100px;
                height: 120px;
                vertical-align: middle;
            }

            #autocomplete-title {
                padding-left: 10px;
            }

            .ui-autocomplete-loading {
                background:url('img/loading.gif') no-repeat right center
            }
    </style>
    </head>
    <body>

        <div th:replace="~{header :: header}"></div>

        <div class="banner">
            <div class="left-column">
                <div class="search_area">
                    <form th:action="@{/mainService}" name="post_form" method="get">
                        <ul>
                            <li>
                                <div class="search_box">
                                    <img src="/img/search.png">
                                    <input type="text" id="autocompleteText" name="searchItem1" placeholder="검색어를 입력하세요."
                                           aria-label="Search">
                                    <!--hidden을 통해서 선택된 item의 link값을 넘겨줌-->
                                    <input type="hidden" name="itemLink1" value="">
                                </div>

                            </li>
                            <li>
                                <div class="search_box">
                                    <img src="/img/search.png">
                                    <input type="text" id="autocompleteText2" name="searchItem2" placeholder="검색어를 입력하세요."
                                           aria-label="Search">
                                    <input type="hidden" name="itemLink2" value="">
                                </div>
                            </li>
                            <li>
                                <input type="submit" id="search_btn" value="검색">
                            </li>
                        </ul>
                    </form>
                </div>
                <h1>Lee<span>Search</span></h1>
                <h3>Search all the movies <span>here!</span></h3>
                <p>
                    해당 페이지는 영화를 검색, 비교할 수 있는 기능을 이용할 수 있습니다.<br>
                    현재 사이트는 수입이 전혀 없는 사이트임을 알려드립니다.
                    <br>
                    <br>
                    This page has the ability to search for movies and compare them.<br>
                    Inform you that the site currently has no income at all.
                </p>
                <div class="more_btn">
                    <span class="learnMore_btn" th:onclick="|location.href = '@{/servicePage}'|">
                        Learn More
                    </span>
                    <span class="about_btn" th:onclick="|location.href = '@{/aboutPage}'|">
                        About Service
                    </span>
                </div>
            </div>
            <div class="right-column">
                <img src="/img/star_logo_white.png">
            </div>
        </div>


        <!--메인 화면의 첫번째 검색 창-->
        <script>
             $(document).ready(function() {
                   $( "#autocompleteText" ).autocomplete({
                       source : function( request, response ) {
                           $.ajax({
                               type : 'get',
                               url: "autoSearch",
                               dataType: "json",
                               data: {
                                 searchValue: request.term // 사용자가 입력하는 값
                               },
                               success: function( data ) {
                                   response(
                                       $.map( data, function( item ) {
                                           return {
                                               label: item.title, // 목록에 표시되는 값
                                               value: item.title, // 선택 시 input창에 표시되는 값
                                               avatar: item.img,
                                               url_link: item.link
                                           }
                                       })
                                   );
                               }
                           });
                       },
                       select : function(event, ui) { // 이벤트 선택시 위에서 선언한 hidden에 link값을 value에 넣어준다.
                           document.post_form.itemLink1.value = ui.item.url_link;
                       },
                       focus : function(event, ui) { // 포커스 시 이벤트
                           return false; // 방향키로 바로 선택 방지(enter시 선택)
                       },
                       minLength: 1,
                       delay : 1000, // 입력창에 글자가 써지고나서 autocomplete 이벤트 발생될 때 까지 지연 시간(ms)
                       close : function(event) { // 자동완성 창 닫아질 때의 이벤트
                           console.log(event);
                       }
                   }).autocomplete('instance')._renderItem = function(ul, item) { // UI 변경 부
                       return $('<li>') //기본 tag가 li
                       .append('<div>' +
                                   '<img id="autocomplete-image" src="' + item.avatar + '"/>' +
                                    '<span id="autocomplete-title">' + item.label + '</span>' + '</div>') // 원하는 모양의 HTML 만들면 됨
                       .appendTo(ul);
                   };
             });
        </script>

        <!--메인 화면의 두번째 검색 창-->
        <script>
            $(document).ready(function() {
                $( "#autocompleteText2" ).autocomplete({
                    source : function( request, response ) {
                        $.ajax({
                            type : 'get',
                            url: "autoSearch",
                            dataType: "json",
                            data: {
                              searchValue: request.term // 사용자가 입력하는 값
                            },
                            success: function( data ) {
                                response(
                                    $.map( data, function( item ) {
                                        return {
                                            label: item.title, // 목록에 표시되는 값
                                            value: item.title, // 선택 시 input창에 표시되는 값
                                            avatar: item.img,
                                            url_link: item.link
                                        }
                                    })
                                );
                            }
                        });
                    },
                    select : function(event, ui) { // 이벤트 선택시 위에서 선언한 hidden에 link값을 value에 넣어준다.
                        document.post_form.itemLink2.value = ui.item.url_link;
                    },
                    focus : function(event, ui) { // 포커스 시 이벤트
                        return false; // 방향키로 바로 선택 방지(enter시 선택)
                    },
                    minLength: 1,
                    delay : 1000, // 입력창에 글자가 써지고나서 autocomplete 이벤트 발생될 때 까지 지연 시간(ms)
                    close : function(event) { // 자동완성 창 닫아질 때의 이벤트
                        console.log(event);
                    }
                }).autocomplete('instance')._renderItem = function(ul, item) { // UI 변경 부
                    return $('<li>') //기본 tag가 li
                    .append('<div>' +
                                '<img id="autocomplete-image" src="' + item.avatar + '"/>' +
                                 '<span id="autocomplete-title">' + item.label + '</span>' + '</div>') // 원하는 모양의 HTML 만들면 됨
                    .appendTo(ul);
                };
            });
        </script>
    </body>
</html>
```
</details>

## 📎<a href="https://kangtaegong.github.io/project/Project_Report_10/#mainpagehtml---ajax-%EC%A0%81%EC%9A%A9">BLOG</a>

<br>

## 🎞️ View

<details markdown="1">
<summary>AutoComplete</summary>

![autoSearch](https://user-images.githubusercontent.com/97094897/237062690-c689b4e2-0439-43bf-aba8-3ce922b0d892.png)

</details>