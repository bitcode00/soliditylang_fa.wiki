<div lang='fa' dir='rtl'>

## NatSpec فرمت
قراردادهای سالیدتی می‌توانند از فرم خاصی از نظرات، برای تهیه مستنداتی غنی برای توابع، متغیرهای برگشتی و موارد دیگر استفاده کنند. این فرم خاص Ethereum Natural Language Specification Format یا به اختصار **NatSpec** نامگذاری شده است.

| توجه داشته باشید | 
| ------------- | 
|   NatSpec از Doxygen الهام گرفته شده است. آنچنان که از نظرات و برچسب‌های سبک Doxygen استفاده می‌کند، اما قصد حفظ سازگاری دقیق با Doxygen وجود ندارد. لطفاً برچسب‌های پشتیبانی شده در زیر را به دقت بررسی کنید.   


این مستندات به پیام‌های متمرکز بر توسعه دهنده(developer-focused)  و پیام‌های کاربر نهایی(end-user-facing) تقسیم بندی می‌شوند. این پیام‌ها ممکن است در زمانی که با قرارداد تعامل دارند (به عنوان مثال امضا کردن یک تراکنش) به کاربر نهایی (انسان) نشان داده شود.
توصیه می‌شود که قراردادهای سالیدیتی با استفاده از NatSpec برای همه رابط‌های عمومی (همه موارد در ABI) به طور کامل شرح داده شوند.

NatSpec شامل قالب بندی برای نظراتی است که نویسنده قرارداد هوشمند از آنها استفاده می‌کند و توسط کامپایلر سالیدتی قابل درک است. همچنین جزئیات زیر، خروجی کامپایلر سالیدتی است که این نظرات را  به حالت فرمت ماشین‌خوان(machine-readable) استخراج می‌کند.

NatSpec همچنین ممکن است حاوی حاشیه نویسی باشد که توسط ابزارهای شخص ثالث استفاده می‌شود. این موارد به احتمال زیاد از طریق @custom:<name> tag محقق می‌شوند، و یک مورد خوب استفاده از آن، در ابزارهای تجزیه و تحلیل و تأیید کننده است.

### مثال‌های اسناد 

مستندات در بالای هر قرارداد، رابط، تابع و رویداد با استفاده از قالب علامت گذاری Doxygen وارد می‌شوند. یک متغیر حالت عمومی(public state variable) برای اهداف NatSpec معادل یک تابع است.

*	برای سالیدتی می‌توانید از `///` برای نظرات یک یا چند خطی استفاده کنید، یا `/**`  و با `*/` پایان می‌یابد.

*	برای Vyper، از `"""` تورفته(indented) در محتوای داخلی با نظرات خالی(bare comments) استفاده کنید. به اسناد Vyper مراجعه کنید. مثال زیر یک قرارداد و تابع را با استفاده از همه برچسب‌های موجود نشان می‌دهد.

| توجه داشته باشید | 
| ------------- | 
|     کامپایلر سالیدیتی تنها در صورت خارجی یا عمومی بودن، برچسب گذاری را تفسیر می‌کند. شما می‌توانید از نظرات مشابه برای توابعی داخلی و خصوصی خود استفاده کنید، اما تجزیه و تحلیل نمی‌شود.
 




</div>

``` solidity
// SPDX-License-Identifier: GPL-3.0
pragma solidity >=0.8.2 < 0.9.0;

/// @title A simulator for trees
/// @author Larry A. Gardner
/// @notice You can use this contract for only the most basic simulation
/// @dev All function calls are currently implemented without side effects
/// @custom:experimental This is an experimental contract.
contract Tree {
    /// @notice Calculate tree age in years, rounded up, for live trees
    /// @dev The Alexandr N. Tetearing algorithm could increase precision
    /// @param rings The number of rings from dendrochronological sample
    /// @return Age in years, rounded up for partial years
    function age(uint256 rings) external virtual pure returns (uint256) {
        return rings + 1;
    }

    /// @notice Returns the amount of leaves the tree has.
    /// @dev Returns only a fixed number.
    function leaves() external virtual pure returns(uint256) {
        return 2;
    }
}

contract Plant {
    function leaves() external virtual pure returns(uint256) {
        return 3;
    }
}

contract KumquatTree is Tree, Plant {
    function age(uint256 rings) external override pure returns (uint256) {
        return rings + 2;
    }

    /// Return the amount of leaves that this specific kind of tree has
    /// @inheritdoc Tree
    function leaves() external override(Tree, Plant) pure returns(uint256) {
        return 3;
    }
}
```

<div lang='fa' dir='rtl'>

### برچسب‌ها Tags 

همه برچسب ها اختیاری هستند. جدول زیر هدف هر برچسب NatSpec و محل استفاده از آن را توضیح می‌دهد. به عنوان یک مورد خاص، اگر از هیچ برچسبی استفاده نشود، کامپایلر سالیدیتی کامنت /// یا **/  را به همان روشی که با @notice برچسب گذاری شده تفسیر می‌کند.

