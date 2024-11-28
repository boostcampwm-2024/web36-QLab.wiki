<h2>잘한 점</h2>
<ul>
<li>배포를 성공적으로 했다.</li>
<li>워라밸이 지켜지는 편 일껄요?! (진짜요..? 아닌것 같은데)</li>
<li>api 연동에 성공했다.</li>
<li>핵심적인 기능은 구현해냈다.</li>
</ul>

<br>
<br>

## 아쉬운 점 / 개선 내용

| **아쉬운 점** | **개선할 내용** |
| --- | --- |
| 버그 픽스, 리팩토링, 배포가 예상보다 더 많이 시간이 들었습니다.  | 목요일은 일정산정에 추가하지 않고 온전히 리팩토링, 배포 준비를 하는 날로 잡는게 어떨까요? |
| 어제 디버깅하는데 시간을 너무 많이썼는데, 어떤게 문제였는지 하나씩 기록하고 이를 테스트 코드로 옮기는 과정이 있었으면 좋을 것 같았습니다. | 문제 날때마다 기록하고 테스트코드로 옮기기. |
| 자잘한 이슈 처리가 잘 안되는 점. | 기능 구현에 급급해서 잘 안되는 것 같은데, 일단 백로그 옆에 적어두었다가 시간 날때마다 적용하는게 좋을 것 같습니다.  |
| 기능 구현에 급급해서 코드 품질이 떨어지는 느낌입니다. | 금토일을 리팩토링에 할애해 보겠습니다. |

<br>
<br>

## 기타 제안시간

- 금요일은 버그 픽스, 배포 day
- 금토일은 리팩토링, 문서화 day

---

<br>
<br>

## 지난주 계획 회고

**다영**

