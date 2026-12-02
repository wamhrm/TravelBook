# TravelBook

TravelBook — iOS-путеводитель с подборками стран и мест.

<table>
  <tr>
    <td align="center">
      <sub>Главная</sub><br/>
      <img
        src="https://github.com/user-attachments/assets/e949162d-5171-451e-9dbc-026f54144d68"
        width="245"
        alt="travelbook-1"
      />
    </td>
    <td align="center">
      <sub>Поиск</sub><br/>
      <img
        src="https://github.com/user-attachments/assets/b9cd5c8e-ab4b-4df9-8b69-d9fc87170a22"
        width="245"
        alt="travelbook-1"
      />
    </td>
    <td align="center">
      <sub>Избранное</sub><br/>
      <img
        src="https://github.com/user-attachments/assets/988298c0-8980-4a6a-b7a4-93b90e35876e"
        width="245"
        alt="travelbook-1"
      />
    </td>
  </tr>
  <tr>
    <td align="center">
      <sub>Профиль</sub><br/>
      <img
        src="https://github.com/user-attachments/assets/55a02ab6-7ddc-42f3-88c1-53f06fe8109d"
        width="245"
        alt="travelbook-1"
      />
    </td>
    <td align="center">
      <sub>Темная тема</sub><br/>
      <img
        src="https://github.com/user-attachments/assets/f85efb0e-8a0f-4c34-b484-a89ee3029ae5"
        width="245"
        alt="travelbook-1"
      />
    </td>
  </tr>
</table>

## Функционал

- Лента с популярными материалами и постраничной подгрузкой каталога.
- Поиск по названию, подзаголовку и категории. Просмотр подборок по категориям и карточек с фотогалереями.
- Регистрация и вход по email. Сохранение карточек в избранное с синхронизацией через сервер.
- Светлая, тёмная и системная темы.

## Стэк и архитектура

| Категория              | Технологии                      |
| ---------------------- | ------------------------------- |
| Язык                   | Swift 6 (iOS & Backend)         |
| Фреймворки             | SwiftUI, Vapor                  |
| ORM                    | Fluent                          |
| Облачная база данных   | PostgreSQL (Neon)               |
| Хранилище изображений  | Postgres Storage (Neon)         |
| Локальное хранение     | UserDefaults, Keychain          |
| Загрузка изображений   | Kingfisher                      |
| Инфраструктура         | Render, Docker                  |
| Сетевое взаимодействие | URLSession, REST API            |
| Concurrency            | Swift Concurrency (async/await) |
| Реактивность           | Combine                         |
| Архитектура            | MVVM, DI, SOLID                 |
| Тесты                  | XCTest (Unit, UI)               |
| Инструменты            | Git, Swift Package Manager      |

## Технические особенности

- **Общие сервисы.** Точка входа передаёт сервисы авторизации, каталога и избранного во ViewModel. Combine связывает состояние избранного с лентой, поиском и карточкой. Токен сессии хранится в Keychain.
- **Постраничный каталог.** Лента и экран поиска ведут независимое состояние страниц. Сервер использует переданный клиентом seed для порядка выдачи, который сохраняется при переходе к следующей странице и меняется при обновлении подборки.
- **Избранное.** Клиент обновляет состояние карточки сразу и восстанавливает его при ошибке API. Backend хранит связь пользователя и карточки в PostgreSQL с уникальностью пары.

## Код и запуск

- [iOS](TravelBook/TravelBook) · [Backend](TravelBookBackend/Sources/TravelBookBackend) · [Unit-тесты](TravelBook/TravelBookUnitTests) · [UI-тесты](TravelBook/TravelBookUITests)
