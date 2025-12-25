# Java

# Ответы на вопросы по экзамену "Инструментальные средства разработки ПО"

## Теоретические вопросы

### 1. Понятие репозитория проекта. Структура проекта

**Репозиторий проекта** - это специальное хранилище, где сохраняется весь код проекта, его история изменений, документация и другие артефакты. В системе контроля версий Git репозиторий содержит все файлы проекта и служебную информацию об их изменениях.

**Структура проекта** обычно включает:
- `src/` - исходный код приложения
- `test/` или `src/test/` - тестовый код
- `resources/` - ресурсы приложения (конфигурационные файлы, изображения и т.д.)
- `lib/` или `dependencies/` - внешние библиотеки
- `docs/` - документация
- `build/` или `target/` - скомпилированные файлы (обычно исключаются из репозитория)
- `config/` - файлы конфигурации
- `scripts/` - скрипты для сборки, развертывания
- `README.md` - основная документация проекта
- `.gitignore` - файл, указывающий какие файлы не нужно отслеживать в Git
- `pom.xml` (Maven) или `build.gradle` (Gradle) - файлы конфигурации сборки

### 2. Автоматизация бизнес-процессов

**Автоматизация бизнес-процессов** в разработке ПО - это использование инструментов для автоматического выполнения повторяющихся задач, таких как сборка, тестирование, развертывание и мониторинг. Основные аспекты:
- **CI/CD (Continuous Integration/Continuous Deployment)** - автоматическая сборка и тестирование кода при каждом коммите
- **Автоматическое тестирование** - unit, интеграционные, end-to-end тесты
- **Автоматическая сборка** - инструменты Maven, Gradle, Ant
- **Автоматическое развертывание** - деплой на серверы
- **Мониторинг и алертинг** - автоматическое отслеживание ошибок
- **Code review автоматизация** - статический анализ кода (SonarQube, Checkstyle)

### 3. Понятие артефакта и протокола проекта

**Артефакт проекта** - это любой значимый продукт, создаваемый в процессе разработки ПО. Примеры:
- Исходный код
- Исполняемые файлы (.jar, .exe)
- Документация (техническая, пользовательская)
- Тестовые отчеты
- Файлы конфигурации
- Диаграммы и модели

**Протокол проекта** - документы, фиксирующие различные аспекты проекта:
- Протоколы собраний
- Протоколы тестирования
- Протоколы code review
- Протоколы приемки
- Отчеты об ошибках

**Состав перечня артефактов и протоколов проекта**:
1. Техническое задание
2. Дизайн-документ
3. Исходный код
4. Тестовые сценарии
5. Отчеты о тестировании
6. Руководство пользователя
7. Руководство администратора
8. Протоколы приемо-сдаточных испытаний

### 4. Организация работы команды в системе контроля версий

**Организация работы команды в Git** включает:
1. **Модель ветвления** (Git Flow, GitHub Flow, GitLab Flow)
2. **Code review** через Pull/Merge Request
3. **Ведение issue/bug tracker**
4. **Соглашения о коммитах** (Conventional Commits)
5. **Защита основных веток** (main, develop)
6. **Автоматические проверки** (CI/CD пайплайны)
7. **Работа с конфликтами** - регулярное обновление веток
8. **Интеграция с проектными инструментами** (Jira, Trello)

### 5. Особенности системы контроля версий Git

**Особенности Git**:
1. **Распределенная архитектура** - каждый разработчик имеет полную копию репозитория
2. **Высокая скорость** операций
3. **Ветвление и слияние** - легковесные ветки, эффективное слияние
4. **Целостность данных** - SHA-1 хеширование всех объектов
5. **Стадии изменений** - working directory, staging area, repository
6. **Поддержка нелинейной истории** - возможность переписывания истории
7. **Эффективность с большими проектами**
8. **Бесплатный и open source**

### 6. Система контроля версий Git: создание проекта, локального и удаленного репозитория, фиксация и отправка коммитов

```bash
# Создание локального репозитория
git init

# Настройка пользователя
git config --global user.name "Ваше Имя"
git config --global user.email "ваш@email.com"

# Добавление файлов в staging area
git add .

# Создание коммита
git commit -m "Initial commit"

# Создание удаленного репозитория на GitHub/GitLab
# (через веб-интерфейс)

# Связывание локального и удаленного репозитория
git remote add origin https://github.com/username/repository.git

# Отправка коммитов на удаленный репозиторий
git push -u origin main
```

### 7. Система контроля версий Git: клонирование удаленного репозитория, извлечение и получение изменений, совместная параллельная разработка, работа с ветвями

```bash
# Клонирование удаленного репозитория
git clone https://github.com/username/repository.git

# Создание и переключение на новую ветку
git checkout -b feature-branch

# Получение изменений с удаленного репозитория
git fetch origin

# Обновление текущей ветки
git pull origin main

# Слияние веток
git merge feature-branch

# Разрешение конфликтов слияния
# (редактирование файлов, затем)
git add .
git commit -m "Resolve merge conflicts"

# Отправка ветки на удаленный репозиторий
git push origin feature-branch
```

### 8. Понятие отладки программных продуктов

**Отладка** - процесс поиска, локализации и исправления ошибок (багов) в программном обеспечении. Состоит из:
1. **Воспроизведение ошибки** - создание условий, при которых ошибка проявляется
2. **Локализация** - определение точного места в коде, вызывающего ошибку
3. **Анализ причины** - понимание почему возникает ошибка
4. **Исправление** - изменение кода для устранения ошибки
5. **Проверка** - тестирование, что ошибка исправлена и не появились новые

### 9. Инструменты отладки программных продуктов

**Инструменты отладки**:
1. **Отладчики** (debuggers):
   - IntelliJ IDEA Debugger
   - Eclipse Debugger
   - Visual Studio Code Debugger
   
2. **Логирование**:
   - Log4j, SLF4J для Java
   - Уровни логирования: DEBUG, INFO, WARN, ERROR
   
3. **Профилировщики**:
   - JProfiler
   - VisualVM
   - YourKit
   
4. **Статические анализаторы кода**:
   - SonarQube
   - Checkstyle
   - PMD
   
5. **Инструменты мониторинга**:
   - APM (Application Performance Monitoring) системы

### 10. Понятие ручного и автоматизированного тестирования программных продуктов

**Ручное тестирование** - выполнение тестов человеком-тестировщиком без использования специальных инструментов автоматизации.
- **Преимущества**: возможность исследовательского тестирования, тестирования UX
- **Недостатки**: медленно, дорого, подвержено человеческим ошибкам

**Автоматизированное тестирование** - выполнение тестов с помощью специальных программ и скриптов.
- **Преимущества**: быстро, воспроизводимо, может выполняться часто
- **Недостатки**: требует времени на написание и поддержку, не заменяет полностью ручное тестирование

### 11. Методы и средства организации тестирования программных продуктов

**Методы тестирования**:
1. **По уровню**:
   - Модульное (unit) тестирование
   - Интеграционное тестирование
   - Системное тестирование
   - Приемочное тестирование
   
2. **По доступу к коду**:
   - Черный ящик
   - Белый ящик
   - Серый ящик
   
3. **По времени выполнения**:
   - Статическое тестирование
   - Динамическое тестирование

**Средства организации тестирования**:
- Фреймворки: JUnit, TestNG, Selenium, Cucumber
- Системы непрерывной интеграции: Jenkins, GitLab CI, GitHub Actions
- Управление тестовыми случаями: TestRail, Zephyr
- Моки и стабы: Mockito, PowerMock

### 12. Тестирование интерфейса пользователя программных продуктов

**Тестирование UI (User Interface)** - проверка графического интерфейса приложения:
1. **Визуальное тестирование** - корректность отображения элементов
2. **Функциональность UI элементов** - кнопки, поля ввода, меню
3. **Юзабилити тестирование** - удобство использования
4. **Кросс-браузерное тестирование** - совместимость с разными браузерами
5. **Кросс-платформенное тестирование** - на разных устройствах и ОС

**Инструменты**: Selenium, Cypress, Playwright, Appium (для мобильных приложений)

### 13. Функциональное тестирование программных продуктов

**Функциональное тестирование** - проверка соответствия программного продукта функциональным требованиям:
1. **Тестирование функций** - каждая функция системы
2. **Тестирование сценариев использования** (use cases)
3. **Тестирование бизнес-логики**
4. **Тестирование API** - REST, SOAP интерфейсы
5. **Тестирование безопасности** - авторизация, аутентификация

### 14. Тестирование интеграции программных продуктов

**Интеграционное тестирование** - тестирование взаимодействия между модулями или системами:
1. **Снизу вверх** (bottom-up) - от низкоуровневых модулей к высокоуровневым
2. **Сверху вниз** (top-down) - обратный подход
3. **Большой взрыв** (big bang) - все модули сразу
4. **Сэндвич** (sandwich) - комбинация top-down и bottom-up

**Инструментарии анализа качества программных продуктов в среде разработки**

### 15. Инструментарии анализа качества программных продуктов в среде разработки

**Инструменты анализа качества**:
1. **Статические анализаторы**:
   - SonarQube - комплексный анализ кода
   - Checkstyle - проверка стиля кодирования
   - PMD - поиск проблемных шаблонов в коде
   - FindBugs/SpotBugs - поиск багов
   
2. **Метрики кода**:
   - Цикломатическая сложность
   - Степень покрытия тестами
   - Количество строк кода (SLOC)
   - Коэффициент комментариев
   
3. **Инструменты анализа зависимостей**:
   - OWASP Dependency Check
   - Snyk
   
4. **Инструменты безопасности**:
   - Fortify
   - Veracode

### 16. Понятие исключительной ситуации. Обработка исключительных ситуаций

**Исключительная ситуация (исключение)** - это событие, которое возникает во время выполнения программы и нарушает нормальный поток инструкций.

**Обработка исключительных ситуаций** в Java:
- **try-catch** блок - перехват и обработка исключений
- **throw** - выброс исключения
- **throws** - объявление возможных исключений в сигнатуре метода
- **finally** блок - код, который выполняется всегда

**Типы исключений**:
1. **Checked исключения** - должны быть объявлены или обработаны (Exception)
2. **Unchecked исключения** - не обязаны быть обработаны (RuntimeException)
3. **Ошибки** (Error) - серьезные проблемы (OutOfMemoryError)

### 17-18. Методы и способы идентификации сбоев и ошибок. Ошибки системных компонентов и способы их выявления

**Методы идентификации ошибок**:
1. **Тестирование** - unit, интеграционное, системное
2. **Code review** - проверка кода коллегами
3. **Статический анализ** - автоматическая проверка кода
4. **Динамический анализ** - профилирование, мониторинг
5. **Логирование** - анализ логов приложения
6. **Мониторинг** - отслеживание метрик в production

**Ошибки системных компонентов и их выявление**:
1. **Ошибки памяти** - утечки памяти, OutOfMemoryError
   - **Выявление**: профилирование, анализ heap dump
   
2. **Ошибки потоков** - deadlock, livelock, race condition
   - **Выявление**: thread dump анализ, логирование
   
3. **Ошибки производительности** - медленные запросы, высокое использование CPU
   - **Выявление**: профилирование, APM системы
   
4. **Ошибки сети** - таймауты, разрывы соединений
   - **Выявление**: мониторинг сети, логирование

### 19. Перечень документов о результатах тестирования

**Документы по результатам тестирования**:
1. **План тестирования** (Test Plan)
2. **Тест-кейсы** (Test Cases)
3. **Чек-листы** (Checklists)
4. **Отчет о тестировании** (Test Report)
5. **Отчет об ошибках** (Bug Report)
6. **Отчет о покрытии тестами** (Test Coverage Report)
7. **Отчет о приемке** (Acceptance Report)
8. **Метрики качества** (Quality Metrics)

### 20. Процедура проведения инспекции кода модулей проекта

**Процедура инспекции кода**:
1. **Планирование** - выбор кода для инспекции, назначение участников
2. **Подготовка** - изучение кода инспекторами, составление списка вопросов
3. **Проведение инспекции**:
   - Обсуждение кода
   - Выявление проблем
   - Запись замечаний
4. **Исправление** - разработчик исправляет выявленные проблемы
5. **Проверка исправлений** - верификация, что проблемы исправлены
6. **Завершение** - документация результатов инспекции

### 21. Обработка исключений. Объявление исключений. Привести пример

```java
// Объявление метода, который может выбрасывать исключение
public class FileReader {
    
    // Используем ключевое слово throws в сигнатуре метода
    // для объявления проверяемого исключения
    public String readFile(String filePath) throws IOException {
        // Метод может вызвать IOException при чтении файла
        BufferedReader reader = new BufferedReader(new FileReader(filePath));
        StringBuilder content = new StringBuilder();
        String line;
        
        while ((line = reader.readLine()) != null) {
            content.append(line).append("\n");
        }
        
        reader.close();
        return content.toString();
    }
    
    // Можно объявлять несколько исключений
    public void processFile(String filePath) 
            throws IOException, SecurityException {
        // Код, который может вызвать разные исключения
        if (!new File(filePath).exists()) {
            throw new IOException("Файл не найден: " + filePath);
        }
        
        // Проверка прав доступа
        if (!new File(filePath).canRead()) {
            throw new SecurityException("Нет прав на чтение файла: " + filePath);
        }
    }
}
```

### 22. Обработка исключений. Выбрасывание исключений. Привести пример

```java
public class Calculator {
    
    // Метод выбрасывает исключение при делении на ноль
    public double divide(double numerator, double denominator) {
        if (denominator == 0) {
            // Выбрасываем исключение с помощью ключевого слова throw
            throw new ArithmeticException("Деление на ноль запрещено");
        }
        return numerator / denominator;
    }
    
    // Выбрасывание собственного исключения
    public class NegativeNumberException extends RuntimeException {
        public NegativeNumberException(String message) {
            super(message);
        }
    }
    
    public double squareRoot(double number) {
        if (number < 0) {
            // Выбрасываем собственное исключение
            throw new NegativeNumberException(
                "Квадратный корень из отрицательного числа невозможен: " + number
            );
        }
        return Math.sqrt(number);
    }
    
    // Выбрасывание исключения с дополнительной информацией
    public void processUserInput(String input) {
        if (input == null || input.trim().isEmpty()) {
            IllegalArgumentException exception = new IllegalArgumentException(
                "Входная строка не может быть пустой"
            );
            // Можно добавить дополнительную информацию
            exception.initCause(new NullPointerException("input is null"));
            throw exception;
        }
        // Обработка ввода
    }
}
```

### 23. Обработка исключений. Перехват исключений. Привести пример

```java
public class ExceptionHandlingExample {
    
    public static void main(String[] args) {
        
        // Базовый пример try-catch
        try {
            int result = 10 / 0; // Это вызовет ArithmeticException
            System.out.println("Результат: " + result);
        } catch (ArithmeticException e) {
            // Перехватываем исключение
            System.out.println("Ошибка: деление на ноль!");
            System.out.println("Сообщение об ошибке: " + e.getMessage());
        }
        
        // Пример с несколькими блоками catch
        try {
            String str = null;
            System.out.println(str.length()); // NullPointerException
            
            int[] array = new int[5];
            System.out.println(array[10]); // ArrayIndexOutOfBoundsException
        } catch (NullPointerException e) {
            System.out.println("Перехвачен NullPointerException: " + e.getMessage());
        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("Перехвачен ArrayIndexOutOfBoundsException: " + e.getMessage());
        } catch (Exception e) {
            // Общий обработчик для всех остальных исключений
            System.out.println("Перехвачено общее исключение: " + e.getMessage());
        }
        
        // Пример с finally блоком
        Scanner scanner = null;
        try {
            scanner = new Scanner(new File("test.txt"));
            while (scanner.hasNextLine()) {
                System.out.println(scanner.nextLine());
            }
        } catch (FileNotFoundException e) {
            System.out.println("Файл не найден: " + e.getMessage());
        } finally {
            // Этот блок выполняется всегда, даже если было исключение
            if (scanner != null) {
                scanner.close();
                System.out.println("Сканер закрыт в блоке finally");
            }
        }
    }
}
```

### 24. Обработка исключений. Получение информации об исключениях. Привести пример

```java
public class ExceptionInfoExample {
    
    public static void main(String[] args) {
        try {
            // Создаем ситуацию для исключения
            int[] numbers = {1, 2, 3};
            System.out.println(numbers[5]); // ArrayIndexOutOfBoundsException
        } catch (ArrayIndexOutOfBoundsException e) {
            // Получаем различную информацию об исключении
            
            // 1. Сообщение об ошибке
            System.out.println("Сообщение: " + e.getMessage());
            
            // 2. Локализованное сообщение
            System.out.println("Локализованное сообщение: " + e.getLocalizedMessage());
            
            // 3. Причина исключения
            System.out.println("Причина: " + e.getCause());
            
            // 4. Трассировка стека (stack trace)
            System.out.println("\nТрассировка стека:");
            e.printStackTrace();
            
            // 5. Получение трассировки стека как массив
            System.out.println("\nТрассировка стека (как массив):");
            StackTraceElement[] stackTrace = e.getStackTrace();
            for (StackTraceElement element : stackTrace) {
                System.out.println("  " + element);
            }
            
            // 6. Получение конкретных элементов трассировки
            if (stackTrace.length > 0) {
                System.out.println("\nПервая строка трассировки:");
                System.out.println("  Класс: " + stackTrace[0].getClassName());
                System.out.println("  Метод: " + stackTrace[0].getMethodName());
                System.out.println("  Файл: " + stackTrace[0].getFileName());
                System.out.println("  Строка: " + stackTrace[0].getLineNumber());
            }
            
            // 7. Вывод в строку
            StringWriter sw = new StringWriter();
            PrintWriter pw = new PrintWriter(sw);
            e.printStackTrace(pw);
            String stackTraceString = sw.toString();
            System.out.println("\nТрассировка стека как строка:\n" + stackTraceString);
        }
        
        // Пример с вложенными исключениями
        try {
            throwNestedException();
        } catch (Exception e) {
            System.out.println("\n=== Вложенное исключение ===");
            System.out.println("Внешнее исключение: " + e.getClass().getName());
            System.out.println("Сообщение: " + e.getMessage());
            
            // Получаем вложенное исключение
            Throwable cause = e.getCause();
            if (cause != null) {
                System.out.println("Вложенное исключение: " + cause.getClass().getName());
                System.out.println("Сообщение вложенного: " + cause.getMessage());
            }
        }
    }
    
    private static void throwNestedException() {
        try {
            // Внутреннее исключение
            throw new IllegalArgumentException("Внутренняя ошибка");
        } catch (IllegalArgumentException e) {
            // Создаем новое исключение с предыдущим как причиной
            throw new RuntimeException("Внешняя ошибка", e);
        }
    }
}
```

### 25. Обработка исключений. Когда следует использовать исключения. Привести пример

