# 활동 스케줄링 (Activity Scheduling)
*javascript · 그리디 · 보통 · 정렬, 그리디, 배열*

## 입출력 환경

Node.js 환경에서 표준 입력을 전체적으로 읽어와 파싱해야 합니다. (예: fs.readFileSync('/dev/stdin', 'utf8') 사용 권장)

## 문제

당신은 여러 개의 활동(Activity) 목록을 받았습니다. 각 활동은 시작 시간(Start Time)과 종료 시간(End Time)으로 정의됩니다. 활동 간에는 겹치는 시간이 없어야 하며, 하나의 시간대에 하나의 활동만 진행될 수 있습니다.

주어진 활동 목록 중에서 서로 겹치지 않으면서 최대한 많은 수의 활동을 선택하는 문제입니다. 즉, 최대 활동 개수를 구하세요.

각 활동의 시간은 1부터 1000 사이의 정수입니다.

## 입력

첫 번째 줄에는 총 활동의 개수 N이 주어집니다.
다음 N줄에는 각 활동의 시작 시간 s와 종료 시간 e가 공백으로 구분되어 순서대로 주어집니다. (s e)

## 출력

선택할 수 있는 최대 활동의 개수 (정수)를 한 줄로 출력합니다.

## 제약 조건

1 <= N <= 10^5
1 <= Start Time, End Time <= 1000
시간 복잡도는 O(N log N) 또는 O(N)을 목표로 합니다.

## 예제 1

**입력**
```
4
1 3
2 4
3 5
6 7
```

**출력**
```
3
```

*활동 (1, 3), (3, 5), (6, 7)을 선택하면 겹치지 않으며, 최대 3개입니다.*

## 예제 2

**입력**
```
5
0 6
1 4
3 5
5 7
8 9
```

**출력**
```
3
```

*활동 (1, 4), (5, 7), (8, 9)을 선택하는 것이 최적입니다.*

## 힌트

- 모든 활동을 임의로 선택하는 것은 안 됩니다. '겹치지 않는다'는 조건이 핵심입니다.
- 이 문제는 탐욕적 선택(Greedy Choice)의 원리를 활용해야 합니다. 무엇을 기준으로 정렬할지 고민해보세요.


## 알고리즘 요약

활동 스케줄링 문제의 고전적인 그리디 알고리즘입니다. 활동을 종료 시간(End Time)을 기준으로 오름차순 정렬한 후, 가장 빨리 끝나는 활동부터 순차적으로 선택해 나가는 것이 최적 해를 보장합니다.

## 풀이 해설

풀이 해설: 아이디어 → 단계 → 시간복잡도

**💡 아이디어 (Greedy Choice):**
이 문제의 목표는 겹치지 않는 최대 활동 개수를 찾는 것입니다. 가장 좋은 선택(Greedy Choice)이란, 현재 선택할 수 있는 활동들 중에서 '가장 빨리 끝나는 활동'을 선택하는 것입니다. 이렇게 함으로써 남은 시간대에 최대한 많은 활동을 수행할 여유 공간을 확보할 수 있습니다.

**🪜 단계:**
1. **입력 및 구조화:** 주어진 N개의 활동을 [시작 시간, 종료 시간] 쌍의 배열로 저장합니다.
2. **정렬:** 이 활동 배열을 **종료 시간**을 기준으로 오름차순 정렬합니다. 만약 종료 시간이 같다면, 시작 시간을 기준으로 정렬해도 무방합니다.
3. **선택 (순회):**
    a. 첫 번째 활동은 무조건 선택합니다. (개수 = 1, 마지막 종료 시간 = 첫 활동의 종료 시간)
    b. 배열의 두 번째 활동부터 순회하면서, 현재 활동의 시작 시간이 '마지막으로 선택한 활동의 종료 시간'보다 크거나 같은 경우에만 선택합니다.
    c. 선택할 때마다 활동 개수를 1 증가시키고, '마지막 종료 시간'을 현재 활동의 종료 시간으로 업데이트합니다.
4. **결과 반환:** 순회가 끝난 후의 활동 개수가 최대 활동 개수입니다.

**⏱️ 시간 복잡도:**
*   입력 및 저장: O(N)
*   정렬: O(N log N) (배열 크기 N)
*   순회: O(N)
따라서 전체 시간 복잡도는 정렬 과정에 의해 **O(N log N)**이 됩니다.

## 참고 코드 (javascript)

```javascript
/**
 * 활동 스케줄링 문제 해결 (Greedy Approach)
 * @param {Array<[number, number]>} activities - [[start, end], ...]
 * @returns {number} 최대 활동 개수
 */
function solve(activities) {
    if (!activities || activities.length === 0) {
        return 0;
    }

    // 1. 종료 시간을 기준으로 오름차순 정렬 (Greedy Choice의 핵심)
    // a[1]은 종료 시간(End Time)
    activities.sort((a, b) => a[1] - b[1]);

    let count = 0;
    // 마지막으로 선택한 활동이 끝난 시간. 초기에는 매우 작은 값으로 설정하거나, 첫 활동을 기준으로 시작합니다.
    let lastFinishTime = -Infinity;

    for (const activity of activities) {
        const startTime = activity[0];
        const endTime = activity[1];

        // 현재 활동이 마지막으로 선택된 활동과 겹치지 않는지 확인
        if (startTime >= lastFinishTime) {
            // 선택! 활동 개수 증가
            count++;
            // 마지막 종료 시간을 현재 활동의 종료 시간으로 업데이트
            lastFinishTime = endTime;
        }
    }

    return count;
}

// Node.js 표준 입력 처리 예시
function main() {
    const fs = require('fs');
    // /dev/stdin을 통해 전체 입력을 읽어옵니다.
    const input = fs.readFileSync(0, 'utf8').trim().split('\n');

    if (input.length === 0 || input[0] === '') {
        console.log(0);
        return;
    }

    // 첫 줄은 N (활동 개수)
    const N = parseInt(input[0].trim());
    let activities = [];

    // 나머지 N줄을 파싱하여 [start, end] 형태로 저장
    for (let i = 1; i <= N; i++) {
        const line = input[i].trim();
        if (line === '') continue;
        
        const parts = line.split(' ').map(Number);
        if (parts.length === 2) {
            activities.push(parts);
        }
    }

    const result = solve(activities);
    console.log(result);
}

// main(); // 실제 테스트 환경에서 실행하려면 이 주석을 제거해야 합니다.
```
