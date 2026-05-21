# Настройка Git и подключение GitHub

## 1. Проверка установки Git

```powershell
git --version
```

Фактический результат в рабочей среде проекта:

```text
git version 2.52.0.windows.1
```

## 2. Настройка пользователя

Глобальная настройка:

```powershell
git config --global user.name "Имя Фамилия"
git config --global user.email "email@example.com"
```

Локальная настройка только для текущего проекта:

```powershell
git config user.name "Имя Фамилия"
git config user.email "email@example.com"
```

Проверка настроек:

```powershell
git config --list
```

## 3. Создание локального репозитория

```powershell
git init
git status
```

## 4. Добавление файлов и создание коммита

```powershell
git add .
git status
git commit -m "Initial project structure"
```

## 5. Работа с ветками

```powershell
git branch feature/prototype
git switch feature/prototype
git status
git stash
git stash pop
git log --oneline --graph --decorate
```

## 6. Подключение внешнего репозитория

Сначала создайте пустой репозиторий на GitHub, например:

```text
https://github.com/ValentinaKashirina/deloproizvodstvo.git
```

Затем подключите его к локальному проекту:

```powershell
git branch -M main
git remote add origin https://github.com/ValentinaKashirina/deloproizvodstvo.git
git remote -v
git push -u origin main
```

## 7. Работа с удаленным репозиторием

Клонирование:

```powershell
git clone https://github.com/ValentinaKashirina/deloproizvodstvo.git
```

Получение сведений о внешних изменениях:

```powershell
git fetch
```

Получение и объединение изменений:

```powershell
git pull
```

Отправка локальных изменений:

```powershell
git push
```

## 8. Скриншоты для отчета

Рекомендуется добавить скриншоты:

1. `git --version`.
2. `git config --list`.
3. `git init` и `git status`.
4. `git add .` и `git commit`.
5. `git branch`, `git stash`, `git log`.
6. `git remote -v` и `git push`.
7. Страница репозитория на GitHub.
