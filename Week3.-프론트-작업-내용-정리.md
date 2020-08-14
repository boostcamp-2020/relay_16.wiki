# Week 3 프론트엔드

## 작업자

- J037 김민지
- J077 박소현
- J095 서유빈
- J167 이호영



## 구현 내용

- 회원가입 페이지 구현 (register.html)
- 회원가입 페이지 스크립트 작성 (register.js)
- 회원 가입 시 입력한 정보 모아서 서버에 전송 



## 사용 기술

- Vanilla JavaScript
- JQuery



## 참고 사항

- 이미지의 경우, 업로드를 받은 뒤 비젼 처리를 위해서 Base64 포맷으로 받아온 상태. 다만, 서버로 전송할 때 길이 때문에 오류가 출력되어서 잠시 주석 처리가 되어 있음. 사용할 때 아래 주석을 해제해주세요 :)

  front/js/register.html

  ```javascript
    const data = {
      userid: email,
      password: password,
      nickname: nickname,
      mbti: mbti,
      movie: movie,
      music: music,
      location: area,
      is_mint: is_mint,
      is_boumeok: is_boumeok,
      is_earlybird: is_earlybird,
      like_drink: like_drink,
  	// image : img.replace(/^data:image\/(png|jpg|jpeg);base64,/, "")
    };
  ```

- 회원가입 설문 작성 완료 후 회원가입 버튼 클릭 시 main.html(혹은 login.html)로 redirect 되어야 하나, 현재 오류가 발생하는 상태. db에는 정상적으로 데이터가 축적되고 있음. 

  front/js/register.html

```javascript
  const url = "/api/login/signup";

  fetch(`${url}`, {
    method: "POST",
    body: JSON.stringify(data),
    headers: {
      "Content-Type": "application/json",
    },
  })
    .then((response) => {
		response.json()
	})
    .then((response) => {
    //   console.log(response);
      if (response !== null) {
        alert("메인으로 넘어가자.....");
        // 성공
        //localStorage.setItem('token', response);
        window.location.href = "login.html"; // 이 부분이 작동 X. 확인 바람. 
      } else {
        alert("회원가입에 실패했습니다.");
      }
    });
```







