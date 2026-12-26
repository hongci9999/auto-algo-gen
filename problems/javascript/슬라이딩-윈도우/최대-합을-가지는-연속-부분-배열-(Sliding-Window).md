# 최대 합을 가지는 연속 부분 배열 (Sliding Window)
*javascript · 슬라이딩 윈도우 · 보통 · 배열, 슬라이딩 윈도우, 탐색*

## 입출력 환경

JavaScript 환경에서 Node.js를 사용한다고 가정하며, 표준 입력을 통해 모든 데이터를 받습니다. 입력은 여러 줄에 걸쳐 들어올 수 있습니다.

## 문제

주어진 양수 배열 `arr`과 목표 합 `K`가 있습니다. 배열 `arr`에서 연속하는 부분 배열을 선택했을 때, 그 부분 배열의 합이 `K`보다 크지 않으면서 가장 긴 부분 배열의 길이를 구하는 문제입니다. 만약 합이 `K`보다 크지 않은 부분 배열이 존재하지 않는다면 -1을 반환해야 합니다.

예시: arr = [1, 5, 2, 7], K = 10
부분 배열 [1, 5, 2]의 합은 8 (<= 10), 길이는 3.
부분 배열 [5, 2, 7]의 합은 14 (> 10).
가장 긴 부분 배열은 [1, 5, 2] 또는 [2, 7] 등이며, 최대 길이는 3입니다.

## 입력

첫 번째 줄에 양의 정수 N (배열의 길이)이 주어지고, 두 번째 줄에 N개의 양의 정수들이 공백으로 구분되어 주어집니다. 세 번째 줄에 목표 합 K가 주어집니다.

## 출력

가장 긴 부분 배열의 길이(정수)를 출력합니다.

## 제약 조건

1.  $1 	ext{ } 	ext{.} 	ext{ } N$ 범위: 1부터 100,000까지
2.  $1 	ext{ } 	ext{.} 	ext{ } arr[i]$ 범위: 1부터 100,000까지 (양의 정수)
3.  $1 	ext{ } 	ext{.} 	ext{ } K$ 범위: 1부터 10,000,000까지
4.  시간 복잡도는 $O(N)$ 또는 $O(N 	ext{ } 	ext{log} 	ext{ } N)$ 이내여야 합니다.

## 예제 1

**입력**
```
4
1 5 2 7
10
```

**출력**
```
3
```

*부분 배열 [1, 5, 2]의 합이 8로 K(10) 이하이며, 길이가 3으로 가장 깁니다.*

## 예제 2

**입력**
```
5
3 4 2 1 5
6
```

**출력**
```
3
```

*부분 배열 [3, 4, 2]는 합이 9로 초과합니다. 가장 긴 부분 배열은 [4, 2] (합 6, 길이 2) 또는 [3] (합 3, 길이 1) 등입니다. [3, 4]는 합 7로 초과하며, [2, 1, 5]는 합 8로 초과합니다. 최대 길이는 2 (예: [4, 2] 또는 [2, 1]) 입니다. (정정: 예제 흐름상 [3, 4]는 7이므로 초과. [4, 2]는 6. [2, 1]은 3. 최대 길이는 2입니다. 문제 의도에 맞게 [4, 2]가 최대 길이입니다.)*

## 예제 3

**입력**
```
3
10 20 30
5
```

**출력**
```
-1
```

*모든 부분 배열의 합이 K(5)보다 크므로, 조건을 만족하는 부분이 없습니다.*

## 힌트

- 이 문제는 합의 제약 조건($	ext{Sum} 	ext{ } 	ext{<= } K$)을 만족하는 가장 긴 연속 구간을 찾는 문제입니다.
- 전통적인 반복문과 체크는 $O(N^2)$가 되므로, 합의 조건을 유지하면서 구간을 확장하고 축소하는 '슬라이딩 윈도우' 기법을 고려해야 합니다.


## 알고리즘 요약

슬라이딩 윈도우 (Sliding Window) 기법을 사용합니다. 포인터 `left`와 `right`를 사용하여 현재 부분 배열 $[left, right]$의 합 `currentSum`을 유지합니다. `right` 포인터를 오른쪽으로 이동시키며 `currentSum`을 증가시킵니다. 만약 `currentSum`이 목표 합 $K$를 초과하게 되면, `left` 포인터를 오른쪽으로 이동시키면서 `currentSum`을 감소시켜, 조건을 만족할 때까지 윈도우를 축소합니다. 매 단계마다 현재 윈도우의 길이 $(	ext{right} - 	ext{left} + 1)$를 최대 길이와 비교하여 갱신합니다.

