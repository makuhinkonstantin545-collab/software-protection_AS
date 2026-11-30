# Лабораторная работа №5: Обследование и логирование облачных систем

**Стек:** FastAPI, Kubernetes (Minikube), Prometheus, Grafana, Loki, Promtail.

## 🎯 Цель работы
Освоить методы сбора, анализа и корреляции логов и метрик для расследования инцидентов.

## 📊 Результаты работы
В ходе работы было настроено JSON-логирование, развернут стек мониторинга и проведено расследование инцидента.

### 1. Сбор метрик
Сервис успешно добавлен в Prometheus Targets.
![Prometheus Targets](screenshots/1_prometheus.png)

### 2. Дашборд
Настроен дашборд для корреляции ошибок 5xx и логов.
![Grafana Dashboard](screenshots/2_dashboard.png)

### 3. Алертинг
Настроено оповещение в Telegram при спайке ERROR-логов.
![Alert Firing](screenshots/3_alert.png)
![Telegram](screenshots/4_telegram.png)

## 🚀 Структура проекта
*    — исходный код микросервиса.
*    — манифесты (PodMonitor и др.).
*    — полный текстовый отчет.
