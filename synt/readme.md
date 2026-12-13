# Cisco IOS — Шпаргалка (Packet Tracer)

Базовая настройка → SSH → Безопасность. Все команды с описанием.

---

## 1. Режимы работы и навигация

| Команда | Описание |
|---|---|
| `enable` | Переход из пользовательского режима в привилегированный (EXEC) |
| `configure terminal` (или `conf t`) | Вход в глобальный режим конфигурации |
| `interface fa0/1` | Вход в режим настройки интерфейса (`fa` = FastEthernet, `gi` = GigabitEthernet) |
| `line console 0` | Режим настроек консольного порта |
| `line vty 0 4` (или `vty 0 15`) | Режим виртуальных терминальных линий (Telnet/SSH) |
| `vlan 10` | Вход в режим настройки VLAN 10 |
| `router rip` / `router ospf 1` | Вход в режим настройки протокола маршрутизации |
| `exit` | Выход на один уровень назад |
| `end` (или Ctrl+Z) | Мгновенный выход из любого режима в privileged EXEC |
| `do show ...` | Выполнить show-команду из режима конфигурации, не выходя из него |
| `Tab` | Автодополнение команды |
| `?` | Справка: `?` — список команд, `com?` — команды на префикс |
| `hostname R1` | Задать имя устройства |
| `enable secret cisco` | Пароль privileged-режима (хранится в хэше MD5) |
| `enable password cisco` | Старый пароль enable (открытый текст, хуже `secret`) |
| `service password-encryption` | Шифровать все пароли открытого типа в конфиге |
| `banner motd #Текст#` | Приветственное сообщение при входе (`#` — разделитель) |

---

## 2. Проверка состояния (show-команды)

| Команда | Описание |
|---|---|
| `show running-config` (или `sh run`) | Текущий активный конфиг в памяти |
| `show startup-config` | Сохранённый конфиг в NVRAM (загружается при старте) |
| `show ip interface brief` (или `sh ip int br`) | Кратко: все интерфейсы, IP и статус (up/down) |
| `show interfaces` | Подробная информация по интерфейсам (ошибки, счётчики) |
| `show vlan brief` | Список VLAN и порты в них |
| `show ip route` | Таблица маршрутизации |
| `show arp` | Таблица соответствия IP ↔ MAC |
| `show version` | Версия IOS, модель, uptime, регистр конфигурации |
| `show ip ssh` | Статус SSH и версия |
| `show line` / `show users` | Состояние линий и активные подключения |
| `show port-security` | Настроенная портовая безопасность |
| `show access-lists` | Все ACL и счётчики совпадений |

---

## 3. Сохранение и сброс

| Команда | Описание |
|---|---|
| `copy running-config startup-config` (или `write` / `wr`) | Сохранить текущий конфиг в NVRAM |
| `erase startup-config` | Удалить сохранённый конфиг |
| `reload` | Перезагрузка (не забыть `wr`, иначе правки пропадут!) |

---

## 4. Базовая настройка устройства

```cisco
enable
configure terminal
 hostname SW1
 enable secret class
 service password-encryption
 banner motd # Authorized access only #
!
 line console 0
  password console123
  login
 exit
!
 no ip domain-lookup        ! не пытаться резать несуществующие имена (не виснет)
 logging synchronous        ! логи не будут рвать ввод командой
```

### Настройка интерфейса (роутер / SVI свича)

```cisco
interface gigabitethernet0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown                ! включить интерфейс
 description Link to SW1    ! описание для себя
exit
```

> На коммутаторе VLAN-интерфейс (management IP):
> ```cisco
> interface vlan 1
>  ip address 192.168.10.11 255.255.255.0
>  no shutdown
> ```

---

## 5. Статическая маршрутизация

```cisco
ip route 192.168.20.0 255.255.255.0 10.0.0.2      ! сеть, маска, следующий роутер (или интерфейс)
ip route 0.0.0.0 0.0.0.0 10.0.0.2                  ! маршрут по умолчанию
```

### DHCP-пул на роутере

```cisco
ip dhcp pool LAN
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1     ! шлюз
 dns-server 8.8.8.8              ! DNS (для Packet Tracer)
exit
ip dhcp excluded-address 192.168.20.1 192.168.20.5 ! исключённые адреса
```

---

## 6. VLAN и транки (коммутаторы)

```cisco
vlan 10
 name Sales                      ! имя VLAN
exit
vlan 20
 name Guests
exit
!
interface range fa0/1-5          ! групповой режим портов
 switchport mode access          ! порт доступа
 switchport access vlan 10       ! зачислить в VLAN 10
exit
!
interface gi0/1                  | транк между свичами:
 switchport trunk encapsulation dot1q   ! (только на многослойных, L2 может не требоваться)
 switchport mode trunk           ! сделать транком
 switchport trunk allowed vlan 10,20    ! какие VLAN пропускать (по умолчанию все)
exit
```

| Команда | Описание |
|---|---|
| `switchport mode access` | Порт одного доступа (компьютер, принтер) |
| `switchport mode trunk` | Транк (несёт несколько VLAN) |
| `show interfaces trunk` | Проверка активных транков |

