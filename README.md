# TravelBook

TravelBook — iOS-путеводитель с подборками стран и мест, поиском по каталогу и личным избранным. Я самостоятельно разработал iOS-клиент на SwiftUI и REST API на Vapor.

## Демонстрация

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

## Возможности

- Лента с популярными материалами и постраничной подгрузкой каталога.
- Поиск по названию, подзаголовку и категории. Просмотр материалов по категориям и карточек с фотогалереей.
- Регистрация и вход по email. Сохранение карточек в избранное с синхронизацией через сервер.
- Светлая, тёмная и системная темы.

## Технологии и архитектура

| Часть | Реализация |
| --- | --- |
| iOS | Swift, SwiftUI, MVVM, Combine, `URLSession` и `async/await`, Keychain, Kingfisher |
| Backend | Swift 6, Vapor, REST API, Fluent, PostgreSQL |
| Развёртывание | Docker, Render, S3-совместимое хранилище Timeweb Cloud для изображений |
| Тесты iOS | XCTest. Unit-тесты ViewModel и сервисов, базовые UI-тесты запуска и панели вкладок |

### Инженерные решения

- **Общие сервисы.** Точка входа передаёт сервисы авторизации, каталога и избранного во ViewModel. Combine связывает состояние избранного с лентой, поиском и карточкой. Токен сессии хранится в Keychain.
- **Постраничный каталог.** Лента и экран поиска ведут независимое состояние страниц. Сервер использует переданный клиентом seed для порядка выдачи, который сохраняется при переходе к следующей странице и меняется при обновлении подборки.
- **Избранное.** Клиент обновляет состояние карточки сразу и восстанавливает его при ошибке API. Backend хранит связь пользователя и карточки в PostgreSQL с уникальностью пары.

## Код и запуск

- [iOS-клиент](TravelBook/TravelBook) · [Backend](TravelBookBackend/Sources/TravelBookBackend) · [Unit-тесты](TravelBook/TravelBookUnitTests) · [UI-тесты](TravelBook/TravelBookUITests)
- Откройте `TravelBook/TravelBook.xcodeproj` в Xcode, выберите схему `TravelBook` и симулятор с iOS 26 или новее. Для загрузки каталога и избранного клиент обращается к развёрнутому API.
