<p align="center"><img src="resources/images/payment.png?raw=true"></p>

<div dir=rtl>

# پکیج درگاه پرداخت برای لاراول


[![Software License][ico-license]](LICENSE.md)
[![Latest Version on Packagist][ico-version]][link-packagist]
[![Total Downloads on Packagist][ico-download]][link-packagist]
[![Tests][ico-tests]][link-tests]
[![Code Style][ico-code-style]][link-code-style]
[![Static Analysis][ico-static-analysis]][link-static-analysis]
[![Code Coverage][ico-coverage]][link-coverage]

این پکیج برای پرداخت آنلاین توسط درگاه‌های مختلف در لاراول ایجاد شده است.


> این پکیج با درگاه‌های پرداخت مختلفی کار میکنه. در صورتی که درگاه مورد نظرتون رو در لیست درایورهای موجود پیدا نکردید می‌تونید برای درگاهی که استفاده می‌کنید درایور مورد نظرتون رو بسازید.

درصورتی که از PHP استفاده میکنید میتونید از پکیج [shetabit/multipay](https://github.com/shetabit/multipay) استفاده کنید.

- [داکیومنت فارسی][link-fa]
- [english documents][link-en]
- [中文文档][link-zh]


در صورتی که از این پکیج خوشتون آمده و ازش استفاده می‌کنید می‌تونید با پرداخت مبلغ اندکی من رو حمایت کنید تا این پکیج رو بیشتر توسعه بدم و درگاه‌های جدیدتری بهش اضافه کنم.

[به منظور کمک مالی کلیک کنید](https://zarinp.al/@mahdikhanzadi) :sunglasses: :bowtie:


در صورتی که نیاز به آموزش دارید میتونید یه نگاهی به لینک زیر بندازید

- [آموزش ویدیویی پرداخت و خرید در لاراول](https://ditty.ir/videos/laravel-online-payment-installation/nM4Y5)

# لیست محتوا

- [درایور های موجود](#درایورهای-موجود)
- [نصب](#نصب)
- [تنظیمات](#تنظیمات)
- [طریقه استفاده](#طریقه-استفاده)
  - [کار با صورتحساب ها](#کار-با-صورتحساب-ها)
  - [ثبت درخواست برای پرداخت صورتحساب](#ثبت-درخواست-برای-پرداخت-صورتحساب)
  - [پرداخت صورتحساب](#پرداخت-صورتحساب)
  - [اعتبار سنجی پرداخت](#اعتبار-سنجی-پرداخت)
  - [قابلیت‌های اختیاری](#optional-features)
  - [ایجاد درایور دلخواه](#ایجاد-درایور-دلخواه)
  - [متدهای سودمند](#متدهای-سودمند)
- [درایور لوکال (برای توسعه)](#local-driver)
- [تغییرات](#تغییرات)
- [مشارکت کننده ها](#مشارکت-کننده-ها)
- [امنیت](#امنیت)
- [توسعه دهندگان](#توسعه-دهندگان)
- [لایسنس](#لایسنس)

# درایورهای موجود

- [آقای پرداخت](https://aqayepardakht.ir/) :heavy_check_mark:
- [آسان‌پرداخت](https://asanpardakht.ir/) :heavy_check_mark:
- [آتی‌پی](https://www.atipay.net/) :heavy_check_mark:
- [ازکی‌وام (پرداخت اقساطی)](https://www.azkivam.com/) :heavy_check_mark:
- [bajet (پرداخت اعتباری باجت بانک تجارت)](https://github.com/shetabit/multipay/blob/master/src/Drivers/Bajet/README-FA.md) :heavy_check_mark:
- [به‌پرداخت (ملت)](http://www.behpardakht.com/) :heavy_check_mark:
- [بیت‌پی](https://bitpay.ir/) :heavy_check_mark:
- [کریپتوموس](https://cryptomus.com/) :heavy_check_mark:
- [داراکارت](https://daracard.co/) :heavy_check_mark:
- [دیجی‌فای](https://digify.ir/) :heavy_check_mark:
- [دیجی‌پی](https://www.mydigipay.com/) :heavy_check_mark:
- [اعتبارینو (پرداخت اقساطی)](https://etebarino.com/) :heavy_check_mark:
- [فن‌آوا‌کارت](https://www.fanava.com/) :heavy_check_mark:
- [گویاپـــی](https://gooyapay.ir/) :heavy_check_mark:
- [ایران‌درگاه](https://irandargah.com/) :heavy_check_mark:
- [ایران‌کیش](http://irankish.com/) :heavy_check_mark:
- [جیبیت](https://jibit.ir/) :heavy_check_mark:
- [لوکال](#local-driver) :heavy_check_mark:
- [مینی پی](https://minipay.me/) :heavy_check_mark:
- [نانو (XNO)](https://github.com/shetabit/multipay/blob/master/src/Drivers/Nano/README.md) :heavy_check_mark:
- [نکست‌پی](https://nextpay.ir/) :heavy_check_mark:
- [نوینوپی](https://novinopay.com/) :heavy_check_mark:
- [امیدپی](https://omidpayment.ir/) :heavy_check_mark:
- [پاناپال](https://panapal.ir/) :heavy_check_mark:
- [پارسیان](https://www.pec.ir/) :heavy_check_mark:
- [پارس‌پال](https://parspal.com/) :heavy_check_mark:
- [پاسارگاد](https://bpi.ir/) :heavy_check_mark:
- [پی‌فا](https://payfa.com/) :heavy_check_mark:
- [پی‌پال](http://www.paypal.com/) :heavy_check_mark:
- [پی‌پینگ](https://www.payping.ir/) :heavy_check_mark:
- [پی‌استار](http://paystar.ir/) :heavy_check_mark:
- [پرداخت نوین](https://www.pna.co.ir/) :heavy_check_mark:
- [پولام](https://poolam.ir/) :heavy_check_mark:
- [رایان‌پی](https://rayanpay.com/) :heavy_check_mark:
- [رفاه](https://kh-poshtibani.ir/) :heavy_check_mark:
- [سداد (ملی)](https://sadadpsp.ir/) :heavy_check_mark:
- [سامان](https://www.sep.ir) :heavy_check_mark:
- [سپ (درگاه الکترونیک سامان) کشاورزی و صادرات](https://www.sep.ir) :heavy_check_mark:
- [سپهر (صادرات)](https://www.sepehrpay.com/) :heavy_check_mark:
- [سپرده](https://sepordeh.com/) :heavy_check_mark:
- [شپا](https://shepa.com/) :heavy_check_mark:
- [سیزپی](https://www.sizpay.ir/) :heavy_check_mark:
- [اسکریل](https://www.skrill.com/) :heavy_check_mark:
- [اسنپ‌پی](https://snapppay.ir/) :heavy_check_mark:
- [استرایپ](https://stripe.com/) :heavy_check_mark:
- [تومن](https://tomanpay.net/) :heavy_check_mark:
- [ترب‌پی (پرداخت اقساطی)](https://torobpay.com/) :heavy_check_mark:
- [وندار](https://vandar.io/) :heavy_check_mark:
- [زندیت](https://xendit.co/) :heavy_check_mark:
- [یک‌پی](https://yekpay.com/) :heavy_check_mark:
- [زرین‌پال](https://www.zarinpal.com/) :heavy_check_mark:
- [زیبال](https://www.zibal.ir/) :heavy_check_mark:

- درایورهای دیگر در حال ساخت هستند.

**با ایجاد `pull requests` به من در اضافه کردن درگاه‌های زیر کمک کنید**

- authorize
- 2checkout
- braintree
- payU
- amazon payments
- wepay
- payoneer
- paysimple

> در صورتی که درایور مورد نظرتون در لیست موجود نیست، می‌تونید درایور دلخواه خودتون رو بسازید. برای این کار بخش `Create custom drivers` (ایجاد درایور دلخواه) رو مطالعه کنید.

## نصب

نصب با استفاده از کامپوزر

</div>

``` bash
composer require shetabit/payment
```

<div dir="rtl">

## تنظیمات

سرویس پروایدر و نام اختصاری (alias) با استفاده از package discovery لاراول به صورت خودکار ثبت می‌شوند، بنابراین نیازی به تغییر فایل `config/app.php` (یا `bootstrap/providers.php`) ندارید.

دستور `php artisan vendor:publish` را اجرا کنید تا فایل `config/payment.php` درون دایرکتوری تنظیمات لاراول قرار بگیرد.

درون فایل تنظیمات در قسمت `default driver` می‌توانید درایوری که قصد استفاده از ان را دارید قرار دهید تا تمامی پرداخت ها از آن طریق انجام شود.


</div>

```php
// Eg. if you want to use zarinpal.
'default' => 'zarinpal',
```

<div dir="rtl">

سپس تنظیمات مرتبط با درایوری که قصد استفاده از ان را دارید انجام دهید

</div>

```php
'drivers' => [
    'zarinpal' => [
        // Fill all the credentials here.
        'apiPurchaseUrl' => 'https://www.zarinpal.com/pg/rest/WebGate/PaymentRequest.json',
        'apiPaymentUrl' => 'https://www.zarinpal.com/pg/StartPay/',
        'apiVerificationUrl' => 'https://www.zarinpal.com/pg/rest/WebGate/PaymentVerification.json',
        'merchantId' => '',
        'callbackUrl' => 'http://yoursite.com/path/to',
        'description' => 'payment in '.config('app.name'),
    ],
    ...
]
```

<div dir="rtl">

## طریقه استفاده

در تمامی پرداخت ها اطلاعات پرداخت درون صورتحساب شما نگهداری میشود. برای استفاده از پکیج ابتدا نحوه ی استفاده از کلاس `Invoice` به منظور کار با صورتحساب ها را توضیح میدهیم.

#### کار با صورتحساب ها

قبل از انجام هرکاری نیاز به ایجاد یک صورتحساب دارید. برای ایجاد صورتحساب می‌توانید از کلاس `Invoice` استفاده کنید.

درون کد خودتون به شکل زیر عمل کنید:

</div>

```php
// At the top of the file.
use Shetabit\Multipay\Invoice;
...

// Create new invoice.
$invoice = new Invoice;

// Set invoice amount.
$invoice->amount(1000);

// Add invoice details: There are 4 syntax available for this.
// 1
$invoice->detail(['detailName' => 'your detail goes here']);
// 2 
$invoice->detail('detailName','your detail goes here');
// 3
$invoice->detail(['name1' => 'detail1','name2' => 'detail2']);
// 4
$invoice->detail('detailName1','your detail1 goes here')
        ->detail('detailName2','your detail2 goes here');

```

<div dir="rtl">

متدهای موجود برای کار با صورتحساب ها:

- `uuid`: یک ایدی یونیک برای صورتحساب تنظیم می‌کند
- `getUuid`: ایدی یونیک فعلی صورتحساب را برمی‌گرداند
- `detail`: توضیحات یا مواردی که مرتبط به صورتحساب است را به صورتحساب اضافه می‌کند
- `getDetails`: تمامی موارد مرتبطی که به صورتحساب افزوده شده است را برمی‌گرداند
- `amount`: مبلغی که باید پرداخت شود را مشخص می‌کند
- `getAmount`: مبلغ صورتحساب را برمی‌گرداند
- `transactionId`: شناسه تراکنش (transaction id) پرداخت صورتحساب را مشخص می‌کند
- `getTransactionId`: شناسه تراکنش پرداخت را برمی‌گرداند
- `referenceId`: شناسه مرجع (reference id) که درگاه به پرداخت اعتبارسنجی‌شده داده است را، بعد از شناسه تراکنش، مشخص می‌کند
- `getReferenceId`: شناسه مرجع را برمی‌گرداند
- `via`: درایوری که قصد پرداخت صورتحساب با آن را داریم مشخص می‌کند
- `getDriver`: درایور انتخاب شده را برمی‌گرداند

بعضی از درگاه‌ها فقط یک عدد را به عنوان شناسه سفارش (order id) پرداخت قبول می‌کنند: asanpardakht، behpardakht، etebarino، fanavacard،
gooyapay، nextpay، parsian، pasargad، pna، refah، sadad، snapppay و yekpay. این درگاه‌ها uuid صورتحساب را، اگر عدد صحیحی با حداکثر ۱۸ رقم
باشد، همان‌طور که هست دریافت می‌کنند و هر uuid دیگری را به شکل یک عدد ۱۵ رقمی که از همان uuid ساخته می‌شود و هر بار یکسان است. درایورها
هیچ‌وقت خود uuid را تغییر نمی‌دهند. برای اینکه شناسه خودتان را در درگاه ببینید، به صورتحساب یک uuid عددی بدهید، برای هر پرداخت یک uuid جدید:
بسیاری از این درگاه‌ها شناسه سفارشی را که قبلا دیده‌اند رد می‌کنند، حتی اگر پرداخت آن ناموفق بوده باشد.

</div>

```php
$invoice->uuid(1234); // For example the id of the payment in your database.
```

<div dir="rtl">

#### ثبت درخواست برای پرداخت صورتحساب
به منظور پرداخت تمامی صورتحساب ها به یک شماره تراکنش بانکی یا `transactionId` نیاز خواهیم داشت.
با ثبت درخواست به منظور پرداخت میتوان شماره تراکنش بانکی را دریافت کرد:

</div>

```php
// At the top of the file.
use Shetabit\Multipay\Invoice;
use Shetabit\Payment\Facade\Payment;
...

// Create new invoice.
$invoice = (new Invoice)->amount(1000);

// Purchase the given invoice.
Payment::purchase($invoice,function($driver, $transactionId) {
	// We can store $transactionId in database.
});

// Purchase method accepts a callback function.
Payment::purchase($invoice, function($driver, $transactionId) {
    // We can store $transactionId in database.
});

// You can specify callbackUrl
Payment::callbackUrl('http://yoursite.com/verify')->purchase(
    $invoice, 
    function($driver, $transactionId) {
    	// We can store $transactionId in database.
	}
);
```

<div dir="rtl">

#### پرداخت صورتحساب

با استفاده از شماره تراکنش یا `transactionId` میتوانیم کاربر را به صفحه ی پرداخت بانک هدایت کنیم:

</div>

```php
// At the top of the file.
use Shetabit\Multipay\Invoice;
use Shetabit\Payment\Facade\Payment;
...

// Create new invoice.
$invoice = (new Invoice)->amount(1000);
// Purchase and pay the given invoice.
// You should use return statement to redirect user to the bank page.
return Payment::purchase($invoice, function($driver, $transactionId) {
    // Store transactionId in database as we need it to verify payment in the future.
})->pay()->render();

// Do all things together in a single line.
return Payment::purchase(
    (new Invoice)->amount(1000), 
    function($driver, $transactionId) {
    	// Store transactionId in database.
        // We need the transactionId to verify payment in the future.
	}
)->pay()->render();

// Retrieve json format of Redirection (in this case you can handle redirection to bank gateway)
return Payment::purchase(
    (new Invoice)->amount(1000), 
    function($driver, $transactionId) {
    	// Store transactionId in database.
        // We need the transactionId to verify payment in the future.
	}
)->pay()->toJson();
```

<div dir="rtl">

اگر درگاه پرداخت را رد کند، `purchase()` یک استثنا از نوع `PurchaseFailedException` ایجاد می‌کند. درگاه Pasargad پرداخت را فقط در
`pay()` ثبت می‌کند و همان‌جا این استثنا را ایجاد می‌کند.

#### اعتبار سنجی پرداخت

بعد از پرداخت شدن صورتحساب توسط کاربر, بانک کاربر را به یکی از صفحات سایت ما برمیگردونه و ما با اعتبار سنجی میتونیم متوجه بشیم کاربر پرداخت رو انجام داده یا نه!

</div>

```php
// At the top of the file.
use Shetabit\Payment\Facade\Payment;
use Shetabit\Multipay\Exceptions\InvalidPaymentException;
...

// You need to verify the payment to ensure the invoice has been paid successfully.
// We use transaction id to verify payments
// It is a good practice to add invoice amount as well.
try {
	$receipt = Payment::amount(1000)->transactionId($transaction_id)->verify();

    // You can show payment referenceId to the user.
    echo $receipt->getReferenceId();

    // And also you can access verify receipt detail
    echo $receipt->getDetail('give-a-name');
    // Or if you want all details
    $receiptDetails = $receipt->getDetails();
    ...
} catch (InvalidPaymentException $exception) {
    /**
    	when payment is not verified, it will throw an exception.
    	We can catch the exception to handle invalid payments.
    	getMessage method, returns a suitable message that can be used in user interface.
    **/
    echo $exception->getMessage();
}
```

<div dir="rtl">


اگر پرداخت اعتبارسنجی نشود، همه‌ی درایورها یک استثنا از نوع `InvalidPaymentException` ایجاد می‌کنند. دو استثنای خاص از آن ارث‌بری
می‌کنند، پس برای اینکه آن‌ها را از هم تشخیص دهید، اول آن‌ها را catch کنید:

- `PreviouslyVerifiedException`: درگاه پرداخت را قبلا اعتبارسنجی کرده است، برای مثال وقتی پرداخت‌کننده صفحه‌ی callback را دوباره
  بارگذاری می‌کند (bajet، nano، novinopay، payping و zibal).
- `TimeoutException`: درگاه پاسخی نداده است، پس معلوم نیست که پرداخت را اعتبارسنجی کرده است یا نه (snapppay)، درگاه
  هنوز در حال اعتبارسنجی پرداخت است و از شما می‌خواهد آن را دوباره اعتبارسنجی کنید (payping)، یا شبکه‌ی نانو هنوز پرداخت را
  تأیید نکرده است (nano).

<a name="optional-features"></a>
#### قابلیت‌های اختیاری

علاوه بر ثبت درخواست پرداخت (purchase)، پرداخت (pay) و اعتبارسنجی (verify)، بعضی از درگاه‌ها کارهای بیشتری هم انجام می‌دهند: استعلام وضعیت یک پرداخت، تسویه‌ی آن، استرداد وجه آن و غیره.
این‌ها قابلیت‌های اختیاری (optional features) درایورها هستند. هر قابلیت یکی از مقدارهای (case) enum `Shetabit\Multipay\Constants\Feature`، یک قرارداد (contract) کوچک در `Shetabit\Multipay\Contracts` که درایور آن را پیاده‌سازی می‌کند و یک متد هم‌نام در کلاس `Payment` است.

| قابلیت | متد `Payment` | قرارداد | کاربرد | درایورها |
|---|---|---|---|---|
| `Feature::INQUIRY` | `inquiry(): Inquiry` | `Inquirable` | وضعیت پرداخت را از درگاه استعلام می‌کند، بدون اینکه آن را تغییر دهد. | bajet, snapppay, torobpay, xendit, zarinpal |
| `Feature::CHECK_ELIGIBILITY` | `checkEligibility(): Eligibility` | `EligibilityCheckable` | پیش از ثبت درخواست پرداخت، از درگاه می‌پرسد که آیا مبلغ صورتحساب با آن قابل پرداخت است یا نه. | snapppay, torobpay |
| `Feature::SETTLE` | `settle(): ReceiptInterface` | `Settleable` | یک پرداخت اعتبارسنجی‌شده را تسویه می‌کند؛ برای درگاه‌هایی که بدون تسویه، پرداخت را نهایی نمی‌کنند، مثلاً پس از تحویل کالاهای آن. | digipay, snapppay, torobpay |
| `Feature::CANCEL` | `cancel(): ReceiptInterface` | `Cancelable` | کل پرداخت را لغو می‌کند. | asanpardakht, snapppay, torobpay |
| `Feature::REFUND` | `refund(int\|float\|null $amount = null): ReceiptInterface` | `Refundable` | مبلغ داده‌شده از یک پرداخت را به پرداخت‌کننده پس می‌دهد؛ اگر مبلغی داده نشود، کل مبلغ آن را. درگاهی که فقط کل مبلغ را پس می‌دهد، هر مبلغ دیگری را رد می‌کند: `supportsPartialRefunds()` نشان می‌دهد که آیا درایور می‌تواند بخشی از مبلغ را پس بدهد. | asanpardakht, digipay, snapppay, torobpay, zarinpal |
| `Feature::UPDATE` | `update(): ReceiptInterface` | `Updatable` | سفارش تغییرکرده‌ی یک پرداخت تسویه‌شده را به درگاه می‌فرستد؛ برای مثال بعد از اینکه پرداخت‌کننده کالایی را مرجوع کرده است. | snapppay, torobpay |

##### پیش از استفاده از یک قابلیت، پشتیبانی از آن را بررسی کنید

هر درایوری از همه‌ی قابلیت‌ها پشتیبانی نمی‌کند و ممکن است درایور پرداخت‌های شما بعدها تغییر کند. پس اول از خود پرداخت (`$payment`) بپرسید:

</div>

```php
use Shetabit\Multipay\Constants\Feature;
use Shetabit\Payment\Facade\Payment;

$payment = Payment::via('snapppay');

if ($payment->supports(Feature::CHECK_ELIGIBILITY)) {
    $eligibility = $payment->amount(1000)->checkEligibility();

    if ($eligibility->isEligible()) {
        echo $eligibility->getTitle(); // The offer of the gateway, for example "pay in 4 installments".
    }
}

// Or list the features of a driver.
$features = Payment::via('digipay')->features(); // [Feature::SETTLE, Feature::REFUND]

// And whether it can refund a part of a payment.
$partialRefunds = Payment::via('digipay')->supportsPartialRefunds(); // true
```

<div dir="rtl">

`supports()`، `features()` و `supportsPartialRefunds()` فقط به کلاس درایور نگاه می‌کنند: درایور را نمی‌سازند، پس هیچ‌وقت درخواستی به درگاه نمی‌فرستند.

استفاده از قابلیتی که درایور از آن پشتیبانی نمی‌کند، پیش از اینکه چیزی به درگاه فرستاده شود، یک استثنا از نوع `Shetabit\Multipay\Exceptions\FeatureNotSupportedException` (که یک `BadMethodCallException` است) ایجاد می‌کند. اگر درگاه درخواست یک قابلیت را رد کند، متد یک استثنا از نوع `InvalidPaymentException` با پیام درگاه ایجاد می‌کند. هر خطای `refund()` یک استثنا از نوع `InvalidRefundException` ایجاد می‌کند که از `InvalidPaymentException` ارث می‌برد، پس می‌توانید استرداد وجهِ ناموفق را جداگانه catch کنید.

##### استفاده از یک قابلیت

هر قابلیت، پرداخت را با شناسه‌های صورتحساب پیدا می‌کند:

- **شناسه تراکنش (transaction id)**: شناسه‌ای که درگاه هنگام ثبت درخواست پرداخت (purchase) داده است و شما آن را هنگام ثبت درخواست پرداخت صورتحساب ذخیره می‌کنید.
- **شناسه مرجع (reference id)**: شناسه‌ای که درگاه هنگام اعتبارسنجی به پرداخت داده است، یعنی شناسه مرجع رسید.
  `verify()` آن را روی صورتحساب نگه می‌دارد، پس قابلیتی که بلافاصله بعد از اعتبارسنجی استفاده شود به چیز دیگری نیاز ندارد. برای استفاده از
  یک قابلیت در زمانی دیگر، آن را بعد از اعتبارسنجی ذخیره کنید و با `referenceId()` دوباره به پرداخت بدهید. با دادن یک شناسه تراکنش دیگر،
  شناسه مرجع پرداخت قبلی فراموش می‌شود؛ پس شناسه مرجع را بعد از شناسه تراکنش بدهید.
- **مبلغ و جزئیات (details) صورتحساب**، برای قابلیت‌هایی که به آن‌ها نیاز دارند (نکات مربوط به درایورها را در ادامه ببینید).

</div>

```php
use Shetabit\Multipay\Constants\Feature;
use Shetabit\Multipay\Exceptions\InvalidRefundException;
use Shetabit\Payment\Facade\Payment;

// In the callback, right after the verification.
$payment = Payment::amount(1000)->transactionId($transactionId);
$receipt = $payment->verify();

// Store $receipt->getReferenceId() with the transaction id of the order.

if ($orderCanNotBeShipped && $payment->supports(Feature::REFUND)) {
    $payment->refund();
}

// Later, in another request: give 300 of the 1000 back.
$payment = Payment::via($order->driver)
    ->amount($order->amount)
    ->transactionId($order->transactionId)
    ->referenceId($order->referenceId);

if ($payment->supportsPartialRefunds()) {
    try {
        $receipt = $payment->refund(300);
    } catch (InvalidRefundException $exception) {
        echo $exception->getMessage();
    }
}
```

<div dir="rtl">

`inquiry()` یک `Inquiry` برمی‌گرداند. متد `getStatus()` آن یکی از مقدارهای enum `Shetabit\Multipay\Constants\PaymentStatus` را برمی‌گرداند که برای همه‌ی درایورها یکسان است: `PENDING`، `PAID`، `VERIFIED`، `SETTLED`، `CANCELED`، `REFUNDED`، `FAILED` یا `UNKNOWN`. جزئیات (details) آن هم پاسخ درگاه را بدون تغییر در خود دارد. یک پرداخت `VERIFIED` هنوز منتظر `settle()` است. پرداخت `SETTLED` نهایی شده است: درگاهی که تسویه ندارد، پرداخت اعتبارسنجی‌شده را `SETTLED` گزارش می‌کند. پرداخت `REFUNDED` تمام یا بخشی از مبلغش را، پیش یا پس از تسویه، به پرداخت‌کننده پس داده است.

</div>

```php
use Shetabit\Multipay\Constants\PaymentStatus;

$payment = Payment::transactionId($transactionId);

if ($payment->supports(Feature::INQUIRY)) {
    $inquiry = $payment->inquiry();

    if ($inquiry->getStatus() === PaymentStatus::PAID) {
        // The payer paid, but the payment is not verified yet.
    }

    $answer = $inquiry->getDetails();
}
```

<div dir="rtl">

`checkEligibility()` یک `Eligibility` برمی‌گرداند (با `isEligible()`، `getTitle()`، `getDescription()` و پاسخ درگاه در جزئیات آن). بقیه‌ی قابلیت‌ها مانند `verify()` یک رسید (receipt) برمی‌گردانند که پاسخ درگاه در جزئیات آن قرار دارد.

##### نکات مربوط به درایورها

- **asanpardakht**: `verify()` خودش پرداخت را تسویه می‌کند. `refund()` و `cancel()` از شناسه مرجع استفاده می‌کنند که همان `payGateTranID` درگاه است. `refund()` کل پرداخت را برگشت می‌دهد، پس مبلغ دیگری نمی‌پذیرد.
- **bajet**: `inquiry()` از شناسه تراکنش استفاده می‌کند و پرداخت را تسویه نمی‌کند.
- **digipay**: ثبت درخواست پرداخت به شماره موبایل پرداخت‌کننده در جزئیات `phone`، `cellphone` یا `mobile` نیاز دارد. جزئیات `providerId`
  مقدار providerId خرید را تعیین می‌کند و بدون آن، uuid صورتحساب فرستاده می‌شود. `verify()` جزئیات `providerId` را همراه با کد رهگیری
  callback می‌فرستد، یا اگر چنین جزئیاتی وجود نداشته باشد، providerId خود callback را. `verify()` به مبلغ صورتحساب نیاز دارد:
  callback با مبلغی دیگر اعتبارسنجی نمی‌شود، پس Digipay پرداخت آن را پس از ۳ دقیقه برگشت می‌دهد، و پاسخی با مبلغی دیگر هم استثنا
  ایجاد می‌کند، هرچند Digipay آن پرداخت را اعتبارسنجی کرده است و مبلغ آن باید مسترد شود. قابلیت‌ها از شناسه مرجع (کد رهگیری) استفاده
  می‌کنند و به جزئیات `type` نیاز دارند، یعنی نوع تیکتی که درگاه به callback شما می‌فرستد: `$payment->detail('type', $type)`. `refund()`
  بدون مبلغ، خرید را برگشت می‌دهد که کل مبلغ آن را پس می‌دهد، و جزئیات `providerId` را می‌فرستد، یا اگر چنین جزئیاتی وجود نداشته باشد،
  شناسه تراکنش را. `refund()` با مبلغ، درخواست استرداد همان مبلغ را می‌فرستد و به جزئیات `providerId` نیاز دارد: شناسه‌ای جداگانه برای
  همان استرداد وجه، نه providerId خرید. `settle()` به Digipay اعلام می‌کند که کالاها تحویل داده شده‌اند: علاوه بر این‌ها به جزئیات
  `invoiceNumber`، `deliveryDate` و `products` نیاز دارد و فقط برای تیکت‌های نوع ۵ و ۱۳ کار می‌کند. `deliveryDate` یک `DateTimeInterface` است، یا تاریخی با قالب
  `Y-m-d` که ساعتِ زمان درخواست را می‌گیرد؛ Digipay آن را به میلی‌ثانیه از Epoch دریافت می‌کند.
- **snapppay**: پرداخت را بعد از اعتبارسنجی آن تسویه کنید؛ پیش از تسویه، `refund()` کل مبلغ آن را پس می‌دهد. `update()` مانند ثبت درخواست پرداخت، مبلغ
  صورتحساب و جزئیات `cartList` آن را می‌فرستد، به همراه جزئیات اختیاری `discountAmount` و `externalSourceAmount`.
- **torobpay**: قابلیت‌ها از شناسه تراکنش استفاده می‌کنند. `refund()` کل مبلغ را پس می‌دهد و فقط پیش از اعتبارسنجی کار می‌کند؛ بعد از آن، پرداخت
  را با `cancel()` لغو کنید. `update()` فقط می‌تواند مبلغ را کم کند و سفارشی را که تخفیف دارد نمی‌پذیرد: مانند ثبت درخواست
  پرداخت، مبلغ صورتحساب و جزئیات `cartItems` آن را می‌فرستد. ثبت درخواست پرداخت به کلیدهای `address`، `postalCode`،
  `customer_full_name`، `city`، `province` و `registration_phone_number` در جزئیات `optionalField` نیاز دارد؛ این
  جزئیات، کلیدهای اختیاری `discountAmount` و `externalSourceAmount` را هم می‌پذیرد. `inquiry()` وضعیت `REVERT` ترب‌پی را
  `PaymentStatus::FAILED` گزارش می‌کند، چون ترب‌پی سفارش ناموفق، برگشت‌خورده و لغوشده را یکسان گزارش می‌کند.
- **xendit**: قابلیت‌ها از شناسه تراکنش استفاده می‌کنند.
- **zarinpal**: `inquiry()` و `refund()` در همه‌ی حالت‌ها (mode) از شناسه تراکنش (همان authority پرداخت) استفاده می‌کنند.
  `refund()` کل مبلغ را پس می‌دهد و Zarinpal این کار را فقط تا ۳۰ دقیقه بعد از پرداخت انجام می‌دهد، آن هم فقط وقتی که آدرس IP سرور شما روی ترمینال در پنل Zarinpal
  تنظیم شده باشد. `inquiry()` فقط وضعیت یک پرداخت را گزارش می‌کند: هیچ‌وقت از آن به جای `verify()` استفاده نکنید.

##### کد خود را برای درایورهای دیگر آماده نگه دارید

قابلیت‌ها طوری طراحی شده‌اند که بتوانید بعدها بدون بازنویسی کد خود به درایور دیگری مهاجرت کنید:

- پیش از استفاده از یک قابلیت، `supports()` را بررسی کنید یا استثنای `FeatureNotSupportedException` را catch کنید تا درایوری که آن قابلیت را
  ندارد روند برنامه‌ی شما را خراب نکند.
- پیش از استرداد بخشی از یک پرداخت، `supportsPartialRefunds()` را بررسی کنید: بیشتر درگاه‌ها فقط کل مبلغ را پس می‌دهند.
- درایور، شناسه تراکنش و شناسه مرجع هر پرداخت را ذخیره کنید: قابلیت‌هایی که در درخواست‌های بعدی استفاده می‌شوند، با هر درایوری که باشد، به آن‌ها نیاز دارند.
- تصمیم‌های خود را بر اساس `Inquiry::getStatus()` و مقدارهای `PaymentStatus` بگیرید، نه بر اساس جزئیات: جزئیات در هر درگاه متفاوت است.
- مبالغ را، مانند همه‌جای پکیج، به واحد پول صورتحساب بدهید: درایورها خودشان آن‌ها را برای درگاهشان تبدیل می‌کنند.
- استثنای `PurchaseFailedException` را هنگام ثبت درخواست پرداخت، و `InvalidPaymentException` را هنگام اعتبارسنجی و استفاده از قابلیت‌ها
  catch کنید: همه‌ی درایورها وقتی درگاه درخواست را رد کند، این استثناها را ایجاد می‌کنند.

#### ایجاد درایور دلخواه:

 برای ایجاد درایور جدید ابتدا نام (اسم) درایوری که قراره بسازید رو به لیست درایور ها اضافه کنید و لیست تنظیات مورد نیاز را نیز مشخص کنید.

</div>

```php
'drivers' => [
    'zarinpal' => [...],
    'my_driver' => [
        ... // Your Config Params here.
    ]
]
```

<div dir="rtl">


کلاس درایوری که قصد ساختنش رو دارید باید کلاس `Shetabit\Multipay\Abstracts\Driver` رو به ارث ببره.

به عنوان مثال:

</div>

```php
namespace App\Packages\PaymentDriver;

use Shetabit\Multipay\Abstracts\Driver;
use Shetabit\Multipay\Exceptions\InvalidPaymentException;
use Shetabit\Multipay\{Contracts\ReceiptInterface, Invoice, Receipt, RedirectionForm};

class MyDriver extends Driver
{
    // The invoice and the settings are declared by the Driver class already,
    // do not redeclare them here.

    public function __construct(Invoice $invoice, array|object $settings)
    {
        $this->invoice($invoice); // Set the invoice.
        $this->settings = (object) $settings; // Set settings.
    }

    // Purchase the invoice, save its transactionId and finaly return it.
    public function purchase() : string|int|null {
        // Request for a payment transaction id.
        ...
            
        $this->invoice->transactionId($transId);
        
        return $transId;
    }
    
    // Redirect into bank using transactionId, to complete the payment.
    public function pay() : RedirectionForm {
        // It is better to set bankApiUrl in config/payment.php and retrieve it here:
        $bankUrl = $this->settings->bankApiUrl; // bankApiUrl is the config name.

        // Prepare payment url.
        $payUrl = $bankUrl.$this->invoice->getTransactionId();

        // Redirect to the bank. The form is rendered with blade, so it is sent
        // with a CSRF field.
        return $this->redirectWithForm($payUrl, [], 'GET');
    }
    
    // Verify the payment (we must verify to ensure that user has paid the invoice).
    public function verify(): ReceiptInterface {
        // Read what the gateway sent back from $this->getRequest(), never from $_GET or $_POST.
        $status = $this->getRequest()->input('status');

        $verifyPayment = $this->settings->verifyApiUrl;
        
        $verifyUrl = $verifyPayment.$this->invoice->getTransactionId();
        
        ...
        
        /**
			Then we send a request to $verifyUrl and if payment is not valid we throw an InvalidPaymentException with a suitable message.
        **/
        throw new InvalidPaymentException('a suitable message');
        
        /**
        	We create a receipt for this payment if everything goes normally.
        **/
        return new Receipt('driverName', 'payment_receipt_number');
    }
}
```

<div dir="rtl">


بعد از اینکه کلاس درایور خودتون رو ایجاد کردید به فایل `Config/payment.php` برید و درایور خودتون رو در قسمت `map` اضافه کنید.

</div>

```php
'map' => [
    ...
    'my_driver' => App\Packages\PaymentDriver\MyDriver::class,
]
```

<div dir="rtl">


**نکته:** دقت کنید کلیدی که قسمت `map` قرار میدهید باید همنام با نامی باشد که در قسمت `drivers` قرار داده اید.

برای ارائه یک [قابلیت اختیاری](#optional-features)، قرارداد (contract) آن را در درایور خود پیاده‌سازی کنید. `supports()`،
`features()` و متدهای `Payment` خودشان آن را پیدا می‌کنند.

</div>

```php
use Shetabit\Multipay\Constants\PaymentStatus;
use Shetabit\Multipay\Contracts\Inquirable;
use Shetabit\Multipay\Contracts\Refundable;
use Shetabit\Multipay\Exceptions\InvalidPaymentException;
use Shetabit\Multipay\Exceptions\InvalidRefundException;
use Shetabit\Multipay\Inquiry;

class MyDriver extends Driver implements Inquirable, Refundable
{
    ...

    public function inquiry(): Inquiry
    {
        $transactionId = $this->invoice->getTransactionId();

        if ($transactionId === null || $transactionId === '') {
            throw new InvalidPaymentException('The transaction id of the payment is missing.');
        }

        // Ask the gateway for the state of the payment.
        ...

        return new Inquiry('my_driver', PaymentStatus::SETTLED)->detail($answer);
    }

    public function refund(int|float|null $amount = null): ReceiptInterface
    {
        // Throws an InvalidRefundException when the invoice has no reference id.
        $referenceId = $this->requireReferenceId(InvalidRefundException::class);
        $amount ??= $this->invoice->getAmount();

        // Ask the gateway to refund the amount, and throw an InvalidRefundException when it refuses.
        ...

        return new Receipt('my_driver', $referenceId)->detail($answer);
    }

    public static function supportsPartialRefunds(): bool
    {
        // The gateway refunds any amount, so refund() takes a part of the payment too.
        return true;
    }
}
```

<div dir="rtl">

بقیه‌ی متدهای درایور خود را `protected` یا `private` نگه دارید. یک متد public که فقط یک درایور آن را دارد، کد کاربران شما را به همان
درایور وابسته می‌کند. اگر درگاه شما کاری انجام می‌دهد که هنوز هیچ قابلیتی آن را پوشش نمی‌دهد، لطفا یک issue باز کنید تا آن قابلیت برای
همه‌ی درایورها اضافه شود.

اگر درگاه شما فقط یک عدد را به عنوان شناسه سفارش قبول می‌کند، به جای uuid صورتحساب، `$this->numericUuid()` را بفرستید.
هیچ‌وقت uuid را تغییر ندهید: برنامه‌ای که آن را داده است، باید همان را پس بگیرد.

برای هر خطای `refund()` یک `InvalidRefundException` ایجاد کنید. `requireReferenceId()` کلاس استثنایی را
که ایجاد می‌کند می‌گیرد که به طور پیش‌فرض `InvalidPaymentException` است. اگر درگاه شما فقط کل مبلغ یک پرداخت را پس می‌دهد، از
`supportsPartialRefunds()` مقدار `false` را برگردانید و در `refund()` اول `$this->requireWholeRefund($amount)` را صدا بزنید: این متد پیش از فرستادن هر درخواستی، برای هر مبلغ دیگری یک
`InvalidRefundException` ایجاد می‌کند.

#### متدهای سودمند

- `callbackUrl`: با استفاده از این متد به صورت داینامیک می‌توانید ادرس صفحه ای که بعد از پرداخت آنلاین کاربر به ان هدایت میشود را مشخص کنید

</div>

  ```php
  // At the top of the file.
  use Shetabit\Multipay\Invoice;
  use Shetabit\Payment\Facade\Payment;
  ...
  
  // Create new invoice.
  $invoice = (new Invoice)->amount(1000);
  
  // Purchase the given invoice.
  Payment::callbackUrl($url)->purchase(
      $invoice, 
      function($driver, $transactionId) {
      // We can store $transactionId in database.
  	}
  );
  ```

<div dir="rtl">

- `amount`: به کمک این متد می‌توانید به صورت مستقیم هزینه صورتحساب را مشخص کنید

</div>

  ```php
  // At the top of the file.
  use Shetabit\Multipay\Invoice;
  use Shetabit\Payment\Facade\Payment;
  ...
  
  // Purchase (we set invoice to null).
  Payment::callbackUrl($url)->amount(1000)->purchase(
      null, 
      function($driver, $transactionId) {
      // We can store $transactionId in database.
  	}
  );
  ```

<div dir="rtl">

- `via`: به منظور تغییر درایور در هنگام اجرای برنامه مورد استفاده قرار میگیرد

</div>

  ```php
  // At the top of the file.
  use Shetabit\Multipay\Invoice;
  use Shetabit\Payment\Facade\Payment;
  ...
  
  // Create new invoice.
  $invoice = (new Invoice)->amount(1000);
  
  // Purchase the given invoice.
  Payment::via('driverName')->purchase(
      $invoice, 
      function($driver, $transactionId) {
      // We can store $transactionId in database.
  	}
  );
  ```

<div dir="rtl">

- `config`: به منظور تغییر تنظیمات درایور در هنگام اجرای برنامه مورد استفاده قرار میگیرد.

</div>

  ```php
  // At the top of the file.
  use Shetabit\Multipay\Invoice;
  use Shetabit\Payment\Facade\Payment;
  ...
  
  // Create new invoice.
  $invoice = (new Invoice)->amount(1000);
  
  // Purchase the given invoice with custom driver configs.
  Payment::config('mechandId', 'your mechand id')->purchase(
      $invoice,
      function($driver, $transactionId) {
      // We can store $transactionId in database.
  	}
  );

  // Also we can change multiple configs at the same time.
  // To use wages in Zarinpal, you can configure it as shown in the example below.
  Payment::config(['wages' => [/* use Zarinpal documentation for values */], 'key1' => 'value1', 'key2' => 'value2'])->purchase(
      $invoice,
      function($driver, $transactionId) {
      // We can store $transactionId in database.
  	}
  );
  ```

<div dir="rtl">

- `custom fields`: استفاده از فیلدهای اضافی (دلخواه) درگاه (در نظر داشته باشید که تمامی درگاه‌ها از این امکان پشتیبانی نمیکنند).
  درگاه **پرداخت الکترونیک سامان** (SEP) تا ۴ فیلد اضافه را پشتیبانی میکند و هرکدام از فیلدها تا ۵۰ کاراکتر اطلاعات را میتوانند در خود نگهداری کنند.
  اطلاعات این فیلدها فقط در هنگام گزارش گیری در پنل پذیرنده نمایش داده میشوند.

</div>

  ```php
  // At the top of the file.
  use Shetabit\Multipay\Invoice;
  ...


  // Create new invoice.
  $invoice = (new Invoice)->amount(1000);

  // Use invoice bag to store custom field values.
  $invoice->detail([
              'ResNum1' => $order->orderId,
              'ResNum2' => $customer->verifiedCode,
              'ResNum3' => $someValue,
              'ResNum4' => $someOtherValue,
              ]);
  ```

<div dir="rtl">

- `jibit details`: درایور jibit این جزئیات صورتحساب را همراه با ثبت درخواست پرداخت به درگاه می‌فرستد و همه‌ی آن‌ها اختیاری هستند.
  جیبیت بررسی‌هایی روی پرداخت‌کننده را که برای حساب شما فعال نکرده است، نادیده می‌گیرد.

</div>

  ```php
  // Send more about the payment to Jibit with the purchase.
  $invoice->detail([
      // The mobile number of the payer, filled in on the payment page. The `mobile` detail works too.
      'payerMobileNumber' => '09120000000',
      // Only a card of the owner of this mobile number can pay.
      'checkPayerMobileNumber' => true,
      // Only this card can pay. `payerCardNumbers` takes a list of cards instead.
      'payerCardNumber' => '6037990000000000',
      // Only a card of the owner of this national code can pay.
      'payerNationalCode' => '0012345678',
      // Paid on top of the amount, in the currency of the invoice: at most 15% of the amount.
      'wage' => 50,
      // Your id of the payer, at most 50 characters. The mobile number of the payer when missing.
      'userIdentifier' => 'user-12',
      // At most 256 characters. The description of the configuration when missing.
      'description' => 'Order 12',
      // Your own data, which Jibit keeps with the payment.
      'additionalData' => ['orderId' => 12],
      // The terminals to try first, in this order. With `autoSwitching` false, only these.
      'switching' => ['terminalIds' => ['terminal-1', 'terminal-2'], 'autoSwitching' => false],
  ]);
  ```

<div dir="rtl">


#### رویدادها

شما می‌توانید درون برنامه خود دو رویداد را ثبت و ضبط کنید

- **InvoicePurchasedEvent**: هنگامی که یک پرداخت به درستی ثبت شود این رویداد اتفاق می‌افتد.
- **InvoiceVerifiedEvent**: هنگامی که یک پرداخت به درستی وریفای شود این رویداد اتفاق می‌افتد

هر دو رویداد، درایور و صورتحساب مربوطه را به صورت پراپرتی‌های `readonly` در اختیار شما می‌گذارند و رویداد وریفای، رسید پرداخت را هم اضافه می‌کند:

</div>

```php
public function handle(InvoiceVerifiedEvent $event): void
{
    $event->receipt->getReferenceId();
    $event->invoice->getTransactionId();
    $event->driver->getInvoice();
}
```

<div dir="rtl">

هر پرداخت listener های خودش را هم می‌پذیرد: `addPurchaseListener()`، `addPayListener()` و `addVerifyListener()`. این listener ها متعلق به همان پرداختی هستند که به آن اضافه می‌شوند. listener مربوط به pay وقتی اجرا می‌شود که صورتحساب برای پرداخت آماده می‌شود و هیچ رویداد لاراولی آن را پوشش نمی‌دهد:

</div>

```php
Payment::addPayListener(function ($driver, $invoice) {
    // The invoice is about to be paid.
});
```

<div dir="rtl">

#### Laravel Octane

این پکیج هیچ داده‌ای را بین درخواست‌ها نگه نمی‌دارد، بنابراین در [Laravel Octane](https://laravel.com/docs/octane) (Swoole، RoadRunner و FrankenPHP) هم کار می‌کند. هر پرداختی که کانتینر لاراول می‌سازد، اطلاعات بازگشتی درگاه را از درخواست جاری می‌خواند، رویدادهای بالا را اجرا می‌کند و فرم انتقال به درگاه را با blade رندر می‌کند.

هر پرداخت، صورتحسابی را که در حال پرداخت است نگه می‌دارد: از facade استفاده کنید یا پرداخت را همان جایی که لازم دارید از کانتینر بگیرید، اما آن را در یک singleton یا پراپرتی static نگه ندارید.

<a name="local-driver"></a>
## درایور لوکال (Local driver)

درایور `Local` روند پرداخت یک درگاه واقعی را برای استفاده در زمان توسعه شبیه سازی میکند.

شروع روند پرداخت مانند بقیه درایورها است.

</div>

```php
$invoice = (new Invoice)->amount(10000);
return Payment::via('local')->purchase($invoice, function($driver, $transactionId) {
    // a fake transaction ID is generated and returned.
})->pay()->render();
```

<p align="center"><img src="https://github.com/shetabit/multipay/blob/master/resources/images/local-form-fa.png?raw=true"></p>

<div dir="rtl">

بعد از صدا زدن متد `render()` یک فرم `HTML` با دکمه های **پرداخت موفق** و **پرداخت ناموفق** نمایش داده میشود. این دکمه‌ها یک پرداخت موفق یا ناموفق درگاه بانکی واقعی را شبیه سازی میکنند و پس از آن مسیر را به callbackUrl انتقال میدهند.
در هر دو حالت پارامتر `transactionId` به انتهای مسیر callbackUrl اضافه شده و قابل دسترسی است.

بعد از دریافت درخواست callback امکان اعتبارسنجی پرداخت وجود دارد.

</div>

```php
$receipt = Payment::via('local')->verify();
```

<div dir="rtl">

در صورت پرداخت موفق، `$receipt` شامل پارامترهای (ساختگی) زیر خواهد بود:

</div>

```php
[
'orderId' => // fake order number 
'traceNo' => // fake trace number (this should be stored in database)
'referenceNo' => // generated transaction ID in `purchase` method callback
'cardNo' => // fake last four digits of card 
]
```

<div dir="rtl">

در صورتی که پرداخت لغو شود، یک استثنا از نوع `InvalidPaymentException` ایجاد میشود که اعتبارسنجی ناموفق درگاه را شبیه سازی میکند و حاوی پیام لغو تراکنش توسط کاربر است.

تعدادی از امکانات درایور توسط مقدارهایی که به جزئیات (detail) صورتحساب (`Invoice`) داده میشوند، قابل تنظیم است.

- ###### `available parameters` (پارامترهای قابل تنظیم)

</div>

```php
$invoice->detail([
    // setting this value will cause `purchase` method to throw an `PurchaseFailedException` 
    // to simulate when a gateway can not initialize the payment.
        'failedPurchase' => 'custom message to describe the error',

    // Setting this parameter will be shown in payment form.
        'orderId' => 4444,
]);
```

<div dir="rtl">

- ###### `appearance` (ظاهر فرم)

بعضی از مشخصات ظاهری فرم پرداخت از طریق پارامترهای تنظیمات درایور `local` در فایل `config/payment.php` قابل تغییر هستند.

</div>

```php
'local' => [
    // default callback url of the driver
    'callbackUrl' => '/callback',

    // main title of the form
    'title' => 'Test gateway',
  
    // a description to show under the title for more clarification
    'description' => 'This gateway is for using in development environments only.',
  
    // custom label to show as order No.
    'orderLabel' => 'Order No.',
  
    // custom label to show as payable amount
    'amountLabel' => 'Payable amount',
  
    // custom label of successful payment button
    'payButton' => 'Successful Payment',
  
    // custom label of cancel payment button
    'cancelButton' => 'Cancel Payment',
],
```

<div dir="rtl">

## تست‌ها

هر pull request و هر push روی برنچ `master` توسط [GitHub Actions][link-actions] بررسی می‌شود: تست‌ها روی PHP 8.4 و 8.5، روی لاراول ۱۲ و ۱۳ و همچنین با کمترین و بیشترین نسخه‌ی وابستگی‌ها اجرا می‌شوند، استایل کد با PHP_CodeSniffer بررسی می‌شود، کد با PHPStan آنالیز می‌شود و پوشش تست‌ها (code coverage) اندازه‌گیری می‌شود و باید بالای ۹۵ درصد باقی بماند.

در صورتی که PHP و Composer روی سیستم شما نصب است، می‌توانید همین بررسی‌ها را به صورت محلی اجرا کنید:

</div>

```bash
composer install

composer test           # اجرای تست‌ها
composer test-coverage  # اجرای تست‌ها همراه با گزارش پوشش تست
composer check-style    # بررسی استایل کد
composer fix-style      # اصلاح استایل کد در حدی که ممکن باشد
composer analyse        # آنالیز استاتیک کد
composer ci             # اجرای تمام بررسی‌های بالا
```

<div dir="rtl">

اگر ترجیح می‌دهید PHP را روی سیستم خود نصب نکنید، `Dockerfile` و `Makefile` موجود در پکیج همه‌ی این دستورات را داخل یک کانتینر اجرا می‌کنند:

</div>

```bash
make test              # اجرای تست‌ها
make coverage          # اجرای تست‌ها همراه با گزارش پوشش تست
make check-style       # بررسی استایل کد
make fix-style         # اصلاح استایل کد در حدی که ممکن باشد
make analyse           # آنالیز استاتیک کد
make ci                # اجرای تمام بررسی‌های بالا
make shell             # اجرای یک شل داخل کانتینر
make help              # نمایش تمام دستورات موجود
```

<div dir="rtl">

با `make test PHP_VERSION=8.5` می‌توانید نسخه‌ی دیگری از PHP و با `make test-laravel LARAVEL=12` می‌توانید یک نسخه‌ی مشخص از لاراول را تست کنید.

## تغییرات

برای مشاهده آخرین تغییرات انجام شده در پکیج [قسمت تغییرات](CHANGELOG.md) را بررسی کنید.

## مشارکت کننده ها

برای مشاهده لیست مشارکت کننده ها [CONTRIBUTING](CONTRIBUTING.md) and [CONDUCT](CONDUCT.md) را بررسی کنید.

## امنیت

در صورتی که مشکل امنیتی در پکیج پیدا کردید به منظور رفع مشکل با ایمیل khanzadimahdi@gmail.com در ارتباط باشید.

## توسعه دهندگان

- [Mahdi khanzadi][link-author]
- [All Contributors][link-contributors]

## لایسنس

توسعه و تولید تحت لایسنس MIT است. برای اطلاعات بیشتر [فایل لایسنس](LICENSE.md) را مطالعه کنید.

</div>

[ico-version]: https://img.shields.io/packagist/v/shetabit/payment.svg?style=flat-square
[ico-download]: https://img.shields.io/packagist/dt/shetabit/payment.svg?color=%23F18&style=flat-square
[ico-license]: https://img.shields.io/badge/license-MIT-brightgreen.svg?style=flat-square
[ico-tests]: https://img.shields.io/github/actions/workflow/status/shetabit/payment/tests.yml?branch=master&label=Tests&style=flat-square
[ico-code-style]: https://img.shields.io/github/actions/workflow/status/shetabit/payment/code-style.yml?branch=master&label=Code%20Style&style=flat-square
[ico-static-analysis]: https://img.shields.io/github/actions/workflow/status/shetabit/payment/static-analysis.yml?branch=master&label=Static%20Analysis&style=flat-square
[ico-coverage]: https://img.shields.io/codecov/c/github/shetabit/payment/master?label=Coverage&style=flat-square

[link-fa]: README-FA.md
[link-en]: README.md
[link-zh]: README-ZH.md
[link-packagist]: https://packagist.org/packages/shetabit/payment
[link-actions]: https://github.com/shetabit/payment/actions
[link-tests]: https://github.com/shetabit/payment/actions/workflows/tests.yml
[link-code-style]: https://github.com/shetabit/payment/actions/workflows/code-style.yml
[link-static-analysis]: https://github.com/shetabit/payment/actions/workflows/static-analysis.yml
[link-coverage]: https://codecov.io/gh/shetabit/payment
[link-author]: https://github.com/khanzadimahdi
[link-contributors]: ../../contributors
