# Лаб6

Автентифікація (JWT у SecureStorage), сервіс сесії з роллю, приховування UI та перевірка ролі в командах, вхід через Windows Hello, сертифікат-пінінг.

Запуск (Windows 10/11, .NET 8 SDK з робочим навантаженням maui-windows):

```
cd RailwayErp.MvvmDemo
dotnet build -c Debug
dotnet run -f net8.0-windows10.0.19041.0
```

Спочатку запустити заглушковий сервер (HTTPS, самопідписаний тестовий сертифікат certs/stubapi.pfx):

```
dotnet run --project RailwayErp.StubApi
```
Сервер слухає https://localhost:7085. На https://localhost:7086 той самий API працює з іншим сертифікатом — модель атаки «людина посередині» для перевірки сертифікат-пінінгу (перемикач на екрані входу).

Тестові облікові записи (задані в RailwayErp.StubApi/Program.cs):

| Логін | Пароль | Роль |
|---|---|---|
| berezynets.admin | Admin#2026 | Administrator |
| berezynets.dispatcher | Disp#2026 | Dispatcher |

Вхід через біометрію (Windows Hello) доступний після першого входу за паролем, якщо в Windows налаштовано Windows Hello (PIN, відбиток або обличчя).