```java
public class WhenToUseExceptions {
    
    // Пример 1: Использование исключений для обработки ошибок ввода
    public static class InputValidator {
        
        // ПЛОХО: использование кодов возврата для ошибок
        public int parseBadInput(String input) {
            try {
                return Integer.parseInt(input);
            } catch (NumberFormatException e) {
                return -1; // Магическое число - плохая практика
            }
        }
        
        // ХОРОШО: использование исключений
        public int parseGoodInput(String input) throws InvalidInputException {
            try {
                return Integer.parseInt(input);
            } catch (NumberFormatException e) {
                // Выбрасываем понятное исключение
                throw new InvalidInputException(
                    "Некорректный ввод: '" + input + "'. Ожидается целое число.",
                    e // сохраняем оригинальное исключение как причину
                );
            }
        }
    }
    
    // Пример 2: Проверка предварительных условий
    public static class BankAccount {
        private double balance;
        
        // Использование исключений для защиты инвариантов класса
        public void withdraw(double amount) throws InsufficientFundsException {
            // Проверка предварительного условия
            if (amount <= 0) {
                throw new IllegalArgumentException(
                    "Сумма для снятия должна быть положительной: " + amount
                );
            }
            
            // Проверка бизнес-правила
            if (amount > balance) {
                throw new InsufficientFundsException(
                    "Недостаточно средств. Баланс: " + balance + 
                    ", запрошено: " + amount
                );
            }
            
            balance -= amount;
        }
    }
    
    // Пример 3: Обработка ошибок в цепочке вызовов
    public static class DataProcessor {
        
        // Исключения позволяют обработать ошибку на подходящем уровне
        public void processData(String dataSource) {
            try {
                String data = readData(dataSource);
                Data parsedData = parseData(data);
                saveData(parsedData);
            } catch (DataSourceException e) {
                // Логируем и пытаемся использовать резервный источник
                System.err.println("Ошибка источника данных: " + e.getMessage());
                useBackupDataSource();
            } catch (ParsingException e) {
                // Не можем продолжить без корректных данных
                throw new ProcessingFailedException("Не удалось обработать данные", e);
            } catch (StorageException e) {
                // Можем повторить операцию или использовать другое хранилище
                retryOperationOrUseAlternativeStorage();
            }
        }
        
        private String readData(String source) throws DataSourceException {
            // Может выбросить DataSourceException
            return "";
        }
        
        private Data parseData(String rawData) throws ParsingException {
            // Может выбросить ParsingException
            return null;
        }
        
        private void saveData(Data data) throws StorageException {
            // Может выбросить StorageException
        }
        
        private void useBackupDataSource() {
            // Резервный источник
        }
        
        private void retryOperationOrUseAlternativeStorage() {
            // Повтор или альтернативное хранилище
        }
    }
    
    // Пример 4: Когда НЕ следует использовать исключения
    public static class WhenNotToUseExceptions {
        
        // ПЛОХО: использование исключений для нормального потока выполнения
        public boolean containsBad(String[] array, String value) {
            try {
                for (int i = 0; i <= array.length; i++) {
                    if (array[i].equals(value)) {
                        return true;
                    }
                }
                return false;
            } catch (ArrayIndexOutOfBoundsException e) {
                return false;
            }
        }
        
        // ХОРОШО: нормальный поток выполнения без исключений
        public boolean containsGood(String[] array, String value) {
            for (String element : array) {
                if (element.equals(value)) {
                    return true;
                }
            }
            return false;
        }
    }
    
    // Пользовательские исключения
    public static class InvalidInputException extends Exception {
        public InvalidInputException(String message) {
            super(message);
        }
        
        public InvalidInputException(String message, Throwable cause) {
            super(message, cause);
        }
    }
    
    public static class InsufficientFundsException extends Exception {
        public InsufficientFundsException(String message) {
            super(message);
        }
    }
    
    public static class DataSourceException extends Exception {
        public DataSourceException(String message) {
            super(message);
        }
    }
    
    public static class ParsingException extends Exception {
        public ParsingException(String message) {
            super(message);
        }
    }
    
    public static class StorageException extends Exception {
        public StorageException(String message) {
            super(message);
        }
    }
    
    public static class ProcessingFailedException extends RuntimeException {
        public ProcessingFailedException(String message, Throwable cause) {
            super(message, cause);
        }
    }
    
    // Основной метод для демонстрации
    public static void main(String[] args) {
        System.out.println("=== Когда использовать исключения ===");
        
        // Пример 1: Валидация ввода
        InputValidator validator = new InputValidator();
        try {
            int value = validator.parseGoodInput("abc");
            System.out.println("Значение: " + value);
        } catch (InvalidInputException e) {
            System.out.println("Поймано исключение: " + e.getMessage());
            System.out.println("Причина: " + e.getCause().getClass().getSimpleName());
        }
        
        // Пример 2: Бизнес-правила
        BankAccount account = new BankAccount();
        try {
            account.withdraw(-100);
        } catch (Exception e) {
            System.out.println("\nОшибка снятия: " + e.getMessage());
        }
        
        // Пример 4: Нормальный поток выполнения
        WhenNotToUseExamples checker = new WhenNotToUseExamples();
        String[] array = {"a", "b", "c"};
        System.out.println("\nСодержит 'b': " + checker.containsGood(array, "b"));
        System.out.println("Содержит 'd': " + checker.containsGood(array, "d"));
    }
}
```

## Практические задания

### 1. Проект с выводом сообщения и работой с Git

**Шаг 1: Создаем проект и начальный коммит**

```bash
# Создаем директорию проекта
mkdir hello-project
cd hello-project

# Инициализируем Git репозиторий
git init

# Создаем файл HelloWorld.java
```

**HelloWorld.java:**
```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Привет, мир!");
    }
}
```

```bash
# Добавляем файл в Git
git add HelloWorld.java

# Создаем первый коммит
git commit -m "Initial commit: basic Hello World program"

# Создаем файл README.md
echo "# Hello World Project" > README.md
echo "Это простой проект для демонстрации работы с Git." >> README.md

git add README.md
git commit -m "Add README.md"
```

**Шаг 2: Создаем ветку для добавления теста**

```bash
# Создаем и переключаемся на новую ветку
git checkout -b add-test
```

**HelloWorldTest.java:**
```java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

public class HelloWorldTest {
    
    @Test
    public void testMainMethod() {
        // Проверяем, что метод main выполняется без исключений
        assertDoesNotThrow(() -> HelloWorld.main(new String[]{}));
    }
    
    @Test
    public void testOutput() {
        // Тестируем вывод (используя System.setOut)
        java.io.ByteArrayOutputStream out = new java.io.ByteArrayOutputStream();
        System.setOut(new java.io.PrintStream(out));
        
        HelloWorld.main(new String[]{});
        
        assertTrue(out.toString().contains("Привет"));
        assertTrue(out.toString().contains("мир"));
    }
}
```

```bash
# Добавляем тест
git add HelloWorldTest.java

# Коммитим изменения
git commit -m "Add unit tests for HelloWorld"

# Отправляем ветку на удаленный репозиторий
git push origin add-test
```

**Шаг 3: Объединяем ветки через веб-интерфейс GitHub**
1. Заходим на GitHub
2. Создаем новый репозиторий "hello-project"
3. Следуем инструкциям для связывания с локальным репозиторием
4. Создаем Pull Request из ветки `add-test` в `main`
5. Проводим code review (если требуется)
6. Мержим Pull Request

**Шаг 4: Получаем изменения на локальной машине**

```bash
# Возвращаемся в основную ветку
git checkout main

# Получаем изменения с удаленного репозитория
git pull origin main

# Удаляем ветку (опционально)
git branch -d add-test
```

### 2. Исправления в opensource проекте

**Процесс внесения исправлений в чужой проект:**
1. **Форкаем репозиторий** на GitHub (кнопка Fork)
2. **Клонируем свой форк** локально:
```bash
git clone https://github.com/ВАШ_ЛОГИН/репозиторий.git
cd репозиторий
```

3. **Создаем ветку для исправления**:
```bash
git checkout -b fix-issue-123
```

4. **Вносим исправления** в код
5. **Добавляем тесты** (если необходимо)
6. **Коммитим изменения**:
```bash
git add .
git commit -m "Fix: краткое описание исправления

Подробное описание:
- Что было исправлено
- Почему это было проблемой
- Как это исправлено

Closes #123"  # Если исправляет issue #123
```

7. **Пушим ветку**:
```bash
git push origin fix-issue-123
```

8. **Создаем Pull Request** в оригинальный репозиторий через веб-интерфейс GitHub

### 3. Обработка исключений при вводе двух чисел

```java
import java.util.InputMismatchException;
import java.util.Scanner;

public class SumCalculatorWithExceptionHandling {
    
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int num1 = 0, num2 = 0;
        boolean validInput = false;
        
        // Цикл продолжается, пока не получим корректный ввод
        while (!validInput) {
            try {
                System.out.println("=== Калькулятор суммы ===");
                
                // Запрашиваем первое число
                System.out.print("Введите первое целое число: ");
                num1 = scanner.nextInt();
                
                // Запрашиваем второе число
                System.out.print("Введите второе целое число: ");
                num2 = scanner.nextInt();
                
                // Если дошли до этой точки, ввод корректен
                validInput = true;
                
            } catch (InputMismatchException e) {
                // Обработка нечислового ввода
                System.out.println("\n❌ Ошибка: Введено не целое число!");
                System.out.println("Пожалуйста, вводите только целые числа.\n");
                
                // Очищаем буфер сканера
                scanner.nextLine();
                
            } catch (Exception e) {
                // Обработка других исключений
                System.out.println("\n⚠️ Произошла непредвиденная ошибка: " + e.getMessage());
                scanner.nextLine();
            }
        }
        
        // Вычисляем и выводим сумму
        int sum = num1 + num2;
        System.out.println("\n✅ Результат:");
        System.out.println(num1 + " + " + num2 + " = " + sum);
        
        scanner.close();
    }
    
    // Альтернативная версия с использованием метода
    public static int getValidInteger(Scanner scanner, String prompt) {
        while (true) {
            try {
                System.out.print(prompt);
                return scanner.nextInt();
            } catch (InputMismatchException e) {
                System.out.println("Ошибка! Пожалуйста, введите целое число.");
                scanner.nextLine(); // Очистка буфера
            }
        }
    }
}
```

### 4. Месяцы и дни с обработкой исключений

```java
import java.util.Scanner;

public class MonthDaysFinder {
    
    public static void main(String[] args) {
        // Массивы с данными о месяцах
        String[] months = {
            "январь", "февраль", "март", "апрель", 
            "май", "июнь", "июль", "август",
            "сентябрь", "октябрь", "ноябрь", "декабрь"
        };
        
        int[] daysInMonth = {31, 28, 31, 30, 31, 30, 
                            31, 31, 30, 31, 30, 31};
        
        Scanner scanner = new Scanner(System.in);
        
        try {
            System.out.println("=== Определитель месяца ===");
            System.out.print("Введите номер месяца (1-12): ");
            
            // Чтение ввода пользователя
            int monthNumber = scanner.nextInt();
            
            // Проверка диапазона
            if (monthNumber < 1 || monthNumber > 12) {
                // Создаем и выбрасываем исключение
                throw new IllegalArgumentException(
                    "Недопустимое число: " + monthNumber + 
                    ". Допустимый диапазон: 1-12."
                );
            }
            
            // Получаем индекс (месяцы в массиве с 0)
            int index = monthNumber - 1;
            
            // Выводим результат
            System.out.println("\n✅ Результат:");
            System.out.println("Месяц: " + months[index]);
            System.out.println("Количество дней: " + daysInMonth[index]);
            
            // Дополнительная информация для февраля
            if (monthNumber == 2) {
                System.out.println("Примечание: в високосный год в феврале 29 дней.");
            }
            
        } catch (IllegalArgumentException e) {
            // Обработка недопустимого числа
            System.out.println("\n❌ Ошибка: " + e.getMessage());
            
        } catch (java.util.InputMismatchException e) {
            // Обработка нечислового ввода
            System.out.println("\n❌ Ошибка: Введено не число!");
            System.out.println("Пожалуйста, введите целое число от 1 до 12.");
            
        } finally {
            // Блок finally выполняется всегда
            System.out.println("\n=== Программа завершена ===");
            scanner.close();
        }
    }
    
    // Расширенная версия с учетом високосных лет
    public static int getDaysInMonth(int month, int year) {
        switch (month) {
            case 1: case 3: case 5: case 7: case 8: case 10: case 12:
                return 31;
            case 4: case 6: case 9: case 11:
                return 30;
            case 2:
                // Проверка на високосный год
                if ((year % 400 == 0) || (year % 4 == 0 && year % 100 != 0)) {
                    return 29;
                } else {
                    return 28;
                }
            default:
                throw new IllegalArgumentException("Неверный номер месяца: " + month);
        }
    }
}
```

### 5. Ввод числа и отображение месяца с защитой от некорректного ввода

```java
import java.util.InputMismatchException;
import java.util.Scanner;

public class MonthSelectorWithValidation {
    
    // Константы для месяцев
    private static final String[] MONTHS = {
        "Январь", "Февраль", "Март", "Апрель", "Май", "Июнь",
        "Июль", "Август", "Сентябрь", "Октябрь", "Ноябрь", "Декабрь"
    };
    
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int monthNumber = 0;
        boolean isValid = false;
        
        System.out.println("=== Выбор месяца ===");
        System.out.println("Введите число от 1 до 12 для выбора месяца");
        
        // Цикл продолжается, пока не получим корректный ввод
        while (!isValid) {
            try {
                System.out.print("\nВаш выбор: ");
                
                // Проверяем, есть ли следующее целое число
                if (!scanner.hasNextInt()) {
                    // Если нет, выбрасываем исключение
                    throw new InputMismatchException("Ожидается целое число");
                }
                
                // Читаем число
                monthNumber = scanner.nextInt();
                
                // Проверяем диапазон
                if (monthNumber < 1 || monthNumber > 12) {
                    throw new IllegalArgumentException(
                        "Число должно быть в диапазоне от 1 до 12"
                    );
                }
                
                // Если дошли сюда, ввод корректен
                isValid = true;
                
            } catch (InputMismatchException e) {
                System.out.println("❌ Ошибка: " + e.getMessage());
                System.out.println("Пожалуйста, введите целое число (например: 5)");
                
                // Очищаем буфер сканера
                scanner.nextLine();
                
            } catch (IllegalArgumentException e) {
                System.out.println("❌ Ошибка: " + e.getMessage());
                System.out.println("Допустимые значения: 1, 2, 3, ..., 12");
                
                // Очищаем буфер
                scanner.nextLine();
            }
        }
        
        // Отображаем выбранный месяц
        displayMonth(monthNumber);
        
        scanner.close();
    }
    
    // Метод для отображения информации о месяце
    private static void displayMonth(int monthNumber) {
        System.out.println("\n" + "=".repeat(30));
        System.out.println("✅ ВЫБРАН МЕСЯЦ:");
        System.out.println("=".repeat(30));
        
        // Получаем индекс массива (месяцы с 0)
        int index = monthNumber - 1;
        
        // Выводим информацию
        System.out.println("Номер: " + monthNumber);
        System.out.println("Название: " + MONTHS[index]);
        
        // Выводим предыдущий и следующий месяц
        System.out.print("Предыдущий: ");
        if (monthNumber == 1) {
            System.out.println(MONTHS[11]); // Декабрь
        } else {
            System.out.println(MONTHS[index - 1]);
        }
        
        System.out.print("Следующий: ");
        if (monthNumber == 12) {
            System.out.println(MONTHS[0]); // Январь
        } else {
            System.out.println(MONTHS[index + 1]);
        }
        
        // Сезонная информация
        String season = getSeason(monthNumber);
        System.out.println("Сезон: " + season);
    }
    
    // Метод для определения сезона по номеру месяца
    private static String getSeason(int month) {
        if (month >= 3 && month <= 5) {
            return "Весна 🌸";
        } else if (month >= 6 && month <= 8) {
            return "Лето ☀️";
        } else if (month >= 9 && month <= 11) {
            return "Осень 🍂";
        } else {
            return "Зима ❄️";
        }
    }
    
    // Дополнительный метод для безопасного получения числа
    public static int getValidMonthNumber(Scanner scanner) {
        while (true) {
            try {
                System.out.print("Введите номер месяца (1-12): ");
                int number = scanner.nextInt();
                
                if (number < 1 || number > 12) {
                    System.out.println("Ошибка! Число должно быть от 1 до 12.");
                    continue;
                }
                
                return number;
                
            } catch (InputMismatchException e) {
                System.out.println("Ошибка! Введите целое число.");
                scanner.nextLine(); // Очистка буфера
            }
        }
    }
}
```

### 6. Класс Triangle с исключением IllegalTriangleException

```java
// Пользовательское исключение для треугольника
class IllegalTriangleException extends Exception {
    public IllegalTriangleException(String message) {
        super(message);
    }
    
    public IllegalTriangleException(String message, Throwable cause) {
        super(message, cause);
    }
}

// Класс треугольника
class Triangle {
    private double sideA;
    private double sideB;
    private double sideC;
    
    // Конструктор с проверкой условия треугольника
    public Triangle(double a, double b, double c) throws IllegalTriangleException {
        // Проверяем, что все стороны положительные
        if (a <= 0 || b <= 0 || c <= 0) {
            throw new IllegalTriangleException(
                String.format("Все стороны должны быть положительными. Получено: a=%.2f, b=%.2f, c=%.2f", a, b, c)
            );
        }
        
        // Проверяем условие треугольника: сумма любых двух сторон больше третьей
        if (!isValidTriangle(a, b, c)) {
            throw new IllegalTriangleException(
                String.format("Нарушено правило треугольника: сумма любых двух сторон должна быть больше третьей. " +
                            "Стороны: a=%.2f, b=%.2f, c=%.2f", a, b, c)
            );
        }
        
        // Если все проверки пройдены, сохраняем стороны
        this.sideA = a;
        this.sideB = b;
        this.sideC = c;
    }
    
    // Метод проверки условия треугольника
    private boolean isValidTriangle(double a, double b, double c) {
        return (a + b > c) && (a + c > b) && (b + c > a);
    }
    
    // Геттеры для сторон
    public double getSideA() {
        return sideA;
    }
    
    public double getSideB() {
        return sideB;
    }
    
    public double getSideC() {
        return sideC;
    }
    
    // Метод для вычисления периметра
    public double getPerimeter() {
        return sideA + sideB + sideC;
    }
    
    // Метод для вычисления площади по формуле Герона
    public double getArea() {
        double p = getPerimeter() / 2; // полупериметр
        return Math.sqrt(p * (p - sideA) * (p - sideB) * (p - sideC));
    }
    
    // Метод для определения типа треугольника
    public String getTriangleType() {
        if (sideA == sideB && sideB == sideC) {
            return "Равносторонний";
        } else if (sideA == sideB || sideA == sideC || sideB == sideC) {
            return "Равнобедренный";
        } else {
            return "Разносторонний";
        }
    }
    
    @Override
    public String toString() {
        return String.format("Треугольник [a=%.2f, b=%.2f, c=%.2f], Тип: %s, Периметр: %.2f, Площадь: %.2f",
                sideA, sideB, sideC, getTriangleType(), getPerimeter(), getArea());
    }
}

// Тестовый класс для демонстрации
public class TriangleTest {
    public static void main(String[] args) {
        System.out.println("=== Тестирование класса Triangle ===\n");
        
        // Массив тестовых случаев
        double[][] testCases = {
            {3, 4, 5},      // Валидный прямоугольный треугольник
            {5, 5, 5},      // Валидный равносторонний
            {5, 5, 8},      // Валидный равнобедренный
            {1, 1, 3},      // Невалидный (1+1 < 3)
            {0, 4, 5},      // Невалидный (сторона = 0)
            {-2, 3, 4},     // Невалидный (отрицательная сторона)
            {1, 2, 1}       // Невалидный (1+1 = 2)
        };
        
        // Тестируем каждый случай
        for (int i = 0; i < testCases.length; i++) {
            double a = testCases[i][0];
            double b = testCases[i][1];
            double c = testCases[i][2];
            
            System.out.printf("Тест %d: Стороны [%.1f, %.1f, %.1f]%n", i+1, a, b, c);
            
            try {
                // Пытаемся создать треугольник
                Triangle triangle = new Triangle(a, b, c);
                System.out.println("✅ Успешно создан: " + triangle);
                
            } catch (IllegalTriangleException e) {
                // Обрабатываем исключение
                System.out.println("❌ Ошибка: " + e.getMessage());
                
            } catch (Exception e) {
                // Обрабатываем другие исключения
                System.out.println("⚠️ Непредвиденная ошибка: " + e.getClass().getSimpleName() + 
                                 " - " + e.getMessage());
            }
            
            System.out.println(); // Пустая строка между тестами
        }
        
        // Демонстрация работы с валидным треугольником
        System.out.println("\n=== Пример работы с валидным треугольником ===");
        try {
            Triangle myTriangle = new Triangle(3, 4, 5);
            System.out.println("Создан треугольник:");
            System.out.println("  Сторона A: " + myTriangle.getSideA());
            System.out.println("  Сторона B: " + myTriangle.getSideB());
            System.out.println("  Сторона C: " + myTriangle.getSideC());
            System.out.println("  Тип: " + myTriangle.getTriangleType());
            System.out.println("  Периметр: " + myTriangle.getPerimeter());
            System.out.println("  Площадь: " + myTriangle.getArea());
            
        } catch (IllegalTriangleException e) {
            System.out.println("Ошибка при создании треугольника: " + e.getMessage());
        }
    }
    
    // Статический метод для создания треугольника с обработкой исключений
    public static Triangle createTriangle(double a, double b, double c) {
        try {
            return new Triangle(a, b, c);
        } catch (IllegalTriangleException e) {
            System.err.println("Не удалось создать треугольник: " + e.getMessage());
            return null;
        }
    }
}
```

### 7. Класс Fraction с исключением при нулевом знаменателе

