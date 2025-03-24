# 코드 전문
```cpp
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <math.h>

int binaryToDecimal(const char *binary) {
    int decimal = 0;
    int length = strlen(binary);
    for (int i = 0; i < length; i++) {
        if (binary[length - 1 - i] == '1') {
            decimal += pow(2, i);
        }
    }
    return decimal;
}

void decimalToBinary(int decimal, char *binary) {
    int index = 0;
    while (decimal > 0) {
        binary[index++] = (decimal % 2) + '0';
        decimal /= 2;
    }
    binary[index] = '\0';

    for (int i = 0; i < index / 2; i++) {
        char temp = binary[i];
        binary[i] = binary[index - 1 - i];
        binary[index - 1 - i] = temp;
    }
}

void decimalToHex(int decimal, char *hex) {
    sprintf(hex, "%X", decimal);
}

int hexToDecimal(const char *hex) {
    return (int)strtol(hex, NULL, 16);
}

void binaryToHex(const char *binary, char *hex) {
    int decimal = binaryToDecimal(binary);
    decimalToHex(decimal, hex);
}

void hexToBinary(const char *hex, char *binary) {
    int decimal = hexToDecimal(hex);
    decimalToBinary(decimal, binary);
}

int main() {
    char binary[32];
    char hex[10];
    int decimal;

    strcpy(binary, "10111011");
    binaryToHex(binary, hex);
    printf("%s (2진법) → %s (16진법)\n", binary, hex);

    strcpy(hex, "BB");
    hexToBinary(hex, binary);
    printf("%s (16진법) → %s (2진법)\n", hex, binary);

    decimal = binaryToDecimal(binary);
    printf("%s (2진법) → %d (10진법)\n", binary, decimal);

    decimal = 13;
    decimalToBinary(decimal, binary);
    printf("%d (10진법) → %s (2진법)\n", decimal, binary);

    decimalToHex(decimal, hex);
    printf("%d (10진법) → %s (16진법)\n", decimal, hex);

    return 0;
}
```
# 코드설명
## 1.헤더 파일
```cpp
#include <stdio.h>//표준입출력 함수들을 사용하기 위헤 포함시킴
#include <stdlib.h>//메모리 할당 및 변환 함수를 위해 포함
#include <string.h>//문자열 함수를 사용하기 위해 포함
#include <math.h>//수학함수 그중에서도 pow(거듭제곱)를/을 사용하기 위해 포함
```
# 2.이진수에서 십진수 변환 코드 설명
## 함수 선언
```cpp
int binaryToDecimal(const char *binary) {
```
- int 함수->정수형값 반환
- binaryToDecimal는 함수 이름->이진수 문자열을 입력->십진수 변환
- const char *binary는 입력 매개변수(함수가 호출될 때 외부에서 받아들이는 값)->이진수 문자열을 가리킴->const(변수를 상수화 시키는 키워드)는 문자열이 함수 내에서 변경되지않음을 보장

## 변수 초기화
```cpp
int decimal = 0;
```
- decimal 변수를 0으로 초기화함->이 변수에 최종적으로 계산딘 십지수 값이 저장됨

## 문자열 길이 구하기
```cpp
int length = strlen(binary);
```
- stelen(문자열 길이를 계산하는 함수)를 이용->계산된 값을 length에 저장함

## 반복문 시작
```cpp
for (int i = 0; i < length; i++) {
```

- for 반복문을 이용하여 0부터 length에 -1까지의 인덱스를 순회함(이진수 문자열의 각 자리수를 처리하기 위)->각 이진수를 처리하는데 사용

## 조건문->현재 자리수 확인

```cpp
if (binary[length - 1 - i] == '1') {
```
- binary[length - 1 - i]는 이진수 문자열의 현재 자리수를 나타냄(참고||이진수는 오른쪽에서 왼쪽으로 읽어야함)->길이에서 i를 뺴 인덱스를 계산
- 현재자리수가 1인지 확인하는 이유:이진수에서 실제로 값이 존재하는지 판단하기 위해->만약 1이라면 해당자리의 값(2의 거듭제곱)을 decimal에 추가함

