# 최대 길이의 부분 배열 (Prefix Sum 활용)
*java · 자료구조 · 보통 · 접두사 합, 패리티, 해시맵, 슬라이딩 윈도우*

## 입출력 환경

Java에서 빠른 입출력을 위해 BufferedReader와 StringTokenizer를 사용하는 것이 권장됩니다.

## 문제

정수 배열 A와 정수 K가 주어집니다. A의 부분 배열 중에서 합이 K의 배수가 되는 가장 긴 부분 배열의 길이를 구하는 문제입니다. 

부분 배열은 연속된 원소들로 이루어져야 합니다. 또한, 배열의 모든 원소는 양수입니다.

## 입력

첫째 줄에 배열의 크기 N이 주어집니다. 둘째 줄에 N개의 정수 A[1], A[2], ..., A[N]이 공백으로 구분되어 주어집니다. 셋째 줄에 정수 K가 주어집니다.

## 출력

가장 긴 부분 배열의 길이를 하나의 정수 형태로 출력합니다.

## 제약 조건

1 <= N <= 100,000
1 <= A[i] <= 1,000,000
1 <= K <= 1,000,000,000
(시간 복잡도는 O(N) 또는 O(N log N) 이내여야 합니다.)

## 예제 1

**입력**
```
5
1 3 5 2 6
3
```

**출력**
```
3
```

*인덱스 1부터 3까지 (1 + 3 + 5 = 9). 9는 3의 배수이며, 길이가 3입니다. 최대 길이입니다.*

## 예제 2

**입력**
```
6
1 2 3 4 5 6
7
```

**출력**
```
3
```

*부분 배열 [1, 2, 3]의 합은 6 (7의 배수 아님). 부분 배열 [3, 4]의 합은 7. 길이가 2가 최대입니다. (오류 수정: [2, 3, 4]의 합은 9. [1, 2, 3, 4, 5, 6]의 합은 21. K=7일 때, [1, 2, 3, 4]의 합은 10. [3, 4]의 합은 7. 최대 길이는 2입니다.)*

## 힌트

- 접두사 합 $P_j$와 $P_{i-1}$의 나머지 $R_j$와 $R_{i-1}$이 같다면, 그 사이의 부분 배열 합은 K의 배수입니다.
- 이 문제를 풀기 위해 해시맵(HashMap)을 사용하여 '나머지 값'과 '가장 먼저 등장한 인덱스'를 매핑해야 합니다.


## 알고리즘 요약

부분 배열 A[i]...A[j]의 합을 S[i][j]라고 하고, 접두사 합을 P[x] = A[1] + ... + A[x]라고 정의합시다. S[i][j] = P[j] - P[i-1] 입니다. S[i][j]가 K의 배수라는 것은 S[i][j] % K = 0 이라는 뜻입니다. 즉, (P[j] - P[i-1]) % K = 0, 이는 P[j] % K = P[i-1] % K 와 동치입니다. 따라서, 현재까지 계산한 접두사 합의 나머지 값(P[j] % K)이 이전에 계산했던 어떤 접두사 합의 나머지 값과 같다면, 그 사이의 부분 배열의 합은 K의 배수입니다. 우리는 각 나머지 값(Remainder)이 처음 등장한 인덱스를 기록하고, 동일한 나머지 값이 다시 나타났을 때 그 차이를 계산하여 최대 길이를 갱신합니다. 이를 위해 해시맵(HashMap)을 사용합니다.

## 풀이 해설

풀이 과정은 '접두사 합(Prefix Sum)'과 '나머지(Remainder)'의 성질을 이용합니다.

