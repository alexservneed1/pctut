# Развёртывание «ПК ТУТ» на сервере, где уже работает другой сайт

Используйте эту инструкцию, если на новом VPS **уже что-то слушает порты 80/443**
(другой nginx, apache или docker-контейнер соседнего проекта). Мы ставим
наш стек на внутренний порт `127.0.0.1:8081` и просим хостовой веб-сервер
проксировать домен `pctut.ru` на этот порт. Чужой сайт не трогаем.

Если порты 80/443 свободны — переходите к **варианту C** в конце документа.

---

## 1. Подготовка

Все команды — под `root` или с `sudo`. Код из GitHub-репозитория уже должен
быть склонирован в `~/pktut`:

```bash
git clone https://github.com/alexservneed1/pctut ~/pktut
cd ~/pktut/deploy
```

Если `env.example` в репо нет (Emergent-фильтр иногда дропает `.env*`) — создайте
`.env` вручную:

```bash
cat > .env <<'EOF'
MONGO_URL=mongodb://mongo:27017
DB_NAME=pktut
ADMIN_TOKEN=REPLACE_ME
CORS_ORIGINS=https://pctut.ru,https://www.pctut.ru
VK_TOKEN=
VK_PEER_ID=
VK_API_VERSION=5.199
EOF
NEW_TOKEN=$(openssl rand -hex 24) && sed -i "s|^ADMIN_TOKEN=.*|ADMIN_TOKEN=$NEW_TOKEN|" .env
grep ADMIN_TOKEN .env    # СОХРАНИТЕ токен — он нужен для /admin
```

---

## 2. Диагностика: что занимает порты 80 / 443

```bash
# Что слушает TCP :80 и :443
ss -tlnp 'sport = :80 or sport = :443' | awk 'NR>1 {print}'

# Активные веб-серверы на хосте
systemctl status nginx    2>/dev/null | head -5
systemctl status apache2  2>/dev/null | head -5
systemctl status caddy    2>/dev/null | head -5

# Docker-контейнеры, забравшие 80/443
docker ps --format 'table {{.Names}}\t{{.Ports}}' | grep -E ':80->|:443->' || echo "никто из docker"
```

По результату выберите вариант:

- **вариант A** — на хосте `nginx` (service active, слушает `:80` / `:443`);
- **вариант B** — на хосте `apache2` (service active);
- **вариант C** — ничего не слушает порты 80/443, можно использовать обычный
  `docker-compose.yml` с caddy (см. раздел «Вариант C»).

---

## 3. Запуск нашего стека на 127.0.0.1:8081

```bash
cd ~/pktut/deploy
docker compose -f docker-compose.shared.yml up -d --build

# Проверка
docker compose -f docker-compose.shared.yml ps
curl -s http://127.0.0.1:8081/api/health     # ожидаем: {"status":"healthy"}
curl -sI http://127.0.0.1:8081/ | head -3    # ожидаем: HTTP/1.1 200 OK
```

Три контейнера должны быть `Up`:
- `pktut_mongo_shared`
- `pktut_backend_shared`
- `pktut_frontend_shared`

Порт 8081 доступен **только с самого сервера** (bind на 127.0.0.1) — снаружи
его видно не будет. Для публикации в интернет настраиваем хостовой reverse-proxy.

---

## Вариант A: на хосте работает nginx

### A.1. Готовый конфиг виртуального хоста

Создайте файл `/etc/nginx/sites-available/pctut.ru`:

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name pctut.ru www.pctut.ru;

    # Пустая конфигурация до получения сертификата — certbot сам допишет TLS-блоки.

    client_max_body_size 10m;

    # Проксирование на наш docker-контейнер frontend (nginx внутри контейнера
    # отдаёт SPA и сам проксирует /api → backend:8001).
    location / {
        proxy_pass http://127.0.0.1:8081;
        proxy_http_version 1.1;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 60s;
        proxy_send_timeout 60s;
    }
}
```

### A.2. Активация + проверка синтаксиса

```bash
# Включаем сайт
sudo ln -s /etc/nginx/sites-available/pctut.ru /etc/nginx/sites-enabled/pctut.ru

# Проверяем конфиг — ошибок быть не должно
sudo nginx -t

# Применяем без даунтайма
sudo systemctl reload nginx

# Быстрая проверка (DNS pctut.ru должен уже вести на этот сервер)
curl -sI http://pctut.ru/ | head -3   # ожидаем 200 (или 301 позже от certbot)
```

### A.3. SSL через certbot --nginx

Установка certbot (если не стоит):

```bash
sudo apt update
sudo apt install -y certbot python3-certbot-nginx
```

Получение сертификата (certbot сам допишет HTTPS-блоки в наш vhost и настроит
редирект 80 → 443):

```bash
sudo certbot --nginx -d pctut.ru -d www.pctut.ru \
     --agree-tos --redirect -m admin@pctut.ru --non-interactive
```

Проверка: `https://pctut.ru` — зелёный замок.

