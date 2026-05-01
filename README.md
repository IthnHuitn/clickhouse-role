# ClickHouse Role

Роль Ansible для установки ClickHouse на современные RPM-based дистрибутивы (Fedora, AlmaLinux, Rocky Linux) через прямые ссылки на RPM-пакеты.

## Требования

- Ansible 2.9+
- RPM-based дистрибутив (Fedora 37+, AlmaLinux 10+, Rocky Linux 9+)
- Доступ к https://packages.clickhouse.com

## Переменные

| Переменная | Значение по умолчанию | Описание |
|------------|------------------------|----------|
| `clickhouse_version` | `26.3.9.8` | Версия ClickHouse для установки |
| `clickhouse_packages_url` | `https://packages.clickhouse.com/rpm/lts` | URL репозитория ClickHouse |

## Использование

```yaml
- hosts: clickhouse
  become: true
  roles:
    - role: clickhouse-role
      vars:
        clickhouse_version: "26.3.9.8"
```
## Установка

```bash
ansible-galaxy install git+https://github.com/IthnHuitn/clickhouse-role.git
```

## Автор

## `IthnHuitn`