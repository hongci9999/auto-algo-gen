# 최대 합을 갖는 길이 K의 부분 배열
*java · 슬라이딩 윈도우 · 보통 · 배열, 슬라이딩 윈도우, Prefix Sum*

## 입출력 환경

Java의 경우, 입력을 효율적으로 처리하기 위해 java.io.BufferedReader와 StringTokenizer 사용을 권장합니다.

## 문제

정수 배열 A와 양의 정수 K가 주어집니다. 여러분은 배열 A에서 연속된 길이 K를 갖는 부분 배열을 찾을 수 있습니다. 이 모든 길이 K의 부분 배열들 중에서 가장 큰 합(최댓값)을 가지는 부분 배열의 합을 구하는 것이 문제입니다.

예시: A = [1, 2, 3, 4, 5], K = 3
부분 배열: [1, 2, 3] (합 6), [2, 3, 4] (합 9), [3, 4, 5] (합 12)
최댓값은 12입니다.

## 입력

첫 번째 줄에는 배열 A의 크기 N과 원하는 부분 배열의 길이 K가 공백으로 구분되어 주어지고, 두 번째 줄에는 배열 A의 N개의 정수 원소가 공백으로 구분되어 주어집니다.

## 출력

가장 큰 합을 갖는 길이 K의 부분 배열의 합(정수)을 출력합니다.

## 제약 조건

1 <= N <= 100,000
1 <= K <= N
-1,000,000 <= A[i] <= 1,000,000
시간 복잡도는 O(N) 또는 O(N log N) 이하가 되어야 합니다.

## 예제 1

**입력**
```
5 3
1 2 3 4 5
```

**출력**
```
12
```

*길이 3의 부분 배열 중 [3, 4, 5]가 합 12로 최대입니다.*

## 예제 2

**입력**
```
5 2
10 -5 2 7 -1
```

**출력**
```
9
```

*길이 2의 부분 배열 중 [2, 7]이 합 9로 최대입니다.*

## 예제 3

**입력**
```
3 3
-1 -2 -3
```

**출력**
```
-6
```

*길이가 3인 부분 배열은 하나뿐이며, 합은 -6입니다.*

## 힌트

- 모든 가능한 길이 K의 부분 배열을 순회하며 합을 계산하는 방식(O(N*K))은 시간 초과를 유발할 수 있습니다.
- 슬라이딩 윈도우 기법을 사용하여 부분 배열의 합을 O(1) 시간 복잡도로 갱신하는 아이디어를 적용해 보세요.


## 알고리즘 요약

슬라이딩 윈도우 (Sliding Window) 기법을 사용합니다. 먼저, 배열의 처음 K개 원소의 합을 계산하여 초기 최대 합으로 설정합니다. 이후 배열의 인덱스가 1 증가할 때마다, 이전 윈도우의 합에서 이탈하는 원소(A[i-K])를 빼고, 새로운 윈도우에 진입하는 원소(A[i])를 더하여 합을 O(1) 시간에 갱신합니다. 이 과정을 배열 끝까지 반복하며 최댓값을 갱신합니다.

## 풀이 해설

1. **문제 이해 및 접근 방식 설정 (슬라이딩 윈도우):** 이 문제는 고정된 크기 K를 가진 연속된 부분 배열의 최댓값을 찾는 문제입니다. 단순히 K 크기의 부분 배열을 모두 계산하면 시간 복잡도가 O(N*K)가 되어 N이 클 경우 시간 초과가 발생합니다. 따라서, 슬라이딩 윈도우 기법을 사용해야 합니다.
2. **초기 윈도우 합 계산 (Initialization):** 배열의 처음 K개 원소(A[0]부터 A[K-1]까지)의 합을 계산하여 현재 윈도우 합(`currentSum`)을 초기화합니다. 이 값이 초기 최대 합(`maxSum`)이 됩니다.
3. **슬라이딩 (Sliding):** 이제 윈도우의 시작점을 1씩 오른쪽으로 이동시키면서 합을 갱신합니다. 인덱스 i가 K부터 N-1까지 변할 때마다 다음 두 가지 연산을 수행합니다:
    a. **제거 (Subtract):** 윈도우에서 벗어나는 가장 왼쪽 원소 A[i-K]의 값을 `currentSum`에서 <0xEB><0xBA><0x8D>니다.
    b. **추가 (Add):** 새로운 윈도우에 진입하는 가장 오른쪽 원소 A[i]의 값을 `currentSum`에 더합니다.
4. **최댓값 갱신:** 갱신된 `currentSum`을 `maxSum`과 비교하여 더 큰 값으로 `maxSum`을 업데이트합니다.
5. **시간 복잡도:** 초기 합 계산은 O(K)이고, 이후 슬라이딩 과정은 N-K 번의 반복으로 각 반복에서 O(1) 시간이 소요되므로, 전체 시간 복잡도는 O(N)입니다. 공간 복잡도는 O(1)입니다.

## 참고 코드 (java)

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.util.Arrays;
import java.util.StringTokenizer;

public class Main {

    public static void main(String[] args) {
        // 효율적인 입출력을 위해 BufferedReader 사용
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        
        // 첫 번째 줄: N과 K를 읽습니다.
        String line1 = null;
        try {
            line1 = br.readLine();
        } catch (IOException e) {
            // 예외 처리
        }
        
        if (line1 == null) return; 
        
        StringTokenizer st1 = new StringTokenizer(line1);
        int N = Integer.parseInt(st1.nextToken());
        int K = Integer.parseInt(st1.nextToken());

        // 두 번째 줄: 배열 A의 원소들을 읽습니다.
        String line2 = null;
        try {
            line2 = br.readLine();
        } catch (IOException e) {
            // 예외 처리
        }
        
        if (line2 == null) return;

        StringTokenizer st2 = new StringTokenizer(line2);
        long[] A = new long[N];
        for (int i = 0; i < N; i++) {
            A[i] = Long.parseLong(st2.nextToken());
        }

        // 1. 초기 윈도우 합 계산 (A[0]부터 A[K-1]까지)
        long currentSum = 0;
        for (int i = 0; i < K; i++) {
            currentSum += A[i];
        }
        
        long maxSum = currentSum;

        // 2. 슬라이딩 윈도우 적용 (i는 새로운 윈도우의 오른쪽 끝 인덱스)
        // i는 K부터 N-1까지 순회합니다.
        for (int i = K; i < N; i++) {
            // 윈도우 합 갱신: 
            // 1. 이탈하는 원소 A[i - K]를 <0xEB><0xBA><0x8C>
            // 2. 진입하는 원소 A[i]를 더함
            currentSum = currentSum - A[i - K] + A[i];
            
            // 최댓값 갱신
            if (currentSum > maxSum) {
                maxSum = currentSum;
            }
        }

        System.out.println(maxSum);
    }
}
```
