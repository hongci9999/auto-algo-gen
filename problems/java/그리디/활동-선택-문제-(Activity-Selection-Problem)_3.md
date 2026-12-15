# 활동 선택 문제 (Activity Selection Problem)
*java · 그리디 · 보통 · 정렬, 그리디, 자료구조*

## 입출력 환경

Java 환경에서 BufferedReader와 StringTokenizer를 사용하여 입력을 받는 것이 효율적입니다.

## 문제

당신은 여러 개의 활동(Activity) 목록을 받았습니다. 각 활동은 시작 시간과 종료 시간을 가지는 구간 $[s_i, e_i]$로 표현됩니다. 이 활동들 중 서로 시간적으로 겹치지 않으면서(non-overlapping) 최대 개수의 활동을 선택하는 것이 목표입니다.

두 활동 $[s_i, e_i]$와 $[s_j, e_j]$가 겹치지 않는다는 것은, 한 활동이 끝나는 시점이 다른 활동이 시작하는 시점보다 작거나 같다는 것을 의미합니다 (즉, $e_i 	ext{ } 
gtr 	ext{ } s_j$ 이고 $e_j 	ext{ } 
gtr 	ext{ } s_i$ 입니다). 따라서, 한 활동이 끝나는 시점과 다음 활동이 시작하는 시점이 같아도(예: [1, 4]와 [4, 6]) 겹치지 않는 것으로 간주합니다.

주어진 $N$개의 활동 구간을 모두 사용하여 최대 개수의 비겹치는 활동을 선택하는 최대 개수를 반환하세요.

## 입력

첫 번째 줄에 활동의 개수 N이 주어집니다.
다음 N개의 줄에 걸쳐 각 활동의 시작 시간 $s_i$와 종료 시간 $e_i$가 공백으로 구분되어 주어집니다.

## 출력

선택할 수 있는 최대 활동의 개수(정수)를 출력합니다.

## 제약 조건

1. $1 	ext{ } 	ext{.} 	ext{ } N$의 범위: $1 	ext{ } 	ext{.} 	ext{ } 100,000$
2. $s_i, e_i$의 범위: $1 	ext{ } 	ext{.} 	ext{ } 10^9$
3. 시간 복잡도: $O(N 	ext{ } 	ext{.} 	ext{ } 	ext{log } N)$ 또는 $O(N)$ 이하를 목표로 합니다.

## 예제 1

**입력**
```
3
1 4
2 5
4 6
```

**출력**
```
2
```

*활동 [1, 4]와 [4, 6]을 선택할 수 있습니다. [2, 5]는 둘 다와 겹칩니다.*

## 예제 2

**입력**
```
4
1 3
2 4
5 7
6 8
```

**출력**
```
2
```

*최적의 선택은 [1, 3]과 [5, 7] 또는 [1, 3]과 [6, 8]입니다. 최대 개수는 2입니다.*

## 힌트

- 문제의 핵심은 '탐욕적인(Greedy)' 선택에 있습니다.
- 어떤 기준으로 정렬해야 최적의 선택을 할 수 있는지 고민해 보세요.


## 알고리즘 요약

이 문제는 전형적인 활동 선택 문제이며, 그리디 알고리즘을 활용합니다. 최적의 그리디 선택 기준은 '가장 빨리 끝나는 활동'을 선택하는 것입니다. 따라서 모든 활동을 종료 시간(End Time)을 기준으로 오름차순 정렬한 후, 첫 번째 활동을 선택하고, 이후의 활동 중 현재 선택된 활동의 종료 시간보다 크거나 같은 시작 시간을 가지는 활동들 중에서 가장 빨리 끝나는 활동을 순차적으로 선택해 나갑니다.

## 풀이 해설

풀이 해설: 아이디어 → 단계 → 시간복잡도

**아이디어:**
활동 선택 문제에서 최대 개수를 얻기 위한 그리디 전략은 '가장 빨리 끝나는 활동'을 선택하는 것입니다. 만약 우리가 가장 빨리 끝나는 활동을 선택한다면, 남은 시간 범위가 가장 넓게 확보되어 다음 활동을 선택할 여지가 가장 커지기 때문입니다.

