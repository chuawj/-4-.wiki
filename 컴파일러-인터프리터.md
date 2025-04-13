# 컴파일러 인터프리터란 무엇인가¿

## 컴파일러:모든코드를 한번에 번역한 후 실행하는 방식
### 특징
1。속도가 빠르다
2。실행 전에 오류를 알려준다
### 예시

C、C++
## 인터프리터:코드를 한 줄씩 읽고 실행하는 방식
### 특징
1。속도가 느리다
2。코드 실행 중 오류가 발생 할 수 있다
3。수정하고 바로 실행이 가능하다
### 예시
python, JavaScript


# 사용자 정의 함수 코드 작성
```c++
#include <stdio.h>

int getStudentCount() {
    int count;
    printf("학생 수를 입력하세요: ");
    scanf("%d", &count);
    return count;
}

void getScores(int scores[], int count) {
    for (int i = 0; i < count; i++) {
        printf("%d번째 학생의 점수를 입력하세요: ", i + 1);
        scanf("%d", &scores[i]);
    }
}

int getTotal(int scores[], int count) {
    int sum = 0;
    for (int i = 0; i < count; i++) {
        sum += scores[i];
    }
    return sum;
}

void printAverage(int total, int count) {
    double average = (double)total / count;
    printf("평균 점수는 %.2f점 입니다.\n", average);
}

int main() {
    int scores[10]; 
    int count = getStudentCount();

    getScores(scores, count);
    int total = getTotal(scores, count);
    printAverage(total, count);

    return 0;
}

