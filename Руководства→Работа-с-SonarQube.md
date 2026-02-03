- сервер SonarQube запускается на сервере temp-srv
- убедитесь, что запущен сервис PostgreSQL
- в консоли выполняем 
```
cd C:\sonarqube\bin\windows-x86-64
.\startsonar.bat 
```
- ждем минуты 3
- Если запуск успешный, то увидим последнюю строку типа 
```
2025.11.19 10:05:50 INFO  app[][o.s.a.SchedulerImpl] SonarQube is operational
```
- После успешного запуска доступен http://localhost:9000/
- Доступна админка 
- Токен:sqa_fc7d3ba686eb61a5de17b9620442118e0365c63a
#### Загрузка конфигурации 1С
- Подготовить файлы из 1С через Конфигуратор→Конфигурация→"Выгрузить конфигурацию в файлы" 
- Разместить в каталоге проекта, к примеру, C:\sonarqube\project1c\src
- Если файлы есть на git, то пропускаем два пункта выше, делаем так git clone url_моего_проекта_на_git /C:/sonarqube/project1c/src

#### Запуск анализа проекта
```
//Редактируем , если нужно, файл .../project1c/sonar-project.properties, только латиницей, 
или кириллицей, но в уникоде, типа: sonar.projectName=\u041C\u043E\u0439\u041B\u0443\u0447\u0448\u0438\u0439\u041F\u0440\u043E\u0435\u043A\u0442
Для кодировки кириллицы используем сервис https://www.online-toolz.com/tools/text-unicode-entities-convertor.php. После кодировки нужно будет заменить символы % на \.
sonar.projectKey - ключ проекта
sonar.projectName - имя проекта
sonar.projectVersion - версию проекта

# относительный или абсолютный путь к каталогу с исходными кодом - ЭТО ВАЖНО, каждому проекту свой путь , к примеру, **C:\sonarqube\project1c\srclisext1**
sonar.sources=srclisext1
```
- Запускаем анализ проекта через скрипт project1c/check.bat
```
cd C:\sonarqube\bin\windows-x86-64
.\startsonar.bat

Получаем строки типа
15:27:29.673 INFO  Analysis total time: 9:50.869 s
15:27:29.678 INFO  SonarScanner Engine completed successfully
15:27:30.442 INFO  EXECUTION SUCCESS
15:27:30.449 INFO  Total time: 10:07.814s
```
#### Анализ
>Security-Ошибки,
>Reliability-Уязвимости,
>Maintainability- ДефентыКода,
>Hotspots - Покрытие(горячие точки)
>Duplications - Дублирование,%

### Настройки, доступ
#### PostgreSQL
>sonar.jdbc.url=jdbc:postgresql://localhost:5432/sonarqube
>sonar.jdbc.username=postgres
>sonar.jdbc.password=12sql34

#### Веб-сервер
>sonar.web.host=127.0.0.1
>sonar.web.port=9000

#### http://localhost:9000
>admin
>admin

>новый пароль
>Sonarqube#25