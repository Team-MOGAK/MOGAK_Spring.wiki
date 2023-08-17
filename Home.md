## Commit message 작성 규칙
 - Commit message를 작성시에 아래의 형태를 기본으로 한다.

 ```
{타입} : {내용} (#이슈 번호)
ex) [Docs] : Note 작성 (#1)
 ```

 - 타입 : commit message의 타입을 의미하며 타입의 종류는 아래와 같다.

 ```
[Feat] : 새로운 기능 추가
[Fix] : 버그 수정
[Docs] : 문서 수정
[Test] : 테스트 코드 추가
[Refactor] : 코드 리팩토링
[Style] : 코드 의미에 영향을 주지 않는 변경사항
[Chore] : 빌드 부분 혹은 패키지 매니저 수정사항 및 기타사항
 ```

## Branch 규칙

 ```
{feature}/{issue-number}-{feature-name}

 ```
![image](https://techblog.woowahan.com/wp-content/uploads/img/2017-10-30/git-flow_overall_graph.png)

main - 출시용<br>
release - 배포용<br>
develop - 개발용