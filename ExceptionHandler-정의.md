## 에러 처리 로직 통일, 단순화를 위한 ExceptionHandler 정의

> 작업 기간 : 23.07.16 ~ 23.07.17

### 요구사항 및 작업 내용

- 에러 핸들링 로직을 간단하게 변형하기

### 문제점

- 1)try-catch문을 통한 에러 핸들링으로 인해 코드가 복잡해지고, 가독성이 떨어졌다.
- 2)몇 안되는 에러처리에 벌써 일관되지 못한 에러 처리 로직을 만들기 시작했다. 

### 해결

- 스프링에서 제공하는 @ControllerAdvice를 통해 전역에 펼쳐져 있는 에러발생 시점을 ExceptionHandler에서 다룰 수 있게 되었다. 
- 로직에서 에러 처리를 떼어 내는 전형적인 "관심사 분리"라고 생각한다.
- try-catch ( orElseThrow, throw new Exception() ) 로 처리되는 에러 처리 로직을 ExceptionHandle에서 한번에 받아주어 try-catch문 없이 throw만 해주면 알아서 핸들러가 받아서 처리하도록 변경되었다.
- [Feat: 에러 처리를 위한 ExceptionHandler 정의](https://github.com/Chaedie/spring-board/pull/19#top)
#19
```java
  @ExceptionHandler(ItemNotFoundException.class)
    protected String handleItemNotFoundException(ItemNotFoundException ex, Model model) {
        log.error("handleItemNotFoundException  ", ex);
        ErrorCode errorCode = PostErrorCode.ITEM_NOT_FOUND;
        final ErrorResponse errorResponse = ErrorResponse.builder()
                .httpStatus(errorCode.getHttpStatus())
                .errorCode(errorCode.getErrorCode())
                .message(errorCode.getMessage())
                .build();

        model.addAttribute(errorResponse);

        return "errors/error";
    }
```

### 생각

- 핸들러 클래스에서 모든 에러 처리가 가능해서 편해졌다.
- 컨트롤러, 서비스 단 모두에서 에러처리가 사라지니 깔끔해졌다.

#### 레퍼런스

- [[Spring] @RestControllerAdvice를 이용한 Spring 예외 처리 방법 - (2/2)](https://mangkyu.tistory.com/205)