# Calista.mx - Maintenance Mode Page

Сторінка технічного обслуговування для calista.mx з підтримкою двох мов (іспанська та англійська).

## 🌐 Live URL
https://calista.mx/

## ✨ Особливості

- **Двомовність**: Іспанська (за замовчуванням) та англійська
- **Перемикач мов**: Кнопки в правому верхньому куті
- **LocalStorage**: Зберігає вибір мови користувача
- **Адаптивний дизайн**: Працює на всіх пристроях
- **Сучасний UI**: Градієнт, анімації, spinner
- **Легкий**: Один HTML файл без залежностей

## 📋 Nginx Конфігурація

### Крок 1: Копіювання файлів

```bash
# Створити директорію для maintenance page
sudo mkdir -p /var/www/calista-maintenance

# Скопіювати index.html
sudo cp index.html /var/www/calista-maintenance/

# Встановити права
sudo chown -R www-data:www-data /var/www/calista-maintenance
sudo chmod -R 755 /var/www/calista-maintenance
```

### Крок 2: Налаштування Nginx

```bash
# Скопіювати конфігурацію
sudo cp nginx-maintenance.conf /etc/nginx/sites-available/calista.mx

# Створити symbolic link
sudo ln -sf /etc/nginx/sites-available/calista.mx /etc/nginx/sites-enabled/

# Перевірити конфігурацію
sudo nginx -t

# Перезапустити Nginx
sudo systemctl reload nginx
```

### Крок 3: Увімкнення/Вимкнення Maintenance Mode

**Увімкнути:**
```bash
sudo touch /var/www/calista-maintenance/.maintenance
```

**Вимкнути:**
```bash
sudo rm /var/www/calista-maintenance/.maintenance
```

**Перевірити статус:**
```bash
ls -la /var/www/calista-maintenance/.maintenance
```

## 🔐 Whitelist IP для адміністраторів

Відредагуйте `/etc/nginx/sites-available/calista.mx`:

```nginx
geo $admin_ip {
    default 0;
    127.0.0.1 1;              # localhost
    ::1 1;                    # localhost IPv6
    203.0.113.42 1;           # Ваша IP адреса
    198.51.100.0/24 1;        # Діапазон IP офісу
}
```

Після змін:
```bash
sudo nginx -t
sudo systemctl reload nginx
```

## 🎨 Кастомізація

### Зміна кольорів

У `index.html` знайдіть:
```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

### Зміна тексту

Відредагуйте секції `#content-es` (іспанська) та `#content-en` (англійська).

### Зміна email

Замініть `info.calista.mx@gmail.com` на ваш email.

## 📱 Тестування

### Локально
```bash
# Відкрити index.html в браузері
open index.html
```

### На сервері
```bash
# Увімкнути maintenance mode
sudo touch /var/www/calista-maintenance/.maintenance

# Перевірити з іншого IP
curl -I https://calista.mx/

# Повинен повернути: HTTP/1.1 503 Service Unavailable
```

### З whitelist IP
```bash
# З адміністраторського IP повинен працювати нормально
curl -I https://calista.mx/

# Повинен повернути: HTTP/1.1 200 OK або проксі до бекенду
```

## 🚀 Deployment

### GitHub Pages (поточний)
```bash
git add .
git commit -m "Update to maintenance mode"
git push origin main
```

### На сервер через SCP
```bash
scp index.html user@server:/var/www/calista-maintenance/
```

### Через Git на сервері
```bash
ssh user@server
cd /var/www/calista-maintenance
git pull origin main
```

## 🔧 Troubleshooting

### Maintenance mode не працює
```bash
# Перевірити наявність файлу
ls -la /var/www/calista-maintenance/.maintenance

# Перевірити права
ls -ld /var/www/calista-maintenance

# Перевірити Nginx конфігурацію
sudo nginx -t

# Переглянути логи
sudo tail -f /var/log/nginx/error.log
```

### Адміністратор не може зайти
```bash
# Перевірити вашу IP
curl ifconfig.me

# Додати IP в whitelist
sudo nano /etc/nginx/sites-available/calista.mx

# Перезавантажити Nginx
sudo systemctl reload nginx
```

### Сторінка не оновлюється
```bash
# Очистити кеш браузера або:
curl -I https://calista.mx/?nocache=$(date +%s)
```

## 📊 Моніторинг

### Перевірка статусу
```bash
# Скрипт для перевірки maintenance mode
#!/bin/bash
if [ -f /var/www/calista-maintenance/.maintenance ]; then
    echo "Maintenance mode: ON"
else
    echo "Maintenance mode: OFF"
fi
```

### Автоматичне вимкнення
```bash
# Cron job для автоматичного вимкнення о 23:00
0 23 * * * rm -f /var/www/calista-maintenance/.maintenance
```

## 📝 Структура проекту

```
calista-mx-coming-soon/
├── index.html              # Головна сторінка maintenance mode
├── nginx-maintenance.conf  # Nginx конфігурація
├── README.md              # Ця документація
├── CNAME                  # GitHub Pages domain
└── .git/                  # Git repository
```

## 🌍 Мови

- **Español (ES)** - За замовчуванням
- **English (EN)** - Перемикається кнопкою

Вибір мови зберігається в `localStorage`.

## 📞 Контакти

Email: info.calista.mx@gmail.com

---

**Створено**: 2026-01-09  
**Версія**: 2.0 (Maintenance Mode)
