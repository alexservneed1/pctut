# Развёртывание «ПК ТУТ» на сервере, где 80/443 заняты соседним docker-Caddy

Эта инструкция — для конкретной ситуации нового VPS клиента:

- Ubuntu 24.04.5, Docker 29.8.2, Compose v5.6.0 — всё установлено.
- Порты 80/443 держит контейнер `prodevicefinal-caddy-1` (image `caddy:2`) — он
  реверс-прокси для соседнего проекта `prodevicefinal`.
- Хостового nginx/apache нет.

**Схема**: наш стек поднимается без собственного Caddy. Вместо своего TLS-прокси
мы подключаем наш `pktut_frontend` к docker-сети соседа и просто дописываем
блок в его `Caddyfile`. Соседний проект остаётся работать как был, его Caddy
дополнительно обслуживает наш домен `pctut.ru`.

> ⚠️ **Соседний проект не останавливаем и не трогаем.** Единственное
> изменение у соседа — дописанные 2 блока в Caddyfile + `caddy reload`.
> Обязательный бэкап Caddyfile — в шаге 4.

---

## ШАГ 1. Клонирование репо и создание .env

```bash
ssh root@NEW_SERVER_IP

git clone https://github.com/alexservneed1/pctut ~/pktut
cd ~/pktut/deploy

cat > .env <<'EOF'
MONGO_URL=mongodb://mongo:27017
DB_NAME=pktut
ADMIN_TOKEN=REPLACE_ME
CORS_ORIGINS=https://pctut.ru,https://www.pctut.ru
VK_TOKEN=
VK_PEER_ID=
VK_API_VERSION=5.199
# Имя внешней docker-сети соседского Caddy (см. ШАГ 2, по умолчанию подойдёт):
CADDY_NETWORK=prodevicefinal_default
EOF

NEW_TOKEN=$(openssl rand -hex 24) && \
  sed -i "s|^ADMIN_TOKEN=.*|ADMIN_TOKEN=$NEW_TOKEN|" .env

grep ADMIN_TOKEN .env
# Сохраните этот токен — он понадобится для входа в /admin!
```

---

## ШАГ 2. Узнать имя docker-сети соседа

```bash
docker network ls | grep -Ei 'caddy|prodevicefinal'
# Ожидаем примерно:
#   abcdef1234  prodevicefinal_default  bridge  local
```

- Если имя сети **именно `prodevicefinal_default`** — ничего не делаем, в `.env` оно уже правильное.
- Если имя другое (например, `prodevice_default` или `caddynet`) — поправьте
  `CADDY_NETWORK=` в `~/pktut/deploy/.env`.

Дополнительная проверка (к какой сети присоединён соседский Caddy):

```bash
docker inspect prodevicefinal-caddy-1 \
  --format '{{range $name, $_ := .NetworkSettings.Networks}}{{println $name}}{{end}}'
```

---

## ШАГ 3. Запуск нашего стека

```bash
cd ~/pktut/deploy
docker compose -f docker-compose.shared.yml up -d --build
```

Первая сборка занимает 3–5 минут. Проверка:

```bash
docker compose -f docker-compose.shared.yml ps
# Три контейнера должны быть Up:
#   pktut_mongo
#   pktut_backend
#   pktut_frontend

# Прямая проверка через 127.0.0.1 (fallback-доступ)
curl -s  http://127.0.0.1:8081/api/health      # {"status":"healthy"}
curl -sI http://127.0.0.1:8081/ | head -3      # HTTP/1.1 200 OK
```

Если compose упал с ошибкой «network … not found» — значит имя сети в `.env`
не совпадает с реальным. Исправьте (ШАГ 2) и повторите команду `up -d`.

Проверка, что соседский Caddy видит наш контейнер:

```bash
docker exec prodevicefinal-caddy-1 wget -qO- http://pktut_frontend/api/health
# ожидаем {"status":"healthy"}
```

---

## ШАГ 4. Найти Caddyfile соседа и сделать бэкап

