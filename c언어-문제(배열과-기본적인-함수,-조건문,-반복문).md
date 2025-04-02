# 구현해야할것
-간단한 성적 관리 프로그램


## 구현되어야할 기능들

- 1.  **성적 입력:** 학생 수와 각 학생의 점수를 입력받아야함
- 2.  **총점 계산:** 모든 학생의 점수를 더하여 총점을 계산해야함.
- 3.  **평균 계산:** 총점을 학생 수로 나누어 평균을 계산해야함.
- 4.  **최고 점수/최저 점수:** 최고 점수와 최저 점수를 찾아야함.
- 5.  **출력:** 모든 학생의 점수, 총점, 평균, 최고 점수, 최저 점수를 출력해야함.

# 구현해야하는 것들
    *   `inputScores(int scores[], int numStudents)`: 학생 수(`numStudents`)만큼 점수를 입력받아 `scores` 배열에 저장하는 함수
    *   `calculateTotal(int scores[], int numStudents)`: `scores` 배열의 모든 점수를 더하여 총점을 반환하는 함수
    *   `calculateAverage(int total, int numStudents)`: 총점(`total`)을 학생 수(`numStudents`)로 나누어 평균을 반환하는 함수
    *   `findMaxScore(int scores[], int numStudents)`: `scores` 배열에서 최고 점수를 찾아 반환하는 함수
    *   `findMinScore(int scores[], int numStudents)`: `scores` 배열에서 최저 점수를 찾아 반환하는 함수
    *   `printResults(int scores[], int numStudents, int total, float average, int maxScore, int minScore)`: 모든 결과를 출력하는 함수
*   메인 함수에서 위 함수들을 호출하여 프로그램을 실행시키긔

**예시:**

```
학생 수를 입력하세요: 3
학생 1 점수: 80
학생 2 점수: 90
학생 3 점수: 70

--- 결과 ---
학생 점수: 80 90 70
총점: 240
평균: 80.00
최고 점수: 90
최저 점수: 70
```

**힌트:**

*   배열을 써서 학생들의 점수를 저장해야 함
*   반복문을 사용하여 배열을 순회하며 총점, 최고 점수, 최저 점수를 계산하게 함.
*   조건문을 사용하여 최고 점수와 최저 점수를 갱신시킴.

**못풀어도 됨 대신 최대한 노력은 해볼것**