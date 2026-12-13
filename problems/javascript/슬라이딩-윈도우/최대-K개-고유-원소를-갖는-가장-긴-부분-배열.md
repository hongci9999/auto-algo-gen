# 최대 K개 고유 원소를 갖는 가장 긴 부분 배열
*javascript · 슬라이딩 윈도우 · 보통 · 슬라이딩 윈도우, 자료구조, 배열*

## 입출력 환경

Node.js 환경에서 표준 입력을 받습니다. 입력은 두 줄에 걸쳐 주어지며, 첫 줄에서 N과 K를, 두 번째 줄에서 배열 A를 읽습니다.

## 문제

정수 배열 A와 자연수 K가 주어집니다. 배열 A에서 원소의 종류가 K개 이하인 가장 긴 부분 배열의 길이를 구하는 문제입니다.

부분 배열은 A[i]부터 A[j]까지의 연속된 원소들을 의미하며, 원소의 종류(고유 원소의 개수)가 K를 초과해서는 안 됩니다. 이 조건을 만족하는 가장 긴 부분 배열의 길이를 반환하세요.

## 입력

첫째 줄에 정수 A의 길이 N과 정수 K가 주어집니다. 둘째 줄에 공백으로 구분된 N개의 정수 A[0], A[1], ..., A[N-1]이 주어집니다.

## 출력

가장 긴 부분 배열의 길이(정수)를 출력합니다.

## 제약 조건

1 <= N <= 10^5
1 <= K <= N
1 <= A[i] <= 10^5

## 예제 1

**입력**
```
5 3
1 2 1 3 1
```

**출력**
```
5
```

*전체 배열 [1, 2, 1, 3, 1]은 고유 원소가 3개(1, 2, 3)이므로, K=3 이하 조건을 만족하며 길이가 5로 최대입니다.*

## 예제 2

**입력**
```
6 2
1 2 3 2 1 4
```

**출력**
```
4
```

*고유 원소의 개수가 2개 이하인 가장 긴 부분 배열은 [2, 3, 2, 1] (길이 4) 또는 [1, 2] 등 여러 개가 있으며, 최대 길이는 4입니다.*

## 힌트

- 이 문제는 슬라이딩 윈도우(Sliding Window) 기법을 사용하는 것이 효율적입니다.
- 현재 윈도우 내부의 고유 원소 개수를 효율적으로 추적할 자료구조(Map 또는 배열)가 필요합니다.


## 알고리즘 요약

슬라이딩 윈도우 + 빈도 맵 (Frequency Map)

## 풀이 해설

아이디어:
이 문제는 '최대 K개 고유 원소를 갖는 가장 긴 부분 배열'을 찾는 전형적인 슬라이딩 윈도우 문제입니다. 윈도우의 오른쪽 끝(Right Pointer)을 한 칸씩 전진시키면서 윈도우를 확장하고, 윈도우 내의 고유 원소 개수가 K를 초과하게 되면, 윈도우의 왼쪽 끝(Left Pointer)을 전진시켜 조건을 만족할 때까지 윈도우를 축소합니다.

단계:
1. 초기화: `left` 포인터와 `right` 포인터 모두 0으로 설정하고, 현재 윈도우의 원소 빈도를 저장할 `counts` 맵(Map)을 초기화합니다. 최대 길이 `maxLength`를 0으로 설정합니다.
2. 윈도우 확장 (Right Pointer 이동):
   `right` 포인터를 배열 끝까지 이동시키며 A[right]를 윈도우에 추가합니다. `counts` 맵에 A[right]의 빈도를 1 증가시킵니다.
3. 윈도우 조건 검사 및 축소 (Left Pointer 이동):
   현재 `counts` 맵의 크기(즉, 고유 원소의 개수)가 K를 초과하는지 확인합니다. 만약 초과한다면, 윈도우가 조건을 만족하지 못하므로, `left` 포인터가 가리키는 원소 A[left]를 윈도우에서 제거합니다. `counts` 맵에서 A[left]의 빈도를 1 감소시키고, 빈도가 0이 되면 해당 원소는 맵에서 완전히 삭제합니다. 이 과정을 고유 원소 개수가 K 이하가 될 때까지 반복합니다.
4. 최대 길이 갱신:
   윈도우가 조건을 만족할 때마다 (고유 원소 개수 <= K), 현재 윈도우의 길이(`right - left + 1`)를 계산하여 `maxLength`와 비교하고 갱신합니다.
5. 반복: `right` 포인터가 끝까지 이동할 때까지 2단계부터 4단계까지 반복합니다. 최종 `maxLength`가 답입니다.

시간 복잡도: O(N). `left`와 `right` 포인터는 각자 배열을 최대 한 번씩만 순회합니다. 따라서 전체 시간 복잡도는 O(N)입니다. 공간 복잡도는 최악의 경우 N이므로 O(N)입니다.

## 참고 코드 (javascript)

```javascript
/**
 * @param {number[]} A - 정수 배열
 * @param {number} K - 허용 가능한 최대 고유 원소 개수
 * @returns {number} - 가장 긴 부분 배열의 길이
 */
function solve(A, K) {
    // 맵을 사용하여 원소의 빈도를 저장합니다.
    const counts = new Map();
    let left = 0; // 윈도우의 왼쪽 경계
    let maxLength = 0;

    // right 포인터를 이동시키며 윈도우를 확장합니다.
    for (let right = 0; right < A.length; right++) {
        const currentElement = A[right];
        
        // 1. 윈도우에 원소 추가 및 빈도 증가
        if (!counts.has(currentElement)) {
            counts.set(currentElement, 0);
        }
        counts.set(currentElement, counts.get(currentElement) + 1);

        // 2. 윈도우 조건 검사: 고유 원소 개수가 K를 초과하는지 확인
        while (counts.size > K) {
            const leftElement = A[left];
            
            // 윈도우에서 왼쪽 원소를 제거하고 빈도 감소
            counts.set(leftElement, counts.get(leftElement) - 1);
            
            // 빈도가 0이 되면, 해당 고유 원소는 윈도우에서 제거된 것으로 간주하고 맵에서 삭제합니다.
            if (counts.get(leftElement) === 0) {
                counts.delete(leftElement);
            }
            
            // 윈도우를 한 칸 오른쪽으로 이동 (left 증가)
            left++;
        }

        // 3. 현재 윈도우는 조건을 만족하므로, 최대 길이 갱신
        // 현재 길이 = right - left + 1
        maxLength = Math.max(maxLength, right - left + 1);
    }

    return maxLength;
}

// --- 입출력 처리 부분 (Node.js 표준 라이브러리 사용) ---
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
    if (lines.length < 2) return;
    
    // 첫 번째 줄: N과 K
    const [N, K] = lines[0].split(' ').map(Number);
    
    // 두 번째 줄: 배열 A
    const A = lines[1].split(' ').map(Number);

    const result = solve(A, K);
    console.log(result);
});
```