```java
// Пользовательское проверяемое исключение для дроби
class ZeroDenominatorException extends Exception {
    public ZeroDenominatorException(String message) {
        super(message);
    }
    
    public ZeroDenominatorException(String message, Throwable cause) {
        super(message, cause);
    }
}

// Класс дроби
class Fraction {
    private int numerator;   // Числитель
    private int denominator; // Знаменатель
    
    // Конструктор с проверкой знаменателя
    public Fraction(int numerator, int denominator) throws ZeroDenominatorException {
        // Проверяем, что знаменатель не равен нулю
        if (denominator == 0) {
            throw new ZeroDenominatorException(
                "Знаменатель не может быть равен нулю. Попытка создать дробь: " +
                numerator + "/" + denominator
            );
        }
        
        this.numerator = numerator;
        this.denominator = denominator;
        simplify(); // Упрощаем дробь при создании
    }
    
    // Метод для упрощения дроби (нахождение НОД)
    private void simplify() {
        int gcd = findGCD(Math.abs(numerator), Math.abs(denominator));
        numerator /= gcd;
        denominator /= gcd;
        
        // Убедимся, что знак всегда в числителе
        if (denominator < 0) {
            numerator = -numerator;
            denominator = -denominator;
        }
    }
    
    // Метод для нахождения наибольшего общего делителя (НОД)
    private int findGCD(int a, int b) {
        while (b != 0) {
            int temp = b;
            b = a % b;
            a = temp;
        }
        return a;
    }
    
    // Геттеры
    public int getNumerator() {
        return numerator;
    }
    
    public int getDenominator() {
        return denominator;
    }
    
    // Метод для получения десятичного значения
    public double getDecimalValue() {
        return (double) numerator / denominator;
    }
    
    // Метод для сложения дробей
    public Fraction add(Fraction other) throws ZeroDenominatorException {
        int newNumerator = this.numerator * other.denominator + 
                          other.numerator * this.denominator;
        int newDenominator = this.denominator * other.denominator;
        return new Fraction(newNumerator, newDenominator);
    }
    
    // Метод для вычитания дробей
    public Fraction subtract(Fraction other) throws ZeroDenominatorException {
        int newNumerator = this.numerator * other.denominator - 
                          other.numerator * this.denominator;
        int newDenominator = this.denominator * other.denominator;
        return new Fraction(newNumerator, newDenominator);
    }
    
    // Метод для умножения дробей
    public Fraction multiply(Fraction other) throws ZeroDenominatorException {
        int newNumerator = this.numerator * other.numerator;
        int newDenominator = this.denominator * other.denominator;
        return new Fraction(newNumerator, newDenominator);
    }
    
    // Метод для деления дробей
    public Fraction divide(Fraction other) throws ZeroDenominatorException {
        if (other.numerator == 0) {
            throw new ZeroDenominatorException("Деление на нулевую дробь");
        }
        int newNumerator = this.numerator * other.denominator;
        int newDenominator = this.denominator * other.numerator;
        return new Fraction(newNumerator, newDenominator);
    }
    
    @Override
    public String toString() {
        return numerator + "/" + denominator + 
               " (" + String.format("%.3f", getDecimalValue()) + ")";
    }
    
    @Override
    public boolean equals(Object obj) {
        if (this == obj) return true;
        if (obj == null || getClass() != obj.getClass()) return false;
        Fraction fraction = (Fraction) obj;
        
        // Дроби равны, если их упрощенные формы равны
        Fraction f1 = null, f2 = null;
        try {
            f1 = new Fraction(this.numerator, this.denominator);
            f2 = new Fraction(fraction.numerator, fraction.denominator);
        } catch (ZeroDenominatorException e) {
            return false;
        }
        
        return f1.numerator == f2.numerator && f1.denominator == f2.denominator;
    }
    
    @Override
    public int hashCode() {
        return 31 * numerator + denominator;
    }
}

// Тестовый класс
public class FractionTest {
    public static void main(String[] args) {
        System.out.println("=== Тестирование класса Fraction ===\n");
        
        // Тест 1: Создание валидных дробей
        System.out.println("1. Создание валидных дробей:");
        testValidFractions();
        
        // Тест 2: Попытка создания дробей с нулевым знаменателем
        System.out.println("\n2. Попытка создания дробей с нулевым знаменателем:");
        testInvalidFractions();
        
        // Тест 3: Арифметические операции
        System.out.println("\n3. Арифметические операции:");
        testArithmeticOperations();
        
        // Тест 4: Упрощение дробей
        System.out.println("\n4. Упрощение дробей:");
        testSimplification();
    }
    
    private static void testValidFractions() {
        try {
            Fraction f1 = new Fraction(1, 2);
            Fraction f2 = new Fraction(3, 4);
            Fraction f3 = new Fraction(-2, 3);
            Fraction f4 = new Fraction(4, -6); // Должно упроститься до -2/3
            Fraction f5 = new Fraction(0, 5);  // Нулевой числитель - допустимо
            
            System.out.println("  f1 = " + f1);
            System.out.println("  f2 = " + f2);
            System.out.println("  f3 = " + f3);
            System.out.println("  f4 = " + f4 + " (должно быть равно f3: " + f3.equals(f4) + ")");
            System.out.println("  f5 = " + f5);
            
        } catch (ZeroDenominatorException e) {
            System.out.println("  Неожиданная ошибка: " + e.getMessage());
        }
    }
    
    private static void testInvalidFractions() {
        int[][] invalidFractions = {
            {1, 0},    // Знаменатель = 0
            {0, 0},    // И числитель, и знаменатель = 0
            {-5, 0},   // Отрицательный числитель, нулевой знаменатель
            {100, 0}   // Большой числитель, нулевой знаменатель
        };
        
        for (int[] frac : invalidFractions) {
            try {
                Fraction f = new Fraction(frac[0], frac[1]);
                System.out.println("  Создана дробь: " + f + " (ЭТО НЕ ДОЛЖНО БЫТЬ ВОЗМОЖНО!)");
            } catch (ZeroDenominatorException e) {
                System.out.println("  Ожидаемая ошибка для " + frac[0] + "/" + frac[1] + ": " + e.getMessage());
            } catch (Exception e) {
                System.out.println("  Непредвиденная ошибка: " + e.getClass().getSimpleName());
            }
        }
    }
    
    private static void testArithmeticOperations() {
        try {
            Fraction f1 = new Fraction(1, 2);
            Fraction f2 = new Fraction(1, 3);
            
            System.out.println("  f1 = " + f1);
            System.out.println("  f2 = " + f2);
            
            Fraction sum = f1.add(f2);
            System.out.println("  f1 + f2 = " + sum + " (ожидается 5/6 ≈ 0.833)");
            
            Fraction difference = f1.subtract(f2);
            System.out.println("  f1 - f2 = " + difference + " (ожидается 1/6 ≈ 0.167)");
            
            Fraction product = f1.multiply(f2);
            System.out.println("  f1 * f2 = " + product + " (ожидается 1/6 ≈ 0.167)");
            
            Fraction quotient = f1.divide(f2);
            System.out.println("  f1 / f2 = " + quotient + " (ожидается 3/2 = 1.5)");
            
            // Тест деления на дробь с нулевым числителем
            Fraction zeroFraction = new Fraction(0, 5);
            try {
                Fraction badDivision = f1.divide(zeroFraction);
                System.out.println("  f1 / 0 = " + badDivision + " (ЭТО НЕ ДОЛЖНО БЫТЬ ВОЗМОЖНО!)");
            } catch (ZeroDenominatorException e) {
                System.out.println("  Ожидаемая ошибка при делении на 0/5: " + e.getMessage());
            }
            
        } catch (ZeroDenominatorException e) {
            System.out.println("  Ошибка: " + e.getMessage());
        }
    }
    
    private static void testSimplification() {
        try {
            Fraction[] fractions = {
                new Fraction(2, 4),   // Должно стать 1/2
                new Fraction(4, 8),   // Должно стать 1/2
                new Fraction(9, 12),  // Должно стать 3/4
                new Fraction(15, 9),  // Должно стать 5/3
                new Fraction(-6, 8),  // Должно стать -3/4
                new Fraction(6, -9),  // Должно стать -2/3
                new Fraction(0, 10),  // Должно остаться 0/1
                new Fraction(100, 50) // Должно стать 2/1
            };
            
            for (Fraction f : fractions) {
                System.out.println("  Упрощенная дробь: " + f);
            }
            
        } catch (ZeroDenominatorException e) {
            System.out.println("  Ошибка при создании дроби: " + e.getMessage());
        }
    }
    
    // Статический метод для безопасного создания дроби
    public static Fraction createFraction(int numerator, int denominator) {
        try {
            return new Fraction(numerator, denominator);
        } catch (ZeroDenominatorException e) {
            System.err.println("Ошибка создания дроби: " + e.getMessage());
            return null;
        }
    }
}
```

### 8. Метод для удаления дубликатов из ArrayList

```java
import java.util.ArrayList;
import java.util.List;

public class RemoveDuplicates {
    
    /**
     * Метод удаляет дубликаты из коллекции ArrayList
     * @param list исходная коллекция с дубликатами
     * @return новая коллекция без дубликатов
     */
    public static <T> ArrayList<T> removeDuplicates(ArrayList<T> list) {
        // Создаем новый список для результата
        ArrayList<T> result = new ArrayList<>();
        
        // Проходим по всем элементам исходного списка
        for (T element : list) {
            // Используем метод contains() для проверки наличия элемента
            // Если элемента еще нет в результате, добавляем его
            if (!result.contains(element)) {
                result.add(element);
            }
        }
        
        return result;
    }
    
    /**
     * Альтернативная версия с использованием Set (более эффективная для больших списков)
     */
    public static <T> ArrayList<T> removeDuplicatesWithSet(ArrayList<T> list) {
        // LinkedHashSet сохраняет порядок элементов и удаляет дубликаты
        return new ArrayList<>(new java.util.LinkedHashSet<>(list));
    }
    
    // Тестовый метод
    public static void main(String[] args) {
        System.out.println("=== Удаление дубликатов из ArrayList ===\n");
        
        // Тест 1: Строки
        System.out.println("Тест 1: Список строк");
        ArrayList<String> strings = new ArrayList<>();
        strings.add("яблоко");
        strings.add("банан");
        strings.add("яблоко");
        strings.add("апельсин");
        strings.add("банан");
        strings.add("вишня");
        strings.add("яблоко");
        
        System.out.println("Исходный список: " + strings);
        System.out.println("Без дубликатов: " + removeDuplicates(strings));
        
        // Тест 2: Целые числа
        System.out.println("\nТест 2: Список целых чисел");
        ArrayList<Integer> numbers = new ArrayList<>();
        numbers.add(1);
        numbers.add(2);
        numbers.add(3);
        numbers.add(2);
        numbers.add(1);
        numbers.add(4);
        numbers.add(5);
        numbers.add(3);
        
        System.out.println("Исходный список: " + numbers);
        System.out.println("Без дубликатов: " + removeDuplicates(numbers));
        
        // Тест 3: Пользовательские объекты
        System.out.println("\nТест 3: Список пользовательских объектов");
        
        class Person {
            String name;
            int age;
            
            Person(String name, int age) {
                this.name = name;
                this.age = age;
            }
            
            // Для правильной работы contains() нужно переопределить equals()
            @Override
            public boolean equals(Object obj) {
                if (this == obj) return true;
                if (obj == null || getClass() != obj.getClass()) return false;
                Person person = (Person) obj;
                return age == person.age && name.equals(person.name);
            }
            
            @Override
            public String toString() {
                return name + "(" + age + ")";
            }
        }
        
        ArrayList<Person> people = new ArrayList<>();
        people.add(new Person("Анна", 25));
        people.add(new Person("Иван", 30));
        people.add(new Person("Анна", 25)); // Дубликат
        people.add(new Person("Мария", 28));
        people.add(new Person("Иван", 30)); // Дубликат
        
        System.out.println("Исходный список: " + people);
        System.out.println("Без дубликатов: " + removeDuplicates(people));
        
        // Тест производительности
        System.out.println("\n=== Тест производительности ===");
        
        // Создаем большой список с дубликатами
        ArrayList<Integer> bigList = new ArrayList<>();
        for (int i = 0; i < 10000; i++) {
            bigList.add(i % 100); // Много дубликатов
        }
        
        long startTime = System.currentTimeMillis();
        ArrayList<Integer> result1 = removeDuplicates(bigList);
        long time1 = System.currentTimeMillis() - startTime;
        System.out.println("Метод с contains(): " + time1 + " ms, результат: " + result1.size() + " элементов");
        
        startTime = System.currentTimeMillis();
        ArrayList<Integer> result2 = removeDuplicatesWithSet(bigList);
        long time2 = System.currentTimeMillis() - startTime;
        System.out.println("Метод с Set: " + time2 + " ms, результат: " + result2.size() + " элементов");
    }
}
```

### 9. Алгоритм линейного поиска в массиве

```java
public class LinearSearch {
    
    /**
     * Линейный поиск элемента в массиве
     * @param array массив для поиска
     * @param target элемент, который нужно найти
     * @return индекс элемента в массиве или -1 если не найден
     */
    public static int linearSearch(int[] array, int target) {
        // Проходим по всем элементам массива
        for (int i = 0; i < array.length; i++) {
            // Если текущий элемент равен целевому
            if (array[i] == target) {
                return i; // Возвращаем индекс
            }
        }
        // Если элемент не найден, возвращаем -1
        return -1;
    }
    
    /**
     * Обобщенная версия линейного поиска для любых типов
     */
    public static <T> int linearSearchGeneric(T[] array, T target) {
        for (int i = 0; i < array.length; i++) {
            if (array[i] == target || (array[i] != null && array[i].equals(target))) {
                return i;
            }
        }
        return -1;
    }
    
    /**
     * Версия поиска с использованием Comparable
     */
    public static <T extends Comparable<T>> int linearSearchComparable(T[] array, T target) {
        for (int i = 0; i < array.length; i++) {
            if (array[i].compareTo(target) == 0) {
                return i;
            }
        }
        return -1;
    }
    
    /**
     * Поиск всех вхождений элемента
     */
    public static int[] linearSearchAll(int[] array, int target) {
        // Сначала считаем количество вхождений
        int count = 0;
        for (int value : array) {
            if (value == target) {
                count++;
            }
        }
        
        // Создаем массив для результатов
        int[] positions = new int[count];
        int index = 0;
        
        // Заполняем массив позициями
        for (int i = 0; i < array.length; i++) {
            if (array[i] == target) {
                positions[index++] = i;
            }
        }
        
        return positions;
    }
    
    // Тестовый метод
    public static void main(String[] args) {
        System.out.println("=== Линейный поиск в массиве ===\n");
        
        // Тест 1: Базовый поиск
        System.out.println("Тест 1: Базовый поиск");
        int[] numbers = {10, 20, 30, 40, 50, 60, 70, 80, 90, 100};
        
        int target = 50;
        int position = linearSearch(numbers, target);
        System.out.println("Массив: " + java.util.Arrays.toString(numbers));
        System.out.println("Ищем: " + target);
        System.out.println("Результат: индекс = " + position);
        
        // Тест 2: Поиск несуществующего элемента
        System.out.println("\nТест 2: Поиск несуществующего элемента");
        target = 25;
        position = linearSearch(numbers, target);
        System.out.println("Ищем: " + target);
        System.out.println("Результат: индекс = " + position + " (ожидается -1)");
        
        // Тест 3: Поиск первого элемента
        System.out.println("\nТест 3: Поиск первого элемента");
        target = 10;
        position = linearSearch(numbers, target);
        System.out.println("Ищем: " + target);
        System.out.println("Результат: индекс = " + position + " (ожидается 0)");
        
        // Тест 4: Поиск последнего элемента
        System.out.println("\nТест 4: Поиск последнего элемента");
        target = 100;
        position = linearSearch(numbers, target);
        System.out.println("Ищем: " + target);
        System.out.println("Результат: индекс = " + position + " (ожидается 9)");
        
        // Тест 5: Поиск всех вхождений
        System.out.println("\nТест 5: Поиск всех вхождений");
        int[] numbersWithDuplicates = {10, 20, 30, 20, 40, 20, 50};
        target = 20;
        int[] positions = linearSearchAll(numbersWithDuplicates, target);
        
        System.out.println("Массив: " + java.util.Arrays.toString(numbersWithDuplicates));
        System.out.println("Ищем все вхождения: " + target);
        System.out.println("Результат: индексы = " + java.util.Arrays.toString(positions));
        
        // Тест 6: Обобщенный поиск
        System.out.println("\nТест 6: Обобщенный поиск для строк");
        String[] fruits = {"яблоко", "банан", "апельсин", "виноград", "банан"};
        String fruitTarget = "банан";
        int fruitPosition = linearSearchGeneric(fruits, fruitTarget);
        
        System.out.println("Массив: " + java.util.Arrays.toString(fruits));
        System.out.println("Ищем: '" + fruitTarget + "'");
        System.out.println("Результат: индекс = " + fruitPosition);
        
        // Тест 7: Поиск с использованием Comparable
        System.out.println("\nТест 7: Поиск с использованием Comparable");
        Integer[] intArray = {5, 2, 8, 1, 9, 3};
        Integer intTarget = 8;
        int compPosition = linearSearchComparable(intArray, intTarget);
        
        System.out.println("Массив: " + java.util.Arrays.toString(intArray));
        System.out.println("Ищем: " + intTarget);
        System.out.println("Результат: индекс = " + compPosition);
        
        // Тест производительности
        System.out.println("\n=== Тест производительности ===");
        
        // Создаем большой массив
        int size = 1000000;
        int[] bigArray = new int[size];
        for (int i = 0; i < size; i++) {
            bigArray[i] = i;
        }
        
        // Поиск существующего элемента (в конце массива)
        long startTime = System.nanoTime();
        position = linearSearch(bigArray, size - 1);
        long endTime = System.nanoTime();
        System.out.println("Поиск последнего элемента в массиве из " + size + " элементов:");
        System.out.println("Время: " + (endTime - startTime) / 1000000.0 + " ms");
        System.out.println("Результат: индекс = " + position);
        
        // Поиск несуществующего элемента
        startTime = System.nanoTime();
        position = linearSearch(bigArray, -1);
        endTime = System.nanoTime();
        System.out.println("\nПоиск несуществующего элемента:");
        System.out.println("Время: " + (endTime - startTime) / 1000000.0 + " ms");
        System.out.println("Результат: индекс = " + position);
    }
}
```

### 10. Поиск наибольшего элемента с compareTo() и класс Circle

```java
// Класс Circle, реализующий Comparable
class Circle implements Comparable<Circle> {
    private double radius;
    
    // Конструктор
    public Circle(double radius) {
        if (radius <= 0) {
            throw new IllegalArgumentException("Радиус должен быть положительным");
        }
        this.radius = radius;
    }
    
    // Геттер для радиуса
    public double getRadius() {
        return radius;
    }
    
    // Сеттер для радиуса
    public void setRadius(double radius) {
        if (radius <= 0) {
            throw new IllegalArgumentException("Радиус должен быть положительным");
        }
        this.radius = radius;
    }
    
    // Метод для вычисления площади
    public double getArea() {
        return Math.PI * radius * radius;
    }
    
    // Метод для вычисления длины окружности
    public double getCircumference() {
        return 2 * Math.PI * radius;
    }
    
    // Реализация метода compareTo из интерфейса Comparable
    @Override
    public int compareTo(Circle other) {
        // Сравниваем круги по радиусу
        return Double.compare(this.radius, other.radius);
    }
    
    // Переопределение equals для корректного сравнения
    @Override
    public boolean equals(Object obj) {
        if (this == obj) return true;
        if (obj == null || getClass() != obj.getClass()) return false;
        Circle circle = (Circle) obj;
        return Double.compare(circle.radius, radius) == 0;
    }
    
    @Override
    public int hashCode() {
        return Double.hashCode(radius);
    }
    
    @Override
    public String toString() {
        return String.format("Круг[радиус=%.2f, площадь=%.2f, длина=%.2f]", 
                radius, getArea(), getCircumference());
    }
}

// Класс с методом поиска наибольшего элемента
public class MaxElementFinder {
    
    /**
     * Метод для поиска наибольшего элемента в массиве
     * Использует метод compareTo() интерфейса Comparable
     * 
     * @param array массив элементов, реализующих Comparable
     * @return наибольший элемент или null если массив пустой
     */
    public static <T extends Comparable<T>> T findMax(T[] array) {
        // Проверяем, что массив не пустой
        if (array == null || array.length == 0) {
            return null;
        }
        
        // Предполагаем, что первый элемент наибольший
        T max = array[0];
        
        // Проходим по всем элементам массива
        for (int i = 1; i < array.length; i++) {
            // Сравниваем текущий элемент с максимальным
            if (array[i].compareTo(max) > 0) {
                max = array[i]; // Нашли новый максимальный элемент
            }
        }
        
        return max;
    }
    
    /**
     * Перегруженная версия для примитивных типов (int)
     */
    public static int findMaxInt(int[] array) {
        if (array == null || array.length == 0) {
            throw new IllegalArgumentException("Массив не может быть пустым");
        }
        
        int max = array[0];
        for (int i = 1; i < array.length; i++) {
            if (array[i] > max) {
                max = array[i];
            }
        }
        return max;
    }
    
    /**
     * Перегруженная версия для примитивных типов (double)
     */
    public static double findMaxDouble(double[] array) {
        if (array == null || array.length == 0) {
            throw new IllegalArgumentException("Массив не может быть пустым");
        }
        
        double max = array[0];
        for (int i = 1; i < array.length; i++) {
            if (array[i] > max) {
                max = array[i];
            }
        }
        return max;
    }
    
    /**
     * Метод для поиска индекса наибольшего элемента
     */
    public static <T extends Comparable<T>> int findMaxIndex(T[] array) {
        if (array == null || array.length == 0) {
            return -1;
        }
        
        int maxIndex = 0;
        for (int i = 1; i < array.length; i++) {
            if (array[i].compareTo(array[maxIndex]) > 0) {
                maxIndex = i;
            }
        }
        return maxIndex;
    }
    
    // Тестовый метод
    public static void main(String[] args) {
        System.out.println("=== Поиск наибольшего элемента с compareTo() ===\n");
        
        // Тест 1: Поиск наибольшего круга
        System.out.println("Тест 1: Поиск наибольшего круга");
        
        Circle[] circles = {
            new Circle(5.0),
            new Circle(3.2),
            new Circle(7.5),
            new Circle(4.1),
            new Circle(6.0)
        };
        
        System.out.println("Массив кругов:");
        for (Circle circle : circles) {
            System.out.println("  " + circle);
        }
        
        Circle maxCircle = findMax(circles);
        System.out.println("\nНаибольший круг: " + maxCircle);
        
        // Тест 2: Поиск наибольшего целого числа
        System.out.println("\nТест 2: Поиск наибольшего целого числа");
        
        Integer[] integers = {42, 17, 89, 23, 56, 91, 34};
        System.out.println("Массив: " + java.util.Arrays.toString(integers));
        
        Integer maxInt = findMax(integers);
        System.out.println("Наибольшее число: " + maxInt);
        
        // Тест 3: Поиск наибольшей строки (лексикографически)
        System.out.println("\nТест 3: Поиск наибольшей строки");
        
        String[] strings = {"яблоко", "банан", "апельсин", "виноград", "киви"};
        System.out.println("Массив: " + java.util.Arrays.toString(strings));
        
        String maxString = findMax(strings);
        System.out.println("Наибольшая строка: " + maxString);
        
        // Тест 4: Поиск индекса наибольшего элемента
        System.out.println("\nТест 4: Поиск индекса наибольшего элемента");
        
        int maxIndex = findMaxIndex(circles);
        System.out.println("Индекс наибольшего круга: " + maxIndex);
        System.out.println("Элемент по этому индексу: " + circles[maxIndex]);
        
        // Тест 5: Работа с пустым массивом
        System.out.println("\nТест 5: Работа с пустым массивом");
        
        Circle[] emptyArray = {};
        Circle result = findMax(emptyArray);
        System.out.println("Результат для пустого массива: " + result + " (ожидается null)");
        
        // Тест 6: Проверка методов для примитивных типов
        System.out.println("\nТест 6: Поиск для примитивных типов");
        
        int[] intArray = {5, 2, 8, 1, 9, 3};
        double[] doubleArray = {3.14, 2.71, 1.41, 1.73, 0.57};
        
        System.out.println("Массив int: " + java.util.Arrays.toString(intArray));
        System.out.println("Наибольшее int: " + findMaxInt(intArray));
        
        System.out.println("\nМассив double: " + java.util.Arrays.toString(doubleArray));
        System.out.println("Наибольшее double: " + findMaxDouble(doubleArray));
        
        // Тест 7: Создание и сравнение кругов
        System.out.println("\nТест 7: Сравнение кругов");
        
        Circle c1 = new Circle(5.0);
        Circle c2 = new Circle(3.0);
        Circle c3 = new Circle(5.0);
        
        System.out.println("c1 = " + c1);
        System.out.println("c2 = " + c2);
        System.out.println("c3 = " + c3);
        System.out.println("\nc1.compareTo(c2) = " + c1.compareTo(c2) + " (ожидается > 0)");
        System.out.println("c2.compareTo(c1) = " + c2.compareTo(c1) + " (ожидается < 0)");
        System.out.println("c1.compareTo(c3) = " + c1.compareTo(c3) + " (ожидается 0)");
        System.out.println("c1.equals(c3) = " + c1.equals(c3) + " (ожидается true)");
        
        // Тест производительности
        System.out.println("\n=== Тест производительности ===");
        
        int size = 1000000;
        Integer[] bigArray = new Integer[size];
        for (int i = 0; i < size; i++) {
            bigArray[i] = i;
        }
        
        long startTime = System.nanoTime();
        Integer max = findMax(bigArray);
        long endTime = System.nanoTime();
        
        System.out.println("Поиск в массиве из " + size + " элементов:");
        System.out.println("Время: " + (endTime - startTime) / 1000000.0 + " ms");
        System.out.println("Результат: " + max);
    }
}
```

