Map<K, V>.get(Object key) 메서드는 Java에서 Map 인터페이스를 구현한 클래스들(HashMap, TreeMap, LinkedHashMap 등)에서 사용되는 메서드로, 특정 **키(key)**에 대응하는 **값(value)**을 반환하는 역할을 합니다.

## 1. 개요
- 기능: get() 메서드는 키를 입력받아, 해당 키에 대응하는 값을 반환합니다. 만약 해당 키가 Map에 존재하지 않으면 null을 반환합니다.
- 사용 목적: Map에 저장된 데이터 중 특정 키에 대응하는 값을 검색할 때 사용합니다.

## 2. 매개변수
#### key (Object 타입)
- 조회하려는 키를 나타냅니다. 이 키는 Map에 저장된 키와 동일한 타입이어야 합니다. 일반적으로 K 타입으로 지정됩니다.
#### 타입
- Object이지만, 실질적으로는 Map에서 사용된 키의 타입(K)과 일치해야 합니다.
#### 리턴 값
- 해당 키에 대응하는 값(V 타입)을 반환하며, 만약 키가 존재하지 않으면 null을 반환합니다.

## 3. 사용 시 주의사항
- NullPointerException 방지: get() 메서드는 키가 존재하지 않을 때 null을 반환하므로, null 값에 대한 처리를 신중히 해야 합니다.
- 키의 존재 여부 확인: 만약 키가 Map에 존재하는지 먼저 확인하고 싶다면, containsKey() 메서드를 사용할 수 있습니다. get() 메서드만으로는 키가 존재하지 않는지, 아니면 null 값이 저장되어 있는지 구분하기 어렵습니다.
- 타입 일치: get() 메서드의 매개변수로 전달하는 키의 타입이 Map에 저장된 키의 타입과 일치해야 합니다. 타입이 일치하지 않으면 컴파일 오류 또는 런타임 오류가 발생할 수 있습니다.

## 4. 사용 예
```java
코드 복사
import java.util.HashMap;
import java.util.Map;

public class Example {
    public static void main(String[] args) {
        // Map 생성
        Map<Integer, String> map = new HashMap<>();
        
        // 데이터 추가
        map.put(1, "Alice");
        map.put(2, "Bob");
        map.put(3, "Charlie");

        // get() 메서드 사용
        String name1 = map.get(1);  // "Alice" 반환
        String name2 = map.get(4);  // 키가 없으므로 null 반환

        // 결과 출력
        System.out.println("ID 1: " + name1);  // ID 1: Alice
        System.out.println("ID 4: " + name2);  // ID 4: null
        
        // 키가 존재하는지 확인하고 사용
        if (map.containsKey(2)) {
            System.out.println("ID 2: " + map.get(2));  // ID 2: Bob
        } else {
            System.out.println("ID 2 not found.");
        }
    }
}
```
## 요약
- 개요: Map.get() 메서드는 지정된 키에 해당하는 값을 반환합니다.
- 매개변수: 조회하려는 키(key).
- 주의사항: null 반환에 대한 처리를 주의해야 하며, 키의 타입이 Map의 키 타입과 일치해야 합니다.
- 사용 예: Map<Integer, String> map = new HashMap<>();에서 map.get(1)은 "Alice"를 반환합니다.