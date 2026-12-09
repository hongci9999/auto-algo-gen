# 최소 이동 시간 (Minimum Travel Time)
*java · 그래프 · 보통 · BFS, 그래프*

## 입출력 환경

Java 환경에서 BufferedReader와 StringTokenizer를 사용하여 입력을 처리하는 것이 효율적입니다.

## 문제

당신은 M행 N열의 격자(Grid) 위에 서 있습니다. 격자에는 이동할 수 없는 장애물(Obstacle)이 일부 존재합니다.

당신의 목표는 시작 지점 (0, 0)에서 도착 지점 (M-1, N-1)까지 최소한의 이동 횟수로 도달하는 것입니다. 한 번의 이동은 상하좌우 네 방향 중 장애물이 없고 격자 내부에 존재하는 칸으로 이동하는 것을 의미합니다.

이동할 수 없는 장애물 칸은 '1'로 표시되어 있으며, 이동 가능한 칸은 '0'으로 표시되어 있습니다. (0, 0)와 (M-1, N-1)는 반드시 이동이 가능하다고 가정합니다.

만약 도착 지점에 도달할 수 없다면 -1을 출력해야 합니다.

## 입력

첫 줄에 두 정수 M과 N (격자의 행과 열 크기)이 주어집니다. 
다음 M줄에 걸쳐 M x N 크기의 격자 정보가 문자열로 주어집니다. 각 문자는 '0' 또는 '1'입니다.

## 출력

도착 지점까지 도달하는 최소 이동 횟수를 정수로 출력합니다. 도달 불가능할 경우 -1을 출력합니다.

## 제약 조건

1 <= M, N <= 100
격자 내의 요소는 '0' 또는 '1'입니다.

## 예제 1

**입력**
```
3 3
000
010
000
```

**출력**
```
4
```

*상하좌우로 이동하며 장애물(1)을 피합니다. 최단 경로는 4번의 이동이 필요합니다.*

## 예제 2

**입력**
```
3 3
000
111
000
```

**출력**
```
-1
```

*중앙에 장애물이 막혀 시작점과 도착점이 연결되지 않아 도달할 수 없습니다.*

## 힌트

- 최소 이동 횟수를 찾는 문제는 일반적으로 BFS(너비 우선 탐색)를 사용합니다.
- BFS를 구현할 때, 이미 방문한 칸을 기록하는 'visited' 배열 또는 매번 이동할 때마다 이동 횟수를 갱신하는 방식을 사용해야 합니다.


## 알고리즘 요약

BFS를 활용한 최단 경로 탐색입니다. 큐(Queue)에 현재 좌표와 해당 지점까지의 이동 횟수를 저장하고, 방문하지 않은 인접 칸 중 장애물이 없는 칸을 순차적으로 탐색하며 큐에 추가합니다. 도착 지점에 도달하는 순간 큐에 저장된 이동 횟수(거리)가 최소 이동 횟수가 됩니다.

## 풀이 해설

풀이 과정은 너비 우선 탐색(BFS)을 이용한 최단 경로 탐색 문제입니다.

1. 아이디어:
최소 이동 횟수를 찾기 위해서는 시작점에서부터 가능한 모든 지점을 순차적으로 탐색하는 BFS가 가장 적합합니다. BFS는 레벨별로 탐색하기 때문에, 특정 지점에 도달하는 첫 번째 경로가 곧 최단 경로가 됩니다.

2. 단계:
a. 변수 설정: 격자 크기 M, N과 격자 배열(Grid), 그리고 방문 여부를 체크할 방문 배열(Visited)을 준비합니다.
b. 큐 초기화: 큐에 시작 지점 (0, 0)과 초기 이동 횟수 0을 저장합니다. 큐의 요소는 보통 {행, 열, 거리}의 형태를 가집니다.
c. BFS 탐색: 큐가 빌 때까지 다음 과정을 반복합니다.
    i. 큐에서 현재 위치 (r, c)와 거리(dist)를 꺼냅니다.
    ii. 만약 현재 위치가 도착 지점 (M-1, N-1)이라면, 저장된 거리를 반환하고 종료합니다.
    iii. 상하좌우 네 방향에 대해 인접한 칸 (nr, nc)을 확인합니다.
    iv. 인접한 칸이 다음 조건을 모두 만족할 경우에만:
        - 격자 범위 내에 있어야 합니다.
        - 장애물이 아니어야 합니다 (Grid[nr][nc] == '0').
        - 아직 방문하지 않았어야 합니다 (Visited[nr][nc] == false).
        - 해당 칸을 방문 처리하고, 큐에 (nr, nc)와 (dist + 1)을 저장합니다.

3. 결과 처리: 만약 큐가 모두 비었는데도 도착 지점에 도달하지 못했다면, 도착이 불가능하다는 의미이므로 -1을 반환합니다.

시간 복잡도: 시간 복잡도는 O(M * N)입니다. 격자 내의 모든 칸(M*N)을 최대 한 번씩 방문하며, 각 칸에서 탐색하는 방향(상하좌우 4방향)은 상수 시간(O(1))이므로 전체 시간 복잡도는 격자 크기에 비례합니다.

## 참고 코드 (java)

```java
import java.util.LinkedList;
import java.util.Queue;
import java.util.Scanner;

public class Main {

    // 좌표 및 거리 정보를 담는 클래스 (큐에 저장할 요소)
    static class Point { 
        int r, c, dist;
        Point(int r, int c, int dist) { 
            this.r = r; 
            this.c = c; 
            this.dist = dist; 
        }
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        
        // 1. 크기 입력 (M, N)
        if (!scanner.hasNextInt()) return;
        int M = scanner.nextInt();
        int N = scanner.nextInt();

        // 2. 격자 입력
        char[][] grid = new char[M][N];
        for (int i = 0; i < M; i++) {
            String row = scanner.next();
            for (int j = 0; j < N; j++) {
                grid[i][j] = row.charAt(j);
            }
        }

        // 3. BFS 실행
        int result = solve(M, N, grid);
        System.out.println(result);

        scanner.close();
    }

    private static int solve(int M, int N, char[][] grid) {
        // 방문 배열 초기화
        boolean[][] visited = new boolean[M][N];
        // 큐 초기화
        Queue<Point> queue = new LinkedList<>();

        // 시작점 (0, 0) 설정
        queue.offer(new Point(0, 0, 0));
        visited[0][0] = true;

        // 상하좌우 이동 방향 배열
        int[] dr = {0, 0, 1, -1};
        int[] dc = {1, -1, 0, 0};

        while (!queue.isEmpty()) {
            Point current = queue.poll();
            int r = current.r;
            int c = current.c;
            int dist = current.dist;

            // 4. 도착 조건 확인
            if (r == M - 1 && c == N - 1) {
                return dist;
            }

            // 5. 상하좌우 탐색
            for (int i = 0; i < 4; i++) {
                int nr = r + dr[i];
                int nc = c + dc[i];

                // 경계 조건 체크
                if (nr >= 0 && nr < M && nc >= 0 && nc < N) {
                    // 방문하지 않았고, 장애물이 아니며, 아직 방문하지 않은 경우
                    if (!visited[nr][nc] && grid[nr][nc] == '0') {
                        visited[nr][nc] = true;
                        queue.offer(new Point(nr, nc, dist + 1));
                    }
                }
            }
        }

        // 6. 큐가 비었을 경우 (도착 불가)
        return -1;
    }
}
```
