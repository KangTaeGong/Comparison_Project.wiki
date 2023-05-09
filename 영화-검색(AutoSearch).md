<br>

## ✅전체 흐름

![main](https://user-images.githubusercontent.com/97094897/237063304-f6ec6033-a4bc-4b2b-9ee9-01a11576191f.png)

<br>

## ✅Controller

![controller](https://user-images.githubusercontent.com/97094897/237063371-3ce7cbc3-4d2f-41a2-8f2e-00dc81ff2c80.png)

- **요청 처리 및 결과 응답**
  - Front단에서 실시간으로 넘어오는 파라미터 값을 저장(영화 제목)
  - 비즈니스 로직에서 넘어온 결과 값을 `PrintWriter`를 통해 Front단에 출력.

<details markdown="1">
<summary>코드 확인</summary>

```java
@Controller
@RequiredArgsConstructor
public class MainServiceController {

    private final MainService mainService;
    private final RecordService recordService;

    /*
    * AutoSearch 기능 관련 메소드
    * 사용자가 입력한 값에 따른 결과값(autoSearch 기능)을 화면단에 보여주는 메소드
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

## 📎<a href="https://kangtaegong.github.io/project/Project_Report_10/#mainservicecontroller---searchitem">Blog</a>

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

## 📎<a href="https://kangtaegong.github.io/project/Project_Report_10/#mainservicejava---autosearchservice">Blog</a>

<br>

## ✅NaverMovieApiService

![naverMovieApiService](https://user-images.githubusercontent.com/97094897/237063412-b64ca74c-e67e-49b4-9d5d-70a7116f3714.png)

<br>

<br>

## ✅결과

![fin](https://user-images.githubusercontent.com/97094897/237063518-61289f86-7c36-431a-8657-bbeb617aba30.png)

<br>

## 🎞️ View

<details markdown="1">
<summary>AutoSearch</summary>

![autoSearch](https://user-images.githubusercontent.com/97094897/237062690-c689b4e2-0439-43bf-aba8-3ce922b0d892.png)

</details>



