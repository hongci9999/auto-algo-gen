# 최소 작업자 수 계산 (Minimum Workers for Tasks)
*javascript · 자료구조 · 보통 · 정렬, 스윕 라인, 자료구조*

## 입출력 환경

Node.js 환경에서 표준 입력을 처리합니다. 입력은 줄바꿈으로 구분된 문자열 배열 형태로 받을 수 있다고 가정합니다.

## 문제

회사에서 여러 프로젝트(작업)를 맡았습니다. 각 작업은 시작 시간과 종료 시간을 가집니다. 한 명의 작업자는 한 번에 하나의 작업만 수행할 수 있습니다. 모든 작업을 완료하기 위해 필요한 최소한의 작업자 수를 구하는 것이 목표입니다.

즉, 주어진 작업 일정들이 가장 많이 겹치는 순간의 작업자 수를 구해야 합니다. 시간은 정수이며, 작업은 시작 시간(start)과 종료 시간(end)으로 정의됩니다. (종료 시간은 해당 순간에 작업자가 자유로워진다는 의미입니다.)

## 입력

첫 번째 줄에 작업의 총 개수 N이 주어집니다. 다음 N줄에 걸쳐 각 작업의 시작 시간 s와 종료 시간 e가 공백으로 구분되어 주어집니다. (s <= e)

## 출력

모든 작업을 완료하는 데 필요한 최소 작업자 수를 한 정수로 출력합니다.

## 제약 조건

1 <= N <= 10^5
1 <= start <= end <= 10^5
시간 복잡도는 O(N log N) 이하로 요구됩니다.

## 예제 1

**입력**
```
3
1 3
2 4
5 6
```

**출력**
```
2
```

*시간 2에서 3 사이에 두 개의 작업([1, 3]과 [2, 4])이 겹치므로 최소 2명의 작업자가 필요합니다.*

## 예제 2

**입력**
```
4
1 2
3 4
5 6
1 5
```

**출력**
```
2
```

*작업 [1, 5]가 모든 작업을 포괄하며, [1, 2]와 [3, 4]가 추가로 필요하여 최대 2개의 작업자가 필요합니다.*

## 힌트

- 이 문제는 '스윕 라인(Sweep Line)' 기법을 사용하면 효율적으로 해결할 수 있습니다.
- 모든 시작점과 종료점을 이벤트로 간주하고, 시간 순서대로 정렬하여 순회하는 것이 핵심입니다.


## 알고리즘 요약

스윕 라인 기법 (Sweep Line Algorithm). 모든 시작점과 종료점을 이벤트로 처리하고, 이벤트 발생 시 누적되는 값(겹치는 작업자 수)을 추적하여 최대값을 구합니다.

## 풀이 해설

풀이 해설: 이 문제는 주어진 시간 간격들(작업)이 가장 많이 겹치는 지점을 찾아야 합니다. 이를 위해 '스윕 라인(Sweep Line)' 기법을 사용합니다.

1. **이벤트 생성 및 정렬:** 모든 작업의 시작 시간과 종료 시간을 개별 '이벤트'로 만듭니다. 시작 시간은 작업자 수 증가(+1)를 의미하고, 종료 시간은 작업자 수 감소(-1)를 의미합니다.
2. **정렬 기준:** 모든 이벤트를 시간 순서대로 정렬합니다. 만약 같은 시간대에 시작과 종료 이벤트가 동시에 발생한다면, **종료 이벤트(-1)를 시작 이벤트(+1)보다 먼저 처리**해야 합니다. (예: 작업자가 3에 끝나는 것과 3에 시작하는 것은 작업자 재활용이 가능하므로, 종료를 먼저 처리하여 카운트를 줄인 후, 시작을 처리하여 다시 올리는 것이 정확합니다.)
3. **순회 및 최대값 갱신:** 정렬된 이벤트들을 시간 순서대로 한 번에 순회합니다. 현재 이벤트가 시작(+1)이면 현재 작업자 수를 1 증가시키고, 종료(-1)이면 1 감소시킵니다. 매번 현재 작업자 수를 기록하고, 그중 최대값을 답으로 저장합니다.

*시간 복잡도:* 이벤트 개수는 N(시작) + N(종료) = 2N개입니다. 이들을 정렬하는 데 O(N log N)이 걸리며, 순회는 O(N)이므로 전체 시간 복잡도는 O(N log N)입니다.

## 참고 코드 (javascript)

```javascript
/**
 * @param {number[][]} tasks - [[s1, e1], [s2, e2], ...]
 * @returns {number} - 최소 작업자 수
 */
function solve(tasks) {
    // 1. 이벤트 리스트 생성: [시간, 타입 (+1: 시작, -1: 종료)]
    const events = [];
    for (const task of tasks) {
        const start = task[0];
        const end = task[1];
        // 시작 이벤트: 작업자 수 +1
        events.push([start, 1]); 
        // 종료 이벤트: 작업자 수 -1
        events.push([end, -1]); 
    }

    // 2. 정렬 기준: 시간 순서가 가장 중요하며, 시간이 같을 경우 종료(-1)가 시작(+1)보다 먼저 처리되어야 합니다.
    // (종료가 먼저 처리되어야 작업자 재활용이 가능함)
    events.sort((a, b) => {
        const timeA = a[0];
        const timeB = b[0];
        const typeA = a[1];
        const typeB = b[1];

        if (timeA !== timeB) {
            return timeA - timeB; // 시간 오름차순
        }
        // 시간이 같으면, 종료(-1)를 시작(+1)보다 먼저 처리하도록 정렬합니다.
        return typeA - typeB; 
    });

    let currentWorkers = 0;
    let maxWorkers = 0;

    // 3. 스윕 라인 순회 및 최대 작업자 수 계산
    for (const event of events) {
        const type = event[1];
        currentWorkers += type;
        maxWorkers = Math.max(maxWorkers, currentWorkers);
    }

    return maxWorkers;
}

// --- 입출력 처리 부분 (실제 코딩테스트 환경을 위한 예시) ---
function processInput(inputString) {
    if (!inputString) return null;
    
    const lines = inputString.trim().split('\n').map(line => line.trim()).filter(line => line.length > 0);
    
    if (lines.length === 0) return null;
    
    // 첫 줄은 N (작업 개수)이므로 건너<0xEB><0x9C><0x81>니다.
    const taskLines = lines.slice(1);
    
    const tasks = taskLines.map(line => {
        const parts = line.split(' ').map(Number);
        return [parts[0], parts[1]]; // [start, end]
    });

    return solve(tasks);
}

// 예제 실행 (테스트용)
// console.log("Sample 1 Result:", processInput("3\n1 3\n2 4\n5 6")); // 예상 출력: 2
// console.log("Sample 2 Result:", processInput("4\n1 2\n3 4\n5 6\n1 5")); // 예상 출력: 2
```
