# 🏢 CRM Data Integration System

## 📖 Описание репозитория

Система интеграции данных CRM представляет собой комплексное решение для автоматической обработки и трансформации данных из Microsoft Dynamics CRM. Система обеспечивает:

- 🔍 Автоматический мониторинг новых CSV файлов с данными CRM
- ⚙️ Обработку и валидацию данных через специализированные модули
- 🔄 Конвертацию данных в JSON формат для последующего использования
- 🚀 Непрерывную работу в режиме демона с обработкой ошибок

## 🔧 Блок работ

### Основные компоненты системы:

#### 1. **🎯 Ядро системы** (`scripts/crm.py`)
- 🔌 Базовый класс `CrmClient` для подключения к Microsoft CRM API
- 📦 Абстрактный класс `RemoteEntity` для работы с удаленными сущностями
- 🔐 Система аутентификации через NTLM
- 🧠 Базовая логика обработки данных

#### 2. **📊 Модули обработки данных**
Система поддерживает следующие типы данных CRM:

| Модуль | Назначение | Конфигурация |
|--------|------------|--------------|
| `accounts.py` | Учетные записи компаний | `settings_accounts.py` |
| `businessunits.py` | Бизнес-подразделения | `settings_businessunits.py` |
| `leads.py` | Потенциальные клиенты | `settings_leads.py` |
| `opportunities.py` | Возможности продаж | `settings_opportunities.py` |
| `systemusers.py` | Пользователи системы | `settings_systemusers.py` |
| `teams.py` | Команды | `settings_teams.py` |
| `kc_interviews.py` | Интервью KC | `settings_kc_interviews.py` |
| `gap_powerbioptionsetrefs.py` | Справочники PowerBI | `settings_gap_powerbioptionsetrefs.py` |
| `rn_stagehistories.py` | История этапов | `settings_rn_stagehistories.py` |
| `rn_tenderplatforms.py` | Тендерные платформы | `settings_tender_platform.py` |
| `opportunitysalesprocesses.py` | Процессы продаж | `settings_opportunitysalesprocesses.py` |
| `processstages.py` | Этапы процессов | `settings_processstages.py` |

#### 3. **👁️ Система мониторинга файлов** (`bash/flat_crm.sh`)
- 🕵️ Автоматическое обнаружение новых CSV файлов
- ⏰ Проверка времени модификации файлов (обработка файлов старше 3 секунд)
- ✅ Валидация MIME-типов
- 🚨 Обработка ошибок и перемещение проблемных файлов

#### 4. **🚀 Система запуска** (`bash/run_crm.sh`)
- 🔄 Непрерывная работа в режиме демона
- 🔁 Автоматический перезапуск при ошибках
- ⏸️ Пауза между циклами обработки

## 🛠️ Технологический стек

- 🐍 **Python 3.8+** - основной язык разработки
- 🐼 **pandas 1.4.3** - обработка табличных данных
- 🔢 **numpy 1.23.3** - численные вычисления
- 🏠 **clickhouse-connect 0.5.14** - коннектор для ClickHouse
- 🌐 **requests 2.28.2** - HTTP клиент
- 🔐 **requests_ntlm 1.2.0** - NTLM аутентификация
- 🌍 **python-dotenv 1.0.0** - управление переменными окружения
- 🐳 **Docker** - контейнеризация приложения
- 🖥️ **Bash** - скрипты автоматизации

## 🏗️ Архитектура системы

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   CSV Files     │───▶│   flat_crm.sh    │───▶│  Python Modules │
│   (Input)       │    │   (Monitor)      │    │   (Processing)  │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │                        │
                                ▼                        ▼
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Error Files   │◀───│   File Manager   │───▶│   JSON Files    │
│   (Failed)      │    │                  │    │   (Output)      │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │
                                ▼
                       ┌──────────────────┐
                       │   Done Files     │
                       │   (Processed)    │
                       └──────────────────┘
```

## 🔨 Механика сборки

### 💻 Локальная сборка

#### 1. 📥 Клонирование репозитория
```bash
git clone <repository-url>
cd crm
```

#### 2. 🏠 Создание виртуального окружения
```bash
python3 -m venv venv
source venv/bin/activate  # Linux/Mac
# или
venv\Scripts\activate     # Windows
```

#### 3. 📦 Установка зависимостей
```bash
pip install -r requirements.txt
```

### 🐳 Docker сборка

#### 1. 🔧 Сборка образа
```bash
docker build -t crm-integration . \
  --build-arg XL_IDP_PATH_DOCKER=/app/data