```bash
# Найти mount Caddyfile внутри соседского контейнера
docker inspect prodevicefinal-caddy-1 \
  --format '{{range .Mounts}}{{.Source}} -> {{.Destination}}{{"\n"}}{{end}}'
# В выводе ищем строку, где Destination = /etc/caddy/Caddyfile
# Пример: /home/user/prodevicefinal/Caddyfile -> /etc/caddy/Caddyfile
```

Запишите путь в переменную и сделайте бэкап:

```bash
CADDYFILE=/home/user/prodevicefinal/Caddyfile   # ← подставьте путь из вывода выше
echo "Caddyfile на хосте: $CADDYFILE"

# Показать текущее содержимое
cat "$CADDYFILE"

# ОБЯЗАТЕЛЬНЫЙ бэкап (с датой — чтобы можно было откатиться)
cp "$CADDYFILE" "$CADDYFILE.bak.$(date +%F-%H%M)"
ls -la "$CADDYFILE"*
```

---

## ШАГ 5. Дописать блок для pctut.ru

```bash
cat >> "$CADDYFILE" <<'CADDY'

# --- ПК ТУТ (pctut.ru) ---
www.pctut.ru {
    redir https://pctut.ru{uri} permanent
}

pctut.ru {
    encode zstd gzip
    reverse_proxy pktut_frontend:80 {
        header_up X-Real-IP {remote_host}
        header_up X-Forwarded-For {remote_host}
        header_up X-Forwarded-Proto {scheme}
    }
    header {
        Strict-Transport-Security "max-age=31536000; includeSubDomains"
        X-Content-Type-Options "nosniff"
        Referrer-Policy "strict-origin-when-cross-origin"
    }
}
# --- /ПК ТУТ ---
CADDY

# Проверить, что блок дописался
tail -25 "$CADDYFILE"
```

---

## ШАГ 6. Применить конфиг без остановки соседа

```bash
# Предпочтительно: reload (без прерывания работы соседа)
docker exec prodevicefinal-caddy-1 caddy reload --config /etc/caddy/Caddyfile

# Если reload не отработал — можно сделать перезапуск контейнера
# (короткий даунтайм 1–2 сек у соседа; сертификаты сохраняются в volume):
# docker restart prodevicefinal-caddy-1

# Смотрим логи — должна быть выдача сертификата для pctut.ru
docker logs prodevicefinal-caddy-1 --tail 30 | grep -Ei "obtained|certificate|pctut|error"
```

Признак успеха: в логах фразы `obtained certificate for pctut.ru` и
`obtained certificate for www.pctut.ru`. Обычно это занимает 20–60 секунд
после первого запроса на домен.

Если видите ошибку `could not get certificate` — чаще всего DNS ещё не
долетел до серверов Let's Encrypt. См. ШАГ 7.

---

## ШАГ 7. Проверка снаружи

**Перед этим** убедитесь, что DNS-записи `pctut.ru` и `www.pctut.ru` уже
указывают на `NEW_SERVER_IP`:

```bash
dig +short pctut.ru
dig +short www.pctut.ru
# Оба должны вернуть NEW_SERVER_IP
```

Если нет — обновите A-записи у регистратора домена (TTL 300),
подождите 5–30 минут и повторите ШАГ 6 (`caddy reload` — не обязательно, Caddy
сам попробует снова при следующем запросе).

Проверка HTTPS:

```bash
curl -sI https://pctut.ru/ | head -5          # HTTP/2 200
curl -sI https://www.pctut.ru/ | head -5      # HTTP/2 301 → https://pctut.ru/
curl -s  https://pctut.ru/api/health          # {"status":"healthy"}
```

В браузере открыть `https://pctut.ru` — сайт должен открыться с зелёным замком.
Админка: `https://pctut.ru/admin` (ADMIN_TOKEN из ШАГ 1).

---

## ШАГ 8. Бэкап Mongo по расписанию

Контейнер нашей БД называется `pktut_mongo` — используем `docker exec`:

```bash
# Разовый бэкап — положит архив в /root/
docker exec -i pktut_mongo mongodump --archive --db pktut \
  | gzip > /root/pktut-backup-$(date +%F).gz
ls -lh /root/pktut-backup-*.gz
```

Ежедневный бэкап в 03:30 через crontab:

