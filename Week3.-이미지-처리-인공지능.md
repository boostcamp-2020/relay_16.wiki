# Week3. 이미지처리 작업 내용 정리

# 담당 팀원

* 이호영
* 문혜라
* 한상욱

## 구현 내용

* 졸업 앨범 표지를 이미지로 학교명 인식

  * 회원 가입 시 이미지를 전달 받음

  * 네이버 OCR API 이용함

    * url정보를 내가 신청한 url로 바꿔야 한다.

    * header에 secret정보를 본인 정보로 바꿔야 한다.

    * body에 저장될 객체 형식

      ```json
      {
          "images": [
              {
                  "format": "png",
                  "name": "medium",
                  "data": imagedata(encoded with base64),
                  "url": null,
              }
          ],
          "lang": "ko",
          "requestId": "string",
          "resultType": "string",
          "timestamp": 0,
          "version": "V1"
      }
      ```

    * 응답예시

      ```
      {
      "version":"V1",
      "requestId":"string",
      "timestamp":1576569034247,
      "images":[
        {
          "uid":"9fd73a6aacad4025b3099a36ee55aacd",
          "name":"medium","inferResult":"SUCCESS","message":"SUCCESS",
          "fields":[
              {"inferText":"나","inferConfidence":0.9967288},
              {"inferText":"하늘로","inferConfidence":0.9998919},
              {"inferText":"돌아가리라","inferConfidence":0.9999104},
              {"inferText":"아름다운","inferConfidence":0.99992156},
              {"inferText":"이","inferConfidence":0.99958915},
              {"inferText":"세상","inferConfidence":0.9998707},
              {"inferText":"소풍","inferConfidence":0.9988277},
              {"inferText":"끝내는","inferConfidence":0.9999253},
              {"inferText":"날","inferConfidence":0.99908936},
              {"inferText":"가서","inferConfidence":0.99974936},
              {"inferText":"아름다웠더라고","inferConfidence":0.9997728},
              {"inferText":"말하리라","inferConfidence":0.9993808}
              ],
          "validationResult":{"result":"NO_REQUESTED"}}
          ]
      }
      ```

## 사용된 기술

* javascript
  * requests : http통신을 위한 모듈

## 참고자료

* https://docs.ncloud.com/ko/ocr/ocr-1-4.html
* src/vision/ocr.js