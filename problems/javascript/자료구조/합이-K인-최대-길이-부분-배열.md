# 합이 K인 최대 길이 부분 배열
*javascript · 자료구조 · 보통 · 자료구조, 해시맵, 누적합*

## 입출력 환경

Node.js 환경에서 표준 입력을 받으므로, `fs` 모듈을 사용하거나 `readline` 인터페이스를 사용하는 것이 일반적입니다. 여기서는 모든 입력을 한 번에 받는다고 가정합니다.

## 문제

정수 배열 A와 정수 K가 주어집니다. 배열 A의 부분 배열 중 합이 K가 되는 부분 배열의 최대 길이를 구하세요.

주의: 부분 배열의 시작점과 끝점은 0부터 N-1까지의 인덱스를 사용하며, 반드시 연속된 원소여야 합니다. 배열 전체가 K의 합을 가지지 않더라도, 부분 배열이 존재할 수 있습니다. 만약 합이 K인 부분 배열이 하나도 존재하지 않는다면, 0을 출력해야 합니다.

## 입력

첫 번째 줄에는 배열 A의 길이 N과 목표 합 K가 공백으로 구분되어 주어집니다. 두 번째 줄에는 배열 A의 N개 원소가 공백으로 구분되어 주어집니다.

## 출력

합이 K인 최대 길이를 나타내는 정수 하나를 출력합니다.

## 제약 조건

1. N의 크기는 1부터 100,000 이하입니다. 2. 배열 A의 원소값과 K는 -10^9부터 10^9 사이의 정수일 수 있습니다. 3. 시간 복잡도는 O(N)에 가까워야 합니다.

## 예제 1

**입력**
```
3 6
1 2 3
```

**출력**
```
3
```

*부분 배열 [1, 2, 3]의 합이 6이며, 길이는 3입니다.*

## 예제 2

**입력**
```
5 3
1 -1 5 -2 3
```

**출력**
```
4
```

*부분 배열 [1, -1, 5, -2]의 합이 3이며, 이 중 가장 긴 부분 배열입니다.*

## 예제 3

**입력**
```
4 10
1 2 3 4
```

**출력**
```
0
```

*합이 10인 부분 배열은 존재하지 않습니다.*

## 힌트

- 이 문제는 누적 합(Prefix Sum) 개념을 활용하는 것이 핵심입니다.
- 해시 맵(Map)을 사용하여 이전에 등장했던 누적 합 값을 저장하고 관리해야 합니다.


## 알고리즘 요약

누적 합(Prefix Sum)과 해시맵(Hash Map)을 이용한 O(N) 탐색. 현재까지 계산된 누적 합(Current Sum)에서 목표값 K를 뺀 값(Target Sum)이 이전에 등장한 적이 있다면, 그 시점부터 현재까지의 길이가 답이 됩니다. 해시맵에는 {누적 합: 해당 누적 합이 처음 등장한 인덱스}를 저장합니다.

## 풀이 해설

아이디어: 이 문제는 '합이 K인 부분 배열의 최대 길이'를 찾는 문제로, 누적 합(Prefix Sum)의 성질을 이용합니다. 만약 인덱스 i까지의 누적 합을 P[i]라고 정의하면, 부분 배열 A[j...i]의 합은 P[i] - P[j-1]이 됩니다.

