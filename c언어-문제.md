# 첫번째 문제: 함수,반복,조건,배열사용 문제  
# 구현해야할것
-간단한 성적 관리 프로그램


## 구현되어야할 기능들

 1.  **성적 입력:** 학생 수와 각 학생의 점수를 입력받아야함
 2.  **총점 계산:** 모든 학생의 점수를 더하여 총점을 계산해야함.
 3.  **평균 계산:** 총점을 학생 수로 나누어 평균을 계산해야함.
 4.  **최고 점수/최저 점수:** 최고 점수와 최저 점수를 찾아야함.
 5.  **출력:** 모든 학생의 점수, 총점, 평균, 최고 점수, 최저 점수를 출력해야함.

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

# **정답**
```c
#include <stdio.h>

// 학생 점수를 입력받는 함수
void inputScores(int scores[], int numStudents) {
    for (int i = 0; i < numStudents; i++) {
        printf("학생 %d 점수: ", i + 1);
        scanf("%d", &scores[i]);
    }
}

// 총점을 계산하는 함수
int calculateTotal(int scores[], int numStudents) {
    int total = 0;
    for (int i = 0; i < numStudents; i++) {
        total += scores[i];
    }
    return total;
}

// 평균을 계산하는 함수
float calculateAverage(int total, int numStudents) {
    return (float)total / numStudents;
}

// 최고 점수를 찾는 함수
int findMaxScore(int scores[], int numStudents) {
    int maxScore = scores[0];
    for (int i = 1; i < numStudents; i++) {
        if (scores[i] > maxScore) {
            maxScore = scores[i];
        }
    }
    return maxScore;
}

// 최저 점수를 찾는 함수
int findMinScore(int scores[], int numStudents) {
    int minScore = scores[0];
    for (int i = 1; i < numStudents; i++) {
        if (scores[i] < minScore) {
            minScore = scores[i];
        }
    }
    return minScore;
}

// 결과 출력함수
void printResults(int scores[], int numStudents, int total, float average, int maxScore, int minScore) {
    printf("\n 결과 \n");
    printf("학생 점수: ");
    for (int i = 0; i < numStudents; i++) {
        printf("%d ", scores[i]);
    }
    printf("\n");
    printf("총점: %d\n", total);
    printf("평균: %.2f\n", average);
    printf("최고 점수: %d\n", maxScore);
    printf("최저 점수: %d\n", minScore);
}

int main() {
    int numStudents;

    printf("학생 수를 입력하세요: ");
    scanf("%d", &numStudents);

    int scores[numStudents]; 

    inputScores(scores, numStudents);

    int total = calculateTotal(scores, numStudents);
    float average = calculateAverage(total, numStudents);
    int maxScore = findMaxScore(scores, numStudents);
    int minScore = findMinScore(scores, numStudents);

    printResults(scores, numStudents, total, average, maxScore, minScore);

    return 0;
}
```
# 동적할당방식으로 고친 코드
```cpp
//동적 할당 방식
#include <stdio.h>
#include <stdlib.h> // malloc, free 함수를 사용하기 위해 추가

// 학생 점수 입력 함수
void inputScores(int *scores, int numStudents) {
    for (int i = 0; i < numStudents; i++) {
        printf("학생 %d 점수: ", i + 1);
        scanf("%d", &scores[i]);
    }
}

// 총점 계산 함수
int calculateTotal(int *scores, int numStudents) {
    int total = 0;
    for (int i = 0; i < numStudents; i++) {
        total += scores[i];
    }
    return total;
}

// 평균 계산 함수
float calculateAverage(int total, int numStudents) {
    return (float)total / numStudents;
}

// 최고 점수 찾기 함수
int findMaxScore(int *scores, int numStudents) {
    int maxScore = scores[0];
    for (int i = 1; i < numStudents; i++) {
        if (scores[i] > maxScore) {
            maxScore = scores[i];
        }
    }
    return maxScore;
}

// 최저 점수 찾기 함수
int findMinScore(int *scores, int numStudents) {
    int minScore = scores[0];
    for (int i = 1; i < numStudents; i++) {
        if (scores[i] < minScore) {
            minScore = scores[i];
        }
    }
    return minScore;
}

// 결과 출력 함수
void printResults(int *scores, int numStudents, int total, float average, int maxScore, int minScore) {
    printf("\n--- 결과 ---\n");
    printf("점수: ");
    for (int i = 0; i < numStudents; i++) {
        printf("%d ", scores[i]);
    }
    printf("\n");
    printf("총점: %d\n", total);
    printf("평균: %.2f\n", average);
    printf("최고 점수: %d\n", maxScore);
    printf("최저 점수: %d\n", minScore);
}

int main() {
    int numStudents;
    int *scores; // 포인터 선언

    printf("학생 수를 입력하세요: ");
    scanf("%d", &numStudents);

    // 동적 메모리 할당
    scores = (int *)malloc(numStudents * sizeof(int));

    if (scores == NULL) {
        printf("메모리 할당 실패!\n");
        return 1;
    }

    inputScores(scores, numStudents);

    int total = calculateTotal(scores, numStudents);
    float average = calculateAverage(total, numStudents);
    int maxScore = findMaxScore(scores, numStudents);
    int minScore = findMinScore(scores, numStudents);

    printResults(scores, numStudents, total, average, maxScore, minScore);

    free(scores); 
    scores = NULL; 

    return 0;
}
```
# 정적 배열 방식으로 수정한 코드
```cpp
//정적 배열 방식
#include <stdio.h>

#define MAX_STUDENTS 100 // 최대 학생 수 정의

// 학생 점수 입력 함수
void inputScores(int scores[], int numStudents) {
    for (int i = 0; i < numStudents; i++) {
        printf("학생 %d 점수: ", i + 1);
        scanf("%d", &scores[i]);
    }
}

// 총점 계산 함수
int calculateTotal(int scores[], int numStudents) {
    int total = 0;
    for (int i = 0; i < numStudents; i++) {
        total += scores[i];
    }
    return total;
}

// 평균 계산 함수
float calculateAverage(int total, int numStudents) {
    return (float)total / numStudents;
}

// 최고 점수 찾기 함수
int findMaxScore(int scores[], int numStudents) {
    int maxScore = scores[0];
    for (int i = 1; i < numStudents; i++) {
        if (scores[i] > maxScore) {
            maxScore = scores[i];
        }
    }
    return maxScore;
}

// 최저 점수 찾기 함수
int findMinScore(int scores[], int numStudents) {
    int minScore = scores[0];
    for (int i = 1; i < numStudents; i++) {
        if (scores[i] < minScore) {
            minScore = scores[i];
        }
    }
    return minScore;
}

// 결과 출력 함수
void printResults(int scores[], int numStudents, int total, float average, int maxScore, int minScore) {
    printf("\n--- 결과 ---\n");
    printf("점수: ");
    for (int i = 0; i < numStudents; i++) {
        printf("%d ", scores[i]);
    }
    printf("\n");
    printf("총점: %d\n", total);
    printf("평균: %.2f\n", average);
    printf("최고 점수: %d\n", maxScore);
    printf("최저 점수: %d\n", minScore);
}

int main() {
    int numStudents;

    printf("학생 수를 입력하세요: ");
    scanf("%d", &numStudents);

    if (numStudents > MAX_STUDENTS) {
        printf("최대 학생 수를 초과했습니다.\n");
        return 1; // 에러 처리
    }

    int scores[MAX_STUDENTS]; // 정적 배열 사용

    inputScores(scores, numStudents);

    int total = calculateTotal(scores, numStudents);
    float average = calculateAverage(total, numStudents);
    int maxScore = findMaxScore(scores, numStudents);
    int minScore = findMinScore(scores, numStudents);

    printResults(scores, numStudents, total, average, maxScore, minScore);

    return 0;
}
```
- 코드 분석이라도 한번 해보세요
