# 시작하기
이 페이지에서는 kt_kisopenapi의 레이어 API를 사용하는 법을 다룹니다.
Kotlin을 사용하나, Java로도 가능합니다.

## 레이어 API는
레이어 API는 더욱 간편하게 사용할 수 있으며, API 응답이 캐싱됩니다. 다음처럼 `suspend updateBy(res: KClass<out Response>)` 메서드를 이용해 업데이트하고, 캐싱된 값들을 바로 가져올 수 있습니다.
`updateBy` 메서드를 업데이트할 응답 내용의 클래스로 호출하기만 하면 됩니다. 또는 `updateBy(res: Response)` 메서드로 저수준 API에서 가져온 값을 사용할 수 있습니다.
```kotlin
val stock = Stock(client, STOCK_CODE).apply{
    updateBy(StockPrice::class)
}

stock.price.price
```

## 불러오기
Gradle 기준입니다.
```kotlin
repositories {
    mavenCentral()
    // ...
}

dependencies {
    implementation("io.github.devngho:kt_kisopenapi-jvm:{version}")
    // ...
}
```
## 클라이언트 만들기
```kotlin
class KisOpenApi
suspend fun with(
    appKey: String,
    appSecret: String,
    isDemo: Boolean,
    account: String? = null
): KisOpenApi
fun withToken(
    token: String,
    appKey: String,
    appSecret: String,
    isDemo: Boolean,
    account: String? = null
): KisOpenApi

KisOpenApi.with(APPKEY, APPSECRET, IS_DEMO, ACCOUNT)
// or
KisOpenApi.withToken(TOKEN, APPKEY, APPSECRET, IS_DEMO, ACOUNT)
```

## 국내주식
```kotlin
val stock = Stock(client, STOCK_CODE)
```

### 시세
```kotlin
stock.updateBy(StockPriceFull::class)

stock.price
```

### 주문
```kotlin
stock.buy(BigInteger(COUNT), OrderTypeCode.SelectPrice, BigInteger(PRICE))
stock.sell(BigInteger(COUNT), OrderTypeCode.SelectPrice, BigInteger(PRICE))

// 시장가
stock.buy(BigInteger(COUNT), OrderTypeCode.MarketPrice)
stock.sell(BigInteger(COUNT), OrderTypeCode.MarketPrice)
```

### 이름
```kotlin
stock.updateBy(BaseInfo::class)

stock.name.name
```