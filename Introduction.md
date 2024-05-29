## [개요]

h2 인메모리 DB를 활용한 사원, 부서 CRUD Sample.

swagger3.0 http://localhost:8080/swagger-ui/index.html

h2 http://localhost:8080/h2_console


***

## [구조]

1. InitDB Class 에서 초기값 설정.

* 사원(emp) : 홍길동

* 부서(dept) : 전사

* 휴가(vacationApp)

* 출퇴근(workTime)

2. 사원, 부서 Entity에 대한 CRUD 적용.

3. 출퇴근 조회 구현

* 사원 별 출퇴근, 휴가 내역 조회. -> 초기값 기준 홍길동, 2024년 5월 데이터 조회 가능

* 조회 DTO(WorkTimeQueryResponse) 사용.


***

K-Studio 아키텍쳐 비교

Back-End는 K-Studio 에서 비즈니스 서비스와 SP 로직을 대체하는 것으로 이해할 수 있습니다.

![image](https://github.com/Archon3/employee/assets/105471856/97301abe-e880-44dd-b8e7-61efc59944d2)

