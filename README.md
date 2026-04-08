# 🐍 GameSnake Console Client

Консольный клиент для WebSocket-сервера игры «Змейка». Подключается к серверу, получает состояние игры и рисует его в консоли.

## Запуск

```bash
dotnet run
```

Клиент подключится к серверу на `ws://localhost:5000/ws`.

## Управление

| Клавиша | Действие |
|---|---|
| `↑` / `W` | Вверх |
| `↓` / `S` | Вниз |
| `←` / `A` | Влево |
| `→` / `D` | Вправо |
| `P` / `Space` | Пауза |
| `R` | Перезапуск |
| `Esc` | Выход |

## Архитектура

```
gameSnake-console-client/
├── Core/           ← Игровое ядро (GameState, GameLoop, фабрики, логика)
├── Models/         ← Модели (Snake, Food, Point, Direction)
├── Interfaces/     ← Интерфейсы (IGameRenderer, IInputHandler, ...)
├── Logic/          ← Шаги логики, CollisionDetector
├── ConsoleClient/  ← Клиентский слой
│   ├── DTO/        ← Объекты для JSON
│   ├── Network/    ← WebSocket подключение
│   └── UI/         ← Консольные рендереры (восстановлены из master)
├── Utils/          ← Утилиты
├── Servises/       ← Сообщения
├── Attributes/     ← Атрибуты
├── Program.cs      ← Главный цикл клиента
└── CLIENT_TUTORIAL.md ← Инструкция по эволюции кода
```

## Как работает

```
Сервер → JSON → GameStateDto → DtoToStateConverter → GameState → Рендереры → Консоль
Клавиатура → ConsoleInputHandler → GameClient → Сервер
```

## Инструкция

Подробная пошаговая инструкция создания клиента из монолитного кода — в файле [CLIENT_TUTORIAL.md](ConsoleClient/CLIENT_TUTORIAL.md).

## Сервер

- 🔌 [WebSocket-сервер](https://github.com/VVUshakov/gameSnake-server)