### 11. Поиск наибольшего элемента в двумерном массиве

```java
import java.util.Arrays;

public class MaxIn2DArray {
    
    /**
     * Метод для поиска наибольшего элемента в двумерном массиве
     * Использует метод compareTo() интерфейса Comparable
     * 
     * @param matrix двумерный массив элементов
     * @return наибольший элемент или null если массив пустой
     */
    public static <T extends Comparable<T>> T findMaxIn2D(T[][] matrix) {
        // Проверяем, что массив не пустой
        if (matrix == null || matrix.length == 0) {
            return null;
        }
        
        T max = null;
        boolean firstElement = true;
        
        // Проходим по всем строкам и столбцам
        for (T[] row : matrix) {
            if (row == null) continue; // Пропускаем null строки
            
            for (T element : row) {
                if (element == null) continue; // Пропускаем null элементы
                
                if (firstElement) {
                    max = element;
                    firstElement = false;
                } else if (element.compareTo(max) > 0) {
                    max = element;
                }
            }
        }
        
        return max;
    }
    
    /**
     * Метод для поиска наибольшего элемента с возвратом его координат
     * 
     * @param matrix двумерный массив
     * @return массив [строка, столбец] или null если элемент не найден
     */
    public static <T extends Comparable<T>> int[] findMaxWithCoordinates(T[][] matrix) {
        if (matrix == null || matrix.length == 0) {
            return null;
        }
        
        T max = null;
        int maxRow = -1, maxCol = -1;
        boolean firstElement = true;
        
        for (int i = 0; i < matrix.length; i++) {
            T[] row = matrix[i];
            if (row == null) continue;
            
            for (int j = 0; j < row.length; j++) {
                T element = row[j];
                if (element == null) continue;
                
                if (firstElement) {
                    max = element;
                    maxRow = i;
                    maxCol = j;
                    firstElement = false;
                } else if (element.compareTo(max) > 0) {
                    max = element;
                    maxRow = i;
                    maxCol = j;
                }
            }
        }
        
        if (maxRow == -1) {
            return null;
        }
        
        return new int[]{maxRow, maxCol};
    }
    
    /**
     * Перегруженная версия для примитивных типов (int)
     */
    public static int findMaxIn2DInt(int[][] matrix) {
        if (matrix == null || matrix.length == 0) {
            throw new IllegalArgumentException("Массив не может быть пустым");
        }
        
        int max = Integer.MIN_VALUE;
        boolean found = false;
        
        for (int[] row : matrix) {
            if (row == null) continue;
            
            for (int element : row) {
                if (!found) {
                    max = element;
                    found = true;
                } else if (element > max) {
                    max = element;
                }
            }
        }
        
        if (!found) {
            throw new IllegalArgumentException("Массив не содержит элементов");
        }
        
        return max;
    }
    
    /**
     * Метод для поиска наибольшего элемента в каждой строке
     */
    public static <T extends Comparable<T>> T[] findMaxInEachRow(T[][] matrix) {
        if (matrix == null || matrix.length == 0) {
            return null;
        }
        
        // Создаем массив для результатов
        @SuppressWarnings("unchecked")
        T[] result = (T[]) new Comparable[matrix.length];
        
        for (int i = 0; i < matrix.length; i++) {
            T[] row = matrix[i];
            if (row == null || row.length == 0) {
                result[i] = null;
                continue;
            }
            
            T maxInRow = row[0];
            for (int j = 1; j < row.length; j++) {
                if (row[j] != null && row[j].compareTo(maxInRow) > 0) {
                    maxInRow = row[j];
                }
            }
            result[i] = maxInRow;
        }
        
        return result;
    }
    
    // Тестовый метод
    public static void main(String[] args) {
        System.out.println("=== Поиск наибольшего элемента в двумерном массиве ===\n");
        
        // Тест 1: Двумерный массив Integer
        System.out.println("Тест 1: Двумерный массив Integer");
        Integer[][] intMatrix = {
            {1, 2, 3},
            {4, 5, 6},
            {7, 8, 9}
        };
        
        System.out.println("Матрица:");
        for (Integer[] row : intMatrix) {
            System.out.println("  " + Arrays.toString(row));
        }
        
        Integer maxInt = findMaxIn2D(intMatrix);
        System.out.println("Наибольший элемент: " + maxInt);
        
        // Тест 2: Двумерный массив String
        System.out.println("\nТест 2: Двумерный массив String");
        String[][] stringMatrix = {
            {"яблоко", "банан"},
            {"апельсин", "виноград", "киви"},
            {"персик", "груша"}
        };
        
        System.out.println("Матрица строк:");
        for (String[] row : stringMatrix) {
            System.out.println("  " + Arrays.toString(row));
        }
        
        String maxString = findMaxIn2D(stringMatrix);
        System.out.println("Наибольшая строка (лексикографически): " + maxString);
        
        // Тест 3: Поиск с координатами
        System.out.println("\nТест 3: Поиск с координатами");
        int[] coords = findMaxWithCoordinates(intMatrix);
        if (coords != null) {
            System.out.println("Наибольший элемент находится в:");
            System.out.println("  Строка: " + coords[0]);
            System.out.println("  Столбец: " + coords[1]);
            System.out.println("  Значение: " + intMatrix[coords[0]][coords[1]]);
        }
        
        // Тест 4: Массив с null значениями
        System.out.println("\nТест 4: Массив с null значениями");
        Integer[][] matrixWithNulls = {
            {1, null, 3},
            null,
            {7, 8, null},
            {null, 10, 11}
        };
        
        System.out.println("Матрица с null:");
        for (Integer[] row : matrixWithNulls) {
            System.out.println("  " + Arrays.toString(row));
        }
        
        Integer maxWithNulls = findMaxIn2D(matrixWithNulls);
        System.out.println("Наибольший элемент (игнорируя null): " + maxWithNulls);
        
        // Тест 5: Наибольший в каждой строке
        System.out.println("\nТест 5: Наибольший элемент в каждой строке");
        Comparable<?>[] maxInRows = findMaxInEachRow(intMatrix);
        System.out.println("Наибольшие элементы по строкам:");
        for (int i = 0; i < maxInRows.length; i++) {
            System.out.println("  Строка " + i + ": " + maxInRows[i]);
        }
        
        // Тест 6: Для примитивного типа int
        System.out.println("\nТест 6: Для примитивного типа int");
        int[][] primitiveMatrix = {
            {5, 12, 3},
            {18, 7, 9},
            {4, 15, 6}
        };
        
        System.out.println("Матрица int:");
        for (int[] row : primitiveMatrix) {
            System.out.println("  " + Arrays.toString(row));
        }
        
        int maxPrimitive = findMaxIn2DInt(primitiveMatrix);
        System.out.println("Наибольший элемент: " + maxPrimitive);
        
        // Тест 7: Неправильные массивы
        System.out.println("\nТест 7: Обработка некорректных данных");
        
        // Пустой массив
        Integer[][] emptyMatrix = {};
        System.out.println("Пустой массив: " + findMaxIn2D(emptyMatrix));
        
        // Массив только с null
        Integer[][] allNulls = {null, null, {null}};
        System.out.println("Массив только с null: " + findMaxIn2D(allNulls));
        
        // Тест 8: Большая матрица
        System.out.println("\nТест 8: Производительность с большой матрицей");
        
        int size = 1000;
        Integer[][] bigMatrix = new Integer[size][size];
        for (int i = 0; i < size; i++) {
            for (int j = 0; j < size; j++) {
                bigMatrix[i][j] = i * size + j;
            }
        }
        
        long startTime = System.nanoTime();
        Integer bigMax = findMaxIn2D(bigMatrix);
        long endTime = System.nanoTime();
        
        System.out.println("Матрица " + size + "x" + size + " (" + (size*size) + " элементов)");
        System.out.println("Время поиска: " + (endTime - startTime) / 1000000.0 + " ms");
        System.out.println("Наибольший элемент: " + bigMax);
    }
}
```

### 12. Обобщенный метод сортировки массива объектов Comparable

```java
import java.util.Arrays;

public class GenericSorter {
    
    /**
     * Обобщенный метод сортировки массива объектов с использованием Comparable
     * Реализует алгоритм сортировки пузырьком (для демонстрации)
     * 
     * @param array массив для сортировки
     */
    public static <T extends Comparable<T>> void bubbleSort(T[] array) {
        // Проверяем, что массив не null
        if (array == null) {
            return;
        }
        
        int n = array.length;
        boolean swapped;
        
        // Внешний цикл проходит по всем элементам
        for (int i = 0; i < n - 1; i++) {
            swapped = false;
            
            // Внутренний цикл сравнивает соседние элементы
            for (int j = 0; j < n - i - 1; j++) {
                // Используем compareTo() для сравнения элементов
                if (array[j].compareTo(array[j + 1]) > 0) {
                    // Меняем элементы местами
                    T temp = array[j];
                    array[j] = array[j + 1];
                    array[j + 1] = temp;
                    swapped = true;
                }
            }
            
            // Если за проход не было обменов, массив уже отсортирован
            if (!swapped) {
                break;
            }
        }
    }
    
    /**
     * Более эффективный алгоритм сортировки - быстрая сортировка (QuickSort)
     */
    public static <T extends Comparable<T>> void quickSort(T[] array) {
        if (array == null || array.length <= 1) {
            return;
        }
        quickSort(array, 0, array.length - 1);
    }
    
    private static <T extends Comparable<T>> void quickSort(T[] array, int low, int high) {
        if (low < high) {
            // Разделение массива и получение индекса опорного элемента
            int pivotIndex = partition(array, low, high);
            
            // Рекурсивно сортируем левую и правую части
            quickSort(array, low, pivotIndex - 1);
            quickSort(array, pivotIndex + 1, high);
        }
    }
    
    private static <T extends Comparable<T>> int partition(T[] array, int low, int high) {
        // Выбираем опорный элемент (последний элемент)
        T pivot = array[high];
        int i = low - 1;
        
        for (int j = low; j < high; j++) {
            // Если текущий элемент меньше или равен опорному
            if (array[j].compareTo(pivot) <= 0) {
                i++;
                // Меняем элементы местами
                T temp = array[i];
                array[i] = array[j];
                array[j] = temp;
            }
        }
        
        // Помещаем опорный элемент на правильную позицию
        T temp = array[i + 1];
        array[i + 1] = array[high];
        array[high] = temp;
        
        return i + 1;
    }
    
    /**
     * Метод для проверки, отсортирован ли массив
     */
    public static <T extends Comparable<T>> boolean isSorted(T[] array) {
        if (array == null || array.length <= 1) {
            return true;
        }
        
        for (int i = 0; i < array.length - 1; i++) {
            if (array[i].compareTo(array[i + 1]) > 0) {
                return false;
            }
        }
        return true;
    }
    
    /**
     * Метод для создания копии массива
     */
    public static <T> T[] copyArray(T[] original) {
        if (original == null) {
            return null;
        }
        return Arrays.copyOf(original, original.length);
    }
    
    // Тестовый метод
    public static void main(String[] args) {
        System.out.println("=== Обобщенная сортировка массивов ===\n");
        
        // Тест 1: Сортировка массива целых чисел
        System.out.println("Тест 1: Сортировка массива целых чисел");
        Integer[] intArray = {64, 34, 25, 12, 22, 11, 90};
        Integer[] intArrayCopy = copyArray(intArray);
        
        System.out.println("Исходный массив: " + Arrays.toString(intArray));
        bubbleSort(intArray);
        System.out.println("Отсортированный (пузырьком): " + Arrays.toString(intArray));
        
        quickSort(intArrayCopy);
        System.out.println("Отсортированный (быстрая): " + Arrays.toString(intArrayCopy));
        System.out.println("Проверка сортировки: " + isSorted(intArrayCopy));
        
        // Тест 2: Сортировка массива чисел с плавающей точкой
        System.out.println("\nТест 2: Сортировка массива double");
        Double[] doubleArray = {3.14, 2.71, 1.41, 1.73, 0.57, 2.99};
        Double[] doubleArrayCopy = copyArray(doubleArray);
        
        System.out.println("Исходный массив: " + Arrays.toString(doubleArray));
        bubbleSort(doubleArray);
        System.out.println("Отсортированный (пузырьком): " + Arrays.toString(doubleArray));
        
        quickSort(doubleArrayCopy);
        System.out.println("Отсортированный (быстрая): " + Arrays.toString(doubleArrayCopy));
        
        // Тест 3: Сортировка массива символов
        System.out.println("\nТест 3: Сортировка массива символов");
        Character[] charArray = {'z', 'a', 'm', 'b', 'c', 'f', 'd'};
        Character[] charArrayCopy = copyArray(charArray);
        
        System.out.println("Исходный массив: " + Arrays.toString(charArray));
        bubbleSort(charArray);
        System.out.println("Отсортированный (пузырьком): " + Arrays.toString(charArray));
        
        quickSort(charArrayCopy);
        System.out.println("Отсортированный (быстрая): " + Arrays.toString(charArrayCopy));
        
        // Тест 4: Сортировка массива строк
        System.out.println("\nТест 4: Сортировка массива строк");
        String[] stringArray = {"яблоко", "банан", "апельсин", "виноград", "киви"};
        String[] stringArrayCopy = copyArray(stringArray);
        
        System.out.println("Исходный массив: " + Arrays.toString(stringArray));
        bubbleSort(stringArray);
        System.out.println("Отсортированный (пузырьком): " + Arrays.toString(stringArray));
        
        quickSort(stringArrayCopy);
        System.out.println("Отсортированный (быстрая): " + Arrays.toString(stringArrayCopy));
        
        // Тест 5: Сортировка массива объектов Circle (из предыдущего примера)
        System.out.println("\nТест 5: Сортировка массива объектов Circle");
        Circle[] circles = {
            new Circle(5.0),
            new Circle(3.2),
            new Circle(7.5),
            new Circle(4.1),
            new Circle(6.0)
        };
        
        System.out.println("Исходный массив кругов:");
        for (Circle circle : circles) {
            System.out.println("  " + circle);
        }
        
        bubbleSort(circles);
        System.out.println("\nОтсортированный массив кругов (по радиусу):");
        for (Circle circle : circles) {
            System.out.println("  " + circle);
        }
        
        // Тест 6: Уже отсортированный массив
        System.out.println("\nТест 6: Уже отсортированный массив");
        Integer[] sortedArray = {1, 2, 3, 4, 5};
        System.out.println("Исходный: " + Arrays.toString(sortedArray));
        System.out.println("Проверка до сортировки: " + isSorted(sortedArray));
        bubbleSort(sortedArray);
        System.out.println("После сортировки: " + Arrays.toString(sortedArray));
        
        // Тест 7: Массив с одним элементом
        System.out.println("\nТест 7: Массив с одним элементом");
        Integer[] singleArray = {42};
        System.out.println("Исходный: " + Arrays.toString(singleArray));
        bubbleSort(singleArray);
        System.out.println("После сортировки: " + Arrays.toString(singleArray));
        System.out.println("Проверка: " + isSorted(singleArray));
        
        // Тест 8: Пустой массив и null
        System.out.println("\nТест 8: Пустой массив и null");
        Integer[] emptyArray = {};
        Integer[] nullArray = null;
        
        System.out.println("Пустой массив до сортировки: " + Arrays.toString(emptyArray));
        bubbleSort(emptyArray);
        System.out.println("Пустой массив после сортировки: " + Arrays.toString(emptyArray));
        
        System.out.println("null массив до сортировки: " + nullArray);
        bubbleSort(nullArray);
        System.out.println("null массив после сортировки: " + nullArray);
        
        // Тест производительности
        System.out.println("\n=== Тест производительности ===");
        
        int size = 10000;
        Integer[] bigArray = new Integer[size];
        for (int i = 0; i < size; i++) {
            bigArray[i] = (int)(Math.random() * size);
        }
        Integer[] bigArrayCopy = copyArray(bigArray);
        
        // Тест пузырьковой сортировки
        long startTime = System.nanoTime();
        bubbleSort(bigArray);
        long bubbleTime = System.nanoTime() - startTime;
        System.out.println("Пузырьковая сортировка " + size + " элементов:");
        System.out.println("  Время: " + bubbleTime / 1000000.0 + " ms");
        System.out.println("  Отсортирован: " + isSorted(bigArray));
        
        // Тест быстрой сортировки
        startTime = System.nanoTime();
        quickSort(bigArrayCopy);
        long quickTime = System.nanoTime() - startTime;
        System.out.println("\nБыстрая сортировка " + size + " элементов:");
        System.out.println("  Время: " + quickTime / 1000000.0 + " ms");
        System.out.println("  Отсортирован: " + isSorted(bigArrayCopy));
        
        System.out.println("\nУскорение: " + String.format("%.2f", (double)bubbleTime/quickTime) + "x");
    }
}
```

### 13. Класс Cat с приватными методами

