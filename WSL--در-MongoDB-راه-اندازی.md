<div dir=rtl>

## مونگو دی بی چه هست ؟
مانگودی‌بی یک پایگاه داده‌های سند-گرای متن‌باز، کارا، مقیاس‌پذیر، بدون نیاز به طرح‌بندی اولیه نوشته شده در زبان برنامه‌نویسی سی++ است.
هدف مانگودی‌بی پرکردن فاصلهٔ ذخیره‌بندی‌های کلید/مقداری که سریع و مقیاس پذیر هستند و سامانه‌های سنتی مدیریت پایگاه داده رابطه‌ای که درخواست‌های غنی و عملکرد عمیقی دارند— بوده‌است. مانگودی‌بی برای رفع مشکلاتی طراحی شده که با پایگاه داده‌های رابطه‌ای به سادگی رفع نمی‌شوند؛ برای مثال اگر پایگاه داده کارسازهای زیادی را دربرگیرد.
مانگودی‌بی به جای اینک همانند پایگاه‌های داده‌های رابطه‌ای کلاسیک داده‌ها را در جداول ذخیره کند، داده‌های ساختاریافته را در اسنادی با قالبی شبیه به جی‌سون (مانگودی‌بی این قالب را بی‌سون(BSON) می‌نامد) ذخیره‌سازی می‌کند، و بدین ترتیب یکپارچه‌سازی داده‌ها را در برخی اقسام برنامه‌های کاربردی آسان‌تر و سریع‌تر می‌کند. 

## چگونه مونگو دی بی را نصب کنم؟
نصب MongoDB بر روی WSL با استفاده از سند اصلی سایت سازنده ناخوشایند و ناکارامد است، بنابراین توصیه می کنیم از روش های زیر استفاده کنید:

Mongo DB به دو صورت قابل استفاده است. 

1. MongoDB را روی WSL نصب کنید و از طریق 127.0.0.1:27017 به آن متصل شوید.
2. MongoDB را روی ویندوز نصب کنید و آن را برای استفاده از آیپی WSL پیکربندی کنید. 

## نصب مونگو دی بی بر روی  WSL :

### قدم صفر : نصب های قبلی مونگو را از روی WSL پاک کنید:

اگر قبلاً MongoDB را به طور ناموفق بر روی WSL نصب کرده اید، آن را حذف کنید. 

<div dir=ltr>

```bash
sudo rm -rf /etc/apt/sources.list.d/mongo* 
```
</div>

<div dir=ltr>

```bash
sudo apt purge mongodb-database-tools mongodb-mongosh mongodb-org* -y
```
</div>

### قدم اول : کلید MongoDB GPG 
کلید GPG عمومی MongoDB را از آن دریافت کنید 

<div dir=ltr>

```bash
wget -qO - https://www.mongodb.org/static/pgp/server-5.0.asc | sudo apt-key add -
```
</div>

فرآیند فوق می بایست با نتیجه OK خاتمه یابد.

### قدم دوم : فایل لیست مونگو را که مختص ورژن اوبونتو شما است را ایجاد کنید: 

* اوبونتو 20.04 : 

<div dir=ltr>

```bash
echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu focal/mongodb-org/5.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-5.0.list
```
</div>

* اوبونتو 18.04 : 

<div dir=ltr>

```bash
echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu bionic/mongodb-org/5.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-5.0.list
```
</div>

### قدم سوم : پایگاه داده بسته های محلی را مجدد بارگیری کنید:

<div dir=ltr>

```bash
sudo apt-get update -y
```
</div>

### قدم چهارم: مونگو دی بی را نصب کنید

<div dir=ltr>

```bash
sudo apt install -y mongodb-org
```
</div>

### قدم پنجم: به ترتیب دستورات زیر را برای اصلاح برخی تنظیمات وارد کنید: 

<div dir=ltr>

```bash
sudo rm -f /etc/init/mongodb.conf
```
```bash
sudo rm -f /etc/init/mongod
```
```bash
sudo curl --http1.1 https://raw.githubusercontent.com/mongodb/mongo/master/debian/init.d --output /etc/init.d/mongod
```
```bash
sudo chmod 755 /etc/init.d/mongod
```
```bash
sudo mkdir -p /data/db
```
```bash
sudo chown -R mongodb:mongodb /data/db
```
</div>

***
نصب مونگو کامل شد، اکنون می توانید با استفاده از دستورات زیر از سرویس مونگو استفاده کنید: 

<div dir=ltr>

```bash
sudo service mongod start
```
```bash
sudo service mongod stop
```
</div>

