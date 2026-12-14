# C-program
컴퓨터 프로그래밍 기말 프로젝트 과제 코드 

#define _CRT_SECURE_NO_WARNINGS  
#include <stdio.h>
#include <stdlib.h>  
#include <time.h>     

#define STOCK_COUNT 3   // 종목 3개라는 뜻이다..

// 종목....?
typedef struct {
    char name[30];   // 종목명
    int price;       // 현재가
    int prevPrice;   // 전날 가격 (등락률 계산용)
    int qty;         // 내가 보유한 수량
    int avgPrice;    // 내 평균 매수단가
} Stock;


Stock stocks[STOCK_COUNT] = {
    {"삼성전자", 70000,  70000, 0, 0},
    {"테슬라",  300000, 300000, 0, 0},
    {"엔비디아", 200000, 200000, 0, 0}
};
int balance = 1000000;   // 보유 현금 (시작 100만원)
int day = 1;             // 현재 며칠째인지


void printMenu(void) {
    printf("\n===== 모의 주식 거래 (Day %d) =====\n", day);
    printf("1. 종목 목록 보기\n");
    printf("2. 매수\n");
    printf("3. 매도\n");
    printf("4. 내 보유 현황\n");
    printf("5. 하루 넘기기 (주가 변동)\n");
    printf("0. 종료\n");
    printf("선택 >> ");
}

// ..... 종목,,,
void showMarket(void) {
    printf("\n[종목 목록]  (보유 현금: %d원)\n", balance);
    for (int i = 0; i < STOCK_COUNT; i++) {
        double change = (double)(stocks[i].price - stocks[i].prevPrice)
                        / stocks[i].prevPrice * 100;
        printf("%d. %s - %d원 (전일 대비 %+.2f%%)\n",
               i + 1, stocks[i].name, stocks[i].price, change);
    }
}

// 매수하기
void buyStock(void) {
    int num, count;
    showMarket();
    printf("매수할 종목 번호 >> ");
    scanf("%d", &num);
    if (num < 1 || num > STOCK_COUNT) {
        printf("잘못된 번호입니다.\n");
        return;
    }
    printf("매수 수량 >> ");
    scanf("%d", &count);
    if (count <= 0) {
        printf("수량은 1 이상이어야 합니다.\n");
        return;
    }

    Stock *s = &stocks[num - 1];          // 선택한 종목을 가리키는 포인터 클
    int cost = s->price * count;
    if (cost > balance) {
        printf("잔액이 부족합니다. (필요: %d원)\n", cost);
        return;
    }

    // 평균단가 갱신: (기존 총액 + 새로 산 총액  ) / 전체 수량
    s->avgPrice = (s->avgPrice * s->qty + cost) / (s->qty + count);
    s->qty += count;
    balance -= cost;
    printf("%s %d주 매수 완료! (남은 현금: %d원)\n", s->name, count, balance);
}

// 매도하기
void sellStock(void) {
    int num, count;
    showMarket();
    printf("매도할 종목 번호 >> ");
    scanf("%d", &num);
    if (num < 1 || num > STOCK_COUNT) {
        printf("잘못된 번호입니다.\n");
        return;
    }
    printf("매도 수량 >> ");
    scanf("%d", &count);

    Stock *s = &stocks[num - 1];
    if (count <= 0 || count > s->qty) {
        printf("보유 수량이 부족합니다. (보유: %d주)\n", s->qty);
        return;
    }

    int profit = (s->price - s->avgPrice) * count;   // 이번 매도로 번 돈
    balance += s->price * count;
    s->qty -= count;
    if (s->qty == 0) s->avgPrice = 0;     // 다 팔았으면 평균단가 초기화를 한다...
    printf("%s %d주 매도 완료! (실현손익: %+d원, 보유 현금: %d원)\n",
           s->name, count, profit, balance);
}

//보유 현황
void showPortfolio(void) {
    int total = balance;                  // 총 자산 = 현금 + 주식 평가금액
    printf("\n[내 보유 현황]\n");
    for (int i = 0; i < STOCK_COUNT; i++) {
        if (stocks[i].qty > 0) {
            double rate = (double)(stocks[i].price - stocks[i].avgPrice)
                          / stocks[i].avgPrice * 100;
            int eval = stocks[i].price * stocks[i].qty;
            printf("%s | %d주 | 평균단가 %d원 | 평가금액 %d원 | 수익률 %+.2f%%\n",
                   stocks[i].name, stocks[i].qty, stocks[i].avgPrice, eval, rate);
            total += eval;
        }
    }
    printf("현금: %d원 / 총 자산: %d원 (시작 대비 %+d원)\n",
           balance, total, total - 1000000);
}

// 하루 넘기기: 주가를 -5% ~ +5% 사이로 랜덤이다냥 
void nextDay(void) {
    for (int i = 0; i < STOCK_COUNT; i++) {
        int percent = rand() % 11 - 5;                 // -5 ~ +5 왓다리 갓다리
        stocks[i].prevPrice = stocks[i].price;         
        stocks[i].price += stocks[i].price * percent / 100;
        if (stocks[i].price < 100) stocks[i].price = 100;   
    }
    day++;
    printf("\n하루가 지났습니다! (Day %d)\n", day);
    showMarket();
}

// 반복중...
int main(void) {
    int choice;
    srand((unsigned int)time(NULL));   

    do {
        printMenu();
        scanf("%d", &choice);
        switch (choice) {
            case 1: showMarket();    break;
            case 2: buyStock();      break;
            case 3: sellStock();     break;
            case 4: showPortfolio(); break;
            case 5: nextDay();       break;
            case 0: printf("프로그램을 종료합니다.\n"); break;
            default: printf("잘못된 입력입니다.\n");
        }
    } while (choice != 0);
    return 0;
}