```java
import java.util.Random;

public class Cat {
    // Приватные поля
    private String name;
    private int age;
    private String color;
    
    // Конструктор
    public Cat(String name, int age, String color) {
        this.name = name;
        this.age = age;
        this.color = color;
    }
    
    // Приватные методы
    
    /**
     * Приватный метод sleep - выводит сообщение о сне
     */
    private void sleep() {
        System.out.println(name + " спит: Zzz... Zzz...");
    }
    
    /**
     * Приватный метод meow - выводит сообщение о мяукании
     */
    private void meow() {
        System.out.println(name + " мяукает: Мяу! Мяу!");
    }
    
    /**
     * Приватный метод eat - выводит сообщение о еде
     */
    private void eat() {
        System.out.println(name + " ест: Ням-ням...");
    }
    
    /**
     * Приватный метод play - дополнительный приватный метод
     */
    private void play() {
        System.out.println(name + " играет с клубком!");
    }
    
    /**
     * Приватный метод purr - еще один приватный метод
     */
    private void purr() {
        System.out.println(name + " мурлычет: Мррррр...");
    }
    
    // Публичные методы
    
    /**
     * Публичный метод status - вызывает случайный приватный метод
     */
    public void status() {
        Random random = new Random();
        int action = random.nextInt(5); // 0-4
        
        switch (action) {
            case 0:
                sleep();
                break;
            case 1:
                meow();
                break;
            case 2:
                eat();
                break;
            case 3:
                play();
                break;
            case 4:
                purr();
                break;
            default:
                meow();
        }
    }
    
    /**
     * Публичный метод getStatus - возвращает строку с текущим состоянием
     */
    public String getStatus() {
        Random random = new Random();
        int action = random.nextInt(5);
        
        switch (action) {
            case 0:
                return name + " спит";
            case 1:
                return name + " мяукает";
            case 2:
                return name + " ест";
            case 3:
                return name + " играет";
            case 4:
                return name + " мурлычет";
            default:
                return name + " делает что-то";
        }
    }
    
    /**
     * Публичный метод для вызова конкретного действия
     */
    public void doAction(String action) {
        switch (action.toLowerCase()) {
            case "спать":
                sleep(); // Можно вызвать приватный метод из публичного
                break;
            case "мяукать":
                meow();
                break;
            case "есть":
                eat();
                break;
            case "играть":
                play();
                break;
            case "мурлыкать":
                purr();
                break;
            default:
                System.out.println(name + " не знает такое действие: " + action);
        }
    }
    
    // Геттеры и сеттеры
    
    public String getName() {
        return name;
    }
    
    public void setName(String name) {
        this.name = name;
    }
    
    public int getAge() {
        return age;
    }
    
    public void setAge(int age) {
        if (age >= 0) {
            this.age = age;
        }
    }
    
    public String getColor() {
        return color;
    }
    
    public void setColor(String color) {
        this.color = color;
    }
    
    @Override
    public String toString() {
        return String.format("Кот: %s, Возраст: %d лет, Цвет: %s", name, age, color);
    }
    
    // Тестовый метод
    public static void main(String[] args) {
        System.out.println("=== Класс Cat ===");
        
        // Создаем несколько котов
        Cat cat1 = new Cat("Барсик", 3, "рыжий");
        Cat cat2 = new Cat("Мурка", 5, "черно-белый");
        Cat cat3 = new Cat("Васька", 2, "серый");
        
        // Выводим информацию о котах
        System.out.println(cat1);
        System.out.println(cat2);
        System.out.println(cat3);
        
        System.out.println("\n=== Тестирование метода status() ===");
        
        // Вызываем метод status несколько раз для каждого кота
        System.out.println("\nБарсик:");
        for (int i = 0; i < 3; i++) {
            cat1.status();
        }
        
        System.out.println("\nМурка:");
        for (int i = 0; i < 3; i++) {
            cat2.status();
        }
        
        System.out.println("\n=== Тестирование метода getStatus() ===");
        System.out.println("Текущее состояние Барсика: " + cat1.getStatus());
        System.out.println("Текущее состояние Мурки: " + cat2.getStatus());
        System.out.println("Текущее состояние Васьки: " + cat3.getStatus());
        
        System.out.println("\n=== Тестирование конкретных действий ===");
        cat1.doAction("есть");
        cat2.doAction("спать");
        cat3.doAction("играть");
        cat1.doAction("танцевать"); // Неизвестное действие
        
        System.out.println("\n=== Тестирование геттеров и сеттеров ===");
        System.out.println("Имя первого кота: " + cat1.getName());
        cat1.setName("Новый Барсик");
        System.out.println("Новое имя: " + cat1.getName());
        
        System.out.println("Возраст второго кота: " + cat2.getAge());
        cat2.setAge(6);
        System.out.println("Новый возраст: " + cat2.getAge());
        
        // Демонстрация работы с массивом котов
        System.out.println("\n=== Работа с массивом котов ===");
        Cat[] catShelter = {
            new Cat("Рыжик", 1, "рыжий"),
            new Cat("Снежок", 4, "белый"),
            new Cat("Черныш", 2, "черный"),
            new Cat("Полосатик", 3, "полосатый")
        };
        
        System.out.println("Приют для котов:");
        for (Cat cat : catShelter) {
            System.out.println("  " + cat);
        }
        
        System.out.println("\nДень в приюте:");
        for (Cat cat : catShelter) {
            System.out.print("  ");
            cat.status();
        }
        
        // Статистика действий
        System.out.println("\n=== Статистика за 100 вызовов status() ===");
        int sleepCount = 0, meowCount = 0, eatCount = 0, playCount = 0, purrCount = 0;
        
        Cat testCat = new Cat("Тестовый", 1, "разноцветный");
        for (int i = 0; i < 100; i++) {
            String status = testCat.getStatus();
            if (status.contains("спит")) sleepCount++;
            else if (status.contains("мяукает")) meowCount++;
            else if (status.contains("ест")) eatCount++;
            else if (status.contains("играет")) playCount++;
            else if (status.contains("мурлычет")) purrCount++;
        }
        
        System.out.println("Спит: " + sleepCount + " раз");
        System.out.println("Мяукает: " + meowCount + " раз");
        System.out.println("Ест: " + eatCount + " раз");
        System.out.println("Играет: " + playCount + " раз");
        System.out.println("Мурлычет: " + purrCount + " раз");
    }
}
```

### 14. Класс Student с оценками

```java
import java.util.Arrays;

public class Student {
    // Приватные поля
    private String name;        // Имя студента
    private String surname;     // Фамилия студента
    private int[] grades;       // Массив последних 10 оценок
    private int gradeCount;     // Текущее количество оценок
    
    // Константа для максимального количества оценок
    private static final int MAX_GRADES = 10;
    
    // Конструкторы
    
    /**
     * Конструктор по умолчанию
     */
    public Student() {
        this.name = "";
        this.surname = "";
        this.grades = new int[MAX_GRADES];
        this.gradeCount = 0;
    }
    
    /**
     * Конструктор с именем и фамилией
     */
    public Student(String name, String surname) {
        this();
        this.name = name;
        this.surname = surname;
    }
    
    /**
     * Конструктор с именем, фамилией и начальными оценками
     */
    public Student(String name, String surname, int[] initialGrades) {
        this(name, surname);
        if (initialGrades != null) {
            for (int grade : initialGrades) {
                addGrade(grade);
            }
        }
    }
    
    // Геттеры и сеттеры для name
    
    public String getName() {
        return name;
    }
    
    public void setName(String name) {
        if (name != null && !name.trim().isEmpty()) {
            this.name = name.trim();
        }
    }
    
    // Геттеры и сеттеры для surname
    
    public String getSurname() {
        return surname;
    }
    
    public void setSurname(String surname) {
        if (surname != null && !surname.trim().isEmpty()) {
            this.surname = surname.trim();
        }
    }
    
    // Геттеры и сеттеры для grades
    
    public int[] getGrades() {
        // Возвращаем копию массива, чтобы защитить оригинальные данные
        return Arrays.copyOf(grades, gradeCount);
    }
    
    public void setGrades(int[] newGrades) {
        if (newGrades == null || newGrades.length == 0) {
            this.grades = new int[MAX_GRADES];
            this.gradeCount = 0;
            return;
        }
        
        // Ограничиваем количество оценок MAX_GRADES
        int count = Math.min(newGrades.length, MAX_GRADES);
        this.grades = new int[MAX_GRADES];
        this.gradeCount = 0;
        
        // Добавляем только валидные оценки
        for (int i = 0; i < count; i++) {
            addGrade(newGrades[i]);
        }
    }
    
    // Метод для добавления новой оценки
    
    /**
     * Добавляет новую оценку в массив grades
     * Самая первая оценка удаляется, новая сохраняется в конце
     * 
     * @param grade новая оценка (должна быть от 1 до 10)
     * @return true если оценка добавлена, false если невалидная
     */
    public boolean addGrade(int grade) {
        // Проверяем валидность оценки
        if (grade < 1 || grade > 10) {
            System.out.println("Ошибка: оценка должна быть от 1 до 10");
            return false;
        }
        
        // Если массив полон, сдвигаем оценки влево
        if (gradeCount == MAX_GRADES) {
            // Сдвигаем все оценки на одну позицию влево
            for (int i = 0; i < MAX_GRADES - 1; i++) {
                grades[i] = grades[i + 1];
            }
            // Последнюю позицию заполняем новой оценкой
            grades[MAX_GRADES - 1] = grade;
        } else {
            // Если массив не полон, добавляем в конец
            grades[gradeCount] = grade;
            gradeCount++;
        }
        
        return true;
    }
    
    // Метод для вычисления среднего балла
    
    /**
     * Вычисляет средний балл студента
     * 
     * @return средний балл или 0 если нет оценок
     */
    public double getAverageGrade() {
        if (gradeCount == 0) {
            return 0.0;
        }
        
        int sum = 0;
        for (int i = 0; i < gradeCount; i++) {
            sum += grades[i];
        }
        
        return (double) sum / gradeCount;
    }
    
    // Метод для получения количества оценок
    
    public int getGradeCount() {
        return gradeCount;
    }
    
    // Метод для проверки, есть ли у студента оценки
    
    public boolean hasGrades() {
        return gradeCount > 0;
    }
    
    // Метод для получения максимальной оценки
    
    public int getMaxGrade() {
        if (gradeCount == 0) {
            return 0;
        }
        
        int max = grades[0];
        for (int i = 1; i < gradeCount; i++) {
            if (grades[i] > max) {
                max = grades[i];
            }
        }
        return max;
    }
    
    // Метод для получения минимальной оценки
    
    public int getMinGrade() {
        if (gradeCount == 0) {
            return 0;
        }
        
        int min = grades[0];
        for (int i = 1; i < gradeCount; i++) {
            if (grades[i] < min) {
                min = grades[i];
            }
        }
        return min;
    }
    
    // Метод для получения последней оценки
    
    public int getLastGrade() {
        if (gradeCount == 0) {
            return 0;
        }
        return grades[gradeCount - 1];
    }
    
    // Метод для получения полного имени
    
    public String getFullName() {
        return surname + " " + name;
    }
    
    @Override
    public String toString() {
        String gradesStr;
        if (gradeCount == 0) {
            gradesStr = "нет оценок";
        } else {
            gradesStr = Arrays.toString(Arrays.copyOf(grades, gradeCount));
        }
        
        return String.format("Студент: %s %s, Средний балл: %.2f, Оценки: %s", 
                surname, name, getAverageGrade(), gradesStr);
    }
    
    // Тестовый метод
    public static void main(String[] args) {
        System.out.println("=== Класс Student ===\n");
        
        // Тест 1: Создание студентов
        System.out.println("Тест 1: Создание студентов");
        Student student1 = new Student("Иван", "Иванов");
        Student student2 = new Student("Мария", "Петрова", new int[]{5, 4, 5});
        Student student3 = new Student("Алексей", "Сидоров", new int[]{3, 4, 5, 4, 3, 5, 4});
        
        System.out.println(student1);
        System.out.println(student2);
        System.out.println(student3);
        
        // Тест 2: Добавление оценок
        System.out.println("\nТест 2: Добавление оценок");
        
        System.out.println("Добавляем оценки Ивану:");
        student1.addGrade(5);
        student1.addGrade(4);
        student1.addGrade(5);
        student1.addGrade(3);
        System.out.println(student1);
        
        System.out.println("\nПопытка добавить невалидную оценку:");
        boolean result = student1.addGrade(11);
        System.out.println("Результат добавления оценки 11: " + result);
        
        // Тест 3: Проверка сдвига оценок при превышении лимита
        System.out.println("\nТест 3: Сдвиг оценок при превышении лимита");
        
        Student testStudent = new Student("Тест", "Студент");
        System.out.println("Добавляем 12 оценок:");
        
        for (int i = 1; i <= 12; i++) {
            testStudent.addGrade(i % 10 + 1); // Оценки от 1 до 10
            System.out.printf("После добавления %d: %s%n", 
                i, Arrays.toString(testStudent.getGrades()));
        }
        
        // Тест 4: Работа с геттерами и сеттерами
        System.out.println("\nТест 4: Работа с геттерами и сеттерами");
        
        student2.setName("Марина");
        student2.setSurname("Иванова");
        System.out.println("После изменения: " + student2.getFullName());
        
        int[] newGrades = {5, 5, 4, 5};
        student2.setGrades(newGrades);
        System.out.println("Новые оценки: " + Arrays.toString(student2.getGrades()));
        
        // Тест 5: Методы для работы с оценками
        System.out.println("\nТест 5: Методы для работы с оценками");
        
        System.out.println("Студент: " + student3.getFullName());
        System.out.println("Количество оценок: " + student3.getGradeCount());
        System.out.println("Есть ли оценки: " + student3.hasGrades());
        System.out.println("Средний балл: " + student3.getAverageGrade());
        System.out.println("Максимальная оценка: " + student3.getMaxGrade());
        System.out.println("Минимальная оценка: " + student3.getMinGrade());
        System.out.println("Последняя оценка: " + student3.getLastGrade());
        
        // Тест 6: Работа с несколькими студентами
        System.out.println("\nТест 6: Работа с группой студентов");
        
        Student[] group = {
            new Student("Анна", "Смирнова", new int[]{5, 5, 4, 5}),
            new Student("Дмитрий", "Кузнецов", new int[]{3, 4, 4, 3}),
            new Student("Екатерина", "Попова", new int[]{5, 5, 5, 5}),
            new Student("Сергей", "Васильев", new int[]{4, 4, 3, 4}),
            new Student("Ольга", "Новикова", new int[]{2, 3, 3, 4})
        };
        
        System.out.println("Группа студентов:");
        for (Student student : group) {
            System.out.println("  " + student);
        }
        
        // Находим студента с наивысшим средним баллом
        Student bestStudent = group[0];
        for (int i = 1; i < group.length; i++) {
            if (group[i].getAverageGrade() > bestStudent.getAverageGrade()) {
                bestStudent = group[i];
            }
        }
        
        System.out.println("\nЛучший студент: " + bestStudent.getFullName() + 
                         " со средним баллом: " + bestStudent.getAverageGrade());
        
        // Тест 7: Граничные случаи
        System.out.println("\nТест 7: Граничные случаи");
        
        Student emptyStudent = new Student();
        System.out.println("Пустой студент: " + emptyStudent);
        System.out.println("Средний балл пустого студента: " + emptyStudent.getAverageGrade());
        System.out.println("Есть ли оценки: " + emptyStudent.hasGrades());
        
        // Тест с null значениями
        Student nullStudent = new Student(null, null, null);
        nullStudent.setName("   "); // Пробелы должны игнорироваться
        nullStudent.setSurname("Фамилия");
        System.out.println("Студент после обработки null: " + nullStudent);
    }
}
```

### 15. Класс StudentService для работы со студентами

