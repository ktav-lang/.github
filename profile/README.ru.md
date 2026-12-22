# ktav-lang

**Languages:** [English](README.md) · **Русский** · [简体中文](README.zh.md)

> **Ktav** (כְּתָב, *«письмо»*) — простой формат конфигурации.
> Форма JSON, без кавычек, ключи через точку, многострочные
> строки «из коробки». Правила умещаются на одном экране;
> никаких ловушек с отступами.

## На вкус

```text
port: 20082

banned_patterns: [
    .*\.onion:\d+
]

upstreams: [
    {
        host: a.example
        port: 1080
        timeouts: {
            read: 30
            write: 10
        }
    }
]

motd: (
    Welcome to the node.
    Please behave.
)
```

## Репозитории

| Репозиторий                                         | Реализация              | Установка                                            |
|-----------------------------------------------------|-------------------------|------------------------------------------------------|
| [`spec`](https://github.com/ktav-lang/spec)         | Спецификация + conformance-тесты | —                                            |
| [`rust`](https://github.com/ktav-lang/rust)         | Эталонный Rust crate    | `cargo add ktav`                                     |
| [`csharp`](https://github.com/ktav-lang/csharp)     | C# / .NET               | `dotnet add package Ktav`                            |
| [`golang`](https://github.com/ktav-lang/golang)     | Go                      | `go get github.com/ktav-lang/golang`                 |
| [`java`](https://github.com/ktav-lang/java)         | Java / JVM              | `io.github.ktav-lang:ktav` на Maven Central          |
| [`js`](https://github.com/ktav-lang/js)             | JS / TS (Node, Deno, Bun, браузер) | `npm install @ktav-lang/ktav`             |
| [`php`](https://github.com/ktav-lang/php)           | PHP                     | `composer require ktav-lang/ktav`                    |
| [`python`](https://github.com/ktav-lang/python)     | Python                  | `pip install ktav`                                   |

## Спецификация

Текущая стабильная версия: **[Ktav 0.9.0](https://github.com/ktav-lang/spec/blob/main/versions/0.9/README.ru.md)**.

Формат ест собственную еду: [`versions.ktav`](https://github.com/ktav-lang/spec/blob/main/versions.ktav)
— машиночитаемый индекс всех версий, записанный на Ktav.

## Девиз

> **Будь конфигу другом, а не следователем. Конфиг неидеален —
> но он лучший из возможных.**

## Поддержите проект

У автора много идей, которые могут быть полезны IT во всём мире, — и
далеко не только для Ktav. Их реализация требует финансирования. Если
вы хотите помочь — пишите на **phpcraftdream@gmail.com**.

## Лицензия

Все репозитории `ktav-lang` распространяются по лицензии MIT.
