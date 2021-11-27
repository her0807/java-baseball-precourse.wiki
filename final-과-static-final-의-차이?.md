# **매직 넘버/매직 리터럴을 static final로 선언하는 이유가 뭘까?**
범위를 표현하거나, 출력문을 사용하면서 이전에 읽었던 [자바 코딩의기술](https://github.com/Java-Awesome/Javawesome_reading_book/blob/main/%EC%9E%90%EB%B0%94_%EC%BD%94%EB%94%A9%EC%9D%98%EA%B8%B0%EC%88%A0/2%EC%9E%A5/2%EC%9E%A5_%ED%97%88%EC%88%98%EC%A7%84.md#02--%EC%BD%94%EB%93%9C-%EC%8A%A4%ED%83%80%EC%9D%BC-%EB%A0%88%EB%B2%A8-%EC%97%85) 내용 중 매직넘버를 상수로 대체 하라는 내용이 떠올랐다.

그래서 static final 을 사용해서 구현했는데, 

문득 `불변함을 표시하고 변수명으로 사용 의미를 표현하려면 final로도 충분하지 않나?` 라는 생각이 들었고 알아보기로 했다.

# **매직 넘버/매직 리터럴**
프로그래밍에서 상수로 선언하지 않은 숫자를 매직 넘버, 문자열을 매직 리터럴이라고 한다.

<br>

# **final**
final은 해당 오브젝트가 단 한번 할당할 수 있음을 의미한다. 즉 값이 변하지 않음을 의미한다.

<br>

# **static**
 데이터가 프로그램 실행 직후부터 끝날 때까지 메모리 수명이 유지됨을 의미한다.

<br>

# **매직 넘버/매직 리터럴을 static final로 선언하는 이유가 뭘까?**
이 값들은 모든 클래스 인스턴스에서 똑같이 사용할 값이기 때문에,

클래스 레벨에서 처음 한번만 하나의 메모리 공간을 할당하고 계속 사용하면 메모리 절약이 가능하기 때문임을 알게 되었다.

<br>

# **느낀점**
```
해당 내용을 찾아보며 미션으로 짠 코드가 static final 의 장점을 못살리고 있다고 느꼈다. 

리팩토링 해야겠다.

그리고 네이밍을 할 때  어떻게하면 더 직관적으로 사용 의미가 들어나게 할지? 고민해봐야겠다.

```

# **참고**
- [왜 자바에서 final 멤버 변수는 관례적으로 static을 붙일까?](https://djkeh.github.io/articles/Why-should-final-member-variables-be-conventionally-static-in-Java-kor/)
- [매직 넘버](https://javabom.tistory.com/28)