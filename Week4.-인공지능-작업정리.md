### Recombee를 이용한 추천 알고리즘 도입 시도

## 사용 예시

#### repository

https://gist.github.com/ramram1048/7fb7c9669536aec9a6abbe8e2a65f40d

#### 설치

```shell
git clone https://gist.github.com/ramram1048/7fb7c9669536aec9a6abbe8e2a65f40d recombee-test
cd recombe-test
npm i
```

#### recombee 회원가입 및 client 설정

1. https://www.recombee.com/ 에서 회원가입하고 DB를 생성한다.
2. database id와 private token을 확인한다.
   ![image-20200821171728283](https://user-images.githubusercontent.com/48747221/90870158-287bdf00-e3d4-11ea-83e4-418587f051b0.png)
3. 확인한 id와 key를 code에 삽입한다.
   https://gist.github.com/ramram1048/7fb7c9669536aec9a6abbe8e2a65f40d#file-indexing-js-L4

```
const client = new recombee.ApiClient('--database-id--', '--private-key--');
```

4. `node indexing.js`로 db에 랜덤으로 생성한 user값을 넣을 수 있다.
5. `node main.js`를 이용하면 `user-1`을 위한 5명을 추천받아볼 수 있다.

## 실행예시

![image-20200821172556462](https://user-images.githubusercontent.com/48747221/90870178-2dd92980-e3d4-11ea-9aec-7c39810617c7.png)

## recombee js documentation

https://docs.recombee.com/_static/node/index.html

## API 한계점

1. user에게 user를 추천하는 식으로 하려 했는데, recombee db는 user가 item을 사면 그 item 구매 내역을 기반으로 추천 알고리즘이 작동하게 설계되어있었다. 즉 project의 needs에 부합하는 db구조가 아니었다. 
   억지로 동작하게 만들기 위해, user에 해당하는 item을 하나씩 만들고 각 user가 그 item을 구매하게 한 다음 user에게 item 추천을 해준 뒤 item에 해당하는 user를 돌려주는 식으로 구현하였다.
2. 유료다. 이건 한계점이라 부를만 하다.
3. 기존 mysql db를 migration해오기 상당히 번거롭다.