## 거듭제곱 계산 및 누적
```cpp
decimal += pow(2, i);
```
- pow(2, i)는 2의 i 거듭제곰을 계산->이 값이 현재 이진수값
- 만약 현재자리수가'1'이라면,이 값을 decimal에 누적한다
- ex(이진수가 1011인 경우)
 -첫 번째 자리는 2^0 (1) → 1을 더함
 -두 번째 자리는 2^1 (0) → 더하지 않음
 -세 번째 자리는 2^2 (1) → 4를 더함
 -네 번째 자리는 2^3 (1) → 8을 더함

## 함수 종료및 반환
```cpp
}
return decimal;
```
- 반복문이 끝난후,최종적으로 계산된 십진수(decimal)을 반환

# 3,10진법을 2진법으로 변환하는 함수
##함수 선언
```cpp
void decimalToBinary(int decimal, char *binary) {
```
- void는 decimalToBinary가 반환되지 않음을 의미함
- decimal은 변환할 10진수 값->chat *binary는 변환된 2진수 문자열이 저장된 배열임
##변수 초기화
```cpp
int index = 0;
```
- index변수를 0으로 초기화,이 변수는 2진수 문자열에서 현재 위치를 추적하는데 사용됨
##변환과정
```cpp
while (decimal > 0) {
    binary[index++] = (decimal % 2) + '0';
    decimal /= 2;
}
```
- 루프 초기화:decimal이 0보다 큰 동안 반복됨
- decimal %2:현재 10진수를 2로 나눈 나머지를 계산하여 2진수의 현재 자리 수를 얻음
 - ex)13을 2로 나누면 나머지는 1이고 6을 2로 나누면 나머지는 0입니다
- (decimal%2)+0:2진수의 자리수(0 or 1)을 문자로 반환함->ASCII 코드(아스키코드 주로 영어 알파벳,숫자,구두점 및 제어 문자를 포함)에서 '0'의 값(48)을 더하여 0과1을 문자로 반환
- binary[index++]:변환된 2진수 문자를 binary배열에 저장->index를 증가시킴
- decimal /=2:현재 10진수를 2로 나누어 다음 자리수를 계산
## 문자열 종료
```cpp
binary[index] = '\0';
```
- 2진수 문자열의 끝을 나타내기 위한 null문자(\0)을 추가 시킴->이는 문자열이 끝났음을 c언어에 알리는 역활임

## 문자열 뒤집기
```cpp
for (int i = 0; i < index / 2; i++) {
    char temp = binary[i];
    binary[i] = binary[index - 1 - i];
    binary[index - 1 - i] = temp;
}
```
- 뒤집기 루프->10진법을 변환 시킨 2진수를 저장한 문자열은 뒤집힌 상태로 저장됨->올바른 순서로 만들기 위해 문자열을 뒤집음
- for 루프는 문자열의 처음부터 중간까지 반복
- char temp = binary[i];: 현재 자리의 문자를 임시 변수에 저장
- binary[i] = binary[index - 1 - i];: 현재 자리와 대칭인 자리의 문자를 교환
binary[index - 1 - i] = temp;: 임시 변수에 저장된 문자를 대칭인 자리로 이동

# 4,10진법을 16진법으로 변환
## decimalToHex 함수 선언
```cpp
void decimalToHex(int decimal, char *hex) {
```
- 이 함수는 반환값이 없으며 두 개의 매개변수를 받음
- int decimal: 변환할 십진수 값을 입력받음
-char *hex: 변환된 16진수 문자열을 저장할 배열임
## 10진수를 16진수로 변환 
```cpp
sprintf(hex, "%X", decimal);
}
```
- sprintf함수(printf() 함수는 문자열을 생성하는 함수 중 하나임)를 사용하여 decimal 값을 16진수 형식으로 변환합니다
- %X 포맷 지정자는 대문자로 16진수 문자열로 출력됨
- 변환된 16진수 문자열은 hex 배열에 저장됨