|  برچسب |   | نوشتار  |
------- | --------- | ----
|  @title | عنوانی که باید قرارداد / رابط کاربری را توصیف کند  | contract, library, interface  |
| @author  | نام نویسنده  |  contract, library, interface |
| @notice  |  برای کاربر نهایی توضیح دهید که این کار چه کاری انجام می‌دهد |  contract, library, interface, function, public state variable, event |
| @dev  |  هر جزئیات اضافی‌ای را برای توسعه دهندگان توضیح دهید |  contract, library, interface, function, state variable, event |
|  @param  | یک پارامتر را دقیقاً مانند Doxygen مستند می‌کند(باید با نام پارامتر دنبال شود)  |  function, event |
|  @return  | متغیرهای بازگشت تابع قرارداد را مستند می‌کند  |  function, public state variable |
|  @inheritdoc | همه برچسب های از دست رفته را از تابع پایه(base function) کپی می‌کند (باید نام قرارداد را دنبال کنید)  | function, public state variable  |
| @custom:...  |  برچسب سفارشی(Custom tag)، معناشناسی(semantics) توسط برنامه تعریف شده است |  همه جا |

اگر تابع شما چندین مقدار را برمی گرداند، مانند `(int quotient, int remainder)` بعد از چندین دستور `@return` در همان فرمت `@param` استفاده کنید.

تگ های سفارشی با `@custom:` شروع می شوند و باید با یک یا چند حرف کوچک یا خط تیره دنبال شوند. با این حال نمی تواند با خط فاصله شروع شود. آنها می توانند در همه جا استفاده شوند و بخشی از اسناد توسعه دهنده هستند.

### اصطلاحات پویا Dynamic expressions 
کامپایلر سالیدیتی از طریق اسناد NatSpec از کد منبع سالیدیتی شما به خروجی JSON منتقل می‌شود که در این راهنما توضیح داده شده است. مصرف کننده این خروجی JSON، به عنوان مثال نرم افزار مشتری کاربر نهایی (end-user)، ممکن است این را مستقیماً به کاربر نهایی(end-user) ارائه دهد یا ممکن است مقداری پیش پردازش(pre-processing) را اعمال کند.
به عنوان مثال، برخی از نرم افزارهای مشتری اینگونه رندر خواهند کرد:


</div>

``` solidity
/// @notice This function will multiply `a` by 7

```
<div lang='fa' dir='rtl'>

به کاربر نهایی به عنوان:
</div>

``` solidity
This function will multiply 10 by 7
```
<div lang='fa' dir='rtl'>

اگر یک تابع فراخوانی شود و ورودی a مقدار 10 را به خود اختصاص دهد.
تعیین این عبارات پویا خارج از محدوده مستندات سالیدیتی  است و شما می‌توانید در the radspec project بیشتر بخوانید.
#### متن‌های ارثبری شده Inheritance Notes 
توابع بدون NatSpec به طور خودکار مستندات تابع پایه خود را به ارث می‌برند. استثنا در این موارد:

*	وقتی نام پارامترها متفاوت باشد.
*	هنگامی‌که بیش از یک تابع پایه وجود دارد.
*	وقتی یک برچسب `@inheritdoc` صریح وجود دارد که مشخص می‌کند کدام قرارداد باید برای به ارث بردن استفاده شود.
### Documentation Output 
هنگامی‌که توسط کامپایلر تجزیه می‌شود، اسنادی مانند یکی از مثال های بالا دو فایل مختلف JSON تولید می‌کند. قرار است یکی هنگام استفاده از یک تابع، توسط کاربر نهایی به عنوان یک اخطار مصرف شود و دیگری توسط توسعه دهنده مورد استفاده قرار گیرد.
اگر قرارداد فوق به عنوان `ex1.sol` ذخیره شده است، می‌توانید اسناد را با استفاده از این موارد ایجاد کنید:
و خروجی زیر است.
`solc --userdoc --devdoc ex1.sol`

| توجه داشته باشید | 
| ------------- | 
|       با شروع سالیدیتی نسخه 0.6.11، خروجی NatSpec همچنین شامل یک version و یک فیلد kind است. در حال حاضر version روی 1 تنظیم شده است و kind آن باید یکی از user یا dev باشد. در آینده این امکان وجود دارد که نسخه های جدید معرفی شوند، که نسخه های قدیمی را مستهلاک می‌کند.


#### مستندات کاربر User Documentation 
مستندات فوق، فایل JSON مستندات کاربری زیر را به عنوان خروجی تولید می‌کند:

</div>

``` solidity
{
  "version" : 1,
  "kind" : "user",
  "methods" :
  {
    "age(uint256)" :
    {
      "notice" : "Calculate tree age in years, rounded up, for live trees"
    }
  },
  "notice" : "You can use this contract for only the most basic simulation"
}
```

<div lang='fa' dir='rtl'>

توجه داشته باشید که کلیدی برای یافتن متدها امضای متعارف تابع است که در Contract ABI تعریف شده است و نه به سادگی نام تابع.
#### مستندات توسعه دهنده Developer Documentation 
جدا از پرونده مستندات کاربر، یک فایل JSON مستندات توسعه دهنده نیز باید تولید شود و باید به این شکل باشد:

</div>

``` solidity
{ 
"version" : 1, 
"kind" : "dev", 
"author" : "Larry A. Gardner", 
"details" : "All function calls are currently implemented without side effects", "custom:experimental" : "This is an experimental contract.", 
"methods" : 
{ 
"age(uint256)" : 
{ 
"details" : "The Alexandr N. Tetearing algorithm could increase precision", "params" : 
{ 
"rings" : "The number of rings from dendrochronological sample" 
}, 
"return" : "age in years, rounded up for partial years" 
}

}, 
"title" : "A simulator for trees" 
}

```