**단계:**
1. **데이터 구조화:** 모든 활동 $[s_i, e_i]$를 저장할 리스트를 준비합니다.
2. **정렬 (핵심):** 이 활동 리스트를 **종료 시간 $e_i$을 기준**으로 오름차순 정렬합니다. (종료 시간이 같으면 시작 시간 $s_i$를 기준으로 정렬해도 무방합니다.)
3. **그리디 선택:**
    a. 첫 번째 활동 (정렬된 리스트의 첫 번째)은 무조건 선택합니다. 선택된 활동의 개수 `count`를 1로 초기화하고, 마지막 선택 활동의 종료 시간 `last_end_time`을 이 활동의 종료 시간으로 설정합니다.
    b. 두 번째 활동부터 순회하며, 현재 활동의 시작 시간 $s_i$가 `last_end_time`보다 크거나 같은 경우 (즉, 겹치지 않는 경우)에만 해당 활동을 선택합니다.
    c. 활동을 선택할 때마다 `count`를 1 증가시키고, `last_end_time`을 현재 활동의 종료 시간 $e_i$로 업데이트합니다.
4. **결과 반환:** 순회가 끝난 후의 `count`가 최대 활동의 개수입니다.

**시간 복잡도:**
*   정렬 단계: $O(N 	ext{ } 	ext{.} 	ext{ } 	ext{log } N)$
*   선택 단계: $O(N)$ (단순 순회)
*   총 시간 복잡도: $O(N 	ext{ } 	ext{.} 	ext{ } 	ext{log } N)$ (정렬에 의해 결정됨)

## 참고 코드 (java)

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.util.ArrayList;
import java.util.Collections;
import java.util.Comparator;
import java.util.List;
import java.util.StringTokenizer;

// 활동 정보를 담는 클래스
class Activity {
    long start;
    long end;

    public Activity(long start, long end) {
        this.start = start;
        this.end = end;
    }
}

public class Solution {

    public static void main(String[] args) throws IOException {
        // 빠른 입력을 위한 설정
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        
        // 첫 줄: 활동의 개수 N
        String line = br.readLine();
        if (line == null || line.isEmpty()) {
            System.out.println(0);
            return;
        }
        int N = Integer.parseInt(line.trim());

        List<Activity> activities = new ArrayList<>();
        for (int i = 0; i < N; i++) {
            StringTokenizer st = new StringTokenizer(br.readLine());
            long start = Long.parseLong(st.nextToken());
            long end = Long.parseLong(st.nextToken());
            activities.add(new Activity(start, end));
        }

        // 1. 종료 시간(end)을 기준으로 오름차순 정렬 (그리디 핵심)
        // Comparator.comparingLong(a -> a.end)를 사용하여 end 기준으로 정렬합니다.
        Collections.sort(activities, new Comparator<Activity>() {
            @Override
            public int compare(Activity a1, Activity a2) {
                // 종료 시간 비교
                if (a1.end < a2.end) return -1;
                if (a1.end > a2.end) return 1;
                // 종료 시간이 같으면 시작 시간을 기준으로 비교 (선택 사항)
                return Long.compare(a1.start, a2.start);
            }
        });

        // 2. 그리디 선택 과정
        int count = 0;
        // 마지막으로 선택된 활동의 종료 시간을 저장합니다. 초기에는 매우 작은 값으로 설정합니다.
        long lastEndTime = Long.MIN_VALUE;

        for (Activity activity : activities) {
            // 현재 활동의 시작 시간이 마지막 선택 활동의 종료 시간보다 크거나 같으면 (겹치지 않으면)
            if (activity.start >= lastEndTime) {
                // 활동 선택
                count++;
                // 마지막 종료 시간을 현재 활동의 종료 시간으로 업데이트
                lastEndTime = activity.end;
            }
        }

        System.out.println(count);
    }
}
```
