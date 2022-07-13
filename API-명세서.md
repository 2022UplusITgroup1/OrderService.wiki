### Order (주문)

| 메소드 | 경로                 | 설명                               |
| ------ | ------------------- | ---------------------------------- |
| GET    | /order              | 주문 상세                          |
| GET    | /order/payment      | 주문 결제                          |


#### Parameter

| Paramter 명 | 설명                |
| ----------- | ------------------- |
| phone_id    | 단말 id             |
| plan_id     | 요금제 id           |
| dicount_type| 할인유형            |
| pay_period  | 할부기간            |

#### 요청 형식

```
/order?phone_id=4&plan_id=7&dicount_type=2&pay_period=12
```

-----

#### 응답 바디

**-요청 성공**

```
HTTP/1.1 200 OK
{
    "month_price": 55000
}
```

**-요청 실패**

```
HTTP/1.1 4XX 
{
    "success": false
}
```

