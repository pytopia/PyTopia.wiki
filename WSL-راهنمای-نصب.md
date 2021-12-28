<div dir=rtl>

## راهنمای نصب WSL

## Windows Subsystem For Linux (WSL) چه هست ؟
Windows Subsystem for Linux (WSL) یکی از قابلیت های سیستم عامل ویندوز است که به شما این امکان را می دهد که در کنار دسکتاپ و برنامه های ویندوز خود  مستقیما امکان اجرای یک فایل سیستم لینوکسی به همراه ابزارهای خط فرمان و برنامه های گرافیکی آن را داشته باشید.

## چرا باید از WSL استفاده کنم؟
بسیاری از دستگاه هایی که در طول روز  با آن ها سر و کار داریم از سیستم عامل ویندوز استفاده می کنند بعلاوه بسیاری از نرم افزار های تخصصی نسخه های ویندوزی دارند اما نسخه های لینوکسی آن ها موجود نیست. از سوی دیگر جا به جا شدن مداوم بین لینوکس و ویندوز برای کاربر ویندوز در حالت بوت دوگانه بسیار پر زحمت و آزاردهنده است . واما برخلاف ماشین های مجازی WSL منابع کمتری را مصرف می کند و سرعت اجرای آن به مراتب بیشتر از ماشین مجازی است.
از آنجایی که استفاده از لینوکس در پروژه های علوم داده ضروری است WSL نسخه 2 یک راه حل مناسب به نظر می رسد.

## چگونه WSL را نصب کنم؟
برای استفاده از WSL شما باید از نسخه 64 بیتی ویندوز 10 استفاده کنید و ویندوز خود را به روز کنید:
* برای سیستم های X64: نسخه 1903 یا بالاتر، با ساخت 18362 یا بالاتر.
* برای سیستم های ARM64: نسخه 2004 یا بالاتر، با ساخت 19041 یا بالاتر.

### قدم اول: قابلیت "Windows Subsystem for Linux" را در ویندوز فعال کنید:
یک پاورشل را به حالت مدیر سیستم باز کنید و دستورات زیر را وارد کنید:

<div dir=ltr>

```PowerShell
Enable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform -norestart
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all
```
</div>

![powershell_virtualization_wsl2](https://user-images.githubusercontent.com/82142947/147591603-bbfc4fe5-c44b-4e5e-8259-1bcaadfdcc28.jpg)

**اطمینان حاصل کنید که قابلیت مجازی سازی دستگاه شما در BIOS فعال است.** 

### قدم دوم: WSL 2  را به عنوان نسخه پیش فرض تنظیم کنید.
یک پاورشل را به حالت مدیر سیستم باز کنید و با اجرای دستور زیر به ویندوز اطلاع دهید که از این پس نسخه پیش فرض WSL هایی که بر روی سیستم نصب خواهند شد WSL 2 خواهد بود

<div dir=ltr>

```PowerShell
wsl --set-default-version 2
```

</div>

### قدم سوم: WSL را نصب کنید
* شما می توانید به راحتی با جست و جوی عبارت **Ubuntu 20.04 LTS**  در مایکروسافت استور آن را دانلود و نصب کنید 

![ubuntu_microsoft_stroe](https://user-images.githubusercontent.com/82142947/147591567-bf93d0d4-2813-40b4-ac52-6b1931949815.jpg)


* یا آن را به صورت دستی از طریق [این لینک](https://docs.microsoft.com/en-us/windows/wsl/install-manual) دانلود و نصب کنید. 

![ubuntu_install_manually](https://user-images.githubusercontent.com/82142947/147591732-ca318bb5-ebbf-46d0-8d0a-12af3c4225ee.jpg)

### قدم چهارم: نام کاربری و رمزعبور را تعیین کنید
نام کاربری و رمز عبور WSL را تعیین و آن را حتما به خاطر بسپارید.
 در هنگام وارد کردن رمز عبور علامت  ستاره ای (*) که به طور معمول در سایر مکان ها نمایانگر ورود حروف رمز هستند نمایش داده نمی شود ، اما دقت داشته باشید که رمز شما به درستی توسط WSL دریافت می شود.

![wsl_set_pswd](https://user-images.githubusercontent.com/82142947/147591786-66eb088c-133e-42ef-a72a-fe6eaf5afc22.jpg)

### قدم پنجم 
WSL شما آماده بهره برداری است !
یک قدم اختیاری دیگر هم باقی مانده که توصیه می کنم انجام دهید.
نرم افزار  **Windows Terminal** را نصب کنید تا بتوانید زبانه ها متعددی در هر پنجره داشته باشید بر روی پس زمینه ،رنگ ها و فونت ها  کنترل بیشتری داشته باشید.

شما می توانید ویندوز ترمینال را به راحتی از مایکروسافت استور دانلود کنید و یا به صورت دستی آن را از [این مخزن](https://github.com/microsoft/terminal/releases) دانلود کنید:

[Microsoft.WindowsTerminal_1.11.3471.0_8wekyb3d8bbwe.msixbundle](https://github.com/microsoft/terminal/releases/download/v1.11.3471.0/Microsoft.WindowsTerminal_1.11.3471.0_8wekyb3d8bbwe.msixbundle)

![wsl_windows_terminal](https://user-images.githubusercontent.com/82142947/147591825-d81a3b5d-c611-4a40-b7a5-c492e67e62b2.jpg)

## چطور WSL را پاک کنم؟
* یک پاورشل را به حالت مدیر سیستم باز کنید و دستور زیر را وارد کنید:

<div dir=ltr>

```PowerShell
wsl --unregister Ubuntu-20.04
```
</div>

* قدم دوم : وارد **Settings** شوید و سپس از قسمت **Ubuntu 20.04** ، **Add or Remove Programs**  را پاک کنید.


</div>