همچنین می توانید از افزونه "MongoDB for VS Code" در "VScode" برای اتصال و نمایش بهتر پایگاه داده Mongo استفاده کنید.  
![photo_2021-12-29_15-13-29](https://user-images.githubusercontent.com/82142947/147658901-0840c023-b029-4637-963e-228d39ae86aa.jpg)

## نصب مونگو دی بی در ویندوز :

### قدم اول: نصب MongoDB Community Server 
 نسخه ی [MongoDB Community Server](https://www.mongodb.com/try/download/community) رو  از طریق این لینک دانلود کنید
در هنگام نصب تیک نصب MongoDB Compass رو هم بزنید و نصب روی حالت Network Service انجام بدهید


### Step 2 : MongoDB Shell را نصب کنید
نسخه ی ویندوز [MongoDB Shell](https://www.mongodb.com/try/download/shell) رو هم از طریق این لینک دانلود و  نصب کنید.

### قدم سوم : اجازه ی write را به  mongod.cfg اضافه کنید
بر روی فایل 
```C:\Program Files\MongoDB\Server\5.0\bin\mongod.cfg```
کلیک سمت راست کنید و Properties را باز کنید. از تب Security بر روی Edit کلیک کنید سپس از صفحه باز شده گزینه USERS را انتخاب کنید و تیک Write را بزنید و تنظیمات را ذخیره کنید. 

![image](https://user-images.githubusercontent.com/82142947/147660871-01700f10-efb6-4cdf-b43e-a4e6f4cb5741.png)

### قدم چهارم : تنظیمات MongoDB در فایروال
از منوی استارت Firewall and Network Protecrion رو انتخاب کنید سپس گزینه ی Allow an app through firewall رو انتخاب کنید بر روی دکمه ی change setting کلیک کنید تا بتونید تغییرات رو اعمال کنید. سپس گزینه ی Allow another App رو انتخاب کنید و فایل 
```C:\Program Files\MongoDB\Server\5.0\bin\mongod.exe```
رو به لیست اضافه کنید و هر دو تیک public و private رو براش انتخاب کنید سپس تنظیمات رو با فشار دادن دکمه OK ذخیره کنید.

![image](https://user-images.githubusercontent.com/82142947/147661344-aea0dc34-75ff-4b58-9947-c662a23882eb.png)

### مرحله پنجم : اسکریپت جستجوگر مونگو را بسازید:
دستورات زیر را به صورت یکجا در ترمینال وارد کنید تا فایل ~/findmongo ساخته شود. 

<div dir=ltr>

```bash
echo 'echo "Mongo Bash Script"
cd /mnt/c/Program\ Files/MongoDB/Server
cd $(ls -d */|head -n 1)
cd bin
export MONGO_HOST=$(cat /etc/resolv.conf | grep nameserver | sed "s/nameserver\ //")
sudo cp mongod.cfg ~/.mongod_temp.cfg
sed  -i "s/[0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}/$MONGO_HOST/" ~/.mongod_temp.cfg
sudo cat ~/.mongod_temp.cfg > mongod.cfg
echo "host: $MONGO_HOST  port:27017"
cd' > ~/findmongo
```
</div>

### مرحله ششم: findmongo را اجرا کنید:
دستور زیر را وارد کنید تا تنظیمات مربوط به mongo انجام شود و آیپی و پورت اتصال به مونگو نمایش داده شود:

<div dir=ltr>

```bash
source ~/findmongo
```
</div>

![image](https://user-images.githubusercontent.com/82142947/147662352-b21519f7-bd11-4e49-b366-8166fc1e5816.png)

### قدم هفتم : سرویس سرور مونگو دی بی را در ویندوز اجرا کنید:
حالا برای بررسی وضعیت اجرای سرویس mongo از منوی استارت Services رو باز می کنیم از لیست باز شده Status مونگو MongoDB Servers رو چک می کنیم در هنگامی که می خوایم از مونگو استفاده کنیم باید وضعیت مونگو به حالت Runnig باشه از اونجایی که یه سری تغییرات رو اعمال کردیم یکبار سرویس مونگو رو stop و مجدد start می کنیم تا مجددا به حالت runnig در بیاد.

![image](https://user-images.githubusercontent.com/82142947/147662695-5b6301ab-f832-4655-be8a-dae8e9dfd71c.png) 

### قدم هشتم : استفاده از مونگو دی بی
ا استفاده از آی پی  و پورتی که در مرحله 6 بدست آوردید  از دیتابیس مونگو استفاده کنید: 

<div dir=ltr>

```python
# Python code
import pymongo
client = pymongo.MongoClient(host="172.27.0.1", port=27017)
```
</div>

برای اینکه هر بار که سیستم را ری استارت می کنیم نیازی نباشد که آیپی را به صورت دستی وارد کنیم می توانیم از متغییر محیطی ```MONGO_HOST$``` استفاده کنیم:

<div dir=ltr>

```python
import os
import pymongo

client = pymongo.MongoClient(
             host=os.environ['MONGO_HOST'],
             port=27017
         )
```
</div>

همچنین برای مانیتور کردن وضعیت دیتابیس می تونید هم از افزونه ی MongoDB for VScode استفاده کنید و هم از نرم افزار MongoDB Compass که به صورت پیشفرض در هنگام نصب مونگو نصب شد استفاده کنید

![image](https://user-images.githubusercontent.com/82142947/147663415-e096eaec-c24e-458e-803a-d6b85c5413d4.png)

***
نکته مهم:
هر بار که سیستم ری استارت می شود لازم است که مرحله 6 و 7 تکرار شود:
یعنی دستور زیر را در ترمینال اجرا کنید آیپی و پورت را به خاطر بسپارید:
<div dir=ltr>

```bash
source ~/findmongo
```
</div>

و MongoDB Server را از طریق اپ Services ری استارت کنید.

</div>