| **이슈 번호** | **이슈 이름** | **예상 시간** | **실제 시간** | **시간 괴리 이유** |
| --- | --- | --- | --- | --- |
| [#62](https://github.com/orgs/boostcampwm-2024/projects/39/views/1?filterQuery=&pane=issue&itemId=86327641&issue=boostcampwm-2024%7Cweb36-QLab%7C62) | 서버 통신 로직을 확인하기 위해 모킹 환경을 구축한다. | 5 | 5 |  |
| [#11](https://github.com/orgs/boostcampwm-2024/projects/39/views/1?filterQuery=&pane=issue&itemId=85390183&issue=boostcampwm-2024%7Cweb36-QLab%7C11) | 쉘 삭제 시 삭제 요청을 보낸다. | 2 | 0.5 |  |
| [#37](https://github.com/orgs/boostcampwm-2024/projects/39/views/1?filterQuery=&pane=issue&itemId=85754601&issue=boostcampwm-2024%7Cweb36-QLab%7C37) | 쉘 수정시 쉘 수정 요청을 보낸다. | 2 | 0.5 |  |
| [#38](https://github.com/orgs/boostcampwm-2024/projects/39/views/1?filterQuery=&pane=issue&itemId=85754615&issue=boostcampwm-2024%7Cweb36-QLab%7C38) | 쉘 추가시 쉘 추가 요청을 보낸다.  | 2 | 0.5 |  |
| [#39](https://github.com/orgs/boostcampwm-2024/projects/39/views/1?filterQuery=&pane=issue&itemId=85754634&issue=boostcampwm-2024%7Cweb36-QLab%7C39) | 쉘 실행시 쉘 실행 요청을 보낸다. | 2 | 5 | 감기 때문에 컨디션이 저하된 이유도 있었고, 리액트 쿼리에 대해 제대로 학습하지 않은채 구현하다보니 한 부분에서 막혀서 계속 삽질을 했습니다. 삽질을 하기 시작하면 산책을 다녀오는게 좋은 것 같아요. |
| [#14](https://github.com/orgs/boostcampwm-2024/projects/39/views/1?filterQuery=&pane=issue&itemId=85390581&issue=boostcampwm-2024%7Cweb36-QLab%7C14) | 세션이 존재하는 유저의 경우 서버에 쉘 정보를 요청한다. | 2 | 0.5 |  |
| [#18](https://github.com/orgs/boostcampwm-2024/projects/39/views/1?filterQuery=&pane=issue&itemId=85391230&issue=boostcampwm-2024%7Cweb36-QLab%7C18) | 서버에서 쿼리 실행 결과를 성공적으로 받으면 결과창에 결과를 띄운다. | 2 | 0.5 | 기존에 어느정도 구현이 되어 있었고, 색상변경만 하면 되어서 간단했습니다. |
| [#19](https://github.com/orgs/boostcampwm-2024/projects/39/views/1?filterQuery=&pane=issue&itemId=85391433&issue=boostcampwm-2024%7Cweb36-QLab%7C19) | 서버에서 쿼리 실행 결과를 성공적으로 받으면 테이블 결과를 보여준다. | 5 | 2 | shadcn 라이브러리를 사용하니 생각보다 간편했습니다. |
| [#20](https://github.com/orgs/boostcampwm-2024/projects/39/views/1?filterQuery=&pane=issue&itemId=85391550&issue=boostcampwm-2024%7Cweb36-QLab%7C20) | 서버에서 쿼리 실행 결과 받기를 실패하면 에러를 띄운다. | 1 | X | X |
| [#21](https://github.com/orgs/boostcampwm-2024/projects/39/views/1?filterQuery=&pane=issue&itemId=85391626&issue=boostcampwm-2024%7Cweb36-QLab%7C21) | **결과가 테이블인 경우 row는 10개씩 보여준다** | 2 | X | X |
| [#22](https://github.com/orgs/boostcampwm-2024/projects/39/views/1?filterQuery=&pane=issue&itemId=85391761&issue=boostcampwm-2024%7Cweb36-QLab%7C22) | 테이블의 결과가 10개 이상인 경우 + 버튼을 통해 추가 row를 불러올 수 있다. | 2 | X | X |
| [#15](https://github.com/orgs/boostcampwm-2024/projects/39/views/1?filterQuery=&pane=issue&itemId=85390797&issue=boostcampwm-2024%7Cweb36-QLab%7C15) | 서버에서 쿼리 결과가 도착하기 전까지 로딩 애니메이션을 보여준다. | 5 | X | X |
|  |  | 22 | 14.5 | 이슈를 너무 잘게 쪼갠 것 같습니다.  |

<br>
<br>

**민택**

| **이슈 번호** | **이슈 이름** | **예상 시간** | **실제 시간** | **시간 괴리 이유** |
| --- | --- | --- | --- | --- |
| #24 | 쿼리에 대한 결과값을 쉘db에 저장한다. | 3 | 2 | 단순 crud였다. |
| #25 | select 쿼리는 결과값을 포함한 테이블의 row 100개를 반환하고 저장한다. | 2 | 2 |  |
| #67 | mysql single adapter(쿼리db)에 대한 커넥션 테스트 코드를 작성한다. | 2 | 3 | 통합 테스트 코드를 처음 작성해봐서 어떻게 짜는 것이 옳은건지 판단하는시간. testcontainer 사용시 루트 계정을 어떻게 실행할 수 있는지 삽질 |
| #76 | 미들웨어에서 sessionId와 shell-id가 맞지 않으면 에러를 반환하다. | 2 | 2 |  |
| #27 | 현재 데이터 베이스 구조를 json형태로 반환한다. | 8 | X | 8시간까지는 안걸릴 거 같습니다. |
|  |  | 17 | 9+X |  |

<br>
<br>

**승훈**

| **이슈 번호** | **이슈 이름** | **예상 시간** | **실제 시간** | **시간 괴리 이유** |
| --- | --- | --- | --- | --- |
| [#44](https://github.com/boostcampwm-2024/web36-QLab/issues/44) | main 브랜치에 merge 시 자동으로 서버에 배포한다. | 3 | 10 | 이슈를 너무 크게 묶었다. 더 자세히 이슈를 분리했어야 했을 듯 하다. 서버세팅, db 세팅, 젠킨스 세팅, github 연동, 젠킨스 스크립트 작성, 테스트 도커파일 작성 등 하나를 모두 묶어서 처리하다보니 너무 길어졌던 것 같아요. |
| [#45](https://github.com/boostcampwm-2024/web36-QLab/issues/45) | dev 브랜치에 merge 시 테스트 자동화를 구축한다. | 4 | 12 | 이하 동일 |
| [#74](https://github.com/boostcampwm-2024/web36-QLab/issues/74) | 각 서버를 도커로 감싸서 클라우드에 배포한다. | 4 | 4 |  |
|  |  | 11 | 26(?) | 이슈를 너무 크게 묶었다. |

<br>
<br>

**유진**

| **이슈 번호** | **이슈 이름** | **예상 시간** | **실제 시간** | **시간 괴리 이유** |
| --- | --- | --- | --- | --- |
| [#16](https://github.com/boostcampwm-2024/web36-QLab/issues/16) | 새로운 세션에 대해서 db 유저 계정을 생성한다. | 3 | 1 | 커넥션 관리가 아닌 사용자의 계정을 처리하는 부분은 쿼리문만 작성하면 되어서 오래걸리지 않았다. |
| #69 | 세션 마다 query db 커넥션을 생성하고 등록한다. | 3 | 4 | 작성한 코드를 테스트하는데에 오랜 시간이 걸렸다. |
| [#70](https://github.com/boostcampwm-2024/web36-QLab/issues/70) | 세션 만료시 데이베이스,유저,커넥션을 제거한다. | 3 | 0.5 | 커넥션 등록을 했더니 오래 걸리지 않았다. |
| [#68](https://github.com/boostcampwm-2024/web36-QLab/issues/68) | npm start:container를 통해 도커로 실행될 수 있게 한다. | 6 | 4 | 승훈님과 함께 작업해서 금방할 수 있었다. |
| #66 | 세션 관리(redis)에 대한 테스트 코드를 작성한다. | 2 | 5 | 테스트 컨테이너를 적용하고 타입오류를 해결하는데에 오랜 시간이 걸렸다. |
| [#17](https://github.com/boostcampwm-2024/web36-QLab/issues/17) | 쿼리 실행시간을 측정한다. | 5 | 3 | 기존에 찾아봤던 명령어보다 쉽게 쿼리 실행시간을 계산할 수 있는 mysql 명령어를 찾아서 예상시간보다 빠르게 할 수 있었다. |
|  |  | 22 | 17.5 |  |