1. **핵심 원리**: 부분 배열 A[i]부터 A[j]까지의 합을 $S_{i, j}$라고 할 때, 접두사 합 $P_j = A[1] + Arrdots + A[j]$와 $P_{i-1} = A[1] + Arrdots + A[i-1]$라고 정의합니다. $S_{i, j} = P_j - P_{i-1}$입니다.
2. **문제 조건 변환**: $S_{i, j}$가 K의 배수라는 것은 $S_{i, j} mod K = 0$을 의미합니다. 따라서, $(P_j - P_{i-1}) mod K = 0$이 성립해야 합니다. 이는 $P_j mod K = P_{i-1} mod K$와 완전히 동일한 조건입니다.
3. **알고리즘**: 이 성질을 이용하면, 현재까지 계산한 접두사 합 $P_j$의 나머지 값 $R_j = P_j mod K$가 이전에 계산했던 어떤 접두사 합 $P_{i-1}$의 나머지 값 $R_{i-1}$과 같다면, $A[i]$부터 $A[j]$까지의 부분 배열은 합이 K의 배수가 됩니다. 이때, 부분 배열의 길이는 $j - (i-1)$입니다.
4. **구현**: 우리는 각 나머지 값 $R$이 처음 등장한 인덱스 $i_{first}$를 기록하는 해시맵(`Map<Long, Integer>`)을 사용합니다. 배열을 순회하며 접두사 합 $P$를 계산하고, $R = P mod K$를 구합니다. 이 $R$이 해시맵에 이미 존재한다면, 이전 인덱스 $i_{prev}$를 가져와 현재 길이 $j - i_{prev}$를 계산하고 최대 길이를 갱신합니다. 만약 $R$이 존재하지 않는다면, 현재 인덱스 $j$를 해시맵에 기록합니다. 또한, 모든 접두사 합은 0으로 시작한다는 사실을 이용하기 위해, 초기 상태 $P_{-1} = 0$을 해시맵에 넣고 (나머지 0, 인덱스 -1) 초기화하여 모든 경우를 처리합니다.

**시간 복잡도**: 배열을 한 번만 순회하므로 $O(N)$입니다. 해시맵 삽입/조회는 평균적으로 $O(1)$이므로 효율적입니다.

## 참고 코드 (java)

```java
import java.io.*;
import java.util.*;

public class Main {

    public static void main(String[] args) {
        // 빠른 입력을 위한 설정
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        
        try {
            // N 입력
            int N = Integer.parseInt(br.readLine());
            
            // A 배열 입력
            StringTokenizer st = new StringTokenizer(br.readLine());
            long[] A = new long[N];
            for (int i = 0; i < N; i++) {
                A[i] = Long.parseLong(st.nextToken());
            }
            
            // K 입력
            long K = Long.parseLong(br.readLine());

            // 맵: (나머지 값, 처음 등장한 인덱스)
            // 초기 상태: 접두사 합 0 (인덱스 -1)은 항상 가능하므로 맵에 먼저 추가
            Map<Long, Integer> remainderMap = new HashMap<>();
            remainderMap.put(0L, -1); // 나머지 0은 가상의 인덱스 -1에서 시작
            
            long currentSum = 0;
            int maxLength = 0;

            for (int j = 0; j < N; j++) {
                currentSum += A[j];
                
                // 현재 접두사 합의 나머지 계산
                // Java의 % 연산자는 음수를 처리할 때 주의가 필요하지만, 여기서는 A[i] >= 1 이므로 항상 양수입니다.
                // 그러나 K가 클 경우, Math.floorMod를 사용하는 것이 안전합니다. 여기서는 K가 양수이므로 (currentSum % K + K) % K 와 같은 형태를 사용합니다.
                long remainder = currentSum % K;
                // 만약 나머지가 음수가 될 가능성이 있다면: remainder = (currentSum % K + K) % K;
                
                if (remainderMap.containsKey(remainder)) {
                    // 동일한 나머지가 발견되었으므로, K의 배수가 되는 부분이 존재함
                    // 현재 인덱스 j와 이전에 해당 나머지가 등장했던 인덱스 i_prev를 비교하여 길이를 구함
                    int i_prev = remainderMap.get(remainder);
                    int currentLength = j - i_prev;
                    maxLength = Math.max(maxLength, currentLength);
                }
                
                // 해당 나머지가 처음 등장한 인덱스를 맵에 기록하거나, 이미 존재한다면 무시 (가장 짧은 시작점을 찾기 위함)
                if (!remainderMap.containsKey(remainder)) {
                    remainderMap.put(remainder, j);
                }
            }

            System.out.println(maxLength);
            
        } catch (IOException e) {
            // 에러 처리 (실제 테스트 환경에서는 불필요)
        }
    }
}
```
