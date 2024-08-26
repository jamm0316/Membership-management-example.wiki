## 개요
- 기능: stream() 메서드는 Collection 인터페이스의 메서드로, 컬렉션에 저장된 요소들에 대해 **스트림(Stream)**을 생성하여 반환합니다. 스트림은 컬렉션의 요소들에 대해 일련의 연산(필터링, 매핑, 집계 등)을 수행할 수 있는 기능을 제공합니다.
- 리턴 타입: Stream<V>, 여기서 V는 Map의 값(value) 타입입니다.

## 매개변수
- 없음: stream() 메서드는 매개변수를 받지 않습니다.

## 사용 시 주의사항
- 단일 소비: 스트림은 한 번만 소비(consume)할 수 있습니다. 즉, 스트림의 요소들을 처리하는 연산을 한 번 수행한 후에는 동일한 스트림을 다시 사용할 수 없습니다.
- 순차적/병렬적 처리: 스트림은 기본적으로 순차적으로 처리되지만, 병렬 처리가 필요할 경우 parallelStream()을 사용할 수 있습니다.

## 사용 예
```java
import java.util.HashMap;
import java.util.Map;
import java.util.stream.Stream;

public class Example {
    public static void main(String[] args) {
        Map<Integer, String> map = new HashMap<>();
        map.put(1, "Alice");
        map.put(2, "Bob");
        map.put(3, "Charlie");

        // 스트림 생성
        Stream<String> stream = map.values().stream();

        // 출력
        stream.forEach(System.out::println);  // Alice, Bob, Charlie 출력
    }
}
```