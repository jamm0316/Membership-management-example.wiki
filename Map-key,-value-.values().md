## 개요
- 기능: values() 메서드는 Map에 저장된 모든 **값(value)**을 포함하는 **컬렉션(Collection)**을 반환합니다. 반환된 컬렉션은 Map에 저장된 값들을 포함하며, 순서는 Map의 구현체에 따라 달라질 수 있습니다.
- 리턴 타입: Collection<V>, 여기서 V는 Map의 값(value) 타입입니다.

## 매개변수
- 없음: values() 메서드는 매개변수를 받지 않습니다.

## 사용 시 주의사항
- 읽기 전용이 아님: 반환된 Collection은 읽기 전용이 아니므로, 값을 수정하면 Map에 반영됩니다. 하지만 컬렉션에서 값을 제거하면 Map에서도 해당 키-값 쌍이 삭제됩니다.
반환된 컬렉션의 순서: 반환된 값들의 순서는 Map의 구체적인 구현체에 따라 달라집니다. 예를 들어, HashMap은 순서를 보장하지 않지만, LinkedHashMap은 삽입 순서를 보장합니다.

## 사용 예
```java
import java.util.HashMap;
import java.util.Map;
import java.util.Collection;

public class Example {
    public static void main(String[] args) {
        Map<Integer, String> map = new HashMap<>();
        map.put(1, "Alice");
        map.put(2, "Bob");
        map.put(3, "Charlie");

        // 모든 값들을 가져옴
        Collection<String> values = map.values();

        // 출력
        for (String value : values) {
            System.out.println(value);  // Alice, Bob, Charlie 출력
        }
    }
}
```