<br>

## ✅전체 흐름

![main](https://github.com/KangTaeGong/Comparison_Project/assets/97094897/06b3cf27-841b-40bf-8fa7-e8af7ac49d0e)

- Spring Batch, Scheduler를 사용하기 위해 Main Class에 `@EnableBatchProcessing`, `@EnableScheduling`을 추가해 주었다.

<br>

## ✅BatchScheduler

![scheduler](https://github.com/KangTaeGong/Comparison_Project/assets/97094897/b63fcb6c-6e5e-4ab0-a4a4-78f930b253a9)

- `@Scheduler`의 cron 표현식을 사용해서 Batch가 실행되는 시간 지정
  - 매일 자정에 실행 되도록 설정하였다.
  - 따라서, 매일 자정마다 특정 영화 기록 정보를 DB에서 삭제한다.
- `JobLauncher`를 통해서 `BatchConfig`에 작성한 Job을 실행.

<details markdown="1">
<summary>코드 확인</summary>

```java
@Component
public class BatchScheduler {

    @Autowired
    private JobLauncher jobLauncher;

    @Autowired
    private BatchConfig batchConfig;

    /*
    * Seconds / Minutes / Hours / Day of Month 1-31 / Month / Day of Week / Year
    * * : 필드의 모든 값을 선택
    * 모든 달의 오전 00시에 작업을 실행
    * */
    @Scheduled(cron = "0 0 0 * * *")
    public void runJob() {

        // job parameter 설정
        Map<String, JobParameter> config_map = new HashMap<>();
        config_map.put("time", new JobParameter(System.currentTimeMillis()));
        JobParameters jobParameters = new JobParameters(config_map);

        try {
            // Job Paramter의 역할은 반복해서 실행되는 Job의 유일한 ID.
            jobLauncher.run(batchConfig.job(), jobParameters);
        } catch (JobInstanceAlreadyCompleteException | JobExecutionAlreadyRunningException
                | JobParametersInvalidException | JobRestartException e) {

            e.printStackTrace();
        }
    }
}
```
</details>

<br>

## ✅BatchConfig

![config](https://github.com/KangTaeGong/Comparison_Project/assets/97094897/5dade22c-6254-4613-ad74-afdcdf50dc1e)

- 수행할 Job을 Step으로 구성
- 검색 일자, 즉 생성일을 기준으로 일주일 지난 기록을 삭제하는 것이 목적
  - `LocalDateTime.now()`에서 7일을 뺀 날짜를 구해서 Service에 검색 요청
  - 반환 받은 결과에 값이 들어 있다면 다시 삭제를 요청하고 동작을 마무리 한다.

<details markdown="1">
<summary>코드 확인</summary>

```java
@Configuration
@EnableBatchProcessing
public class BatchConfig {

    @Autowired
    public JobBuilderFactory jobBuilderFactory;

    @Autowired
    public StepBuilderFactory stepBuilderFactory;

    @Autowired
    private RecordService recordService;

    @Bean
    public Job job() {

        Job job = jobBuilderFactory.get("job")
                .start(step())
                .build();
        return job;
    }

    @Bean
    public Step step() {
        return stepBuilderFactory.get("step")
                .tasklet((contribution, chunkContext) -> {
                    // 업데이트 날짜가 일주일 이전인 문서 목록을 가져옴
                    LocalDateTime now = LocalDateTime.now();
                    LocalDateTime aWeekAgo = now.minusDays(7);
                    List<Movie> limitedMovies = recordService.findMovieRecord(aWeekAgo);

                    if(limitedMovies.size() > 0) {
                        for(Movie movie : limitedMovies) {
                            recordService.deleteMovieRecord(movie);
                        }
                    }
                    return RepeatStatus.FINISHED;
                }).build();
    }
}
```
</details>

<br>

## ✅Service

![service](https://github.com/KangTaeGong/Comparison_Project/assets/97094897/a42910b4-1cde-4ac7-8ee2-d24a4a701be3)

- **Repository에 동작 위임**
  - Repository에 생성 일자가 일주일이 넘은 영화 검색 기록 요청
  - Repository에 Movie Entity 삭제 요청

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

    public List<Movie> findMovieRecord(LocalDateTime aWeekAgo) {
        return recordRepository.findByCreatedDateLessThan(aWeekAgo);
    }

    public void deleteMovieRecord(Movie movie) {
        recordRepository.delete(movie);
    }
}
```
</details>

<br>

## ✅Repository

![repository](https://github.com/KangTaeGong/Comparison_Project/assets/97094897/1c2c8353-6339-4e4c-a1a2-0e0d0aa9957d)

- Spring Data JPA
  - 쿼리 메소드 기능 사용(`findByCreatedDateLessThan()`)
  - 파라미터로 들어온 생성일 전에 생성된 영화 검색 정보를 DB에서 찾은 뒤 반환.

<details markdown="1">
<summary>코드 확인</summary>

```java
public interface RecordRepository extends JpaRepository<Movie, Long>, RecordRepositoryCustom {
    List<Movie> findByCreatedDateLessThan(LocalDateTime aWeekAgo);
}
```
</details>

<br>

## 🎞️ View

<details markdown="1">
<summary>Spring Batch</summary>

![tables](https://user-images.githubusercontent.com/97094897/233325239-fec95b36-d1b6-4aea-bbdb-e50066d05c04.png)

</details>

<br>

## 📎<a href="https://kangtaegong.github.io/project/Project_Report_18/#%EC%98%81%ED%99%94-%EA%B2%80%EC%83%89%EA%B8%B0%EB%A1%9D-%EA%B4%80%EB%A6%AC">BLOG</a>