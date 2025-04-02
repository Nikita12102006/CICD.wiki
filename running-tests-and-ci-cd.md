Запуск тестов и настройка CI/CD
Локальное выполнение тестов
Для выполнения тестов локально выполните следующие шаги:

Убедитесь, что у вас установлены необходимые инструменты, такие как .NET SDK.
Клонируйте репозиторий проекта:
```bash
git clone https://github.com/Nikita12102006/CICD.git
`````
Перейдите в директорию проекта:
```bash
cd your-project
`````
Выполните команду для запуска тестов:
```bash
dotnet test
`````
После выполнения команды вы увидите результаты тестов в терминале.

Настройка CI/CD
Для автоматизации процесса сборки, тестирования и развертывания можно использовать платформы CI/CD, такие как GitHub Actions, Azure Pipelines или Jenkins. Приведём пример конфигурации для GitHub Actions.

GitHub Actions
Создайте файл .github/workflows/dotnet-desktop.yml в корне вашего проекта.
Добавьте следующее содержимое в файл:
```bash
name: Build and Test

on: [push, pull_request]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Setup .NET
        uses: actions/setup-dotnet@v2
        with:
          dotnet-version: '6.0'
      - name: Restore dependencies
        run: dotnet restore
      - name: Build
        run: dotnet build
      - name: Test
        run: dotnet test
`````
Этот workflow будет автоматически запускать сборку и тесты при каждом пуше или создании pull request.
