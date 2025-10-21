# Настройка проекта

## 1. Автоматическая настройка

Проект использует WebDriverManager для автоматической загрузки ChromeDriver. Никаких дополнительных настроек не требуется!

## 2. Запуск тестов

### Через командную строку:
```bash
cd pr5
mvn clean test
```

### Через IDE:
1. Откройте папку `pr5` в IntelliJ IDEA
2. Дождитесь загрузки Maven зависимостей
3. Запустите тесты через TestNG

## 3. Требования

- Java 17+
- Maven 3.6+
- Chrome браузер (любая версия)
- Интернет соединение (для загрузки ChromeDriver)

## 4. Структура проекта

```
pr5/
├── pom.xml                    # Maven конфигурация
├── SETUP.md                   # Инструкции
├── src/test/java/
│   ├── BaseTest.java          # Базовый тестовый класс
│   ├── BasePage.java          # Базовый класс страницы
│   ├── pages/                 # Page Objects
│   │   ├── TextBoxPage.java
│   │   ├── ButtonsPage.java
│   │   ├── UploadDownloadPage.java
│   │   ├── AlertsPage.java
│   │   └── WindowsPage.java
│   └── tests/                 # Тестовые классы
│       ├── TextBoxTest.java
│       ├── ButtonsTest.java
│       ├── UploadDownloadTest.java
│       ├── AlertsTest.java
│       └── WindowsTest.java
└── src/test/resources/
    └── testng.xml             # Конфигурация TestNG
```

## 5. Тесты

- **TextBoxTest** - тесты формы Text Box (позитивный и негативный)
- **ButtonsTest** - тесты кнопок (двойной/правый/обычный клик)
- **UploadDownloadTest** - тесты загрузки файлов
- **AlertsTest** - тесты алертов (простой, подтверждение, prompt)
- **WindowsTest** - тесты новых окон/вкладок