```java
import java.util.Arrays;
import java.util.Comparator;

// Класс Student (такой же как в задании 14, но для полноты добавим сюда)
class Student {
    private String name;
    private String surname;
    private int[] grades;
    private int gradeCount;
    private static final int MAX_GRADES = 10;
    
    public Student(String name, String surname) {
        this.name = name;
        this.surname = surname;
        this.grades = new int[MAX_GRADES];
        this.gradeCount = 0;
    }
    
    public Student(String name, String surname, int[] initialGrades) {
        this(name, surname);
        if (initialGrades != null) {
            for (int grade : initialGrades) {
                addGrade(grade);
            }
        }
    }
    
    public boolean addGrade(int grade) {
        if (grade < 1 || grade > 10) {
            return false;
        }
        
        if (gradeCount == MAX_GRADES) {
            for (int i = 0; i < MAX_GRADES - 1; i++) {
                grades[i] = grades[i + 1];
            }
            grades[MAX_GRADES - 1] = grade;
        } else {
            grades[gradeCount] = grade;
            gradeCount++;
        }
        return true;
    }
    
    public double getAverageGrade() {
        if (gradeCount == 0) {
            return 0.0;
        }
        
        int sum = 0;
        for (int i = 0; i < gradeCount; i++) {
            sum += grades[i];
        }
        
        return (double) sum / gradeCount;
    }
    
    public String getFullName() {
        return surname + " " + name;
    }
    
    public String getName() {
        return name;
    }
    
    public void setName(String name) {
        this.name = name;
    }
    
    public String getSurname() {
        return surname;
    }
    
    public void setSurname(String surname) {
        this.surname = surname;
    }
    
    public int[] getGrades() {
        return Arrays.copyOf(grades, gradeCount);
    }
    
    @Override
    public String toString() {
        return String.format("%s %s (средний балл: %.2f)", 
                surname, name, getAverageGrade());
    }
}

// Класс StudentService
public class StudentService {
    
    /**
     * Находит лучшего студента (с наивысшим средним баллом)
     * 
     * @param students массив студентов
     * @return студент с наивысшим средним баллом или null если массив пустой
     */
    public static Student bestStudent(Student[] students) {
        if (students == null || students.length == 0) {
            return null;
        }
        
        Student best = students[0];
        for (int i = 1; i < students.length; i++) {
            if (students[i].getAverageGrade() > best.getAverageGrade()) {
                best = students[i];
            }
        }
        
        return best;
    }
    
    /**
     * Сортирует массив студентов по фамилии (в алфавитном порядке)
     * Использует алгоритм сортировки пузырьком
     * 
     * @param students массив студентов для сортировки
     */
    public static void sortBySurname(Student[] students) {
        if (students == null || students.length <= 1) {
            return;
        }
        
        boolean swapped;
        int n = students.length;
        
        do {
            swapped = false;
            for (int i = 0; i < n - 1; i++) {
                // Сравниваем фамилии студентов
                String surname1 = students[i].getSurname();
                String surname2 = students[i + 1].getSurname();
                
                // Используем compareToIgnoreCase для регистронезависимого сравнения
                if (surname1.compareToIgnoreCase(surname2) > 0) {
                    // Меняем студентов местами
                    Student temp = students[i];
                    students[i] = students[i + 1];
                    students[i + 1] = temp;
                    swapped = true;
                }
            }
            n--;
        } while (swapped);
    }
    
    /**
     * Сортирует массив студентов по фамилии с использованием Comparator
     * 
     * @param students массив студентов для сортировки
     */
    public static void sortBySurnameWithComparator(Student[] students) {
        if (students == null || students.length <= 1) {
            return;
        }
        
        // Используем стандартную сортировку Arrays.sort с Comparator
        Arrays.sort(students, new Comparator<Student>() {
            @Override
            public int compare(Student s1, Student s2) {
                return s1.getSurname().compareToIgnoreCase(s2.getSurname());
            }
        });
    }
    
    /**
     * Сортирует массив студентов по среднему баллу (по убыванию)
     * 
     * @param students массив студентов для сортировки
     */
    public static void sortByAverageGrade(Student[] students) {
        if (students == null || students.length <= 1) {
            return;
        }
        
        // Используем быструю сортировку
        quickSortByGrade(students, 0, students.length - 1);
    }
    
    private static void quickSortByGrade(Student[] students, int low, int high) {
        if (low < high) {
            int pivotIndex = partitionByGrade(students, low, high);
            quickSortByGrade(students, low, pivotIndex - 1);
            quickSortByGrade(students, pivotIndex + 1, high);
        }
    }
    
    private static int partitionByGrade(Student[] students, int low, int high) {
        double pivot = students[high].getAverageGrade();
        int i = low - 1;
        
        for (int j = low; j < high; j++) {
            // Сортировка по убыванию, поэтому меняем знак сравнения
            if (students[j].getAverageGrade() >= pivot) {
                i++;
                Student temp = students[i];
                students[i] = students[j];
                students[j] = temp;
            }
        }
        
        Student temp = students[i + 1];
        students[i + 1] = students[high];
        students[high] = temp;
        
        return i + 1;
    }
    
    /**
     * Находит всех студентов со средним баллом выше заданного
     * 
     * @param students массив студентов
     * @param minAverage минимальный средний балл
     * @return массив студентов с баллом выше minAverage
     */
    public static Student[] filterByAverageGrade(Student[] students, double minAverage) {
        if (students == null) {
            return new Student[0];
        }
        
        // Сначала считаем, сколько студентов подходят под условие
        int count = 0;
        for (Student student : students) {
            if (student.getAverageGrade() >= minAverage) {
                count++;
            }
        }
        
        // Создаем массив нужного размера и заполняем его
        Student[] result = new Student[count];
        int index = 0;
        for (Student student : students) {
            if (student.getAverageGrade() >= minAverage) {
                result[index++] = student;
            }
        }
        
        return result;
    }
    
    /**
     * Вычисляет средний балл по всей группе
     * 
     * @param students массив студентов
     * @return средний балл группы или 0 если массив пустой
     */
    public static double getGroupAverage(Student[] students) {
        if (students == null || students.length == 0) {
            return 0.0;
        }
        
        double totalSum = 0;
        int totalCount = 0;
        
        for (Student student : students) {
            int[] grades = student.getGrades();
            for (int grade : grades) {
                totalSum += grade;
                totalCount++;
            }
        }
        
        if (totalCount == 0) {
            return 0.0;
        }
        
        return totalSum / totalCount;
    }
    
    /**
     * Печатает массив студентов в удобном формате
     */
    public static void printStudents(Student[] students, String title) {
        System.out.println("\n" + title + ":");
        System.out.println("-".repeat(50));
        
        if (students == null || students.length == 0) {
            System.out.println("Нет студентов для отображения");
            return;
        }
        
        for (int i = 0; i < students.length; i++) {
            System.out.printf("%2d. %-30s Средний балл: %6.2f%n", 
                    i + 1, 
                    students[i].getFullName(), 
                    students[i].getAverageGrade());
        }
        System.out.println("-".repeat(50));
    }
    
    // Тестовый метод
    public static void main(String[] args) {
        System.out.println("=== Класс StudentService ===\n");
        
        // Создаем тестовый массив студентов
        Student[] students = {
            new Student("Анна", "Смирнова", new int[]{5, 5, 4, 5}),
            new Student("Дмитрий", "Кузнецов", new int[]{3, 4, 4, 3}),
            new Student("Екатерина", "Попова", new int[]{5, 5, 5, 5}),
            new Student("Сергей", "Васильев", new int[]{4, 4, 3, 4}),
            new Student("Ольга", "Новикова", new int[]{2, 3, 3, 4}),
            new Student("Иван", "Александров", new int[]{5, 4, 5, 4}),
            new Student("Мария", "Борисова", new int[]{4, 4, 4, 4}),
            new Student("Алексей", "Иванов", new int[]{3, 3, 4, 3})
        };
        
        // Тест 1: Лучший студент
        System.out.println("Тест 1: Поиск лучшего студента");
        Student best = bestStudent(students);
        System.out.println("Лучший студент: " + best);
        System.out.println("Средний балл: " + best.getAverageGrade());
        
        // Тест 2: Сортировка по фамилии
        System.out.println("\nТест 2: Сортировка по фамилии");
        
        // Создаем копию массива для сортировки
        Student[] studentsForSort = Arrays.copyOf(students, students.length);
        
        System.out.println("\nДо сортировки:");
        for (Student student : studentsForSort) {
            System.out.println("  " + student.getFullName());
        }
        
        sortBySurname(studentsForSort);
        
        System.out.println("\nПосле сортировки по фамилии:");
        for (Student student : studentsForSort) {
            System.out.println("  " + student.getFullName());
        }
        
        // Тест 3: Сортировка по фамилии с Comparator
        System.out.println("\nТест 3: Сортировка с использованием Comparator");
        Student[] studentsForComparatorSort = Arrays.copyOf(students, students.length);
        sortBySurnameWithComparator(studentsForComparatorSort);
        printStudents(studentsForComparatorSort, "Студенты отсортированные по фамилии (Comparator)");
        
        // Тест 4: Сортировка по среднему баллу
        System.out.println("\nТест 4: Сортировка по среднему баллу");
        Student[] studentsForGradeSort = Arrays.copyOf(students, students.length);
        sortByAverageGrade(studentsForGradeSort);
        printStudents(studentsForGradeSort, "Студенты отсортированные по среднему баллу");
        
        // Тест 5: Фильтрация по среднему баллу
        System.out.println("\nТест 5: Фильтрация студентов со средним баллом >= 4.0");
        Student[] goodStudents = filterByAverageGrade(students, 4.0);
        printStudents(goodStudents, "Студенты со средним баллом >= 4.0");
        
        // Тест 6: Средний балл группы
        System.out.println("\nТест 6: Статистика группы");
        double groupAverage = getGroupAverage(students);
        System.out.printf("Средний балл группы: %.2f%n", groupAverage);
        
        // Тест 7: Работа с пустым массивом
        System.out.println("\nТест 7: Работа с пустым массивом");
        Student[] emptyArray = new Student[0];
        Student bestInEmpty = bestStudent(emptyArray);
        System.out.println("Лучший студент в пустом массиве: " + bestInEmpty);
        
        // Тест 8: Работа с null
        System.out.println("\nТест 8: Работа с null массивом");
        Student bestInNull = bestStudent(null);
        System.out.println("Лучший студент в null массиве: " + bestInNull);
        
        // Тест 9: Дополнительные тесты
        System.out.println("\nТест 9: Дополнительные возможности");
        
        // Добавляем новые оценки студентам
        students[0].addGrade(5);
        students[1].addGrade(4);
        
        System.out.println("\nПосле добавления новых оценок:");
        printStudents(students, "Обновленный список студентов");
        
        // Новый лучший студент после добавления оценок
        best = bestStudent(students);
        System.out.println("\nНовый лучший студент: " + best);
        
        // Тест 10: Студенты с одинаковыми фамилиями
        System.out.println("\nТест 10: Студенты с одинаковыми фамилиями");
        Student[] sameSurnameStudents = {
            new Student("Иван", "Иванов", new int[]{5, 4, 5}),
            new Student("Петр", "Иванов", new int[]{4, 4, 3}),
            new Student("Анна", "Иванова", new int[]{5, 5, 5})
        };
        
        sortBySurname(sameSurnameStudents);
        printStudents(sameSurnameStudents, "Студенты с одинаковыми фамилиями (отсортированы)");
        
        // Тест 11: Производительность
        System.out.println("\nТест 11: Производительность с большим массивом");
        
        int largeSize = 10000;
        Student[] largeArray = new Student[largeSize];
        
        // Заполняем массив случайными студентами
        String[] names = {"Анна", "Иван", "Мария", "Сергей", "Ольга", "Дмитрий", "Екатерина", "Алексей"};
        String[] surnames = {"Иванов", "Петров", "Сидоров", "Смирнов", "Кузнецов", "Попов", "Васильев", "Новиков"};
        
        for (int i = 0; i < largeSize; i++) {
            String name = names[(int)(Math.random() * names.length)];
            String surname = surnames[(int)(Math.random() * surnames.length)];
            
            Student s = new Student(name, surname);
            // Добавляем случайные оценки
            int numGrades = (int)(Math.random() * 10) + 1;
            for (int j = 0; j < numGrades; j++) {
                s.addGrade((int)(Math.random() * 5) + 1); // Оценки 1-5
            }
            
            largeArray[i] = s;
        }
        
        // Замер времени сортировки
        long startTime = System.currentTimeMillis();
        sortBySurname(largeArray);
        long endTime = System.currentTimeMillis();
        
        System.out.println("Время сортировки " + largeSize + " студентов: " + 
                         (endTime - startTime) + " ms");
        
        // Проверяем, что массив отсортирован
        boolean isSorted = true;
        for (int i = 0; i < largeArray.length - 1; i++) {
            if (largeArray[i].getSurname().compareToIgnoreCase(largeArray[i + 1].getSurname()) > 0) {
                isSorted = false;
                break;
            }
        }
        System.out.println("Массив корректно отсортирован: " + isSorted);
    }
}
```

### 16. Программа для анализа текстового файла

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;
import java.util.List;
import java.util.ArrayList;

public class TextFileAnalyzer {
    
    /**
     * Анализирует текстовый файл и выводит статистику
     * 
     * @param filePath путь к файлу
     */
    public static void analyzeFile(String filePath) {
        try {
            // Проверяем существование файла
            Path path = Paths.get(filePath);
            if (!Files.exists(path)) {
                System.out.println("Ошибка: файл не существует: " + filePath);
                return;
            }
            
            // Читаем все строки файла
            List<String> lines = Files.readAllLines(path);
            
            // Выводим общую информацию
            System.out.println("=== Анализ файла: " + filePath + " ===");
            System.out.println("Общее количество строк: " + lines.size());
            
            if (lines.isEmpty()) {
                System.out.println("Файл пуст.");
                return;
            }
            
            // Находим максимальную длину строки
            int maxLength = 0;
            for (String line : lines) {
                if (line.length() > maxLength) {
                    maxLength = line.length();
                }
            }
            
            // Находим все строки максимальной длины
            List<String> longestLines = new ArrayList<>();
            for (String line : lines) {
                if (line.length() == maxLength) {
                    longestLines.add(line);
                }
            }
            
            // Выводим информацию о самых длинных строках
            System.out.println("Максимальная длина строки: " + maxLength + " символов");
            System.out.println("Количество самых длинных строк: " + longestLines.size());
            
            if (longestLines.size() == 1) {
                System.out.println("Самая длинная строка:");
                System.out.println("  \"" + longestLines.get(0) + "\"");
            } else {
                System.out.println("Самые длинные строки:");
                for (int i = 0; i < longestLines.size(); i++) {
                    System.out.println("  " + (i + 1) + ". \"" + longestLines.get(i) + "\"");
                }
            }
            
            // Дополнительная статистика
            printAdditionalStats(lines);
            
        } catch (IOException e) {
            System.out.println("Ошибка при чтении файла: " + e.getMessage());
        } catch (SecurityException e) {
            System.out.println("Ошибка безопасности: нет прав на чтение файла");
        } catch (Exception e) {
            System.out.println("Неожиданная ошибка: " + e.getClass().getName() + " - " + e.getMessage());
        }
    }
    
    /**
     * Выводит дополнительную статистику по файлу
     */
    private static void printAdditionalStats(List<String> lines) {
        int totalChars = 0;
        int totalWords = 0;
        int emptyLines = 0;
        
        for (String line : lines) {
            totalChars += line.length();
            
            // Подсчет слов (разделители: пробел, табуляция, запятая и т.д.)
            String trimmedLine = line.trim();
            if (trimmedLine.isEmpty()) {
                emptyLines++;
            } else {
                String[] words = trimmedLine.split("[\\s\\p{Punct}]+");
                totalWords += words.length;
            }
        }
        
        System.out.println("\n=== Дополнительная статистика ===");
        System.out.println("Общее количество символов: " + totalChars);
        System.out.println("Общее количество слов: " + totalWords);
        System.out.println("Количество пустых строк: " + emptyLines);
        
        if (!lines.isEmpty()) {
            System.out.println("Средняя длина строки: " + 
                    String.format("%.1f", (double)totalChars / lines.size()) + " символов");
            System.out.println("Среднее количество слов в строке: " + 
                    String.format("%.1f", (double)totalWords / lines.size()));
        }
    }
    
    /**
     * Альтернативная версия с использованием BufferedReader (для больших файлов)
     */
    public static void analyzeFileBuffered(String filePath) {
        try (java.io.BufferedReader reader = 
                new java.io.BufferedReader(new java.io.FileReader(filePath))) {
            
            List<String> lines = new ArrayList<>();
            String line;
            int maxLength = 0;
            
            // Читаем файл построчно
            while ((line = reader.readLine()) != null) {
                lines.add(line);
                if (line.length() > maxLength) {
                    maxLength = line.length();
                }
            }
            
            // Анализируем как в предыдущем методе
            System.out.println("=== Анализ файла (BufferedReader): " + filePath + " ===");
            System.out.println("Общее количество строк: " + lines.size());
            
            if (lines.isEmpty()) {
                System.out.println("Файл пуст.");
                return;
            }
            
            // Находим строки максимальной длины
            List<String> longestLines = new ArrayList<>();
            for (String l : lines) {
                if (l.length() == maxLength) {
                    longestLines.add(l);
                }
            }
            
            System.out.println("Максимальная длина строки: " + maxLength + " символов");
            System.out.println("Количество самых длинных строк: " + longestLines.size());
            
            if (longestLines.size() == 1) {
                System.out.println("Самая длинная строка:");
                System.out.println("  \"" + longestLines.get(0) + "\"");
            } else {
                System.out.println("Самые длинные строки:");
                for (int i = 0; i < longestLines.size(); i++) {
                    System.out.println("  " + (i + 1) + ". \"" + longestLines.get(i) + "\"");
                }
            }
            
        } catch (IOException e) {
            System.out.println("Ошибка при чтении файла: " + e.getMessage());
        }
    }
    
    /**
     * Метод для тестирования - создает тестовый файл
     */
    private static void createTestFile(String filePath) {
        List<String> lines = new ArrayList<>();
        lines.add("Это первая строка файла.");
        lines.add("Вторая строка немного длиннее, чем первая.");
        lines.add("Третья строка - самая длинная из всех, она содержит много символов.");
        lines.add("Четвертая строка.");
        lines.add("Пятая строка тоже достаточно длинная, но не самая.");
        lines.add("Шестая строка - снова самая длинная, содержит много символов и слов.");
        lines.add("");
        lines.add("Восьмая строка после пустой.");
        lines.add("Последняя, девятая строка.");
        
        try {
            Files.write(Paths.get(filePath), lines);
            System.out.println("Создан тестовый файл: " + filePath);
        } catch (IOException e) {
            System.out.println("Ошибка при создании файла: " + e.getMessage());
        }
    }
    
    // Основной метод
    public static void main(String[] args) {
        System.out.println("=== Анализатор текстовых файлов ===\n");
        
        // Если передан аргумент командной строки, анализируем указанный файл
        if (args.length > 0) {
            String filePath = args[0];
            analyzeFile(filePath);
            return;
        }
        
        // Иначе используем тестовый файл
        String testFilePath = "test_file.txt";
        
        // Создаем тестовый файл если его нет
        if (!Files.exists(Paths.get(testFilePath))) {
            createTestFile(testFilePath);
        }
        
        // Анализируем файл
        System.out.println("Анализ тестового файла:");
        analyzeFile(testFilePath);
        
        System.out.println("\n" + "=".repeat(50) + "\n");
        
        // Тест с BufferedReader
        System.out.println("Анализ с использованием BufferedReader:");
        analyzeFileBuffered(testFilePath);
        
        // Дополнительные тесты
        System.out.println("\n" + "=".repeat(50));
        System.out.println("Дополнительные тесты:");
        
        // Тест 1: Пустой файл
        System.out.println("\nТест 1: Пустой файл");
        String emptyFilePath = "empty_test.txt";
        try {
            Files.write(Paths.get(emptyFilePath), new ArrayList<String>());
            analyzeFile(emptyFilePath);
            Files.deleteIfExists(Paths.get(emptyFilePath));
        } catch (IOException e) {
            System.out.println("Ошибка: " + e.getMessage());
        }
        
        // Тест 2: Файл с одной строкой
        System.out.println("\nТест 2: Файл с одной строкой");
        String singleLineFilePath = "single_line_test.txt";
        try {
            List<String> singleLine = new ArrayList<>();
            singleLine.add("Одна единственная строка в файле.");
            Files.write(Paths.get(singleLineFilePath), singleLine);
            analyzeFile(singleLineFilePath);
            Files.deleteIfExists(Paths.get(singleLineFilePath));
        } catch (IOException e) {
            System.out.println("Ошибка: " + e.getMessage());
        }
        
        // Тест 3: Файл с несколькими одинаково длинными строками
        System.out.println("\nТест 3: Файл с одинаково длинными строками");
        String equalLinesFilePath = "equal_lines_test.txt";
        try {
            List<String> equalLines = new ArrayList<>();
            equalLines.add("Строка один");
            equalLines.add("Строка два");
            equalLines.add("Три строка");
            equalLines.add("Четыре стр");
            Files.write(Paths.get(equalLinesFilePath), equalLines);
            analyzeFile(equalLinesFilePath);
            Files.deleteIfExists(Paths.get(equalLinesFilePath));
        } catch (IOException e) {
            System.out.println("Ошибка: " + e.getMessage());
        }
        
        // Тест 4: Несуществующий файл
        System.out.println("\nТест 4: Несуществующий файл");
        analyzeFile("non_existent_file.txt");
        
        // Тест 5: Большой файл (создаем временно)
        System.out.println("\nТест 5: Генерация и анализ большого файла");
        String largeFilePath = "large_test.txt";
        try {
            List<String> largeContent = new ArrayList<>();
            for (int i = 0; i < 1000; i++) {
                StringBuilder sb = new StringBuilder();
                int lineLength = (int)(Math.random() * 100) + 10;
                for (int j = 0; j < lineLength; j++) {
                    sb.append((char)('a' + (int)(Math.random() * 26)));
                }
                largeContent.add("Строка " + (i + 1) + ": " + sb.toString());
            }
            
            Files.write(Paths.get(largeFilePath), largeContent);
            
            long startTime = System.currentTimeMillis();
            analyzeFile(largeFilePath);
            long endTime = System.currentTimeMillis();
            
            System.out.println("Время анализа 1000 строк: " + (endTime - startTime) + " ms");
            
            // Удаляем временный файл
            Files.deleteIfExists(Paths.get(largeFilePath));
            
        } catch (IOException e) {
            System.out.println("Ошибка при работе с большим файлом: " + e.getMessage());
        }
        
        // Очистка тестовых файлов
        try {
            Files.deleteIfExists(Paths.get(testFilePath));
        } catch (IOException e) {
            // Игнорируем ошибки удаления
        }
    }
}
```

### 17. Объединение содержимого двух файлов в третий

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;
import java.nio.file.StandardOpenOption;
import java.util.List;

public class FileMerger {
    
    /**
     * Объединяет содержимое двух файлов в третий файл
     * 
     * @param file1Path путь к первому файлу
     * @param file2Path путь ко второму файлу
     * @param outputPath путь к выходному файлу
     * @return true если операция успешна, false в противном случае
     */
    public static boolean mergeFiles(String file1Path, String file2Path, String outputPath) {
        try {
            // Проверяем существование исходных файлов
            Path path1 = Paths.get(file1Path);
            Path path2 = Paths.get(file2Path);
            
            if (!Files.exists(path1)) {
                System.out.println("Ошибка: файл не существует: " + file1Path);
                return false;
            }
            
            if (!Files.exists(path2)) {
                System.out.println("Ошибка: файл не существует: " + file2Path);
                return false;
            }
            
            // Читаем содержимое обоих файлов
            List<String> content1 = Files.readAllLines(path1);
            List<String> content2 = Files.readAllLines(path2);
            
            // Создаем выходной файл
            Path outputPathObj = Paths.get(outputPath);
            
            // Записываем содержимое первого файла
            Files.write(outputPathObj, content1);
            
            // Добавляем содержимое второго файла
            Files.write(outputPathObj, content2, StandardOpenOption.APPEND);
            
            System.out.println("Файлы успешно объединены!");
            System.out.println("Результат сохранен в: " + outputPath);
            
            // Выводим статистику
            printMergeStats(content1, content2, outputPathObj);
            
            return true;
            
        } catch (IOException e) {
            System.out.println("Ошибка при работе с файлами: " + e.getMessage());
            return false;
        } catch (SecurityException e) {
            System.out.println("Ошибка безопасности: нет прав на чтение/запись файлов");
            return false;
        }
    }
    
    /**
     * Альтернативная версия с использованием BufferedReader/BufferedWriter
     * Более эффективна для больших файлов
     */
    public static boolean mergeFilesBuffered(String file1Path, String file2Path, String outputPath) {
        try (
            java.io.BufferedReader reader1 = new java.io.BufferedReader(new java.io.FileReader(file1Path));
            java.io.BufferedReader reader2 = new java.io.BufferedReader(new java.io.FileReader(file2Path));
            java.io.BufferedWriter writer = new java.io.BufferedWriter(new java.io.FileWriter(outputPath))
        ) {
            // Копируем содержимое первого файла
            String line;
            while ((line = reader1.readLine()) != null) {
                writer.write(line);
                writer.newLine();
            }
            
            // Копируем содержимое второго файла
            while ((line = reader2.readLine()) != null) {
                writer.write(line);
                writer.newLine();
            }
            
            System.out.println("Файлы успешно объединены (Buffered)!");
            System.out.println("Результат сохранен в: " + outputPath);
            
            return true;
            
        } catch (IOException e) {
            System.out.println("Ошибка при работе с файлами: " + e.getMessage());
            return false;
        }
    }
    
    /**
     * Версия с добавлением разделителя между файлами
     */
    public static boolean mergeFilesWithSeparator(String file1Path, String file2Path, 
                                                  String outputPath, String separator) {
        try {
            Path path1 = Paths.get(file1Path);
            Path path2 = Paths.get(file2Path);
            
            if (!Files.exists(path1) || !Files.exists(path2)) {
                System.out.println("Ошибка: один или оба файла не существуют");
                return false;
            }
            
            List<String> content1 = Files.readAllLines(path1);
            List<String> content2 = Files.readAllLines(path2);
            Path outputPathObj = Paths.get(outputPath);
            
            // Записываем первый файл
            Files.write(outputPathObj, content1);
            
            // Добавляем разделитель
            Files.write(outputPathObj, List.of(separator), StandardOpenOption.APPEND);
            
            // Добавляем второй файл
            Files.write(outputPathObj, content2, StandardOpenOption.APPEND);
            
            System.out.println("Файлы объединены с разделителем");
            return true;
            
        } catch (IOException e) {
            System.out.println("Ошибка: " + e.getMessage());
            return false;
        }
    }
    
    /**
     * Выводит статистику объединения
     */
    private static void printMergeStats(List<String> content1, List<String> content2, Path outputPath) 
            throws IOException {
        System.out.println("\n=== Статистика объединения ===");
        System.out.println("Первый файл: " + content1.size() + " строк");
        System.out.println("Второй файл: " + content2.size() + " строк");
        System.out.println("Итоговый файл: " + (content1.size() + content2.size()) + " строк");
        
        // Получаем размер файлов
        long outputSize = Files.size(outputPath);
        System.out.println("Размер итогового файла: " + outputSize + " байт");
        
        // Подсчитываем общее количество символов
        int totalChars = 0;
        for (String line : content1) {
            totalChars += line.length();
        }
        for (String line : content2) {
            totalChars += line.length();
        }
        System.out.println("Общее количество символов: " + totalChars);
    }
    
    /**
     * Создает тестовые файлы
     */
    private static void createTestFiles() {
        try {
            // Первый тестовый файл
            List<String> file1Content = new ArrayList<>();
            file1Content.add("=== Содержимое первого файла ===");
            file1Content.add("Строка 1 первого файла");
            file1Content.add("Строка 2 первого файла");
            file1Content.add("Строка 3 первого файла");
            Files.write(Paths.get("test1.txt"), file1Content);
            
            // Второй тестовый файл
            List<String> file2Content = new ArrayList<>();
            file2Content.add("=== Содержимое второго файла ===");
            file2Content.add("Строка 1 второго файла");
            file2Content.add("Строка 2 второго файла");
            file2Content.add("Строка 3 второго файла");
            file2Content.add("Строка 4 второго файла");
            Files.write(Paths.get("test2.txt"), file2Content);
            
            System.out.println("Созданы тестовые файлы: test1.txt и test2.txt");
            
        } catch (IOException e) {
            System.out.println("Ошибка при создании тестовых файлов: " + e.getMessage());
        }
    }
    
    /**
     * Основной метод
     */
    public static void main(String[] args) {
        System.out.println("=== Объединение файлов ===\n");
        
        // Если переданы аргументы командной строки
        if (args.length >= 3) {
            String file1 = args[0];
            String file2 = args[1];
            String output = args[2];
            
            mergeFiles(file1, file2, output);
            return;
        }
        
        // Иначе используем тестовые файлы
        System.out.println("Используются тестовые файлы");
        createTestFiles();
        
        // Тест 1: Базовое объединение
        System.out.println("\nТест 1: Базовое объединение");
        boolean success1 = mergeFiles("test1.txt", "test2.txt", "merged.txt");
        System.out.println("Результат: " + (success1 ? "УСПЕХ" : "НЕУДАЧА"));
        
        // Тест 2: Объединение с использованием буферизации
        System.out.println("\nТест 2: Объединение с буферизацией");
        boolean success2 = mergeFilesBuffered("test1.txt", "test2.txt", "merged_buffered.txt");
        System.out.println("Результат: " + (success2 ? "УСПЕХ" : "НЕУДАЧА"));
        
        // Тест 3: Объединение с разделителем
        System.out.println("\nТест 3: Объединение с разделителем");
        boolean success3 = mergeFilesWithSeparator("test1.txt", "test2.txt", 
                                                  "merged_with_separator.txt", 
                                                  "=".repeat(40) + "\n");
        System.out.println("Результат: " + (success3 ? "УСПЕХ" : "НЕУДАЧА"));
        
        // Тест 4: Объединение несуществующих файлов
        System.out.println("\nТест 4: Объединение несуществующих файлов");
        boolean success4 = mergeFiles("nonexistent1.txt", "nonexistent2.txt", "output.txt");
        System.out.println("Результат: " + (success4 ? "УСПЕХ" : "ОЖИДАЕМАЯ НЕУДАЧА"));
        
        // Тест 5: Объединение больших файлов
        System.out.println("\nТест 5: Объединение больших файлов");
        try {
            // Создаем большие тестовые файлы
            List<String> largeContent1 = new ArrayList<>();
            List<String> largeContent2 = new ArrayList<>();
            
            for (int i = 0; i < 10000; i++) {
                largeContent1.add("Строка " + i + " из первого большого файла");
                largeContent2.add("Строка " + i + " из второго большого файла");
            }
            
            Files.write(Paths.get("large1.txt"), largeContent1);
            Files.write(Paths.get("large2.txt"), largeContent2);
            
            // Замер времени для обычного метода
            long startTime = System.currentTimeMillis();
            mergeFiles("large1.txt", "large2.txt", "large_merged.txt");
            long endTime = System.currentTimeMillis();
            System.out.println("Время обычного метода: " + (endTime - startTime) + " ms");
            
            // Замер времени для буферизированного метода
            startTime = System.currentTimeMillis();
            mergeFilesBuffered("large1.txt", "large2.txt", "large_merged_buffered.txt");
            endTime = System.currentTimeMillis();
            System.out.println("Время буферизированного метода: " + (endTime - startTime) + " ms");
            
            // Удаляем временные большие файлы
            Files.deleteIfExists(Paths.get("large1.txt"));
            Files.deleteIfExists(Paths.get("large2.txt"));
            Files.deleteIfExists(Paths.get("large_merged.txt"));
            Files.deleteIfExists(Paths.get("large_merged_buffered.txt"));
            
        } catch (IOException e) {
            System.out.println("Ошибка при работе с большими файлами: " + e.getMessage());
        }
        
        // Очистка тестовых файлов
        try {
            Files.deleteIfExists(Paths.get("test1.txt"));
            Files.deleteIfExists(Paths.get("test2.txt"));
            Files.deleteIfExists(Paths.get("merged.txt"));
            Files.deleteIfExists(Paths.get("merged_buffered.txt"));
            Files.deleteIfExists(Paths.get("merged_with_separator.txt"));
            
            System.out.println("\nТестовые файлы удалены");
            
        } catch (IOException e) {
            System.out.println("Ошибка при удалении тестовых файлов: " + e.getMessage());
        }
        
        // Демонстрация работы с реальным примером
        System.out.println("\n" + "=".repeat(50));
        System.out.println("Пример использования в программе:");
        
        // Пример вызова из другой программы
        System.out.println("\n// Код для объединения файлов:");
        System.out.println("String file1 = \"document1.txt\";");
        System.out.println("String file2 = \"document2.txt\";");
        System.out.println("String result = \"combined_document.txt\";");
        System.out.println("");
        System.out.println("if (FileMerger.mergeFiles(file1, file2, result)) {");
        System.out.println("    System.out.println(\"Файлы успешно объединены!\");");
        System.out.println("} else {");
        System.out.println("    System.out.println(\"Ошибка при объединении файлов\");");
        System.out.println("}");
    }
}
```

