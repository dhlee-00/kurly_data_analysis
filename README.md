# 마켓컬리 쿠폰 문자 기반 CRM 발송 패턴 분석
직접 수신한 마켓컬리 쿠폰 발송 문자 메시지를 MySQL DB로 구축하고, 요일·시간대별 교차 분석으로 쿠폰 발송 패턴을 파악한 개인 프로젝트입니다.

- **진행 기간:** 【2026.06 ~ 2026.06】
- **참여 인원:** 개인 프로젝트

## 데이터 개요
- **데이터 출처**: 본인과 지인 1명이 실제로 수신한 마켓컬리 쿠폰 발송 문자 메시지
- **데이터 규모**: 쿠폰 문자 100건
- **적재 방식**: 엑셀 없이 MySQL에 `INSERT INTO` 쿼리로 직접 적재
- **데이터 공개 여부**: 개인 수신 문자가 포함되어 있어 원본 문자와 개인 식별 정보는 레포지토리에 포함하지 않음 【공개 가능한 가공 데이터가 있으면 수정】

## 분석 환경
- **DB**: MySQL
- **분석 도구**: MySQL Workbench
- **사용 언어**: SQL, Python(pandas, matplotlib)

## 목차
1. [핵심 요약](#1-핵심-요약)
2. [프로젝트 목적](#2-프로젝트-목적)
3. [DB 설계](#3-db-설계)
4. [상세 분석](#4-상세-분석)
   - [PART 0. 데이터 수집과 전처리](#part-0-데이터-수집과-전처리)
   - [PART 1. 요일·시간대별 발송 패턴 분석](#part-1-요일시간대별-발송-패턴-분석)
5. [종합 결론](#5-종합-결론)

---

## 1. 핵심 요약

### 문제 정의
CRM 쿠폰 문자는 언제 발송되는지, 발송 시점에 어떤 규칙이 있는지 데이터로 확인하고 싶었음

### 분석 및 결론
- **PART 0 · 데이터 구축**: 쿠폰 문자 100건을 4개 테이블(users, products, orders, coupons)로 설계해 MySQL에 적재
- **PART 0 · 정합성 확인**: 쿠폰 만기일이 수신일보다 앞서는 시계열 입력 오류 4건을 발견해 만기일 연도를 수신일과 같은 연도로 보정
- **PART 1 · 발송 패턴**: 요일·시간대별 교차 분석 결과, **주중(화·수·목) 오전 10~12시**에 발송이 가장 많음

---

## 2. 프로젝트 목적

### 프로젝트 배경
CRM 마케팅은 고객에게 쿠폰을 언제, 어떤 조건으로 보내는지가 핵심입니다.
공개된 발송 데이터가 없어, 직접 받은 쿠폰 문자를 데이터로 만들어 발송 패턴을 분석했습니다.

### 분석 목표
- 비정형 문자 메시지를 **분석 가능한 관계형 DB로 구조화**
- 요일·시간대별 교차 분석으로 **쿠폰 발송이 집중되는 시점 파악**

---

## 3. DB 설계

4개 테이블로 고객, 상품, 주문, 쿠폰 정보를 분리했습니다.

```mermaid
erDiagram
    users ||--o{ orders : places
    products ||--o{ orders : contains
    users ||--o{ coupons : receives
    orders ||--o| coupons : "used in"
    users {
        int user_id PK
        date join_date
        string user_grade
    }
    products {
        int product_id PK
        string product_name
        string category
        int price
    }
    orders {
        int order_id PK
        int user_id
        int product_id
        date order_date
        int quantity
    }
    coupons {
        int coupon_id
        int user_id
        string coupon_name
        int discount_amount
        int min_order_price
        datetime received_at
        boolean is_used
        int order_id
    }
```

| 테이블 | 역할 |
|---|---|
| users | 고객 정보 (가입일, 등급) |
| products | 상품 정보 (카테고리, 가격) |
| orders | 주문 내역 (주문일, 수량) |
| coupons | 수신한 쿠폰 정보 (쿠폰명, 할인 금액, 최소 주문 금액, 수신 시각, 사용 여부) |

- 【coupons의 만기일 컬럼명, 컬럼 타입, users·products·orders 데이터를 어떻게 구성했는지 작성】

---

## 4. 상세 분석

### PART 0. 데이터 수집과 전처리

- **수집**: 쿠폰 문자 100건의 발송 시각, 쿠폰명, 할인 금액, 최소 주문 금액, 만기일을 정리해 `INSERT INTO`로 적재
- **데이터 정합성 확인**: 쿠폰 만기일이 수신일보다 앞서는 시계열 입력 오류 4건(전체 100건) 발견
  - 데이터가 100건으로 적어 삭제하면 분석이 왜곡될 수 있다고 판단
  - **만기일의 연도를 수신일과 같은 연도로 보정** (원본 문자의 날짜 표기를 확인해 연도 입력 오류로 판단)

<img src="image_kurly/01_data_check.png" width="500" alt="만기일 오류 확인 및 보정 전후 비교">


```sql
-- 【만기일이 수신일보다 앞선 행 확인 예시]
SELECT coupon_id, received_at, expired_at
FROM coupons
WHERE expired_at < received_at;
```

### PART 1. 요일·시간대별 발송 패턴 분석

- **분석 방법**: 수신 시각을 요일과 시간대로 나눠 발송 건수를 교차 집계

```sql
-- 【예시. 컬럼명은 실제 쿼리로 수정】
SELECT DAYOFWEEK(received_at) AS dow,
       HOUR(received_at)      AS hr,
       COUNT(*)               AS cnt
FROM coupons
GROUP BY dow, hr
ORDER BY cnt DESC;
```

<img src="image_kurly/02_dow_hour_heatmap.png" width="600" alt="요일·시간대별 쿠폰 발송 건수">

#### 결과
- **화·수·목, 오전 10~12시**에 발송이 가장 많음

#### 한계
- 본인과 지인 2명이 받은 문자 100건으로, 마켓컬리 전체 발송 패턴으로 일반화하기는 어려움
- 수신자 수가 적어 고객 등급, 구매 이력에 따른 발송 차이는 확인하지 못함

---

## 5. 종합 결론

### 핵심 인사이트
- **발송 시점**: 쿠폰 문자는 주중(화·수·목) 오전 10~12시에 집중됨
- **데이터 구축 경험**: 비정형 문자를 4개 테이블로 구조화하고, 만기일 오류를 삭제 대신 보정해 소규모 데이터를 보존함

### 아쉬운 점과 보완 방향
- 2명의 데이터라는 한계가 있어, 수신자를 늘리면 발송 패턴의 신뢰도를 높일 수 있음

> 본 프로젝트의 결론은 수집한 100건 범위에서의 관찰이며, 마켓컬리의 실제 CRM 전략을 확정하는 것이 아닙니다.

---
└── data/                   # 원본 문자는 포함하지 않음
```