---

## 7. SSH — настройка с нуля

Telnet шлёт пароль открытым текстом → для SSH нужно: **имя хоста + домен + IP + логин + шифрование ключа**.

### Настройка SSH-сервера (роутер/свич)

```cisco
configure terminal
 hostname R1                       ! 1. имя хоста (без точки!)
 ip domain-name lab.local          ! 2. домен — обязателен для генерации ключей
 crypto key generate rsa           ! 3. генерация RSA-ключей
   modulus 1024                    !    размер: 1024–2048 (в PT максимум обычно 1024/2048)
 ip ssh version 2                  ! 4. только SSHv2 (безопаснее v1)
 ip ssh time-out 60                ! таймаут подключения, сек (опционально)
 ip ssh authentication-retries 3   ! число попыток пароля (опционально)
!
 line vty 0 4                      ! 5. линии VTY
  transport input ssh              ! разрешить ТОЛЬКО SSH (запретит telnet)
  login local                      ! логин брать из локальной базы
 exit
!
 username admin secret MyPass123   ! 6. локальный пользователь (secret = хэш, лучше чем password)
end
write
```

### Подключение к устройству по SSH

- Из другого устройства: `ssh -l admin 192.168.10.1`
- В Packet Tracer: PC → Desktop → Terminal → `ssh admin@192.168.10.1` или Teleprompter/SSH-клиент.

### Проверка SSH

| Команда | Описание |
|---|---|
| `show ip ssh` | Версия, таймауты, число попыток |
| `show ssh` | Активные SSH-сессии |
| `show line vty 0` | Настройки VTY (transport input) |

### Частые ошибки SSH 🐞

1. Нет `ip domain-name` → ключи не генерируются.
2. Имя хоста заканчивается точкой (`R1.`) → ключи не генерируются.
3. Забыт `login local` на VTY → просит только пароль без логина / отклоняет вход.
4. Нет пользователя с `privilege 15`, если нужен enable → добавь `username admin privilege 15 secret ...`.
5. У свича нет management-IP и шлюза: `interface vlan 1` + `ip default-gateway 192.168.10.1`.

---

## 8. Безопасность портов (Port Security)

Защищает от подключения «левых» устройств к конкретному порту по MAC-адресу.

```cisco
interface fa0/1
 switchport port-security                 ! включить на порту доступа
 switchport port-security maximum 2       ! макс. сколько MAC-адресов (по умолчанию 1)
 switchport port-security mac-address sticky   ! «приклеить» изученные MAC к конфигу
 switchport port-security violation restrict    ! реакция: shutdown / restrict / protect
exit
```

| Violation | Поведение при нарушении |
|---|---|
| `shutdown` (по умолчанию) | Порт падает в err-disabled, нужен `shutdown`/`no shutdown` |
| `restrict` | Блокирует чужие MAC + счётчик + syslog-сообщение |
| `protect` | Тихо дропает трафик чужих MAC без уведомления |

Полезное:

```cisco
show port-security interface fa0/1     ! статус и изученные MAC
show port-security                     ! сводка по всем портам
clear port-security sticky interface fa0/1   ! сбросить выученные MAC
```

---

## 9. Защита VTY-линий (Telnet/SSH)

```cisco
line vty 0 4
 password vty123          ! пароль для линии (в паре с login, если нет local users)
 login
exit
!
access-class 10 in        ! применить ACL к входящим подключениям на VTY
```

---

## 10. ACL — стандартные и расширенные (базово)

### Стандартный (по source IP, номер 1–99)

```cisco
access-list 10 deny 192.168.20.0 0.0.0.255    ! wildcard-маска (инверсия маски /24)
access-list 10 permit any                     ! в конце всегда есть implicit deny!
interface gi0/0
 ip access-group 10 in                        ! применить: in или out, на один протокол IP
```

### Расширенный (по source+destination, порт, номер 100–199)

```cisco
access-list 110 deny tcp 192.168.20.0 0.0.0.255 host 192.168.30.5 eq 80   ! запретить HTTP
access-list 110 permit ip any any                                          ! разрешить остальное
```

| Правило | Смысл |
|---|---|
| `host 192.168.1.1` | Один конкретный адрес |
| `eq 80` / `eq ssh` | Равен порт (HTTP / SSH=22) |
| `0.0.0.255` | Wildcard: последние 8 бит «любые» (= маска /24) |

> ⚠️ ACL проверяется сверху вниз, первое совпадение выигрывает. В конце скрытый `deny any` — не забудь явное разрешение в конце.

---

## 11. Мини-чеклист «устройство только что из коробки»

```cisco
hostname R1
enable secret class
service password-encryption
username admin secret MyPass123
crypto key generate rsa modulus 1024
ip domain-name lab.local
ip ssh version 2
line vty 0 4
 transport input ssh
 login local
exit
banner motd # Welcome! #
interface range ...      ! IP-адреса, no shutdown
write
```

---

*Шпаргалка для Cisco IOS / Packet Tracer 8–9. Синтаксис команд идентичен на реальном железе (CCNA).*
