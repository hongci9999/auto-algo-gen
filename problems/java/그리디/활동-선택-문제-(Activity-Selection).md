# 활동 선택 문제 (Activity Selection)
*java · 그리디 · 보통 · 정렬, 그리디, 배열*

## 입출력 환경

Java 환경에서는 BufferedReader와 StringTokenizer를 사용하여 입력을 처리하는 것이 효율적입니다.

## 문제

어떤 컨퍼런스에서 여러 개의 세션이 예정되어 있습니다. 각 세션은 시작 시간과 종료 시간을 가지며, 이 세션들은 시간 순서대로 진행됩니다.

당신은 이 세션들 중에서 서로 시간이 겹치지 않는 최대 개수의 세션을 선택하여 진행해야 합니다. 즉, 선택된 두 세션 A와 B가 있을 때, A의 종료 시간이 B의 시작 시간보다 작거나 같아야 합니다 (즉, 연속 진행 가능).

주어진 N개의 세션 정보 (시작 시간, 종료 시간)를 입력받아, 겹치지 않게 진행할 수 있는 최대 세션의 개수를 구하세요.

## 입력

첫째 줄에 세션의 총 개수 N이 주어집니다. 다음 N줄에 걸쳐 각 세션의 시작 시간 $S$와 종료 시간 $E$가 공백으로 구분되어 주어집니다. (S, E는 1 이상 100,000 이하의 정수입니다.)

## 출력

선택할 수 있는 최대 세션의 개수를 한 정수로 출력합니다.

## 제약 조건

N의 크기는 최대 100,000입니다. 시간 복잡도는 $O(N 	ext{ log } N)$ 이하로 유지해야 합니다.

## 예제 1

**입력**
```
3
1 3
2 4
3 5
```

**출력**
```
2
```

*세션 (1, 3)과 (3, 5)를 선택할 수 있습니다. (2, 4)는 둘 중 어느 것과도 겹치거나 최적의 선택이 아닙니다.*

## 예제 2

**입력**
```
4
0 6
1 2
3 4
5 7
```

**출력**
```
3
```

*세션 (1, 2), (3, 4), (5, 7)을 선택하여 최대 3개의 세션을 진행할 수 있습니다.*

## 힌트

- 이 문제는 그리디 알고리즘으로 접근할 수 있습니다.
- 어떤 기준으로 정렬해야 최적의 선택을 할 수 있는지 고민해 보세요.


## 알고리즘 요약

그리디 알고리즘 (Greedy Approach) 및 정렬
활동 선택 문제의 핵심 그리디 기준은 '종료 시간이 가장 빠른 활동을 선택하는 것'입니다. 아무리 시작 시간이 빨라도 종료 시간이 늦으면 이후 활동에 제약이 커지기 때문에, 가장 빨리 끝나는 활동을 선택하는 것이 전체 선택 가능한 활동의 수를 최대화하는 데 유리합니다. 따라서, 모든 활동을 종료 시간(End Time)을 기준으로 오름차순 정렬한 뒤, 정렬된 순서대로 탐색하며 선택합니다. 현재 활동의 시작 시간이 마지막으로 선택된 활동의 종료 시간보다 크거나 같으면 선택하고, 그렇지 않으면 건너<0xEB><0x9C><0x81>니다.

## 풀이 해설

풀이 해설: 활동 선택 문제의 목표는 겹치지 않는 최대 활동 개수를 찾는 것입니다.

1. **문제 분석 및 그리디 선택 기준 확립:** 이 문제는 전형적인 그리디 알고리즘 문제입니다. 만약 종료 시간이 가장 빠른 세션을 선택한다면, 이 선택이 이후 남은 세션들에 대해 가장 많은 시간적 여유 공간을 남겨주어, 전체적인 선택 개수를 최대화할 가능성이 높아집니다. 따라서, 가장 먼저 종료되는 활동을 선택하는 것이 최적의 그리디 선택입니다.

2. **정렬 (Sorting):** 주어진 N개의 세션 정보를 **종료 시간(End Time)을 기준으로 오름차순 정렬**합니다. 만약 종료 시간이 같다면, 시작 시간 순으로 정렬하는 것이 안정적입니다.

3. **순차 탐색 (Greedy Selection):**
    a. 선택된 활동의 개수 `count`를 0으로 초기화하고, 마지막으로 선택된 활동의 종료 시간 `lastEndTime`을 매우 작은 값으로 초기화합니다.
    b. 정렬된 배열을 처음부터 끝까지 순회합니다.
    c. 현재 세션 $(S, E)$가 `lastEndTime`보다 시작 시간이 크거나 같다면 ($S 	ext{ } 	ext{>= } 	ext{lastEndTime}$): 
        i. 이 세션을 선택합니다. 
        ii. `count`를 1 증가시킵니다.
        iii. `lastEndTime`을 현재 세션의 종료 시간 $E$로 업데이트합니다.
    d. 그렇지 않다면, 이 세션은 이전 세션과 겹치므로 건너<0xEB><0x9C><0x81>니다.

4. **시간 복잡도:** 세션 데이터를 배열에 저장하고, 이를 정렬하는 과정이 $O(N 	ext{ log } N)$이 소요됩니다. 이후 순차 탐색은 $O(N)$이므로, 전체 시간 복잡도는 $O(N 	ext{ log } N)$입니다.

## 참고 코드 (java)

```java
import java.io.BufferedReader;
import java.io.InputStreamReader;
import java.io.IOException;
import java.util.Arrays;
import java.util.Comparator;
import java.util.StringTokenizer;

class Activity {
    int start;
    int end;

    public Activity(int start, int end) {
        this.start = start;
        this.end = end;
    }
}

public class Solution {
    public static void main(String[] args) throws IOException {
        // BufferedReader를 사용하여 입력을 받습니다.
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        
        // 첫 줄에서 N (세션 개수)을 읽습니다.
        int N = Integer.parseInt(br.readLine());

        Activity[] activities = new Activity[N];
        
        // 나머지 N줄에서 활동 정보를 읽습니다.
        for (int i = 0; i < N; i++) {
            StringTokenizer st = new StringTokenizer(br.readLine());
            int start = Integer.parseInt(st.nextToken());
            int end = Integer.parseInt(st.nextToken());
            activities[i] = new Activity(start, end);
        }

        // 1. 그리디 알고리즘을 위해 활동 배열을 '종료 시간'을 기준으로 오름차순 정렬합니다.
        // Comparator.comparingInt(a -> a.end)를 사용하여 종료 시간을 기준으로 정렬합니다.
        Arrays.sort(activities, Comparator.comparingInt(a -> a.end));

        int count = 0;
        // 마지막으로 선택된 활동의 종료 시간을 초기화합니다. (시간 범위보다 작은 값)
        int lastEndTime = -1;

        // 2. 정렬된 배열을 순회하며 그리디 선택을 수행합니다.
        for (int i = 0; i < N; i++) {
            Activity current = activities[i];
            
            // 현재 활동의 시작 시간이 lastEndTime보다 크거나 같으면 (겹치지 않으면) 선택합니다.
            if (current.start >= lastEndTime) {
                count++;
                // 마지막 종료 시간을 현재 활동의 종료 시간으로 업데이트합니다.
                lastEndTime = current.end;
            }
        }

        System.out.println(count);
    }
}
```