```bash
mkdir -p /root/backups
( crontab -l 2>/dev/null; echo "30 3 * * * docker exec -i pktut_mongo mongodump --archive --db pktut 2>/dev/null | gzip > /root/backups/pktut-\$(date +\%F).gz && find /root/backups -name 'pktut-*.gz' -mtime +14 -delete" ) | crontab -
crontab -l
# Последняя строка — наш крон. Старые бэкапы (> 14 дней) чистим автоматически.
```

Восстановление:

```bash
gunzip -c /root/backups/pktut-YYYY-MM-DD.gz \
  | docker exec -i pktut_mongo mongorestore --archive --drop
```

---

## Fallback: если общая docker-сеть не работает

Если по каким-то причинам `caddy_shared` не завелась (compose падает,
сосед перепересобрался с другим именем сети и т.п.), есть **план B**: соседский
Caddy может ходить к нашему frontend через хост-мост по `127.0.0.1:8081` →
`172.17.0.1:8081` (это IP хоста изнутри docker).

В `Caddyfile` соседа вместо `reverse_proxy pktut_frontend:80` поставьте:

```caddy
pctut.ru {
    encode zstd gzip
    reverse_proxy 172.17.0.1:8081
    header {
        Strict-Transport-Security "max-age=31536000; includeSubDomains"
    }
}
```

Это работает, потому что наш compose публикует `127.0.0.1:8081:80` — порт
доступен хосту, а в Linux-docker `172.17.0.1` всегда указывает на хост
изнутри дефолтной bridge-сети. Снаружи порт 8081 закрыт (bind на 127.0.0.1).

---

## Полезные команды

```bash
cd ~/pktut/deploy

# Логи и статус именно нашего стека
docker compose -f docker-compose.shared.yml logs -f backend
docker compose -f docker-compose.shared.yml ps
docker compose -f docker-compose.shared.yml restart backend

# Обновление сайта (после очередного Save to GitHub)
cd ~/pktut && git pull
cd deploy && docker compose -f docker-compose.shared.yml up -d --build

# Полная остановка (volume с данными Mongo остаётся)
docker compose -f docker-compose.shared.yml down
```

---

## Troubleshooting

| Симптом | Что делать |
|---|---|
| `compose up` → `network "prodevicefinal_default" declared as external, but could not be found` | `docker network ls \| grep caddy` — взять настоящее имя, поправить `CADDY_NETWORK` в `.env`. |
| `pktut_frontend` недоступен из соседского Caddy | Проверить, что оба контейнера в одной сети: `docker network inspect <CADDY_NETWORK> \| grep pktut_frontend`. При необходимости вручную `docker network connect <CADDY_NETWORK> pktut_frontend`. |
| `caddy reload` вернул ошибку конфига | Откат: `cp "$CADDYFILE.bak.YYYY-MM-DD-HHMM" "$CADDYFILE" && docker exec prodevicefinal-caddy-1 caddy reload --config /etc/caddy/Caddyfile`. |
| `certbot/caddy` → «challenge failed» | DNS ещё не долетел; `dig +short pctut.ru` должен вернуть NEW_SERVER_IP. Подождать 5–30 минут. |
| CORS в браузере на домене | В `deploy/.env` должно быть `CORS_ORIGINS=https://pctut.ru,https://www.pctut.ru`; после правки `docker compose -f docker-compose.shared.yml up -d --force-recreate backend`. |
| Соседский сайт «моргнул» после reload | Reload — graceful, сосед не должен падать. Если всё же проблема — откатите Caddyfile из `.bak`-копии и свяжитесь. |

---

## Удаление нашего сайта (на случай миграции обратно)

```bash
# 1. Выключаем свой стек
cd ~/pktut/deploy
docker compose -f docker-compose.shared.yml down   # данные Mongo сохранятся в volume pktut_mongo_data
# Для полного удаления с volume: docker compose -f docker-compose.shared.yml down -v

# 2. Удаляем наш блок из Caddyfile соседа и релоадим
nano "$CADDYFILE"   # удалить блок между комментариями # --- ПК ТУТ ... # --- /ПК ТУТ
docker exec prodevicefinal-caddy-1 caddy reload --config /etc/caddy/Caddyfile
```