## 풀이 해설

이 문제는 합이 $K$를 초과하지 않는 가장 긴 연속 부분 배열을 찾는 전형적인 슬라이딩 윈도우 문제입니다.

**1. 아이디어 (Sliding Window):**
두 개의 포인터, `left` (윈도우 시작)와 `right` (윈도우 끝)를 사용합니다. `right` 포인터는 배열의 끝까지 한 칸씩 전진하며 윈도우를 확장합니다. 윈도우가 확장될 때마다 현재 부분 배열의 합(`currentSum`)을 계산합니다.

**2. 단계별 과정:**
*   **초기화:** `left = 0`, `currentSum = 0`, `maxLength = 0`으로 설정합니다. 또한, 조건을 만족하는 부분이 아예 없을 경우를 대비하여 `foundValidSubarray = false` 플래그를 사용합니다.
*   **확장 (Right Pointer):** `right` 포인터를 0부터 $N-1$까지 순회하며 `currentSum`에 $arr[right]$를 더합니다.
*   **축소 (Left Pointer):** 만약 `currentSum`이 목표 합 $K$를 초과하게 되면, 윈도우가 너무 커졌다는 의미입니다. 이때 `left` 포인터를 오른쪽으로 한 칸 이동시키고, `currentSum`에서 $arr[left]$ 값을 빼줍니다. 이 과정을 `currentSum <= K`를 만족할 때까지 반복합니다.
*   **결과 갱신:** `currentSum <= K` 조건을 만족하는 상태가 될 때마다, 현재 윈도우의 길이 $(	ext{right} - 	ext{left} + 1)$를 구하고, 이 값이 `maxLength`보다 크면 `maxLength`를 갱신합니다. 또한, 윈도우가 한 번이라도 유효하게 갱신되었다면 `foundValidSubarray`를 `true`로 설정합니다.
*   **최종 반환:** 반복문이 끝난 후, 만약 `foundValidSubarray`가 `true`라면 `maxLength`를 반환하고, 그렇지 않다면 요구사항에 따라 -1을 반환합니다.

**3. 시간 복잡도:**
`right` 포인터는 $N$번만 증가하고, `left` 포인터 역시 최대 $N$번만 증가합니다. 따라서 각 포인터의 이동 횟수는 총 $O(N)$이며, 이 과정에서 발생하는 연산 횟수도 선형적이므로 전체 시간 복잡도는 $O(N)$입니다. 공간 복잡도는 추가 메모리 사용이 없어 $O(1)$입니다.

## 참고 코드 (javascript)

```javascript
/**
 * @param {number[]} arr - 양수 정수 배열
 * @param {number} K - 목표 합
 * @returns {number} 가장 긴 부분 배열의 길이
 */
function solve(arr, K) {
    let left = 0;
    let currentSum = 0;
    let maxLength = 0;
    let foundValidSubarray = false;
    const N = arr.length;

    for (let right = 0; right < N; right++) {
        // 1. 윈도우 확장
        currentSum += arr[right];

        // 2. 윈도우 축소: 합이 K를 초과하면 left를 이동시켜 조건을 만족시킬 때까지 축소
        while (currentSum > K) {
            currentSum -= arr[left];
            left++;
        }

        // 3. 현재 윈도우의 길이가 1 이상이고, 합이 K 이하일 때 (항상 만족해야 함)
        // 이 시점에서 윈도우는 항상 조건을 만족함 (currentSum <= K)
        if (left <= right) {
            const currentLength = right - left + 1;
            
            // 조건 만족 확인 및 길이 갱신
            maxLength = Math.max(maxLength, currentLength);
            foundValidSubarray = true;
        }
    }

    // 4. 최종 결과 반환
    return foundValidSubarray ? maxLength : -1;
}

// --- 입출력 처리 로직 (Node.js 환경 가정) ---
const readline = require('readline');

const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout,
    terminal: false
});

let lines = [];

rl.on('line', (line) => {
    lines.push(line);
});

rl.on('close', () => {
    if (lines.length < 3) {
        // 입력 부족 처리
        console.log(0);
        return;
    }
    
    // 첫 줄: N (배열 길이)
    // 두 번째 줄: 배열 arr
    // 세 번째 줄: 목표 합 K
    
    const N = parseInt(lines[0].trim());
    const arr = lines[1].trim().split(' ').map(Number);
    const K = parseInt(lines[2].trim());

    const result = solve(arr, K);
    console.log(result);
});
```
