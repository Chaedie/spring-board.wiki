### 골치 아픈 테스트 코드

- 아래는 메일 발송을 위한 UtilClass이다. 원래 해당 로직들은 EmailServiceImpl 내부에 존재하는 메서드였지만 EmailServiceRedisImpl에도 똑같은 로직이 존재해서 UtilClass로 분리해주었다.

```java

@RequiredArgsConstructor
@Service
public class EmailUtilsImpl implements EmailUtils {

    private final JavaMailSender emailSender;

    @Value("${AdminMail.id}")
    private String id;

    @Value("${AdminMail.password}")
    private String password;

    public void sendMail(String userEmail, String authCode) throws Exception {

        String serviceName = "Spring-Boards";
        String subject = serviceName + " 가입 인증 메일";
        String text = "<div style='margin:20px;'>" +
                "<h1> 안녕하세요 " + serviceName + " 입니다.</h1><br>" +
                "<p>아래 코드를 복사해 입력해주세요<p><br>" +
                "<p>감사합니다.<p><br>" +
                "<div align='center' style='border:1px solid black); font-family:verdana');>" +
                "<h3 style='color:blue);'>회원가입 인증 코드입니다.</h3>" +
                "<div style='font-size:130%'>CODE : <strong>" + authCode + "</strong><div><br/></div>";

        MimeMessage message = emailSender.createMimeMessage();
        message.addRecipients(Message.RecipientType.TO, userEmail);// 보내는 대상
        message.setSubject(subject);// 제목
        message.setText(text, "utf-8", "html");// 내용
        message.setFrom(new InternetAddress(id, serviceName));// 보내는 사람

        try {// 예외처리
            emailSender.send(message);
            System.out.println("생성된 AuthCode : " + authCode);
        } catch (MailException es) {
            es.printStackTrace();
            throw new IllegalArgumentException();
        }
    }

    public String createAuthCode() {
        StringBuffer key = new StringBuffer();
        Random rnd = new Random();

        for (int i = 0; i < 8; i++) { // 인증코드 8자리
            int index = rnd.nextInt(3); // 0~2 까지 랜덤

            switch (index) {
                case 0:
                    key.append((char) ((int) (rnd.nextInt(26)) + 97));
                    //  a~z  (ex. 1+97=98 => (char)98 = 'b')
                    break;
                case 1:
                    key.append((char) ((int) (rnd.nextInt(26)) + 65));
                    //  A~Z
                    break;
                case 2:
                    key.append((rnd.nextInt(10)));
                    // 0~9
                    break;
            }
        }
        return key.toString();
    }
}
```

- Do Not Repeat Yourself…! 반복로직을 잘 분리했다..!
- 그런데… 이 분리가 Test Code 짜는걸 힘들게 만들었다.

```java
@Transactional
@Test
public void 인증메일_발송후_sendMail_메서드가_실행되면_패스() throws Exception {
    // given
    EmailUtils mockEmailUtils = mock(EmailUtils.class);

    String authCode = mockEmailUtils.createAuthCode();
    String userEmail = "test@test.com";
    EmailServiceRedisImpl emailServiceRedis = new EmailServiceRedisImpl(redisStringUtil, mockEmailUtils);
    UserEmailRequestDTO userEmailRequest = UserEmailRequestDTO.builder()
            .authCode(authCode)
            .userEmail(userEmail)
            .build();

    // when
    emailServiceRedis.sendSimpleMessage(userEmailRequest);

    // then
    verify(mockEmailUtils).sendMail(userEmail, authCode);
}
```

- 위와 같이 Mock객체를 활용해서 실제 메일 발송 없이 sendMail 실행이 잘되는지 verify하려 했다. 하지만 service에서 Mock으로 생성된 utilClass를 활용해 인증코드를 만들어내는 부분이 있었고, 해당 인증코드는 mock에서의 리턴 값이기에 Redis에 null값을 넣도록 코드가 실행되었다….
- 어떻게 해야하는거지….

### Mock객체는 Stubbing이 가능하다. (행동 정의하기)

- Mockito의 when()메서드를 사용하면 특정 메서드의 리턴값을 정의할 수 있다.

```java
@Transactional
@Test
public void 인증메일_발송후_sendMail_메서드가_실행되면_패스() throws Exception {
    // given
    EmailUtils mockEmailUtils = mock(EmailUtils.class);
    
		// ### 여기가 추가된 1Line ###
    // when메서드로 Mock객체의 행동을 정의할 수 있다.
		when(mockEmailUtils.createAuthCode()).thenReturn("testAuthCode");

    String authCode = mockEmailUtils.createAuthCode();
    String userEmail = "test@test.com";
    EmailServiceRedisImpl emailServiceRedis = new EmailServiceRedisImpl(redisStringUtil, mockEmailUtils);
    UserEmailRequestDTO userEmailRequest = UserEmailRequestDTO.builder()
            .authCode(authCode)
            .userEmail(userEmail)
            .build();

    // when
    emailServiceRedis.sendSimpleMessage(userEmailRequest);

    // then
    verify(mockEmailUtils).sendMail(userEmail, authCode);
}
```

#### 생각

- 리팩토링을 통해 테스트하기 힘든 코드를 만들었다고 오해했다.
- 하지만 테스트 하기 어려운 코드라기보단 Test Code 작성을 많이 안해봐서 Mockito기능 자체를 몰라서 헤맸던거라는 결론을 내릴 수 있었다. JUnit, Mockito 기능도 한번 쭉 훑어봐야함을 배웠다.

> 출처 : **Mockito란? Mockito 사용하기 - 책 읽는 개발자 테드**https://scshim.tistory.com/439
>