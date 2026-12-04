# Ansible: Nginx и Git на Ubuntu

Учебный проект по автоматизации настройки Ubuntu-сервера с помощью Ansible.

## Состав репозитория

| Файл | Назначение |
|---|---|
| `inventory.ini` | Инвентаризация: адрес сервера, SSH-пользователь и порт |
| `ansible.cfg` | Настройки Ansible, инвентаризация по умолчанию |
| `playbook.yml` | Установка Nginx и управление службой |
| `install-git.yml` | Установка Git |
| `remove-git.yml` | Удаление Git |
| `evidence/` | Логи выполнения и проверок |

## Требования

- Ubuntu 24.04 (учебный сервер);
- Ansible 2.16+ на машине управления;
- SSH-доступ к серверу;
- пользователь из инвентаризации должен иметь право выполнять команды через `sudo`.

В текущей конфигурации учебный сервер — это Ubuntu 24.04 в WSL. `sshd` слушает
`127.0.0.1:2222`, Ansible запускается внутри WSL и подключается к нему по SSH.
Пользователь — `kimino`, вход по ключу `~/.ssh/id_ed25519`.

```ini
[web]
ubuntu ansible_host=127.0.0.1 ansible_port=2222 ansible_user=kimino ansible_ssh_private_key_file=/home/kimino/.ssh/id_ed25519
```

Адрес сервера и SSH-пользователь заданы только в `inventory.ini`; в плейбуках
адресов нет. Для другого сервера достаточно изменить значения в инвентаризации.

Пароль `sudo` в репозитории не хранится. При парольном `sudo` Ansible
запрашивает его интерактивно благодаря флагу `-K`.

## Запуск

Из корня репозитория:

```bash
# 1. Установить Nginx и запустить службу
ansible-playbook -K playbook.yml

# 2. Повторный запуск — должен дать changed=0
ansible-playbook -K playbook.yml

# 3. Установить Git
ansible-playbook -K install-git.yml

# 4. Удалить Git
ansible-playbook -K remove-git.yml

# 5. Повторное удаление — должно дать changed=0
ansible-playbook -K remove-git.yml
```

`-K` нужен, если `sudo` требует пароль. Если для пользователя настроен
`NOPASSWD`, флаг можно не указывать.

## Проверка на сервере

```bash
nginx -v
systemctl is-active nginx
systemctl is-enabled nginx
git --version
```

## Результаты выполнения

| Проверка | Результат |
|---|---|
| `nginx -v` | `nginx version: nginx/1.24.0 (Ubuntu)` |
| `systemctl is-active nginx` | `active` |
| `systemctl is-enabled nginx` | `enabled` |
| Первый запуск `playbook.yml` | `changed=1` (установлен пакет Nginx) |
| Повторный запуск `playbook.yml` | `changed=0` |
| `install-git.yml` | `changed=1`, `git version 2.43.0` |
| `remove-git.yml` | `changed=1`, `git: command not found` |
| Повторный `remove-git.yml` | `changed=0` |
| Nginx после удаления Git | `active` |

Подробные логи находятся в каталоге [`evidence/`](evidence/).

## Идемпотентность

После установки Nginx повторный запуск `playbook.yml` не вносит изменений:
пакет уже установлен, служба запущена и включена, кеш `apt` ещё действителен
(`cache_valid_time: 3600`), поэтому итоговая строка содержит `changed=0`.

Повторный запуск `remove-git.yml` также не вносит изменений, так как пакет
уже отсутствует.