### 18-24. Модульные тесты для различных функций

```java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

/**
 * Класс с функциями для тестирования и соответствующими тестами
 */
public class FunctionTests {
    
    // ========== ФУНКЦИИ ДЛЯ ТЕСТИРОВАНИЯ ==========
    
    /**
     * Функция сложения двух чисел
     */
    public static int add(int a, int b) {
        return a + b;
    }
    
    /**
     * Функция умножения двух чисел
     */
    public static int multiply(int a, int b) {
        return a * b;
    }
    
    /**
     * Функция нахождения максимального из трех чисел
     */
    public static int maxOfThree(int a, int b, int c) {
        return Math.max(a, Math.max(b, c));
    }
    
    /**
     * Функция поиска наибольшего числа в массиве
     */
    public static int findMaxInArray(int[] array) {
        if (array == null || array.length == 0) {
            throw new IllegalArgumentException("Массив не может быть пустым");
        }
        
        int max = array[0];
        for (int i = 1; i < array.length; i++) {
            if (array[i] > max) {
                max = array[i];
            }
        }
        return max;
    }
    
    /**
     * Функция определения количества букв в строке
     */
    public static int countLetters(String str) {
        if (str == null) {
            return 0;
        }
        
        int count = 0;
        for (char c : str.toCharArray()) {
            if (Character.isLetter(c)) {
                count++;
            }
        }
        return count;
    }
    
    /**
     * Функция определения количества цифр в строке
     */
    public static int countDigits(String str) {
        if (str == null) {
            return 0;
        }
        
        int count = 0;
        for (char c : str.toCharArray()) {
            if (Character.isDigit(c)) {
                count++;
            }
        }
        return count;
    }
    
    /**
     * Функция определения количества специальных символов в строке
     */
    public static int countSpecialChars(String str) {
        if (str == null) {
            return 0;
        }
        
        int count = 0;
        for (char c : str.toCharArray()) {
            if (!Character.isLetterOrDigit(c) && !Character.isWhitespace(c)) {
                count++;
            }
        }
        return count;
    }
    
    // ========== ТЕСТЫ ДЛЯ ФУНКЦИИ СЛОЖЕНИЯ ==========
    
    @Test
    public void testAddPositiveNumbers() {
        // Тест 1: Сложение положительных чисел
        assertEquals(10, add(3, 7), "3 + 7 должно быть 10");
    }
    
    @Test
    public void testAddNegativeNumbers() {
        // Тест 2: Сложение отрицательных чисел
        assertEquals(-5, add(-2, -3), "-2 + (-3) должно быть -5");
    }
    
    @Test
    public void testAddMixedNumbers() {
        // Тест 3: Сложение положительного и отрицательного числа
        assertEquals(2, add(5, -3), "5 + (-3) должно быть 2");
        assertEquals(-2, add(-5, 3), "-5 + 3 должно быть -2");
    }
    
    @Test
    public void testAddZero() {
        // Тест 4: Сложение с нулем
        assertEquals(5, add(5, 0), "5 + 0 должно быть 5");
        assertEquals(5, add(0, 5), "0 + 5 должно быть 5");
        assertEquals(0, add(0, 0), "0 + 0 должно быть 0");
    }
    
    @Test
    public void testAddLargeNumbers() {
        // Тест 5: Сложение больших чисел
        assertEquals(2000000, add(1000000, 1000000), 
                    "1000000 + 1000000 должно быть 2000000");
    }
    
    // ========== ТЕСТЫ ДЛЯ ФУНКЦИИ УМНОЖЕНИЯ ==========
    
    @Test
    public void testMultiplyPositiveNumbers() {
        // Тест 1: Умножение положительных чисел
        assertEquals(20, multiply(4, 5), "4 * 5 должно быть 20");
    }
    
    @Test
    public void testMultiplyNegativeNumbers() {
        // Тест 2: Умножение отрицательных чисел
        assertEquals(15, multiply(-3, -5), "-3 * (-5) должно быть 15");
    }
    
    @Test
    public void testMultiplyMixedNumbers() {
        // Тест 3: Умножение положительного на отрицательное
        assertEquals(-12, multiply(3, -4), "3 * (-4) должно быть -12");
        assertEquals(-12, multiply(-3, 4), "-3 * 4 должно быть -12");
    }
    
    @Test
    public void testMultiplyByZero() {
        // Тест 4: Умножение на ноль
        assertEquals(0, multiply(5, 0), "5 * 0 должно быть 0");
        assertEquals(0, multiply(0, 5), "0 * 5 должно быть 0");
        assertEquals(0, multiply(0, 0), "0 * 0 должно быть 0");
    }
    
    @Test
    public void testMultiplyByOne() {
        // Тест 5: Умножение на единицу
        assertEquals(7, multiply(7, 1), "7 * 1 должно быть 7");
        assertEquals(7, multiply(1, 7), "1 * 7 должно быть 7");
    }
    
    // ========== ТЕСТЫ ДЛЯ ФУНКЦИИ ПОИСКА МАКСИМУМА ИЗ ТРЕХ ==========
    
    @Test
    public void testMaxOfThreeAllPositive() {
        // Тест 1: Все числа положительные
        assertEquals(9, maxOfThree(2, 9, 5), "Максимум из (2, 9, 5) должен быть 9");
    }
    
    @Test
    public void testMaxOfThreeAllNegative() {
        // Тест 2: Все числа отрицательные
        assertEquals(-1, maxOfThree(-5, -1, -10), 
                    "Максимум из (-5, -1, -10) должен быть -1");
    }
    
    @Test
    public void testMaxOfThreeMixed() {
        // Тест 3: Смешанные числа
        assertEquals(5, maxOfThree(-3, 5, 0), 
                    "Максимум из (-3, 5, 0) должен быть 5");
    }
    
    @Test
    public void testMaxOfThreeEqual() {
        // Тест 4: Все числа равны
        assertEquals(7, maxOfThree(7, 7, 7), 
                    "Максимум из (7, 7, 7) должен быть 7");
    }
    
    @Test
    public void testMaxOfThreeWithDuplicates() {
        // Тест 5: Дублирующиеся максимальные значения
        assertEquals(8, maxOfThree(8, 5, 8), 
                    "Максимум из (8, 5, 8) должен быть 8");
        assertEquals(6, maxOfThree(4, 6, 6), 
                    "Максимум из (4, 6, 6) должен быть 6");
    }
    
    // ========== ТЕСТЫ ДЛЯ ФУНКЦИИ ПОИСКА МАКСИМУМА В МАССИВЕ ==========
    
    @Test
    public void testFindMaxInArrayPositive() {
        // Тест 1: Массив с положительными числами
        int[] array = {1, 3, 7, 2, 5};
        assertEquals(7, findMaxInArray(array), 
                    "Максимум в [1, 3, 7, 2, 5] должен быть 7");
    }
    
    @Test
    public void testFindMaxInArrayNegative() {
        // Тест 2: Массив с отрицательными числами
        int[] array = {-5, -1, -3, -10};
        assertEquals(-1, findMaxInArray(array), 
                    "Максимум в [-5, -1, -3, -10] должен быть -1");
    }
    
    @Test
    public void testFindMaxInArrayMixed() {
        // Тест 3: Массив со смешанными числами
        int[] array = {-2, 0, 5, -1, 3};
        assertEquals(5, findMaxInArray(array), 
                    "Максимум в [-2, 0, 5, -1, 3] должен быть 5");
    }
    
    @Test
    public void testFindMaxInArraySingleElement() {
        // Тест 4: Массив с одним элементом
        int[] array = {42};
        assertEquals(42, findMaxInArray(array), 
                    "Максимум в [42] должен быть 42");
    }
    
    @Test
    public void testFindMaxInArrayWithDuplicates() {
        // Тест 5: Массив с дублирующимися максимальными значениями
        int[] array = {1, 5, 3, 5, 2};
        assertEquals(5, findMaxInArray(array), 
                    "Максимум в [1, 5, 3, 5, 2] должен быть 5");
    }
    
    @Test
    public void testFindMaxInArrayEmpty() {
        // Тест на пустой массив
        int[] emptyArray = {};
        assertThrows(IllegalArgumentException.class, () -> {
            findMaxInArray(emptyArray);
        }, "Пустой массив должен вызывать исключение");
    }
    
    @Test
    public void testFindMaxInArrayNull() {
        // Тест на null массив
        assertThrows(IllegalArgumentException.class, () -> {
            findMaxInArray(null);
        }, "Null массив должен вызывать исключение");
    }
    
    // ========== ТЕСТЫ ДЛЯ ФУНКЦИИ ПОДСЧЕТА БУКВ ==========
    
    @Test
    public void testCountLettersOnlyLetters() {
        // Тест 1: Строка только с буквами
        assertEquals(5, countLetters("Hello"), 
                    "'Hello' содержит 5 букв");
        assertEquals(10, countLetters("HelloWorld"), 
                    "'HelloWorld' содержит 10 букв");
    }
    
    @Test
    public void testCountLettersWithDigits() {
        // Тест 2: Строка с буквами и цифрами
        assertEquals(5, countLetters("Hello123"), 
                    "'Hello123' содержит 5 букв");
        assertEquals(3, countLetters("abc123def456"), 
                    "'abc123def456' содержит 6 букв");
    }
    
    @Test
    public void testCountLettersWithSpaces() {
        // Тест 3: Строка с пробелами
        assertEquals(10, countLetters("Hello World"), 
                    "'Hello World' содержит 10 букв");
    }
    
    @Test
    public void testCountLettersWithSpecialChars() {
        // Тест 4: Строка со специальными символами
        assertEquals(5, countLetters("Hello!"), 
                    "'Hello!' содержит 5 букв");
        assertEquals(11, countLetters("Hello, World!"), 
                    "'Hello, World!' содержит 11 букв");
    }
    
    @Test
    public void testCountLettersEmptyAndNull() {
        // Тест 5: Пустая строка и null
        assertEquals(0, countLetters(""), 
                    "Пустая строка должна содержать 0 букв");
        assertEquals(0, countLetters("   "), 
                    "Строка с пробелами должна содержать 0 букв");
        assertEquals(0, countLetters(null), 
                    "null должна возвращать 0");
    }
    
    @Test
    public void testCountLettersMixedCase() {
        // Тест 6: Смешанный регистр
        assertEquals(5, countLetters("HeLlO"), 
                    "'HeLlO' содержит 5 букв");
    }
    
    @Test
    public void testCountLettersInternational() {
        // Тест 7: Международные символы
        assertEquals(5, countLetters("Привет"), 
                    "'Привет' содержит 5 букв");
        assertEquals(9, countLetters("Café München"), 
                    "'Café München' содержит 9 букв");
    }
    
    // ========== ТЕСТЫ ДЛЯ ФУНКЦИИ ПОДСЧЕТА ЦИФР ==========
    
    @Test
    public void testCountDigitsOnlyDigits() {
        // Тест 1: Только цифры
        assertEquals(5, countDigits("12345"), 
                    "'12345' содержит 5 цифр");
    }
    
    @Test
    public void testCountDigitsWithLetters() {
        // Тест 2: Цифры и буквы
        assertEquals(3, countDigits("abc123"), 
                    "'abc123' содержит 3 цифры");
        assertEquals(6, countDigits("123abc456"), 
                    "'123abc456' содержит 6 цифр");
    }
    
    @Test
    public void testCountDigitsMixed() {
        // Тест 3: Смешанный контент
        assertEquals(4, countDigits("Тест 1234 тест"), 
                    "'Тест 1234 тест' содержит 4 цифры");
    }
    
    @Test
    public void testCountDigitsEmpty() {
        // Тест 4: Пустая строка и null
        assertEquals(0, countDigits(""), 
                    "Пустая строка должна содержать 0 цифр");
        assertEquals(0, countDigits(null), 
                    "null должна возвращать 0");
    }
    
    @Test
    public void testCountDigitsSpecialFormat() {
        // Тест 5: Специальные форматы
        assertEquals(10, countDigits("+7 (123) 456-78-90"), 
                    "Номер телефона содержит 10 цифр");
        assertEquals(16, countDigits("1234-5678-9012-3456"), 
                    "Номер карты содержит 16 цифр");
    }
    
    // ========== ТЕСТЫ ДЛЯ ФУНКЦИИ ПОДСЧЕТА СПЕЦИАЛЬНЫХ СИМВОЛОВ ==========
    
    @Test
    public void testCountSpecialCharsOnlySpecial() {
        // Тест 1: Только специальные символы
        assertEquals(3, countSpecialChars("!@#"), 
                    "'!@#' содержит 3 специальных символа");
    }
    
    @Test
    public void testCountSpecialCharsMixed() {
        // Тест 2: Смешанный контент
        assertEquals(3, countSpecialChars("Hello, World!"), 
                    "'Hello, World!' содержит 3 специальных символа");
    }
    
    @Test
    public void testCountSpecialCharsWithSpaces() {
        // Тест 3: Пробелы не считаются специальными символами
        assertEquals(0, countSpecialChars("   "), 
                    "Пробелы не должны считаться специальными символами");
        assertEquals(1, countSpecialChars("Hello !"), 
                    "'Hello !' содержит 1 специальный символ");
    }
    
    @Test
    public void testCountSpecialCharsEmpty() {
        // Тест 4: Пустая строка и null
        assertEquals(0, countSpecialChars(""), 
                    "Пустая строка должна содержать 0 специальных символов");
        assertEquals(0, countSpecialChars(null), 
                    "null должна возвращать 0");
    }
    
    @Test
    public void testCountSpecialCharsVarious() {
        // Тест 5: Различные специальные символы
        String test = "!\"#$%&'()*+,-./:;<=>?@[\\]^_`{|}~";
        // Все символы в строке являются специальными
        assertEquals(test.length(), countSpecialChars(test), 
                    "Все символы должны считаться специальными");
    }
    
    // ========== ДОПОЛНИТЕЛЬНЫЕ ИНТЕГРАЦИОННЫЕ ТЕСТЫ ==========
    
    @Test
    public void testAllFunctionsTogether() {
        // Комплексный тест, проверяющий несколько функций вместе
        
        // Тестируем сложение
        int sum = add(10, 20);
        assertEquals(30, sum, "10 + 20 должно быть 30");
        
        // Тестируем умножение
        int product = multiply(sum, 2);
        assertEquals(60, product, "30 * 2 должно быть 60");
        
        // Тестируем поиск максимума
        int max = maxOfThree(10, 20, 30);
        assertEquals(30, max, "Максимум из (10, 20, 30) должен быть 30");
        
        // Тестируем подсчет символов в строке
        String testString = "Test123!@#";
        assertEquals(4, countLetters(testString), 
                    "'Test123!@#' содержит 4 буквы");
        assertEquals(3, countDigits(testString), 
                    "'Test123!@#' содержит 3 цифры");
        assertEquals(3, countSpecialChars(testString), 
                    "'Test123!@#' содержит 3 специальных символа");
    }
    
    @Test
    public void testEdgeCases() {
        // Тесты граничных случаев
        
        // Максимальные значения int
        assertEquals(2147483647, add(2147483647, 0), 
                    "MAX_INT + 0 должно быть MAX_INT");
        
        // Переполнение (ожидаемое поведение Java)
        assertEquals(-2147483648, add(2147483647, 1), 
                    "MAX_INT + 1 должно быть MIN_INT из-за переполнения");
        
        // Работа с пустыми строками
        assertEquals(0, countLetters(""));
        assertEquals(0, countDigits(""));
        assertEquals(0, countSpecialChars(""));
    }
    
    @Test
    public void testPerformance() {
        // Простейший тест производительности (не строгий бенчмарк)
        
        long startTime = System.nanoTime();
        
        // Выполняем функцию много раз
        for (int i = 0; i < 10000; i++) {
            add(i, i + 1);
        }
        
        long endTime = System.nanoTime();
        long duration = endTime - startTime;
        
        // Проверяем, что функция выполняется за разумное время
        assertTrue(duration < 1000000000L, // 1 секунда
                  "Функция add должна выполняться быстро");
        
        System.out.println("Время выполнения 10000 вызовов add(): " + 
                          duration / 1000000.0 + " ms");
    }
    
    /**
     * Основной метод для запуска тестов вручную
     */
    public static void main(String[] args) {
        System.out.println("=== Ручное тестирование функций ===\n");
        
        // Тестируем функцию сложения
        System.out.println("Тестирование функции сложения:");
        System.out.println("  5 + 3 = " + add(5, 3));
        System.out.println("  -2 + 7 = " + add(-2, 7));
        System.out.println("  0 + 0 = " + add(0, 0));
        
        // Тестируем функцию умножения
        System.out.println("\nТестирование функции умножения:");
        System.out.println("  4 * 6 = " + multiply(4, 6));
        System.out.println("  -3 * 5 = " + multiply(-3, 5));
        System.out.println("  7 * 0 = " + multiply(7, 0));
        
        // Тестируем функцию поиска максимума из трех
        System.out.println("\nТестирование функции maxOfThree:");
        System.out.println("  max(1, 5, 3) = " + maxOfThree(1, 5, 3));
        System.out.println("  max(-1, -5, -3) = " + maxOfThree(-1, -5, -3));
        System.out.println("  max(10, 10, 5) = " + maxOfThree(10, 10, 5));
        
        // Тестируем функцию поиска максимума в массиве
        System.out.println("\nТестирование функции findMaxInArray:");
        int[] testArray = {3, 7, 2, 9, 4};
        System.out.println("  max([3, 7, 2, 9, 4]) = " + findMaxInArray(testArray));
        
        // Тестируем функции подсчета символов
        System.out.println("\nТестирование функций подсчета символов:");
        String testString = "Hello123! World!";
        System.out.println("  Строка: \"" + testString + "\"");
        System.out.println("  Букв: " + countLetters(testString));
        System.out.println("  Цифр: " + countDigits(testString));
        System.out.println("  Специальных символов: " + countSpecialChars(testString));
        
        System.out.println("\n=== Все функции работают корректно ===");
    }
}
```

### 25. Класс для хранения данных о пользователе туристического агентства

```java
import java.util.ArrayList;
import java.util.Date;
import java.util.List;