```

#### 2. 🔧 Создание Docker Compose (рекомендуется)
```yaml
version: '3.8'
services:
  crm:
    container_name: crm
    restart: always
    ports:
      - "8101:8101"
    volumes:
      - ${XL_IDP_PATH_CRM_SCRIPTS}:${XL_IDP_PATH_DOCKER}
      - ${XL_IDP_ROOT_CRM}:${XL_IDP_PATH_CRM}
    environment:
      XL_IDP_ROOT_CRM: ${XL_IDP_PATH_DOCKER}
      XL_IDP_PATH_CRM: ${XL_IDP_PATH_CRM}
      TOKEN_TELEGRAM: ${TOKEN_TELEGRAM}
    build:
      context: crm
      dockerfile: ./Dockerfile
      args:
        XL_IDP_PATH_DOCKER: ${XL_IDP_PATH_DOCKER}
    command:
      bash -c "sh ${XL_IDP_PATH_DOCKER}/bash/run_crm.sh"
    networks:
      - postgres
```

## ⚙️ Настройка окружения

### 🔑 Обязательные переменные окружения

```bash
# Корневая директория проекта
export XL_IDP_ROOT_CRM=/path/to/crm

# Директория для обработки CSV файлов
export XL_IDP_PATH_CRM=/path/to/csv/files

# Для Docker (устанавливается автоматически)
export XL_IDP_PATH_DOCKER=/app/data
```

### 📁 Структура директорий данных

```
${XL_IDP_PATH_CRM}/
├── *.csv           # Входные CSV файлы
├── done/           # Обработанные файлы
├── json/           # Выходные JSON файлы
└── error_*.csv     # Файлы с ошибками обработки
```

## 🚀 Запуск для разработчика

### 1. 💻 Локальный запуск

#### 🛠️ Подготовка окружения
```bash
# Активация виртуального окружения
source venv/bin/activate

# Установка переменных окружения
export XL_IDP_ROOT_CRM=$(pwd)
export XL_IDP_PATH_CRM=/path/to/your/data/directory

# Создание необходимых директорий
mkdir -p ${XL_IDP_PATH_CRM}/{done,json}
```

#### 🎯 Запуск в режиме разработки
```bash
# Однократная обработка
./bash/flat_crm.sh

# Непрерывная работа
./bash/run_crm.sh
```

#### 🧪 Тестирование отдельного модуля
```bash
python3 scripts/leads.py /path/to/leads.csv /path/to/json/output
```

### 2. 🐳 Docker запуск

#### ⚡ Быстрый старт
```bash
# Сборка и запуск
docker-compose up --build

# Запуск в фоновом режиме
docker-compose up -d
```

#### 🐛 Отладка в контейнере
```bash
# Подключение к работающему контейнеру
docker exec -it crm-integration bash

# Просмотр логов
docker-compose logs -f
```

#### 🔍 Отладка обработки данных
```bash
# Проверка входных файлов
ls -la ${XL_IDP_PATH_CRM}/*.csv

# Проверка результатов
ls -la ${XL_IDP_PATH_CRM}/json/
ls -la ${XL_IDP_PATH_CRM}/done/

# Проверка ошибок
ls -la ${XL_IDP_PATH_CRM}/error_*.csv
```

## 📊 Мониторинг и логирование

### 🔍 Проверка статуса системы
```bash
# Количество обработанных файлов
ls ${XL_IDP_PATH_CRM}/done/ | wc -l

# Количество файлов с ошибками
ls ${XL_IDP_PATH_CRM}/error_*.csv 2>/dev/null | wc -l

# Последние обработанные файлы
ls -lt ${XL_IDP_PATH_CRM}/done/ | head -10
```

### 🚨 Типичные проблемы и решения

| Проблема | Симптом | Решение |
|----------|---------|---------|
| Ошибка аутентификации | Файлы остаются необработанными | Проверить настройки NTLM в `crm.py` |
| Некорректный формат CSV | Файлы перемещаются в error_ | Проверить структуру данных в настройках модуля |
| Проблемы с правами доступа | Permission denied | Установить `chmod 777` на директории данных |
| Переполнение диска | Обработка останавливается | Очистить директории `done/` и `json/` |

## 📋 Структура конфигурации

Каждый модуль имеет свой файл настроек (`settings_*.py`) содержащий:

- 🗂️ `HEADERS_ENG` - маппинг полей из CRM в английские названия
- 🔢 `LIST_OF_FLOAT_TYPE` - поля с типом float
- ✅ `LIST_OF_BOOL_TYPE` - поля с типом boolean  
- 🔢 `LIST_OF_INT_TYPE` - поля с типом integer
- 📅 `LIST_OF_DATE_TYPE` - поля с типом date