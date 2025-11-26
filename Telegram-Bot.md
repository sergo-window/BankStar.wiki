# Интеграция с Telegram

## Конфигурация
```java
@Configuration
public class TelegramBotConfig {
    // Настройка бота через @Value
}

## Основные команды
/start - регистрация пользователя
/recommend - получение персональных рекомендаций
/stats - просмотр статистики

## Взаимодействие
Бот → RecommendationTelegramBot → RecommendationService → Ответ пользователю