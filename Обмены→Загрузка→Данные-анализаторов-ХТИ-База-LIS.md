- [Настройки](#настройки)
- [Используемые константы](#используемые-константы)
- [Отчеты](#отчеты)
- [Тестирование](#тестирование)
- [Порядок работы](#порядок-работы)
- [Использование внешней обработки](#использование-внешней-обработки)
- [Обработка ошибок](#обработка-ошибок)
- [Метаданные](#метаданные)
- [Прочая информация](#прочая-информация)

### Настройки
- нет


### Используемые константы
- нет

### Отчеты
- нет

### Тестирование
1. Тестовая база: 
> Srvr="dbs-12.z.lan";Ref="CL_ABC_2021_TEST";
2. Публикация/каталог, Apache 2.4: 
> CL_ABC_2021_TEST

> D:\apach_publications\CL_ABC_2021_TEST\
3. Коллекция в postman: folder **Lis_test**
```bsl
//отправить результат по одному иссл-нию
//post, http://dbs-12.z.lan:80/CL_ABC_2021_TEST/ru_RU/ws/SarmatSVExchange
//авторизация базовая, softbal, пароль ...
```
//body
```xml
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <Download xmlns="http://Apps-10/ws/SarmatSVExchange/Exchange">
      <IncomingData>{"date":"12:51:22 30.01.2026","probeNumber":"780000964109","substanceResults":[{"substance":"PCP","conclusion":"1"}]}</IncomingData>
    </Download>
  </soap:Body>
</soap:Envelope>
```
//ответ
```xml
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
    <soap:Body>
        <m:DownloadResponse xmlns:m="http://Apps-10/ws/SarmatSVExchange/Exchange">
            <m:return xmlns:xs="http://www.w3.org/2001/XMLSchema"
					xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">{"КодСостояния":"200","Описание":"OK. Thank you. I'm waiting for the next batch."}</m:return>
        </m:DownloadResponse>
    </soap:Body>
</soap:Envelope>
```
### Порядок работы
0. Информация отправляется из анализатора в веб-сервис 1С
1. Рабочая база (прод): 
> Srvr="dbs-08.z.lan";Ref="LIS";
2. Публикация/каталог, Apache 2.4: 
> lis

> C:\Web_services\
3. Коллекция в postman: folder **Lis**
```bsl
//отправить результат по одному иссл-нию
//post, http://172.30.14.240:8080/lis/ru_RU/ws/SarmatSVExchange
//авторизация базовая, softbal, пароль ...
```
//body
```xml
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <Download xmlns="http://Apps-10/ws/SarmatSVExchange/Exchange">
      <IncomingData>{"date":"12:51:22 30.01.2026","probeNumber":"780000964109","substanceResults":[{"substance":"PCP","conclusion":"1"}]}</IncomingData>
    </Download>
  </soap:Body>
</soap:Envelope>
```
//ответ
```xml
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
    <soap:Body>
        <m:DownloadResponse xmlns:m="http://Apps-10/ws/SarmatSVExchange/Exchange">
            <m:return xmlns:xs="http://www.w3.org/2001/XMLSchema"
					xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">{"КодСостояния":"200","Описание":"OK. Thank you. I'm waiting for the next batch."}</m:return>
        </m:DownloadResponse>
    </soap:Body>
</soap:Envelope>
```
### Использование внешней обработки
- нет

### Обработка ошибок
- нет 

### Метаданные
- Веб-сервис *SarmatSVExchange*
  - метод *Download*
### Прочая информация
- Рабочая база *Srvr="dbs-08.z.lan";Ref="LIS";* опубликована на апаче, который запущен на *http://apps-10.z.lan:8080*
