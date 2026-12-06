# K로 나누어지는 연속 부분 배열의 개수
*python · 자료구조 · 보통 · 모듈러 연산, Prefix Sum, 해시맵*

## 입출력 환경

입력은 표준 입력(stdin)에서 받습니다. 파이썬에서는 sys.stdin.readline을 사용하여 데이터를 읽고, 모든 정수 배열은 공백으로 구분되어 한 줄에 들어온다고 가정합니다.

## 문제

정수 배열 `nums`와 양의 정수 `K`가 주어집니다. 이 배열에서 합이 `K`로 나누어지는 연속된 부분 배열(subarray)의 총 개수를 구하세요.

부분 배열의 합이 `K`로 나누어지는 조건은 $\text{sum} \% K = 0$ 입니다.

## 입력

첫 번째 줄에 정수 N (배열의 길이)이 주어집니다.
두 번째 줄에 공백으로 구분된 N개의 정수 nums[0], nums[1], ..., nums[N-1]이 주어집니다.
세 번째 줄에 정수 K가 주어집니다.

## 출력

K로 나누어지는 연속 부분 배열의 총 개수를 출력합니다.

## 제약 조건

1. $1 \le N \le 10^5$
2. $-10^9 \le \text{nums}[i] \le 10^9$
3. $1 \le K \le 10^5$
4. 시간 복잡도는 $O(N)$을 목표로 합니다.

## 예제 1

**입력**
```
4
4 5 1 0
5
```

**출력**
```
3
```

*부분 배열 [4, 5, 1, 0] (합 10), [4, 5, 1] (합 10), [0] (합 0) 세 개입니다.*

## 예제 2

**입력**
```
3
1 2 3
3
```

**출력**
```
3
```

*부분 배열 [1, 2] (합 3), [3] (합 3), [1, 2, 3] (합 6) 세 개입니다.*

## 힌트

- 이 문제는 접두사 합(Prefix Sum) 개념과 모듈러 연산을 활용해야 합니다.
- 부분 배열의 합이 K로 나누어지려면, 특정 지점까지의 누적 합의 나머지가 같아야 한다는 점에 주목하세요.


## 알고리즘 요약

접두사 합(Prefix Sum)과 해시맵(Dictionary)을 사용합니다. 배열의 인덱스 $j$까지의 누적 합을 $S_j$라고 할 때, 부분 배열 $\text{nums}[i..j]$의 합은 $S_j - S_{i-1}$입니다. 이 합이 $K$로 나누어지려면, $S_j - S_{i-1} \equiv 0 \pmod K$ 이어야 하므로, $S_j \equiv S_{i-1} \pmod K$를 만족하는 $i-1$ 지점을 찾아야 합니다. 해시맵에 지금까지 만난 각 나머지 값의 등장 횟수를 저장하고, 현재 나머지 값을 계산할 때마다 그 횟수만큼 답에 더해줍니다.

## 풀이 해설

1. **문제 정의 및 핵심 아이디어:**
   문제는 $\text{nums}[i..j]$의 합이 $K$의 배수인 경우의 수를 찾는 것입니다. 이 합은 접두사 합을 이용하여 $S_j - S_{i-1}$로 표현할 수 있습니다.
2. **수학적 변환:**
   $S_j - S_{i-1}$이 $K$의 배수라는 것은, 모듈러 연산으로 표현하면 $S_j \equiv S_{i-1} \pmod K$ 임을 의미합니다.
3. **해시맵 사용:**
   우리는 지금까지 계산한 접두사 합 $S$에 대해, $S \% K$ 값을 키(Key)로, 해당 나머지가 등장한 횟수를 값(Value)으로 저장하는 해시맵(Dictionary)을 사용합니다.
4. **순회 및 계산:**
   - 초기화: `count = 0`, `current_sum = 0`, `remainder_map = {0: 1}` (빈 배열의 접두사 합 0은 $K$로 나누어지는 경우를 처리하기 위해 초기 횟수 1로 설정합니다).
   - 배열을 순회하면서 `current_sum`을 업데이트합니다.
   - 현재 나머지 `r = current_sum % K`를 계산합니다. (파이썬에서는 음수 처리 시 `(r % K + K) % K`를 사용하는 것이 안전합니다.)
   - 만약 `remainder_map`에 나머지 `r`이 이미 존재한다면, 이는 현재 위치보다 이전의 $r$과 동일한 나머지를 가진 접두사 합이 존재했다는 의미입니다. 따라서, 이 나머지 값을 가진 접두사 합의 횟수만큼 `count`를 증가시킵니다.
   - 마지막으로, 현재 나머지 `r`의 횟수를 `remainder_map`에 1 증가시켜 저장합니다.
5. **시간 복잡도:** 배열을 한 번만 순회하므로 $O(N)$입니다. 공간 복잡도는 나머지 값의 종류만큼 $O(K)$입니다.

## 참고 코드 (python)

```python
import sys
from collections import defaultdict

def solve():
    # 표준 입력을 빠르게 읽기 위해 sys.stdin.readline 사용
    try:
        # N (길이는 사용하지 않음)
        input_lines = sys.stdin.readlines()
        if not input_lines:
            return 0
        
        # nums 배열 (두 번째 줄)
        # 문제에서 N이 별도로 주어지고, 그 다음 줄에 배열이 있다고 가정합니다.
        # samples의 입력 형식을 고려하여, 첫 줄은 N, 두 번째 줄은 nums, 세 번째 줄은 K
        N = int(input_lines[0].strip())
        nums = list(map(int, input_lines[1].strip().split()))
        K = int(input_lines[2].strip())
    except Exception as e:
        # 예외 처리: 테스트 환경에 따라 입력 형식이 다를 수 있음
        # 로컬 테스트용 강제 입력 설정 (실제 제출 환경에서는 위 코드가 적합)
        # print(f"Error reading input: {e}")
        return 0

    # 딕셔너리: {나머지: 등장 횟수}
    # 0은 '빈 접두사 합'을 의미하며, 이를 포함해야 시작부터 K로 나누어지는 경우를 처리할 수 있습니다.
    remainder_map = defaultdict(int)
    remainder_map[0] = 1

    current_sum = 0
    count = 0

    for num in nums:
        current_sum += num
        
        # 모듈러 연산 처리: 파이썬에서 % 연산은 음수에 대해서도 수학적 정의를 따르므로,
        # (A % K + K) % K 형태를 사용하는 것이 가장 안전합니다.
        remainder = current_sum % K
        if remainder < 0:
            remainder = (remainder + K) % K
            
        # 1. 현재 나머지가 이미 존재한다면, 그 횟수만큼 count를 증가시킨다.
        # 이는 현재 위치까지의 합과, 과거에 그 나머지를 가졌던 지점까지의 합의 차이가 K의 배수라는 의미이다.
        if remainder in remainder_map:
            count += remainder_map[remainder]
            
        # 2. 현재 나머지 값을 맵에 1 증가시킨다.
        remainder_map[remainder] += 1
        
    return count

# 테스트를 위해 solve() 함수를 호출합니다.
# print(solve())
```
