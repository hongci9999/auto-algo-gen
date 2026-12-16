# 합이 K가 되는 부분 배열의 개수
*javascript · 자료구조 · 보통 · 자료구조, 해시맵, 누적합, Prefix Sum*

## 입출력 환경

JavaScript 환경에서는 함수(function)의 파라미터로 배열과 K를 받아 처리하는 형태로 코드를 작성하고, 실제 테스트 시에는 입력을 파싱하는 과정을 추가해야 합니다.

## 문제

정수 배열 `arr`과 정수 `K`가 주어집니다. 이 배열에서 합이 정확히 `K`가 되는 연속된 부분 배열(subarray)의 개수를 구하세요. 

부분 배열은 최소 1개의 원소를 가집니다. 만약 배열의 모든 원소가 0이라면, 모든 원소가 합이 K가 되는 경우를 포함합니다.

## 입력

배열의 길이 N (1 <= N <= 10^5), 배열의 원소 N개의 리스트 (각 원소는 -10^9 이상 10^9 이하의 정수), 목표 합 K (정수).
(실제 코딩 환경에서는 보통 한 줄에 N, 배열, K가 주어집니다.)

## 출력

정수 (부분 배열의 총 개수)

## 제약 조건

N: 1부터 10^5까지. 배열 원소: -10^9 ~ 10^9. K: -10^9 ~ 10^9. 시간 복잡도는 O(N)을 목표로 합니다.

## 예제 1

**입력**
```
[1, 2, 3], 3
```

**출력**
```
2
```

*합이 3인 부분 배열은 [1, 2]와 [3] 두 개입니다.*

## 예제 2

**입력**
```
[1, 1, 1, 1], 2
```

**출력**
```
3
```

*인덱스 (0, 1), (1, 2), (2, 3)에 위치한 [1, 1] 세 개의 부분 배열이 있습니다.*

## 힌트

- 이 문제는 누적 합(Prefix Sum) 개념과 해시맵(Map)을 결합하여 풀 수 있습니다.
- 부분 배열의 합 $S[i..j]$는 $P[j] - P[i-1]$로 표현됩니다. 이 관계를 이용하세요.


## 알고리즘 요약

누적 합(Prefix Sum)과 해시맵(Hash Map)을 이용한 방법입니다. 현재까지 계산된 누적 합 $P_{current}$와 목표 합 $K$를 이용하여, 이전에 기록된 누적 합 $P_{target} = P_{current} - K$의 개수를 세면 됩니다. 해시맵은 각 누적 합이 몇 번 나타났는지를 저장합니다.

## 풀이 해설

💡 아이디어: 부분 배열의 합을 누적 합(Prefix Sum)을 이용해 계산합니다. 만약 인덱스 $j$까지의 누적 합을 $P[j]$라고 정의하면, 배열 $[i..j]$의 합은 $P[j] - P[i-1]$입니다. 우리가 찾는 합이 $K$이 되려면, $P[j] - P[i-1] = K$가 되어야 합니다. 즉, $P[i-1] = P[j] - K$가 되어야 합니다.

✅ 단계:
1. 해시맵 `sum_counts`를 준비하고, 초기 상태인 누적 합 0이 한 번 나타났음을 기록합니다: `sum_counts.set(0, 1)`.
2. 현재 누적 합 `current_sum`을 0으로 초기화하고, 부분 배열의 개수 `count`를 0으로 초기화합니다.
3. 배열 `arr`을 처음부터 끝까지 순회합니다.
4. 각 원소 `num`에 대해 `current_sum`에 `num`을 더합니다.
5. 우리가 원하는 이전 누적 합 `target_sum = current_sum - K`를 계산합니다.
6. `sum_counts` 맵에 `target_sum`이 존재하는지 확인합니다. 만약 존재한다면, 해당 횟수만큼 `count`를 증가시킵니다. (이것이 합이 K가 되는 부분 배열의 개수입니다.)
7. 현재 누적 합 `current_sum`이 `sum_counts`에 이미 기록되어 있다면 횟수를 1 증가시키고, 없다면 1로 초기 설정합니다.
8. 모든 원소를 순회할 때까지 3~7단계를 반복합니다.

⏱️ 시간 복잡도: 배열을 한 번만 순회하므로 $O(N)$입니다. 해시맵 연산(삽입, 검색)은 평균적으로 $O(1)$입니다.
⏱️ 공간 복잡도: 최악의 경우 모든 누적 합이 다르므로 $O(N)$입니다.

## 참고 코드 (javascript)

```javascript
/**
 * @param {number[]} arr - 정수 배열
 * @param {number} K - 목표 합
 * @returns {number} 합이 K가 되는 부분 배열의 개수
 */
function subarraySum(arr, K) {
    // 해시맵: 누적합(Sum) -> 해당 누적합이 나타난 횟수(Count)
    const sumCounts = new Map();
    // 초기 상태: 합 0은 배열 시작 전 항상 한 번 존재함.
    sumCounts.set(0, 1);

    let currentSum = 0;
    let count = 0;

    for (let i = 0; i < arr.length; i++) {
        const num = arr[i];
        
        // 1. 현재 누적 합 업데이트
        currentSum += num;
        
        // 2. 우리가 찾고자 하는 목표 이전 합 (P[i-1] = P[i] - K) 계산
        const targetSum = currentSum - K;
        
        // 3. 해시맵에서 targetSum의 개수를 찾아 count에 더함
        if (sumCounts.has(targetSum)) {
            count += sumCounts.get(targetSum);
        }
        
        // 4. 현재 누적 합 currentSum을 맵에 기록하거나 횟수를 증가시킴
        if (sumCounts.has(currentSum)) {
            sumCounts.set(currentSum, sumCounts.get(currentSum) + 1);
        } else {
            sumCounts.set(currentSum, 1);
        }
    }

    return count;
}

// 테스트 케이스 실행 (Node.js 환경 가정)
function runTest(arr, K, expected) {
    const result = subarraySum(arr, K);
    console.log(`Input: [${arr.join(', ')}], K=${K}`);
    console.log(`Result: ${result} (Expected: ${expected})`);
    console.log(`Test Passed: ${result === expected}`);
}

// 예제 1 테스트
runTest([1, 2, 3], 3, 2);

// 예제 2 테스트
runTest([1, 1, 1, 1], 2, 3);

// 예제 3: 합이 0인 경우
runTest([1, -1, 0, 1], 0, 3); // [1, -1], [0], [1, -1, 0] -> 3개
```
