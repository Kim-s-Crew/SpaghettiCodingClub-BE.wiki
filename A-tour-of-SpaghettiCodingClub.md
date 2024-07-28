A tour of SpaghettiCodingClub
=============

SpaghettiCodingClub은 프론트, 백엔드 개발자들의 협업으로 만들어진 어플리케이션 입니다.

* _server_ (backend) programming (running on [Spring](https://spring.io/)),
* _client_ (frontend) programming (compiled to JavaScript) and
* _database_ programming (using [MySQLDB](https://www.mysql.com/)).



## ERD
![KimsCrew ERD](https://github.com/user-attachments/assets/17163178-212b-4dca-9f9b-97a382200acb)

=============

## FrameWork
![KimsCrew 프레임](https://github.com/user-attachments/assets/a9083302-b921-4004-8567-b9ed839a1f17)

=============

## 사용기술
**Backend**
- Spring Boot 3.2.5
- Java 17
- Spring Data JPA
- Spring Validation
- Spring security
- Lombok
- JSON Web Token
- Spring Web Service
- WebSocket
- Shell

 **Database**
- MySQL

 **Infra**
- AWS CodeDeploy
- AWS Parameter Store
- AWS Route53
- AWS Certificate Manager
- AWS S3
- AWS RDS
    - VPC
- AWS CloudWatch
- AWS EC2
- GitHub Actions

 **Frontend**
- 

=============

## 기능구조

---

**회원 기능** 
- 로그인
- 회원 CRUD
    - 비밀번호 확인을 통해 정확성 증가
    - 탈퇴시 본인의 비밀번호 입력을 통한 정확성 향상
    - 관리자는 사용자의 이름 변경 가능

**평가** 
- 평가 CRUD
    - 관리자 전용 기능
    - 수강생의 배경, 진도, 교우관계 에대한 내용을 작성 가능

**일정** 
- 일정 CRUD
    - 팀원들과 일정을 하나의 캘린더에서 공유 가능

**팀**
- 팀 CRU
    - 해당 트랙, 주차별 팀 미배정자 조회
    

**트랙** 
- 트랙 CRU
- 트랙 공지 CRUD
    - 수강생은 본인의 트랙에 대한 공지만 확인 가능
    - 관리자는 전트랙의 공지 확인 가능
- 트랙 참여자 RU
- 트랙 주차 CRUD    

**비호감도** 
- 비호감도 생성
    - 같은 트랙, 주차의 팀에 있는 팀원에게 1회만 전송 가능