# 5,16진법을 10진법으로 변환
## hexToDecimal 함수선언
```cpp
int hexToDecimal(const char *hex) {
```
- 이 함수는 16진수 문자열을 입력받고->해당하는 십진수 값을 반환함
- const char *hex: 변환할 16진수 문자열을 입력받음
## 16진수를 10진수로 변환
```cpp
return (int)strtol(hex, NULL, 16);
```
- strtol 함수는 문자열을 정수로 변환하는 함수다
- 첫 번째 인자로 16진수 문자열을 입력->두 번째 인자는 변환 결과의 다음 위치를 저장할 공간(여기서는 사용하지 않으므로 NULL(빈칸이라는뜻)
#10진법<->16진법 변환하는 작업을 거치는 이유
- 진법 변환: 이 두 함수는 서로 다른 진법 간의 변환을 수행하는 데 필수적입니다. 예를 들어, 2진수를 10진수로 변환한 후, 그 결과를 16진수로 변환해야 할 때 사용됭
- 간결함: sprintf와 strtol 같은 표준 라이브러리 함수를 사용하여 변환을 간편하고 효율적으로 수행합니다. 직접 변환 로직을 구현하는 것보다 더 빠르고 안정적으로 변환할 수 있엉
- 재사용성: 이러한 변환 함수는 프로그램에서 여러 번 호출될 수고 있고, 코드의 재사용성을 높이고 가독성을 향상시켱

# 6,2진법을 16진법으로 변환
## binaryToHex 함수 선언
```cpp
void binaryToHex(const char *binary, char *hex) {
```
- 이 함수는 반환값이 없으,두 개의 매개변수를 받어
- const char *binary: 변환할 2진수 문자열을 입력받는당
- char *hex: 변환된 16진수 문자열을 저장할 배열의 저장소 입니당
## 2진수를 10진수로 변환
```cpp
int decimal = binaryToDecimal(binary);
```
- binaryToDecimal 함수를 호출하여 입력된 2진수 문자열을 10진수 정수로 변환됨
- 변환된 십진수 값은 decimal 변수에 저장됨
## 10진수를 16진수로 변환
```cpp
decimalToHex(decimal, hex);
}
```
- decimalToHex 함수를 호출하여 decimal 값을 16진수 문자열로 변환하며 그 결과값을 hex에 저장합니다
# 7,16진법을 2진법으로 변환
## hexToBinary 함수 선언
```cpp
void hexToBinary(const char *hex, char *binary) {
```
- 이 함수 역시 반환 값 따윈 없다->허나 두 개의 매개변수를 받는다.
- const char *hex: 변환할 16진수 문자열을 입력 받는다
- char *binary: 변환된 2진수 문자열을 저장할 배열의 저장소 입다.
## 16진수를 십진수로 변환
```cpp
int decimal = hexToDecimal(hex);
```
- hexToDecimal 함수를 불러서 입력된 16진수 문자열을 10진수 정수로 변환함
- 변환된 십진수 값은 decimal 변수에 저장됨
## 10진수를 2진수로 변환
```cpp
decimalToBinary(decimal, binary);
}
```
- decimalToBinary 함수를 호출하여 decimal 값을 2진수 문자열로 변환하고, 그 결과를 binary에 저장합니다.
# 8,코드사용예시
## main() 변수 선언
```cpp
int main() {
    char binary[32];
    char hex[10];
    int decimal;
```
- char binary[32]: 최대 31비트의 2진수 문자열을 저장할 배열
- char hex[10]: 최대 8자리의 16진수 문자열을 저장할 배열
- int decimal: 십진수 값을 저장할 정수형 변수
## 2진수를 16진수로 변환 후 출력 방식
```cpp
    strcpy(binary, "10111011");
    binaryToHex(binary, hex);
    printf("%s (2진법) → %s (16진법)\n", binary, hex);
```
- 2진수 문자열 초기화:binary 배열에 "10111011"이라는 2진수 문자열을 복사->변환 후 호출:binaryToHex 함수를 호출하여 binary를 16진수로 변환하고 hex에 저장함->출력
## 16진수를 2진수로 변환
```cpp
    strcpy(hex, "BB");
    hexToBinary(hex, binary);
    printf("%s (16진법) → %s (2진법)\n", hex, binary);
```
- 16진수 문자열 초기화(strcpy(hex, "BB"):): hex 배열에 "BB"라는 16진수 문자열을 복사->변한 후 호출(hexToBinary(hex, binary);):hexToBinary 함수를 호출하여 hex를 2진수로 변환하고 결과를 binary에 저장
->출력
## 2진수를 10진수로 변환
```cpp
    decimal = binaryToDecimal(binary);
    printf("%s (2진법) → %d (10진법)\n", binary, decimal);
```
- 변환 호출(decimal = binaryToDecimal(binary);):binaryToDecimal 함수를 호출하여 binary를 10진수로 변환하고 결과를 decimal에 저장->출력(printf("%s (2진법) → %d (10진법)\n", binary, decimal);)
## 10진수를 2진수로 변환
```cpp
    decimal = 13;
    decimalToBinary(decimal, binary);
    printf("%d (10진법) → %s (2진법)\n", decimal, binary);
```
- 10진수 초기화(decimal = 13;):decimal 변수에 13을 저장->변환 및 호출(decimalToBinary(decimal, binary);):decimalToBinary 함수를 호출하여 decimal을 2진수로 변환하고 결과를 binary에 저장->출력(printf("%d (10진법) → %s (2진법)\n", decimal, binary);)
## 10진수를 16진수로 변환
```cpp
    decimalToHex(decimal, hex);
    printf("%d (10진법) → %s (16진법)\n", decimal, hex);
```
- 변환 호출(decimalToHex(decimal, hex);):decimalToHex 함수를 호출하여 decimal을 16진수로 변환하고 결과를 hex에 저장->출력(printf("%d (10진법) → %s (16진법)\n", decimal, hex);)
## 프로그램 종료
```cpp
    return 0;
}
```
- 프로그램 종료(return 0;)->main 함수가 정상적으로 종료되었음을 나타낸

# 1,2진법->10진법 변환 수식
## 2진법이란? 각 자리 수가 0또는 1로 이루어진 숫자 체계이다,각 자리의 값은 2의 거듭 제곱으로 표현되게 된다.
##10진법은 일상에서 가장 많이 사용하는 숫자체계이다, 기본적으로는 10개의 숫자(0,1,2,3,4,5,6,7,8,9)를 사용,자리수는 10의 거듭제곱으로 표현되게 된다.
##예를 들어 이해를 도와 보자면 2진수 10111011을 10진수로 변환하는 과정을 보러 바로 가보자
-각 자리의 위치는 우에서 좌로 0부터 시작해 지수를 매기게 된다
-2진수의 각 자리수에 해당하는 2의 거듭제곱 값을 모~~두 더해버리면 된다
## ex)-2진수 10111011을 10진수로 변환하는 과정
```
1 * 2^7 + 0 * 2^6 + 1 * 2^5 + 1 * 2^4 + 1 * 2^3 + 0 * 2^2 + 1 * 2^1 + 1 * 2^0
=128+0+32+16+8+0+2+1
=128+32+16+8+2+1
=187
```
#2,2진법->16진법 변환 수식
## 앞서 설명했지만 다시 설명해보면 2진법은 0또는 1로 이루어진 숫자 체계이고 각 자리의 값들은 2의 거듭 제곱으로 표현되게 된다. 2진법에서 16진법으로 변환되는 원리는 4자리 2진수를 1자리 16진법으로 변화 시키는 데에 기반 된다.각 16진수의 자리는 2진수 4자리로 표시 가능하다
##자 그럼 16진수는 무엇이냐?,바로 설명 들어간다,16진수는 16개의 숫자를 사용하는 숫자 체계로 0부터9까지의 숫자 A부터F까지의 알파벳을 사용하고.여기서 알아야할점 A는10,B는=11,C는12,D는13,E는 14,F는 15를 나타낸다,여기서도 앞선 자이수와 똑같이 16의 거듭제곱으로 표현된다,이해를 돕기위해 예시를 들어주면 
1A3->1*16^2+A(10)*16^1+3*16^0=256+160+3=419로 표현된다
## 이번에도 10111011을 16진수로 변환하는 것을 예시로 들어 보겠다
-step1->일단 2진수를 16진수로 한번에 변환할수는 없기에 10진수로 변환한다
```
10111011->187(위 과정과 똑같음)
```
-step2->2진수가 변환된 10진수를 다시 16진수로 변환한다
```
187%16=11(몫)
187//16=11(나머지)
나머지 11은 16진법에서 B다
몫은 11을 다시 16으로 나누게 되면 11//16=11(나머지)이다,이번에도 B
최종적으로는 BB이지만 10진법->16진법으로 변환인 경우에는 무조건 거꾸로 읽어야 한다(중요)
```


  
    

