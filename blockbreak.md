1. scanf 및 보안   
```
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
#include <string.h>
void main(void) {
    char str[120];
    printf("문장 입력: ");
    scanf("%[^\n]", str); // 엔터(\n) 전까지 공백 포함 문장 전체 입력
    for (int i = (int)strlen(str) - 1; i >= 0; i--) {
        printf("%c", str[i]);
    }
    printf("\n");
}
```
2. 함수의 포인터
```
#include <stdio.h>
int add(int a, int b) {
    return a + b;
}
void main() {
    int a = 15, b = 25;
    int (*sum)(int, int) = add;
    printf("%d\n", sum(a, b));
}
```
3.2차원 배열
```
#include <stdio.h>
void main() {
    int a[3][4] = { 2, 4, 6, 8, 10, 12, 14, 16, 18, 20, 22, 24 };
    int i, j, s = 0;
    for (i = 0; i < 3; i++)
        for (j = 0; j < 4; j++)
            s += a[i][j];
    printf("%d\n", s);
}
```
4. 구조체로 2명의 3과목 성적을 생성해서 바이너리 형태로 my.bin에 저장하기
```
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
struct S {
    int k, e, m;
};
void main() {
    struct S a[2] = { {82, 90, 88}, {70, 75, 95} };
    FILE *p = fopen("data.bin", "wb");
    fwrite(a, sizeof(struct S), 2, p);
    fclose(p);
}
```
5. 파일을 읽고 개인 평균, 과목 평균 출력하기
```
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
struct S {
    int k, e, m;
};
void main() {
    struct S a[2];
    FILE *p = fopen("data.bin", "rb");
    fread(a, sizeof(struct S), 2, p);
    fclose(p);
    printf("개인1: %.1f, 개인2: %.1f\n", (a[0].k + a[0].e + a[0].m) / 3.0, (a[1].k + a[1].e + a[1].m) / 3.0);
    printf("과목1: %.2f, 과목2: %.2f, 과목3: %.2f\n", (a[0].k + a[1].k) / 2.0, (a[0].e + a[1].e) / 2.0, (a[0].m + a[1].m) / 2.0);
}
```
6. {2,4,1,5,3}을 버블 쇼팅하기
```
#include <stdio.h>
void main() {
    int a[] = { 2, 4, 1, 5, 3 }, i, j, t;
    for (i = 0; i < 4; i++)
        for (j = 0; j < 4 - i; j++)
            if (a[j] > a[j + 1]) {
                t = a[j];
                a[j] = a[j + 1];
                a[j + 1] = t;
            }
    for (i = 0; i < 5; i++)
        printf("%d ", a[i]);
    printf("\n");
}
```
7. 입력받은 두 정수 구하기
```
#include <stdio.h>
int main(void) {
    int a = 24;
    int b = 36;
    int sum = a + b;
    printf("합계: %d\n", sum);
    return 0;
}
```
8. 명령행 인자로 두 정수 합 구하기
```
#include <stdio.h>
#include <stdlib.h>
int main(int argc, char *argv[]) {
    if (argc != 3) {
        printf("실행 방법: %s <정수1> <정수2>\n", argv[0]);
        return 1;
    }
    int num1 = atoi(argv[1]);
    int num2 = atoi(argv[2]);
    printf("두 수의 합: %d\n", num1 + num2);
    return 0;
}
```
9. 반복문으로 더하기
```
#include <stdio.h>

int main(void) {
    int sum = 0;

    for (int i = 5; i <= 10; i++) {
        sum += i;
    }

    printf("5부터 10까지의 합: %d\n", sum);
    return 0;
}
```
10. 동적 메모리 할당으로 저장하고 더한 후 출력하기
```
#include <stdio.h>
#include <stdlib.h>
int main(void) {
    int *arr = (int *)malloc(sizeof(int) * 3);
    if (arr == NULL) {
        printf("메모리 할당 실패\n");
        return 1;
    }
    arr[0] = 12;
    arr[1] = 34;
    arr[2] = 56;
    int sum = 0;
    for (int i = 0; i < 3; i++) {
        sum += arr[i];
    }
    printf("총합: %d\n", sum);
    free(arr);
    arr = NULL;
    return 0;
}
```
11. 3명의 성적을 구하고 구조체로 초기화하기
```
#include <stdio.h>
struct Student {
    char name[20];
    int kr;
    int en;
};
int main(void) {
    struct Student students[3] = {
        {"J.C. Shim", 88, 90},
        {"G.D. Hong", 78, 84},
        {"J.Y. Ko",   92, 96}
    };
    for (int i = 0; i < 3; i++) {
        double avg = (students[i].kr + students[i].en) / 2.0;
        printf("%-10s | 국어: %d, 영어: %d | 평균: %.2f\n",
               students[i].name, students[i].kr, students[i].en, avg);
    }
    return 0;
}
```
