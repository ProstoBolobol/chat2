# SignalProcessing.Core

Библиотека для обработки цифровых сигналов.

## Назначение

Проект содержит основную логику обработки сигналов. Библиотека предназначена для использования в приложении SignalGenerator и других программах.

## Состав проекта

- `SignalProcessing.Core` — библиотека классов для работы с сигналами, фильтрации и анализа данных.
- `SignalProcessing.Core.Tests` — проект модульных тестов библиотеки.

## Технологии

- .NET Framework 4.8
- C#

## Связанный проект

Графическое приложение: [signals-generator-app](https://github.com/ProstoBolobol/signals-generator-app).

## Структура каталогов

Репозитории `signals-core` и `signals-generator-app` должны располагаться рядом в одном общем родительском каталоге.

Это необходимо, поскольку решение `SignalGenerator.sln` подключает проект библиотеки через относительный путь:

`..\signals-core\SignalProcessing.Core\SignalProcessing.Core.csproj`

## Сборка

Для сборки проекта требуется Visual Studio с поддержкой .NET Framework 4.8.