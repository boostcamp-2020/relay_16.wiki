# 웹 🌐

---

## 기획의도

### 목표

**`기능 C` -** 가입시 작성했던 설문지를 기반으로 나와 유사도가 높은(알고 있을 가능성이 높은) 사람을 예측

## 체크리스트

- [x]  설문지 수정
- [x]  채팅창 옆에 유사도 측정한 유저 정보 추가
- [x]  유사도 측정 인공지능 모델 구현
- [ ]  db에서 유저 정보 추출
- [ ]  인고지능 모델을 이용한 유사도 측정
- [ ]  배포

## 변경된 기획

- 주관식 설문 DATA가 학습 시키기에 적합하지 않음 → 설문지 객관식으로 변경
- 학습을 시키기 위한 실제 학습 데이터의 부족 → 매칭 로직을 인공지능 대신 점수제로 변경
- 유사도가 높은 사람 간, 개별 채팅방 매칭 → 단체 채팅방에서 나와 유사한 사람들을 분류/표시

## 데이터베이스 질의

현재 채팅방에 있는 유저 중 일부(약 10명)의 설문조사 결과를 얻어 와 자신의 설문조사 결과와 비교하고, 유사도 수치를 획득한다. 이를 통해 유사도가 높은 순서에서 낮은 순서별로 정렬된 Array를 생성하여 화면에 넘겨준다.

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/fd0f90f1-4736-4757-8960-ab0fe09745af/Untitled_Diagram.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/fd0f90f1-4736-4757-8960-ab0fe09745af/Untitled_Diagram.png)

## 수정 내역

- 회원가입 설문지 수정 (MBTI, 영화, 음악)

    `기존` : input (주관식)

    `변경` : select (객관식)

- 매칭 리스트 BOX 추가 (유사도 기준 내림차순)

    `기능` : 현재 채팅에 접속한 사용자들과의 유사도를 분석하고, 분류 후 매칭 리스트 BOX에 표시

    `분류 기준`  : 유사도

    `유사도 등급` : 높음, 중간, 낮음

## 결과 화면

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f8bcb9a3-5fe1-4b8a-bfd7-f2bb2cb0d6f4/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f8bcb9a3-5fe1-4b8a-bfd7-f2bb2cb0d6f4/Untitled.png)

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/154873ce-66c0-4439-b2bd-6284fc7e6980/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/154873ce-66c0-4439-b2bd-6284fc7e6980/Untitled.png)

## 시행착오

### 문제

- db에 축적이 되지 않는 이슈가 발생 → 포트 번호 이상,  변수명 오탈자
- sequelize로 작성된 db 접근 방식을 단시간 내에 이해하기가 어려운 문제
- 실제 데이터가 부족한 문제
- 프론트가 서버/db로부터 데이터를 받아오는 방식을 파악할 시간이 부족
- 전날 과제가 너무 힘들었다...
- 시간이 너무 촉박했다
- 우리도 보노보노를 넣고 싶다

### 결과

db에 접근하여 축적된 유저 데이터를 뽑아온 뒤, 현재 로그인 중인 유저와 설문지의 유사도를 측정하여 채팅창 옆에 유사도 내림차순으로 출력할 예정이었으나 실패. db에 다시 데이터가 잘 축적되는지까지만 확인한 후 계속 코드를 탐색하다 마무리가 되었음. 

## 번외

### 기술적 어려움에 봉착

1. 두근두근 새로운 모듈과의 만남^^ : 3주차에 시퀄라이저 모듈로 mysql을 구동하는 것이 구현되어 있었다. 하지만 4주차에 새로운 프로젝트를 받게된 우리는 시퀄라이저를 할 줄 몰랐다. 허겁지겁 피어세션이 끝나고 시간안에 데이터베이스에서 정보를 읽고 쓰는 것을 해보려고 했으나 아무것도 몰라서 ... 😱 망 ㅋ ㅐㅆ다 ㅋ
2. 어려웠던 개발환경 : 소스코드와 디렉토리가 제일 많은 상태로 넘겨받게 된 4주차에는 소스를 읽는데 걸린 시간도 어마어마했다. 어떤 환경에서 어떻게 구동해야할지 이해하는데만도 1시간이 넘게 걸렸던 것 같다. 이를 구성하기 위해 여러 시도를 해서 결국 구동하는데는 성공했지만 시간은 벌써 16시 ~
3. 엎친데 덮친격 : node_modules디렉토리말고 또 다른 친구들을 발견했다. 바로 python module(자연어 처리 모듈)이다. 바로 본론으로 들어가겠다. python 모른다. 따라서 이에 대한 소스코드를 계속해서 읽어보다가 17시가 되었다. 

결론 : 독서하다 끝나게 되었다. 나란존..재 한낱... 미물에 불과한 것.. 아무것도 모른다.

ㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋ

- 윤현우님 편의점 Vlog

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/32ba7833-df76-4d77-b652-3db95d835e7f/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/32ba7833-df76-4d77-b652-3db95d835e7f/Untitled.png)

- 즐거운 단체 사진 🥳

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/bb2fe4a6-6f8b-4449-9768-51a5668010cc/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/bb2fe4a6-6f8b-4449-9768-51a5668010cc/Untitled.png)

- ✨

    ![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ba845fe4-8d87-4587-b70e-5ae0f373de8a/thumb.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/ba845fe4-8d87-4587-b70e-5ae0f373de8a/thumb.png)