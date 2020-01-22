# Selamat datang di Artikel mengenai Robot Framework

**Cara Instalasi Robot Framework**

Untuk memulai menggunakan Robot Framework, pertama kita harus melakukan Instalasi.

Sebelumnya kita akan melakukan pengecekan apakah Python atau Robot Framework sudah terinstall.

**Pengecekan ulang**

Pengecekan jika Python sudah terinstall
> python --version

> pip --version

Pengecekan jika Robot Framework sudah terinstal : 
Check if Robot Framework is already installed
> robot --version

Untuk windows :
> robot --version

Instalasi untuk pengguna windows :

* Download Python for Windows
https://www.python.org/downloads/windows/

* Setelah download file python for windows, lakukan instalasi ( run file yang sudah terdownload )
Selanjutnya cari letak instalasi dari Python tersebut.

* Selanjutnya cari letak instalasi dari Python tersebut.
contoh : 
![letak instalasi ](https://github.com/sqaaffixabidita/robotframewok/blob/master/picture/Letak%20instalasi.PNG)

* Lakukan setup pada environment variable - path.
contoh : 
![setting variable](https://github.com/sqaaffixabidita/robotframewok/blob/master/picture/setting%20env%20variable.PNG)

* Kemudian cek pada cmd, Apakah python sudah terinstall dan dapat di panggil melalui terminal?
contoh : 
![cek versi python](https://github.com/sqaaffixabidita/robotframewok/blob/master/picture/Cek%20versi.PNG)

* Instalasi Robot Framework melalui pip
![instalasi pip](https://github.com/sqaaffixabidita/robotframewok/blob/master/picture/pip.PNG)
> pip install robotframework

* Lakukan setup lagi pada environment variable - path
contoh : 
![robot path](https://github.com/sqaaffixabidita/robotframewok/blob/master/picture/robot.PNG)

* Cek instalasi robot melakui cmd
contoh : 
![Robot cek](https://github.com/sqaaffixabidita/robotframewok/blob/master/picture/robot%20cek.PNG)

* Setelah semua selesai, selanjutnya kita akan melakukan setup pada IDE. 
* IDE yang akan kita pakai adalah eclipse.
Download eclipse :
https://www.eclipse.org/downloads/
* Install Eclipse.
* Install Robot editor pada eclipse - menu - Help - Eclipse Marketplace
![Install Red](https://github.com/sqaaffixabidita/robotframewok/blob/master/picture/Install%20Red.PNG)
* Download webdriver selenium dan letakan pada root instalasi python
https://www.seleniumhq.org/download/
* ![webdriver site](https://github.com/sqaaffixabidita/robotframewok/blob/master/picture/webdriver.PNG)
-- Letak webdriver --
contoh : 
![letak webdriver](https://github.com/sqaaffixabidita/robotframewok/blob/master/picture/letak%20webdriver.PNG)
* Install Selenium library pada Eclipse
Rekomendasi penginstalan menggunakan pip : 
> pip install --upgrade robotframework-seleniumlibrary