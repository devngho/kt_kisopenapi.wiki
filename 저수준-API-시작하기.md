# 시작하기
이 페이지에서는 kt_kisopenapi의 저수준 API를 사용하는 법을 다룹니다.
Kotlin을 사용하나, Java로도 가능합니다.

## 시작하기 전에
가능하면 이 API를 사용하지 않고, 보다 직관적인 추상화된 API로 접근하는 것을 추천합니다.
## 불러오기
Gradle를 사용합니다.
```kotlin
repositories {
    mavenCentral()
    // ...
}

dependencies {
    implementation("io.github.devngho:kt_kisopenapi:{version}")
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

### kt_kisopenapi 요청
kt_kisopenapi의 요청은 기본적으로,
```kotlin
interface Request<T : Response>
interface Response
interface Data
```
```kotlin
Request(client).call(Data) // returns Response
```
형태로 이루어지며 suspend입니다.

### 상품 기본 정보
```kotlin
class ProductBaseInfo(
    val client: KisOpenApi
) : DataRequest<ProductBaseInfo.ProductBaseInfoData, ProductBaseInfo.ProductBaseInfoResponse>
data class ProductBaseInfoData(
    val code: String,
    val type: ProductTypeCode,
    val tradeContinuous: String? = ""
) : Data, TradeContinuousData
data class ProductBaseInfoResponseOutput(
    val code: String?,
    val type: ProductTypeCode?,
    val name: String?,
    val name120: String?,
    val nameShort: String?,
    val nameEng: String?,
    val nameEng120: String?,
    val nameEngShort: String?,
    val codeStandard: String?,
    val codeShort: String?,
    val productSaleState: String?,
    val productRiskGrade: String?,
    val productClassifier: String?,
    val productClassifierName: String?,
    val saleStartDate: String?,
    val saleEndDate: String?,
    val wrapAssetType: String?,
    val productInvestmentType: String?,
    val productInvestmentTypeName: String?,
    val firstRegisterDate: String?
) : BaseInfo
```
```kotlin
ProductBaseInfo(client).call(ProductBaseInfo.ProductBaseInfoData(STOCK_TYPE, PRODUCT_TYPE))
```

## OAuth
### 토큰 발급
```kotlin
class GrantToken(val client: KisOpenApi) : NoDataRequest<GrantToken.GrantTokenResponse>
data class GrantTokenResponse(val access_token: String, val expires_in: Int) : Response
data class ProductBaseInfoResponse(
    var tradeId: String?,
    var tradeContinuous: String?,
    var globalTradeID: String?,
    val code: String?,
    val msg: String?,
    var output: ProductBaseInfo.ProductBaseInfoResponseOutput?,
    var next: suspend () -> Response?
) : Response, TradeContinuousResponse
```
```kotlin
GrantToken(client).call()
```

### 토큰 취소
```kotlin
class RevokeToken(
    val client: KisOpenApi
) : DataRequest<RevokeToken.RevokeTokenData, RevokeToken.RevokeTokenResponse>
data class RevokeTokenData(val token: String) : Data
data class RevokeTokenResponse(val code: Int, val message: String) : Response
```
```kotlin
RevokeToken(client).call(RevokeTokenData(TOKEN))
```

## 주문
### 구매(매수)
```kotlin
data class OrderData(
    val stockCode: String, 
    val accountFirst: String, 
    val accountSecond: String, 
    val orderType: OrderTypeCode, 
    val count: BigInteger, 
    val price: BigInteger = BigInteger(0), 
    val tradeContinuous: String? = ""
) : Data, TradeContinuousData
OrderResponse
data class OrderResponse(
    var tradeId: String?,
    var tradeContinuous: String?,
    var globalTradeID: String?,
    val code: String?,
    val msg: String?,
    var output: OrderBuy.OrderResponseOutput?,
    var next: suspend () -> Response?
) : Response, TradeContinuousResponse
data class OrderResponseOutput(
    val orderOffice: String,
    val orderNumber: BigInteger,
    val orderTime: String
)
enum OrderTypeCode : Enum<OrderTypeCode>
class OrderBuy(val client: KisOpenApi) : DataRequest<OrderBuy.OrderData, OrderBuy.OrderResponse>
```
```kotlin
OrderBuy(client).call(OrderBuy.OrderData(STOCK_CODE, ACCOUNT_FIRST, ACCOUNT_SECOND, ORDER_TYPE_CODE, COUNT, PRICE))
```
### 판매(매도)
```kotlin
data class OrderData(
    val stockCode: String, 
    val accountFirst: String, 
    val accountSecond: String, 
    val orderType: OrderTypeCode, 
    val count: BigInteger, 
    val price: BigInteger = BigInteger(0), 
    val tradeContinuous: String? = ""
) : Data, TradeContinuousData
OrderResponse
data class OrderResponse(
    var tradeId: String?,
    var tradeContinuous: String?,
    var globalTradeID: String?,
    val code: String?,
    val msg: String?,
    var output: OrderBuy.OrderResponseOutput?,
    var next: suspend () -> Response?
) : Response, TradeContinuousResponse
data class OrderResponseOutput(
    val orderOffice: String,
    val orderNumber: BigInteger,
    val orderTime: String
)
enum OrderTypeCode : Enum<OrderTypeCode>
class OrderSell(val client: KisOpenApi) : DataRequest<OrderBuy.OrderData, OrderBuy.OrderResponse>
```
```kotlin
OrderSell(client).call(OrderBuy.OrderData(STOCK_CODE, ACCOUNT_FIRST, ACCOUNT_SECOND, ORDER_TYPE_CODE, COUNT, PRICE))
```

## 시세
### 현재가
```kotlin
class InquirePrice(val client: KisOpenApi) : DataRequest<InquirePrice.InquirePriceData, InquirePrice.InquirePriceResponse>
data class InquirePriceData(
    val stockCode: String,
    val tradeContinuous: String? = ""
) : Data, TradeContinuousData
data class InquirePriceResponse(
    var tradeId: String?,
    var tradeCount: String?,
    var globalTradeID: String?,
    val code: String?,
    val msg: String?,
    var output: InquirePrice.InquirePriceResponseOutput?,
    var next: suspend () -> Response?,
    val tradeContinuous: String?
) : Response, TradeContinuousResponse
data class InquirePriceResponseOutput(
    val stockState: StockState?,
    val marginRate: BigDecimal?,
    val marketName: String?,
    val newHighLowCode: BigInteger?,
    val sectorName: String?,
    val tempStop: Boolean?,
    val marketPriceRangeExtended: Boolean?,
    val endPriceRangeExtended: Boolean?,
    val creditAble: Boolean?,
    val hasElw: Boolean?,
    val price: BigInteger?,
    val changeFromYesterday: BigInteger?,
    val signFromYesterday: SignYesterday?,
    val rateFromYesterday: BigDecimal?,
    val accumulateTradeVolume: BigInteger?,
    val rateTradeVolumeFromYesterday: BigDecimal?,
    val marketPrice: BigInteger?,
    val highPrice: BigInteger?,
    val lowPrice: BigInteger?,
    val maxPrice: BigInteger?,
    val minPrice: BigInteger?,
    val weightedAverageStockPrice: BigDecimal?,
    val htsForeignerExhaustionRate: BigDecimal?,
    val foreignerNetBuyCount: BigInteger?,
    val programNetBuyCount: BigInteger?,
    val pivotSecondResistancePrice: BigInteger?,
    val pivotFirstResistancePrice: BigInteger?,
    val pivotPointValue: BigInteger?,
    val pivotFirstBackingPrice: BigInteger?,
    val pivotSecondBackingPrice: BigInteger?,
    val resistanceValue: BigInteger?,
    val backingValue: BigInteger?,
    val capitalFinance: BigInteger?,
    val restrictedWidthPrice: BigInteger?,
    val facePrice: BigInteger?,
    val substitutePrice: BigInteger?,
    val askingPrice: BigInteger?,
    val htsSellCountUnit: BigInteger?,
    val listedStockCount: BigInteger?,
    val htsMarketCap: BigInteger?,
    val per: BigDecimal?,
    val pbr: BigDecimal?,
    val settlementMonth: Int?,
    val tradeVolumeTurningRate: BigDecimal?,
    val eps: BigDecimal?,
    val bps: BigDecimal?,
    val highPriceD250: BigInteger?,
    val highPriceDateD250: String?,
    val lowPriceD250: BigInteger?,
    val lowPriceDateD250: String?,
    val highPriceInYear: BigInteger?,
    val highPriceDateInYear: String?,
    val lowPriceInYear: BigInteger?,
    val lowPriceDateInYear: String?,
    val highPriceW52: BigInteger?,
    val highPriceDateW52: BigInteger?,
    val lowPriceW52: BigInteger?,
    val lowPriceDateW52: String?,
    val totalLoanBalanceRate: BigDecimal?,
    val shortSelling: Boolean?,
    val stockShortCode: String?,
    val facePriceCurrencyName: String?,
    val capitalFinanceCurrencyName: String?,
    val approachRate: BigDecimal?,
    val foreignerHoldingCount: BigInteger?,
    val viCode: String?,
    val viCodeOvertime: String?,
    val shortSellingLastConfirmedTradeCount: BigInteger?,
    val investmentCareful: Boolean?,
    val marketWarnCode: MarketWarnCode?,
    val shortOver: Boolean,
    val criteriaPrice: BigInteger?,
    val accumulateTradePrice: BigInteger?
) : StockPriceFull, StockTradeFull
```
```kotlin
InquirePrice(client).call(InquirePrice.InquirePriceData(STOCK_CODE))
```
### 기간별 가격
```kotlin
class InquirePricePerDay(
    val client: KisOpenApi
) : DataRequest<InquirePricePerDay.InquirePricePerDayData, InquirePricePerDay.InquirePricePerDayResponse>
data class InquirePricePerDayData(
    val stockCode: String,
    val period: PeriodDivisionCode = PeriodDivisionCode.Days30,
    val useOriginalPrice: Boolean = false,
    val tradeContinuous: String? = ""
) : Data, TradeContinuousData
data class InquirePricePerDayResponse(
    var tradeId: String?,
    var tradeContinuous: String?,
    var globalTradeID: String?,
    val code: String?,
    val msg: String?,
    var output: List<InquirePricePerDay.InquirePricePerDayResponseOutput>?,
    var next: suspend () -> Response?
) : Response, TradeContinuousResponse
data class InquirePricePerDayResponseOutput(
    val bizDate: String?,
    val marketPrice: BigInteger?,
    val highPrice: BigInteger?,
    val lowPrice: BigInteger?,
    val price: BigInteger?,
    val changeFromYesterday: BigInteger?,
    val signFromYesterday: SignYesterday?,
    val rateFromYesterday: BigDecimal?,
    val lockCode: LockCode?,
    val accumulateDivisionRate: BigDecimal?,
    val accumulateTradeVolume: BigInteger?,
    val htsForeignerExhaustionRate: BigDecimal?,
    val foreignerNetBuyCount: BigInteger?,
    val rateTradeVolumeFromYesterday: BigDecimal?
) : StockPriceHighMax, StockTrade, StockPriceChange, StockPriceForeigner
```
```kotlin
InquirePricePerDay(client).call(InquirePricePerDay.InquirePricePerDayData(STOCK_CODE, PERIOD_CODE))
```
### 당일 분봉
```kotlin
class InquirePriceTodayMinute(
    val client: KisOpenApi
) : DataRequest<InquirePriceTodayMinute.InquirePriceTodayMinuteData, InquirePriceTodayMinute.InquirePriceTodayMinuteResponse>
data class InquirePriceTodayMinuteData(
    val stockCode: String,
    val startDate: String,
    val usePreviousData: Boolean,
    val tradeContinuous: String? = ""
) : Data, TradeContinuousData
data class InquirePriceTodayMinuteResponse(
    var tradeId: String?,
    var tradeContinuous: String?,
    var globalTradeID: String?,
    val code: String?,
    val msg: String?,
    var Output1: InquirePriceTodayMinute.InquirePriceTodayMinuteResponseOutput1?,
    var Output2: List<InquirePriceTodayMinute.InquirePriceTodayMinuteResponseOutput2>?,
    var next: suspend () -> Response?
) : Response, TradeContinuousResponse
data class InquirePriceTodayMinuteResponseOutput1(
    val changeFromYesterday: BigInteger?,
    val signFromYesterday: SignYesterday?,
    val rateFromYesterday: BigDecimal?,
    val priceFinalYesterday: BigInteger?,
    val accumulateDivisionRate: BigDecimal?,
    val htsForeignerExhaustionRate: BigDecimal?,
    val foreignerNetBuyCount: BigInteger?,
    val accumulateTradeVolume: BigInteger?,
    val rateTradeVolumeFromYesterday: BigDecimal?,
    val price: BigInteger?
) : StockPriceBase, StockTrade, StockPriceForeigner, StockPriceChange
data class InquirePriceTodayMinuteResponseOutput2(
    val bizDate: String?,
    val stockConfirmTime: String,
    val rateTradeVolumeFromYesterday: BigDecimal?,
    val accumulateTradeVolume: BigInteger?,
    val accumulateTradePrice: BigInteger?,
    val price: BigInteger?,
    val marketPrice: BigInteger?,
    val highPrice: BigInteger?,
    val lowPrice: BigInteger?,
    val confirmVolume: BigInteger?
) : StockPriceHighMax, StockTradeAccumulate
```
```kotlin
InquirePriceTodayMinute(client).call(InquirePriceTodayMinute.InquirePriceTodayMinuteData(STOCK_CODE, START_TIME, USE_PREVIOUS_DATA))
```

### 체결
```kotlin
class InquireConfirm(
    val client: KisOpenApi
) : DataRequest<InquireConfirm.InquireConfirmData, InquireConfirm.InquireConfirmResponse>
data class InquireConfirmData(
    val stockCode: String,
    val tradeContinuous: String? = ""
) : Data, TradeContinuousData
data class InquireConfirmResponse(
    var tradeId: String?,
    var tradeContinuous: String?,
    var globalTradeID: String?,
    val code: String?,
    val msg: String?,
    var output: List<InquireConfirm.InquireConfirmResponseOutput>?,
    var next: suspend () -> Response?
) : Response, TradeContinuousResponse
data class InquireConfirmResponseOutput(
    val stockConfirmHour: Int,
    val price: BigInteger,
    val changeFromYesterday: BigInteger,
    val signFromYesterday: SignYesterday,
    val confirmVolume: BigInteger,
    val todayConfirmPowerVolume: BigDecimal,
    val rateFromYesterday: BigDecimal
) : StockPriceBase, StockPriceChange
```
```kotlin
InquireConfirm(client).call(InquireConfirm.InquireConfirmData(STOCK_CODE))
```