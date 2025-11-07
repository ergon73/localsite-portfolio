## Портфолио Георгия Белянина

Локальная версия страницы-портфолио, созданная в рамках домашнего задания по HTML. Проект содержит одну статическую страницу `index.html` и ресурсы в каталоге `assets/`.

### Содержание

- `index.html` — основная страница с краткой информацией, структурированными блоками компетенций и проектов.
- `assets/avatar.png` — локально сохранённый аватар, отображаемый в шапке.

### Локальный просмотр

```bash
npm install --global serve # либо любой другой статический сервер
serve .
# или
python3 -m http.server 8080
```

После запуска статического сервера откройте страницу в браузере по адресу `http://localhost:8080` (или другому указанному порту).

### Развёртывание через Nginx

На Ubuntu/Debian можно раздавать сайт напрямую через Nginx:

```bash
sudo apt update && sudo apt install -y nginx
sudo mkdir -p /var/www/ergon73
sudo cp -r index.html assets /var/www/ergon73/

sudo tee /etc/nginx/sites-available/ergon73.conf >/dev/null <<'EOF'
server {
    listen 80;
    listen [::]:80;
    server_name _;

    root /var/www/ergon73;
    index index.html;

    access_log /var/log/nginx/ergon73.access.log;
    error_log  /var/log/nginx/ergon73.error.log;

    location / {
        try_files $uri $uri/ =404;
    }
}
EOF

sudo ln -s /etc/nginx/sites-available/ergon73.conf /etc/nginx/sites-enabled/ergon73.conf
sudo rm /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl reload nginx
```

После этого страница будет доступна по `http://<ip_сервера>/`. При необходимости добавьте DNS/SSL (например, через certbot).

### Лицензия

Контент предоставляется «как есть» и предназначен исключительно для учебных целей. Распространяется без отдельной лицензии.

