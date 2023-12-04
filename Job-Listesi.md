![parameters](https://github.com/saitorhan/ABAPRapor/assets/6633924/c8fe8006-78e7-43fb-8309-870d38541d89)

SAP sistemimizde job sayıları arttıkça bunun takibi zorlaşmaktadır. Repoda yer alan [jobList.abap](https://github.com/saitorhan/ABAPRapor/blob/main/jobList.abap) raporundan faydalanarak aşağıdaki formatta bir rapor elde edebilirsiniz.

![list](https://github.com/saitorhan/ABAPRapor/assets/6633924/01c56044-47e8-493c-834d-129402e219fa)

### Parametre Listesi:

* Job name: Job ismini temsil eder
* Rept Name: Jobın bağlı olduğu rapor adını temsil eder
* İşlem Kodu: Jobın bağlı olduğu raporu çalıştıran işlem kodu ile rapor sorgulanabilir. Bu parametre kullanıldığında işlem koduna bağlı raporlar **Rept name** parametresine eklenerek sorgu çalışır.
* Job schedular: Jobı oluşturan kullanıcı
* Backgroung User: Jobın çalıştırılmasında yetkisinin kullanıldığı kullanıcı

Listeye gelen job listesi sadece durumu release olan ve çalışma zamanını bekleyen joblardır. Rapor sonucunda görünen zamanlar da önümüzdeki ilk çalışma zamnını ifade eder.

Raporda yer alan Step no kolonu da bir job içerisinde birden fazla adım olması durumunda adım numarasını ifade eder.

### Bu Sayfaya Özel Udemy İndirim Kuponları
* SAP ABAP eğitimime indirimli kaydolmak için aşağıdaki linki kullanabilirsiniz:
> https://www.udemy.com/course/sapabapprogramlama/?couponCode=GITHUBOZEL

* SAP BASIS eğitimime indirimli kaydolmak için aşağıdaki linki kullanabilirsiniz.
> https://www.udemy.com/course/sap-basis-egitimi/?couponCode=GITHUBOZEL
