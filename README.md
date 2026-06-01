# Ansible Role: lighthouse

## Описание
Роль для установки и настройки Lighthouse — веб-интерфейса для ClickHouse.

## Требования
- Ansible >= 2.16
- Ubuntu 20.04/22.04
- Установленный Nginx

## Переменные роли

| Имя | Значение по умолчанию | Описание |
|-----|----------------------|----------|
| `lighthouse_repo` | `https://github.com/VKCOM/lighthouse.git` | Репозиторий с исходниками Lighthouse |
| `lighthouse_dest` | `/var/www/lighthouse` | Путь для установки файлов Lighthouse |

## Зависимости
Нет

## Пример плейбука

```yaml
- hosts: lighthouse
  become: true
  vars:
    lighthouse_repo: "https://github.com/VKCOM/lighthouse.git"
    lighthouse_dest: "/var/www/lighthouse"
  roles:
    - lighthouse
```