단계:
1. 누적 합(current_sum)을 0으로 초기화하고, 최대 길이(max_length)를 0으로 초기화합니다.
2. 해시 맵(prefix_map)을 준비합니다. 이 맵은 {누적 합 값: 해당 누적 합이 처음 발생한 인덱스}를 저장합니다. 모든 합은 인덱스 -1에서 0으로 시작한다고 가정하기 위해, `prefix_map`에 {0: -1}을 초기 삽입합니다.
3. 배열 A를 처음부터 끝까지 순회합니다 (인덱스 i).
4. 매 단계마다 `current_sum`에 A[i]를 더합니다.
5. 목표 값 `target_sum = current_sum - K`를 계산합니다.
6. 만약 `target_sum`이 이미 `prefix_map`에 존재한다면, 이는 A[target_sum 등장 인덱스 + 1]부터 A[i]까지의 합이 K가 된다는 의미이므로, 현재 길이 `i - prefix_map.get(target_sum)`를 계산하고 `max_length`를 갱신합니다.
7. 현재 누적 합 `current_sum`이 `prefix_map`에 아직 존재하지 않는 경우에만, `prefix_map.set(current_sum, i)`를 실행합니다. (최초 등장 인덱스만 저장해야, 가장 긴 길이를 보장할 수 있습니다.)

시간 복잡도: 배열을 한 번만 순회하며, 해시맵 연산은 평균 O(1)이므로, 전체 시간 복잡도는 O(N)입니다.

## 참고 코드 (javascript)

```javascript
/**
 * 합이 K인 최대 길이 부분 배열 (Prefix Sum + Hash Map)
 * @param {number[]} A - 정수 배열
 * @param {number} K - 목표 합
 * @returns {number} - 최대 길이
 */
function solve(A, K) {
    // prefix_map: {누적합: 최초 등장 인덱스}
    // 합 0은 가상의 인덱스 -1에서 발생한 것으로 초기화
    const prefix_map = new Map();
    prefix_map.set(0, -1);

    let current_sum = 0;
    let max_length = 0;

    for (let i = 0; i < A.length; i++) {
        current_sum += A[i];

        // 1. 목표 합 (target_sum)을 계산: 현재 합 - K
        const target_sum = current_sum - K;

        // 2. 목표 합이 맵에 존재하는지 확인
        if (prefix_map.has(target_sum)) {
            // 합이 K가 되는 부분 배열의 시작점(target_sum의 인덱스)을 찾아 길이 계산
            const start_index = prefix_map.get(target_sum);
            const current_length = i - start_index;
            max_length = Math.max(max_length, current_length);
        }

        // 3. 현재 누적 합이 맵에 처음 등장하는 경우에만 인덱스 저장
        // (같은 합이 여러 번 나오더라도, 가장 초기의 인덱스를 저장해야 최대 길이를 보장할 수 있습니다.)
        if (!prefix_map.has(current_sum)) {
            prefix_map.set(current_sum, i);
        }
    }

    return max_length;
}

// --- 입출력 시뮬레이션 (Node.js 환경을 가정) ---
function main() {
    const fs = require('fs');
    // 실제 테스트 환경에서는 입력 방식을 조정해야 합니다. 예시를 위해 문자열로 가정합니다.
    // 예시 입력: "3 6\n1 2 3"
    
    // 테스트 케이스 1: 합이 6인 최대 길이
    let input1 = "3 6\n1 2 3";
    let lines1 = input1.split('\n');
    let [N1, K1] = lines1[0].split(' ').map(Number);
    let A1 = lines1[1].split(' ').map(Number);
    console.log(`테스트 1 결과: ${solve(A1, K1)} (기대값: 3)`);

    // 테스트 케이스 2: 합이 3인 최대 길이 (음수 포함)
    let input2 = "5 3\n1 -1 5 -2 3";
    let lines2 = input2.split('\n');
    let [N2, K2] = lines2[0].split(' ').map(Number);
    let A2 = lines2[1].split(' ').map(Number);
    console.log(`테스트 2 결과: ${solve(A2, K2)} (기대값: 4)`);

    // 테스트 케이스 3: 합이 10인 부분 배열 없음
    let input3 = "4 10\n1 2 3 4";
    let lines3 = input3.split('\n');
    let [N3, K3] = lines3[0].split(' ').map(Number);
    let A3 = lines3[1].split(' ').map(Number);
    console.log(`테스트 3 결과: ${solve(A3, K3)} (기대값: 0)`);
}

main();
```
