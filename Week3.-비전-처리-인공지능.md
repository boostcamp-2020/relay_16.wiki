# Week3. 이미지처리 작업 내용 정리

# 담당 팀원

* 이호영
* 문혜라
* 한상욱

## 구현 내용

* 졸업 앨범 표지를 이미지로 학교명 인식

  * 메인 api에서 졸업 앨범에 대한 사진 정보를 전달받음

  * 네이버 ocr 이용

    * url정보를 내가 신청한 url로 바꿔야 한다.

    * header에 secret정보를 본인 정보로 바꿔야 한다.

    * body에 저장될 객체 형식

      ```json
      {
          "images": [
              {
                  "format": "png",
                  "name": "medium",
                  "data": null,
                  "url": imageurl
              }
          ],
          "lang": "ko",
          "requestId": "string",
          "resultType": "string",
          "timestamp": 0,
          "version": "V1"
      }
      ```

* 졸업 앨범 표지 분석에서 전달 받은 정보를 메인 api에 넘김

  * 포스트로 전달

## 사용된 기술

* javascript
  * requests : http통신을 위한 모듈

## 참고자료

* https://docs.ncloud.com/ko/ocr/ocr-1-4.html