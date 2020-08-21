이번 주차에서 구현하고자 했던 알고리즘 기능은 '회원가입 시 작성했던 설문조사 내용을 기반으로 유사한 사람들을 추천해주는 기능'이다. 해당 기능은 채팅에 접속했을 경우, 우측에 추천하는 사람들을 리스트 형태로 보여주는 역할을 한다.

처음으로 생각했던 방법은 머신러닝 기법 중 '군집화 알고리즘'이다. 군집화 알고리즘이란, 비슷한 군집끼리 묶어 가면서 최종적으로는 하나의 케이스가 될 때까지 군집을 묶는 클러스터링 알고리즘으로 다양한 종류가 있는데 그 중에서 K 평균-군집화 알고리즘을 채택하고자 했다.



하지만 문제는 다음과 같았다.

* 아이디어를 생각해내는 데까지가 너무 오래 걸렸다.

- nodejs로 구현된 웹 서비스의 DB 내용을 리스트로 가져오는 것이 어려웠다.
- javascript 내에서 클러스터링하는 방법을 학습할 시간이 부족했다.



하여, 어떠한 기능을 구현하고 싶었는지 설계한 내용을 기술하고자 한다. 해당 내용을 설명하기 위해 R을 활용했다.

```R
library(cluster)
library(fpc)

dummy <- read.csv("C:/Users/USER/Desktop/dev/NaverBoostCamp/relay16/dummy.csv")
head(dummy, 10)
dummy <- dummy[, -c(2)]
head(dummy, 10)

mydata <-na.omit(dummy)
fit <-kmeans(mydata, 8)
plotcluster(mydata, fit$cluster)
```



1. 먼저 더미 데이터의 모양은 다음과 같다.

![image](https://user-images.githubusercontent.com/46754917/90870945-48f86900-e3d5-11ea-944e-d3ad33b03869.png)

<br>

2. 클러스터링을 하기 위해 number 형태만 남긴다.

![image](https://user-images.githubusercontent.com/46754917/90870982-544b9480-e3d5-11ea-9b07-fad7fd09b209.png)

<br>

3. n개의 군집으로 구분하여 클러스터링 알고리즘을 적용한다. (테스트할 때는 n = 8)

   ```R
   mydata <-na.omit(dummy)
   fit <-kmeans(mydata, 8)
   plotcluster(mydata, fit$cluster)
   ```
![image](https://user-images.githubusercontent.com/46754917/90871003-5dd4fc80-e3d5-11ea-9fcc-7ca4ebf113a9.png)

<br>

4. 새롭게 회원가입한 사람이 군집화되었을 때, 6번 군집에 해당하고 아래의 위치(빨간 점)에 존재하게 된다고 가정하자.
![image](https://user-images.githubusercontent.com/46754917/90871051-6b8a8200-e3d5-11ea-92c4-c1b215a5e6f6.png)

<br>

그렇게 된다면 6번 군집에 속하게 된 사람들을 배열 형태로 뽑아서 거리(distance)가 가까운 사람 n명을 추천하는 방식의 알고리즘이다. 만약 해당 회원이 계속 본인과 유사하지 않다고 추천을 거부하게 된다면 군집화를 하는 과정에 있어서 overfitting 등이 존재할 수 있으므로 군집의 개수를 조정할 필요가 있다.



# Recombee를 이용한 추천 알고리즘 도입 시도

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