Автопродление сертификатов certbot ставит в systemd-timer — отдельно ничего делать не нужно:

```bash
sudo systemctl list-timers | grep certbot
```

---

## Вариант B: на хосте работает apache2

### B.1. Включаем нужные модули

```bash
sudo a2enmod proxy proxy_http headers rewrite ssl
sudo systemctl reload apache2
```

### B.2. VirtualHost

Создайте `/etc/apache2/sites-available/pctut.ru.conf`:

```apache
<VirtualHost *:80>
    ServerName pctut.ru
    ServerAlias www.pctut.ru

    ProxyPreserveHost On
    ProxyRequests Off

    # /api и статика — всё на наш контейнер
    ProxyPass        / http://127.0.0.1:8081/
    ProxyPassReverse / http://127.0.0.1:8081/

    RequestHeader set X-Forwarded-Proto "http"
    RequestHeader set X-Forwarded-For "%{REMOTE_ADDR}s"

    LimitRequestBody 10485760

    ErrorLog  ${APACHE_LOG_DIR}/pctut.ru_error.log
    CustomLog ${APACHE_LOG_DIR}/pctut.ru_access.log combined
</VirtualHost>
```

### B.3. Активация + SSL

```bash
sudo a2ensite pctut.ru.conf
sudo apache2ctl configtest
sudo systemctl reload apache2

# Certbot для apache
sudo apt install -y certbot python3-certbot-apache
sudo certbot --apache -d pctut.ru -d www.pctut.ru \
     --agree-tos --redirect -m admin@pctut.ru --non-interactive
```

Certbot сам создаст `-le-ssl.conf` с HTTPS-блоком и настроит редирект 80 → 443.

---

## Вариант C: порты 80/443 свободны

Если `ss -tlnp` показал, что на 80/443 никто не слушает — используйте
обычный compose со встроенным caddy, как в основном `DEPLOY.md` (раздел 8):

```bash
cd ~/pktut/deploy
# Если наш shared-стек уже был запущен — остановите, чтобы не конфликтовать по БД:
docker compose -f docker-compose.shared.yml down   # volume mongo_data_shared останется
# Запускаем обычный стек с caddy:
docker compose up -d --build
```

Caddy сам получит Let's Encrypt для pctut.ru и www.pctut.ru.

> **Важно:** mongo из shared-стека (`mongo_data_shared`) и из обычного
> стека (`mongo_data`) — разные volume. Не переключайтесь туда-сюда без
> миграции данных — заявки останутся в том volume, где они создавались.

---

## 4. Firewall и безопасность

```bash
# Если ufw активен — убедитесь, что 80/443 открыты:
sudo ufw status
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw reload
```

Порт **8081 наружу выставлять не нужно** — наш compose bind'ит его на
`127.0.0.1`, снаружи он недоступен. Это слой изоляции: чужой сайт на том же
сервере тоже не видит наш 8081.

---

## 5. Полезные команды

```bash
# Логи и статус именно нашего shared-стека
cd ~/pktut/deploy
docker compose -f docker-compose.shared.yml logs -f backend
docker compose -f docker-compose.shared.yml ps
docker compose -f docker-compose.shared.yml restart backend

# Обновление сайта
cd ~/pktut
git pull
cd deploy
docker compose -f docker-compose.shared.yml up -d --build

# Бэкап Mongo
docker compose -f docker-compose.shared.yml exec -T mongo \
    mongodump --archive --db pktut \
  | gzip > ~/pktut-backup-$(date +%F).gz
```

---

## 6. Чужой сайт — не трогаем

- Мы **не меняли** конфиг существующего домена на этом сервере.
- Создали отдельный vhost только для `pctut.ru` / `www.pctut.ru`.
- При удалении нашего сайта достаточно: `rm /etc/nginx/sites-enabled/pctut.ru`
  (или `a2dissite pctut.ru.conf` для apache) + `docker compose -f docker-compose.shared.yml down -v`.

---

## 7. Troubleshooting

| Симптом | Что делать |
|---|---|
| `nginx -t` → `duplicate server_name "pctut.ru"` | Такой vhost уже был — удалите старый из `/etc/nginx/sites-enabled/`. |
| `certbot` → `Challenge failed for domain pctut.ru` | DNS ещё не долетел; `dig +short pctut.ru` должен вернуть IP сервера. |
| `502 Bad Gateway` после reload nginx | Наш стек не запущен: `docker compose -f docker-compose.shared.yml ps`; проверьте `curl http://127.0.0.1:8081/`. |
| CORS в браузере | В `deploy/.env` строка `CORS_ORIGINS=https://pctut.ru,https://www.pctut.ru` — после правки `docker compose -f docker-compose.shared.yml up -d --force-recreate backend`. |
| Порт 8081 на хосте уже занят | Поменяйте `127.0.0.1:8081:80` → `127.0.0.1:8082:80` в `docker-compose.shared.yml` и `proxy_pass` в nginx vhost. |