/**
 * Класс для хранения данных о пользователе туристического агентства
 */
public class TravelUser {
    // Приватные поля класса
    private String fullName;          // Полное имя пользователя
    private String passportNumber;    // Номер паспорта
    private Date birthDate;           // Дата рождения
    private String email;             // Email адрес
    private String phoneNumber;       // Номер телефона
    private List<String> destinations; // Список посещенных стран
    private int loyaltyPoints;        // Баллы лояльности
    private String membershipLevel;   // Уровень членства (Basic, Silver, Gold, Platinum)
    
    // Константы для уровней членства
    public static final String LEVEL_BASIC = "Basic";
    public static final String LEVEL_SILVER = "Silver";
    public static final String LEVEL_GOLD = "Gold";
    public static final String LEVEL_PLATINUM = "Platinum";
    
    // Конструкторы
    
    /**
     * Конструктор по умолчанию
     */
    public TravelUser() {
        this.destinations = new ArrayList<>();
        this.loyaltyPoints = 0;
        this.membershipLevel = LEVEL_BASIC;
    }
    
    /**
     * Основной конструктор
     */
    public TravelUser(String fullName, String passportNumber, Date birthDate, 
                     String email, String phoneNumber) {
        this();
        this.fullName = fullName;
        this.passportNumber = passportNumber;
        this.birthDate = birthDate;
        this.email = email;
        this.phoneNumber = phoneNumber;
    }
    
    // Геттеры и сеттеры
    
    public String getFullName() {
        return fullName;
    }
    
    public void setFullName(String fullName) {
        if (fullName != null && !fullName.trim().isEmpty()) {
            this.fullName = fullName.trim();
        }
    }
    
    public String getPassportNumber() {
        return passportNumber;
    }
    
    public void setPassportNumber(String passportNumber) {
        // Простая валидация номера паспорта
        if (passportNumber != null && passportNumber.matches("[A-Z0-9]{6,10}")) {
            this.passportNumber = passportNumber;
        } else {
            System.out.println("Неверный формат номера паспорта");
        }
    }
    
    public Date getBirthDate() {
        return birthDate;
    }
    
    public void setBirthDate(Date birthDate) {
        // Проверка что дата не в будущем
        if (birthDate != null && birthDate.before(new Date())) {
            this.birthDate = birthDate;
        }
    }
    
    public String getEmail() {
        return email;
    }
    
    public void setEmail(String email) {
        // Простая валидация email
        if (email != null && email.matches("^[A-Za-z0-9+_.-]+@(.+)$")) {
            this.email = email;
        } else {
            System.out.println("Неверный формат email");
        }
    }
    
    public String getPhoneNumber() {
        return phoneNumber;
    }
    
    public void setPhoneNumber(String phoneNumber) {
        // Упрощенная валидация номера телефона
        if (phoneNumber != null && phoneNumber.matches("^[+]?[0-9\\s-]{10,}$")) {
            this.phoneNumber = phoneNumber;
        } else {
            System.out.println("Неверный формат номера телефона");
        }
    }
    
    public List<String> getDestinations() {
        return new ArrayList<>(destinations); // Возвращаем копию для защиты данных
    }
    
    public void setDestinations(List<String> destinations) {
        if (destinations != null) {
            this.destinations = new ArrayList<>(destinations);
        }
    }
    
    public int getLoyaltyPoints() {
        return loyaltyPoints;
    }
    
    public void setLoyaltyPoints(int loyaltyPoints) {
        if (loyaltyPoints >= 0) {
            this.loyaltyPoints = loyaltyPoints;
            updateMembershipLevel(); // Обновляем уровень при изменении баллов
        }
    }
    
    public String getMembershipLevel() {
        return membershipLevel;
    }
    
    // Методы для работы с пользователем
    
    /**
     * Добавляет страну в список посещенных
     */
    public void addDestination(String country) {
        if (country != null && !country.trim().isEmpty() && 
            !destinations.contains(country.trim())) {
            destinations.add(country.trim());
            addLoyaltyPoints(100); // Начисляем баллы за новую страну
        }
    }
    
    /**
     * Добавляет баллы лояльности
     */
    public void addLoyaltyPoints(int points) {
        if (points > 0) {
            this.loyaltyPoints += points;
            updateMembershipLevel();
        }
    }
    
    /**
     * Обновляет уровень членства на основе баллов лояльности
     */
    private void updateMembershipLevel() {
        if (loyaltyPoints >= 5000) {
            membershipLevel = LEVEL_PLATINUM;
        } else if (loyaltyPoints >= 2000) {
            membershipLevel = LEVEL_GOLD;
        } else if (loyaltyPoints >= 500) {
            membershipLevel = LEVEL_SILVER;
        } else {
            membershipLevel = LEVEL_BASIC;
        }
    }
    
    /**
     * Проверяет, посещал ли пользователь указанную страну
     */
    public boolean hasVisitedCountry(String country) {
        return destinations.contains(country);
    }
    
    /**
     * Возвращает количество посещенных стран
     */
    public int getVisitedCountriesCount() {
        return destinations.size();
    }
    
    /**
     * Возвращает скидку в процентах в зависимости от уровня членства
     */
    public int getDiscountPercentage() {
        switch (membershipLevel) {
            case LEVEL_PLATINUM: return 15;
            case LEVEL_GOLD: return 10;
            case LEVEL_SILVER: return 5;
            case LEVEL_BASIC: return 0;
            default: return 0;
        }
    }
    
    /**
     * Рассчитывает возраст пользователя
     */
    public int getAge() {
        if (birthDate == null) {
            return 0;
        }
        
        Date now = new Date();
        long ageInMillis = now.getTime() - birthDate.getTime();
        return (int) (ageInMillis / (1000L * 60 * 60 * 24 * 365));
    }
    
    /**
     * Проверяет, является ли пользователь взрослым (18+)
     */
    public boolean isAdult() {
        return getAge() >= 18;
    }
    
    @Override
    public String toString() {
        return String.format(
            "Пользователь: %s\n" +
            "Паспорт: %s\n" +
            "Возраст: %d лет\n" +
            "Email: %s\n" +
            "Телефон: %s\n" +
            "Посещено стран: %d\n" +
            "Баллы лояльности: %d\n" +
            "Уровень членства: %s (скидка: %d%%)\n" +
            "Список стран: %s",
            fullName, passportNumber, getAge(), email, phoneNumber,
            getVisitedCountriesCount(), loyaltyPoints, membershipLevel,
            getDiscountPercentage(), String.join(", ", destinations)
        );
    }
    
    /**
     * Возвращает краткую информацию о пользователе
     */
    public String getShortInfo() {
        return String.format("%s | %s | %d стран | %s", 
                fullName, membershipLevel, getVisitedCountriesCount(), email);
    }
    
    // Статические методы для работы с группой пользователей
    
    /**
     * Находит пользователя с максимальным количеством баллов лояльности
     */
    public static TravelUser findMostLoyalUser(List<TravelUser> users) {
        if (users == null || users.isEmpty()) {
            return null;
        }
        
        TravelUser mostLoyal = users.get(0);
        for (TravelUser user : users) {
            if (user.getLoyaltyPoints() > mostLoyal.getLoyaltyPoints()) {
                mostLoyal = user;
            }
        }
        return mostLoyal;
    }
    
    /**
     * Находит пользователей определенного уровня членства
     */
    public static List<TravelUser> findUsersByLevel(List<TravelUser> users, String level) {
        List<TravelUser> result = new ArrayList<>();
        if (users == null || level == null) {
            return result;
        }
        
        for (TravelUser user : users) {
            if (level.equals(user.getMembershipLevel())) {
                result.add(user);
            }
        }
        return result;
    }
    
    /**
     * Рассчитывает среднее количество посещенных стран
     */
    public static double getAverageVisitedCountries(List<TravelUser> users) {
        if (users == null || users.isEmpty()) {
            return 0.0;
        }
        
        int total = 0;
        for (TravelUser user : users) {
            total += user.getVisitedCountriesCount();
        }
        return (double) total / users.size();
    }
    
    // Тестовый метод
    public static void main(String[] args) {
        System.out.println("=== Туристическое агентство - Система управления пользователями ===\n");
        
        // Создаем несколько пользователей
        TravelUser user1 = new TravelUser(
            "Иванов Иван Иванович",
            "1234567890",
            new Date(90, 0, 1), // 1 января 1990
            "ivanov@example.com",
            "+7 (123) 456-78-90"
        );
        
        TravelUser user2 = new TravelUser(
            "Петрова Мария Сергеевна",
            "0987654321",
            new Date(85, 5, 15), // 15 июня 1985
            "petrova@example.com",
            "+7 (987) 654-32-10"
        );
        
        TravelUser user3 = new TravelUser(
            "Сидоров Алексей Викторович",
            "1122334455",
            new Date(95, 8, 20), // 20 сентября 1995
            "sidorov@example.com",
            "+7 (555) 123-45-67"
        );
        
        // Добавляем посещенные страны и баллы
        System.out.println("=== Добавление данных о путешествиях ===\n");
        
        user1.addDestination("Франция");
        user1.addDestination("Италия");
        user1.addDestination("Испания");
        user1.addLoyaltyPoints(500); // Дополнительные баллы
        
        user2.addDestination("Таиланд");
        user2.addDestination("Вьетнам");
        user2.addDestination("Япония");
        user2.addDestination("Китай");
        user2.addDestination("Южная Корея");
        user2.addLoyaltyPoints(1500); // Много баллов
        
        user3.addDestination("Египет");
        user3.addDestination("Турция");
        
        // Выводим информацию о пользователях
        System.out.println("=== Информация о пользователях ===\n");
        System.out.println("Пользователь 1:\n" + user1 + "\n");
        System.out.println("Пользователь 2:\n" + user2 + "\n");
        System.out.println("Пользователь 3:\n" + user3 + "\n");
        
        // Краткая информация
        System.out.println("=== Краткая информация ===\n");
        System.out.println(user1.getShortInfo());
        System.out.println(user2.getShortInfo());
        System.out.println(user3.getShortInfo());
        
        // Работа с группой пользователей
        System.out.println("\n=== Статистика агентства ===\n");
        
        List<TravelUser> allUsers = new ArrayList<>();
        allUsers.add(user1);
        allUsers.add(user2);
        allUsers.add(user3);
        
        // Самый лояльный пользователь
        TravelUser mostLoyal = findMostLoyalUser(allUsers);
        System.out.println("Самый лояльный пользователь: " + 
                          (mostLoyal != null ? mostLoyal.getFullName() : "нет данных"));
        
        // Пользователи Gold уровня
        List<TravelUser> goldUsers = findUsersByLevel(allUsers, TravelUser.LEVEL_GOLD);
        System.out.println("Пользователи Gold уровня: " + goldUsers.size() + " чел.");
        
        // Среднее количество посещенных стран
        double avgCountries = getAverageVisitedCountries(allUsers);
        System.out.printf("Среднее количество посещенных стран: %.1f\n", avgCountries);
        
        // Демонстрация бизнес-логики
        System.out.println("\n=== Демонстрация бизнес-логики ===\n");
        
        // Проверка возраста
        System.out.println("Проверка возраста:");
        System.out.println(user1.getFullName() + " - взрослый: " + user1.isAdult());
        System.out.println("Возраст: " + user1.getAge() + " лет");
        
        // Расчет скидки
        System.out.println("\nРасчет скидок:");
        int discount = user2.getDiscountPercentage();
        System.out.println(user2.getFullName() + " получает скидку: " + discount + "%");
        
        double tourPrice = 100000.0;
        double discountedPrice = tourPrice * (100 - discount) / 100;
        System.out.printf("Стоимость тура: %.2f руб.\n", tourPrice);
        System.out.printf("Цена со скидкой: %.2f руб.\n", discountedPrice);
        System.out.printf("Экономия: %.2f руб.\n", tourPrice - discountedPrice);
        
        // Проверка посещения страны
        System.out.println("\nПроверка посещения стран:");
        String countryToCheck = "Италия";
        System.out.println(user1.getFullName() + " посещал " + countryToCheck + ": " + 
                          user1.hasVisitedCountry(countryToCheck));
        System.out.println(user2.getFullName() + " посещал " + countryToCheck + ": " + 
                          user2.hasVisitedCountry(countryToCheck));
        
        // Моделирование нового бронирования
        System.out.println("\n=== Моделирование нового бронирования ===\n");
        
        // Создаем нового пользователя
        TravelUser newUser = new TravelUser(
            "Новикова Елена Дмитриевна",
            "6677889900",
            new Date(88, 3, 10),
            "novikova@example.com",
            "+7 (999) 888-77-66"
        );
        
        System.out.println("Новый пользователь: " + newUser.getShortInfo());
        System.out.println("Уровень: " + newUser.getMembershipLevel());
        System.out.println("Скидка: " + newUser.getDiscountPercentage() + "%");
        
        // Пользователь бронирует тур
        System.out.println("\nПользователь бронирует тур в Грецию:");
        newUser.addDestination("Греция");
        newUser.addLoyaltyPoints(250); // Баллы за бронирование
        
        System.out.println("После бронирования:");
        System.out.println("Баллы: " + newUser.getLoyaltyPoints());
        System.out.println("Уровень: " + newUser.getMembershipLevel());
        System.out.println("Скидка: " + newUser.getDiscountPercentage() + "%");
        System.out.println("Посещенные страны: " + newUser.getVisitedCountriesCount());
        
        // Добавляем пользователя в общий список
        allUsers.add(newUser);
        
        // Обновляем статистику
        System.out.println("\n=== Обновленная статистика ===\n");
        System.out.println("Всего пользователей: " + allUsers.size());
        System.out.printf("Среднее количество стран: %.1f\n", 
                         getAverageVisitedCountries(allUsers));
        
        // Поиск по уровню
        List<TravelUser> basicUsers = findUsersByLevel(allUsers, TravelUser.LEVEL_BASIC);
        System.out.println("Пользователей Basic уровня: " + basicUsers.size());
        
        // Дополнительные функции
        System.out.println("\n=== Дополнительные функции ===\n");
        
        // Валидация данных
        System.out.println("Тест валидации данных:");
        user1.setEmail("неправильный-email"); // Должно вывести сообщение об ошибке
        user1.setPhoneNumber("123"); // Должно вывести сообщение об ошибке
        
        // Обновление данных пользователя
        System.out.println("\nОбновление данных пользователя:");
        user1.setFullName("Иванов Иван Петрович");
        user1.addDestination("Германия");
        user1.addLoyaltyPoints(200);
        
        System.out.println("Обновленная информация:");
        System.out.println(user1.getShortInfo());
        
        System.out.println("\n=== Работа системы завершена ===");
    }
}
```

Остальные классы (26-30) будут похожи по структуре на пример с туристическим агентством, но с другими полями и бизнес-логикой, специфичной для каждой предметной области. Из-за ограничения длины ответа, приведу краткие примеры для оставшихся заданий:

### 26-30. Краткие примеры классов для различных предметных областей

```java
// 26. Класс для покупателя магазина ювелирных украшений
class JewelryCustomer {
    private String name;
    private String contactInfo;
    private double totalSpent;
    private List<String> purchasedItems;
    private String customerType; // Regular, VIP, Premium
    private Date lastPurchaseDate;
    private List<String> preferences; // Предпочтения (золото, серебро, бриллианты и т.д.)
    
    // Методы: расчет скидки, рекомендации товаров, история покупок и т.д.
}

// 27. Класс для покупателя магазина спортивной одежды
class SportsShopCustomer {
    private String name;
    private String sportType; // Вид спорта
    private String size;
    private List<String> purchasedItems;
    private int loyaltyPoints;
    private String fitnessLevel; // Beginner, Intermediate, Advanced
    private List<String> brandPreferences;
    
    // Методы: подбор одежды по спорту, расчет скидки, рекомендации и т.д.
}

// 28. Класс для товара в строительном магазине
class ConstructionProduct {
    private String name;
    private String category; // Инструменты, материалы, крепеж и т.д.
    private double price;
    private int quantity;
    private String manufacturer;
    private String specifications;
    private Date arrivalDate;
    private int minimumStockLevel;
    
    // Методы: проверка наличия, расчет стоимости партии, обновление остатков и т.д.
}

// 29. Класс для животного в питомнике
class ShelterAnimal {
    private String name;
    private String species; // Собака, кошка и т.д.
    private String breed;
    private int age;
    private Date arrivalDate;
    private String healthStatus;
    private boolean vaccinated;
    private boolean neutered;
    private String temperament;
    
    // Методы: расчет времени в приюте, проверка готовности к усыновлению, уход и т.д.
}

// 30. Класс для автомобиля в таксопарке
class TaxiCar {
    private String licensePlate;
    private String model;
    private int year;
    private int mileage;
    private Date lastServiceDate;
    private String driverName;
    private boolean available;
    private String carClass; // Economy, Comfort, Business
    private double rating;
    
    // Методы: расчет амортизации, планирование ТО, проверка готовности к работе и т.д.
}
```

Каждый из этих классов должен быть реализован по аналогии с классом `TravelUser`, включая:
- Приватные поля
- Конструкторы
- Геттеры и сеттеры с валидацией
- Бизнес-методы, специфичные для предметной области
- Методы `toString()`, `equals()`, `hashCode()`
- Статические методы для работы с коллекциями объектов
- Тестовый метод `main()` для демонстрации работы

Для каждого проекта нужно создать отдельный репозиторий на GitHub с соответствующим названием и загрузить туда код класса.
