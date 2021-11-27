# **camp.nextstep.edu.missionutils.Console? 뭐지?**
우테코 미션을 진행하며 아래와 같은 요구사항이 있었다.

- 사용자가 입력하는 값은 `camp.nextstep.edu.missionutils.Console의 readLine()`을 활용한다.

패키지명을 보니 이것 또한 포비 대장님이 계신 nextstep 에서 만든 것 같았다.

메서드 내부를 살펴보자!

# **목록**
- readLine
- getInstance
- isClosed

<br>

# **readLine**
getInstance 메서드로 Scanner 객체가 없으면 만들어서 nextLine() 문자열(한줄)을 받고, 받은 문자열을 리턴한다.

<br>

# **getInstance**
Scanner 객체가 없으면 만들어서 반환하고, 있으면 있는 Scanner 객체를 반환한다.

# **isClosed**
위에서 사용한 Scanner 객체를 닫는다.

```java
final Field sourceClosedField = Scanner.class.getDeclaredField("sourceClosed"); // Scanner 에 접근하기 위한 작업
 sourceClosedField.setAccessible(true);// Scanner 값에 접근하기 위한 권한 부여
return sourceClosedField.getBoolean(scanner); // // Scanner 자원을 반납했는지?
```
<br>

# **느낀점**
지금 구현한 클래스에서 isClosed로 객체를 닫지 않았다.. 메서드를 보지 않았다면 파악하지 못했을 것이다.

# **참고**
- camp.nextstep.edu.missionutils.Console
- [Field 클래스](https://junhyunny.blogspot.com/2019/03/field-getdeclaredfields-setaccessible.html)