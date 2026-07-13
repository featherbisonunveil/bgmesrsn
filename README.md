# TG-WS-PROXY: Документация и Руководство по Использованию


---

## 📌 Что такое TG-WS-PROXY?

TG-WS-Proxy — это локальное решение для улучшения производительности соединения Telegram Desktop. Он обеспечивает стабильную работу даже при наличии ограничений на уровне DPI и традиционных прокси-сетей.

Ключевая особенность — передача данных через WebSocket, что позволяет обходить некоторые блокировки без участия сторонних серверов. Трафик остаётся шифрованным, а подключение можно настроить для работы в разных условиях и с различными типами сетевых окружений.

---

## 🛠️ Возможности

- Поддержка MTProto протокола.
- Перенаправление трафика через WebSocket.
- Автоматическое переключение между прокси, Cloudflare и TCP.
- Настройка IP-адресов датацентров (DC).
- Использование секретных ключей для авторизации.
- Поддержка пользовательских доменов для обхода блокировок.

---

## 📦 Установка

### 🖥️ Windows

1. Перейдите на [страницу релизов](https://github.com/yourprojectname/TG_WS_Proxy/releases) и скачайте нужную версию:
   - `TgWsProxy_windows.exe` — для Windows 10+
   - `TgWsProxy_windows_7_64bit.exe` — для Windows 7 (x64)
   - `TgWsProxy_windows_7_32bit.exe` — для Windows 7 (x32)

2. Запустите `.exe`-файл, и приложение автоматически откроет окно с инструкцией.

---

### 🍎 macOS

1. Скачайте образ `TgWsProxy_macos_universal.dmg`.
2. Перенесите приложение в папку "Applications".
3. Если macOS предупреждает, что приложение не проверено, перейдите в **Системные настройки → Конфиденциальность и безопасность**, и нажмите **Всё равно открыть**.

---

### 🐧 Linux

1. Для Debian/Ubuntu скачайте пакет `TgWsProxy_linux_amd64.deb` и установите через `dpkg`.
2. Для Arch: используйте AUR-пакеты:
   ```bash
   paru -S tg-ws-proxy-bin
   ```
3. Для других систем — использовать бинарный файл `TgWsProxy_linux_amd64`.

---

### 🐳 Docker

1. Клонируйте репозиторий:

```bash
git clone https://github.com/yourprojectname/TG_WS_Proxy.git
```

2. Соберите образ и запустите контейнер:

```bash
cd TG_WS_Proxy
docker build -t tg-ws-proxy .
docker run -d \
  --name tg-ws-proxy \
  --restart=always \
  -p 1443:1443 \
  tg-ws-proxy:latest
```

---

## 🔍 Как работает

TG-WS-Proxy использует MTProto-прокси, который перехватывает трафик от Telegram Desktop и направляет его через WebSocket.

Схема работы:

1. Прокси запускается на `127.0.0.1:1443`.
2. Перехватывает соединения с IP-адресами Telegram.
3. Извлекает ID датацентра из пакета init обфускации MTProto.
4. Устанавливает WebSocket-соединение к соответствующему DC через домен Telegram.
5. В случае невозможности подключения через WebSocket, автоматически переключается на Cloudflare или TCP.

> ⚠️ Если не загружаются фото/видео — удалите все IP-адреса в разделе `DC → IP`, кроме одного: `4:149.154.167.220`. Если это не помогло — настройте собственный домен по инструкции [CfProxy.md](./CfProxy.md).

---

## 🛠️ Настройка через GUI

После установки приложения, значок появится в системном трее. Щёлкните правой кнопкой мыши и выберите:

- **Открыть в Telegram** — автоматически настроить прокси.
- **Скопировать ссылку** — скопировать URL подключения.
- **Настройки...** — редактирование параметров (версия, проверка обновлений).
- **Открыть логи** — просмотореть файлы журналов.
- **Выход** — остановить приложение.

---

## 📁 Конфигурация

Файлы конфигурации хранятся в следующих директориях:

- **Windows:** `%APPDATA%/TgWsProxy`
- **macOS:** `~/Library/Application Support/TgWsProxy`
- **Linux:** `~/.config/TgWsProxy` или `$XDG_CONFIG_HOME/TgWsProxy`

Пример конфига (JSON):

```json
{
  "host": "127.0.0.1",
  "port": 1443,
  "secret": "...",
  "dc_ip": [
    "2:149.154.167.220",
    "4:149.154.167.220"
  ],
  "verbose": false,
  "buf_kb": 256,
  "pool_size": 4,
  "log_max_mb": 5.0,
  "check_updates": true,
  "cfproxy": true,
  "appearance": "auto"
}
```

---

## 🌐 Проксирование через Cloudflare

### ✅ Зачем использовать собственный домен?

Cloudflare имеет лимиты по количеству одновременных WebSocket-соединений. Для более стабильной работы рекомендуется заменить стандартный домен на свой.

### 🛠️ Настройка

1. Добавьте свой домен в Cloudflare.
2. В разделе **SSL/TLS → Overview** выставьте режим **Flexible**.
3. В **DNS → Records** добавьте следующие A-записи:

```
kws1: 149.154.175.50
kws2: 149.154.167.51
kws3: 149.154.175.100
kws4: 149.154.167.91
kws5: 149.154.171.5
kws203: 91.105.192.100
```

4. Добавьте домен в [zapret](https://www.zapret.info), если вы находитесь в России.
5. В настройках TG-WS-Proxy замените стандартный домен на ваш.

---

## 🧰 Дополнительные функции

### 🔄 Автоматическое переключение между прокси

TG-WS-Proxy автоматически переключается между WebSocket, Cloudflare и TCP, если одно из соединений становится недоступным. Это улучшает стабильность работы.

---

## 🛡️ Безопасность

- Используйте сильные секреты — генерируйте их через `openssl rand -hex 16`.
- Проверяйте наличие обновлений, особенно если включена опция проверки.
- Убедитесь, что при использовании Cloudflare ваш домен добавлен в [zapret](https://www.zapret.info), чтобы избежать блокировок.

---

## 📋 Решения распространённых проблем

### 🔧 Проблемы с медиа (фото/видео)

- Если не загружаются фото и видео, проверьте настройки `DC → IP`. Убедитесь, что только `4:149.154.167.220` указан.
- Если это не помогло — настройте собственный домен по инструкции [CfProxy.md](./CfProxy.md).

### 🔧 Приложение не запускается

- Убедитесь, что установлены зависимости: `Python`, `pip`.
- Проверьте наличие ошибок в логах.
- Перезапустите систему и попробуйте снова.

---

## 📌 Рекомендации по настройке

### 🔁 Продвинутые настройки

Для более высокой производительности:

- Увеличьте размер буфера (`--buf-kb`).
- Настройте количество одновременных соединений (`--pool-size`).

---

## 📦 Установка из исходников

### 🛠️ Консольный прокси (без GUI)

Для запуска только прокси:

```bash
pip install -e .
tg-ws-proxy
```

### 📱 Tray-приложение по ОС

#### Windows 7/10+

```bash
pip install -e .
tg-ws-proxy-tray-win
```

#### macOS

```bash
pip install -e .
tg-ws-proxy-tray-macos
```

#### Linux

```bash
pip install -e .
tg-ws-proxy-tray-linux
```

---

## 📌 Обновления и поддержка

- Для Windows: в настройках можно активировать опцию `check_updates`.
- Для macOS/Linux: используйте команду:
  ```bash
  pip install -e . --upgrade
  ```

---

## 🚀 Запуск через Nginx

Используйте Fake TLS + upstream для маршрутизации трафика через Nginx:

### 🔧 Пример конфига `nginx.conf`:

```nginx
upstream mtproto {
    server 127.0.0.1:8446;
}

map $ssl_preread_server_name $sni_name {
    hostnames;
    example.com mtproto;
    # sub.example.com www;
    # default xray;
}

server {
    proxy_protocol on;
    set_real_ip_from unix:;
    listen          443;
    proxy_pass      $sni_name;
    ssl_preread     on;
}
```

### 📌 Запуск прокси:

```bash
python3 proxy/tg_ws_proxy.py \
  --port 8446 \
  --host 127.0.0.1 \
  --fake-tls-domain example.com \
  --proxy-protocol \
  --secret <32-hex-chars>
```

Ссылка для подключения будет выглядеть так:

```text
tg://proxy?server=your.domain.com&port=443&secret=ee<secret><domain_hex>
```

---

## 🌐 Альтернативный способ проксирования через Workers

1. Добавьте следующие домены в [zapret](https://www.zapret.info):
   ```
   cloudflare.com
   cloudflare.dev
   workers.dev
   ```

2. Создайте аккаунт на [Cloudflare](https://dash.cloudflare.com/).

3. В разделе **Compute → Workers & Pages**:
   - Нажмите **Create application**.
   - Выберите **Start with Hello World!** и нажмите **Deploy**.

4. Замените стандартный код на:

```javascript
import { connect } from "cloudflare:sockets";


function toBytes(data) {
    if (data instanceof ArrayBuffer) {
        return new Uint8Array(data);
    }
    if (typeof data === "string") {
        return new TextEncoder().encode(data);
    }
    if (data && typeof data.arrayBuffer === "function") {
        return data.arrayBuffer().then((ab) => new Uint8Array(ab));
    }
    return new Uint8Array();
}


export default {
    async fetch(request) {
        if ((request.headers.get("Upgrade") || "").toLowerCase() !== "websocket") {
            return new Response("Expected websocket", { status: 426 });
        }

        const url = new URL(request.url);
        if (url.pathname !== "/apiws") {
            return new Response("Not found", { status: 404 });
        }

        const dst = url.searchParams.get("dst");
        const pair = new WebSocketPair();
        const client = pair[0];
        const server = pair[1];
        server.accept();

        const socket = connect({ hostname: dst, port: 443 });
        const tcpReader = socket.readable.getReader();
        const tcpWriter = socket.writable.getWriter();

        server.addEventListener("message", async (event) => {
            try {
                await tcpWriter.write(await toBytes(event.data));
            } catch {
                try {
                    server.close(1011, "tcp write failed");
                } catch {}
            }
        });

        server.addEventListener("close", async () => {
            try {
                await tcpWriter.close();
            } catch {}
            try {
                socket.close();
            } catch {}
        });

        (async () => {
            try {
                while (true) {
                    const { value, done } = await tcpReader.read();
                    if (done) {
                        break;
                    }
                    if (value) {
                        server.send(value);
                    }
                }
            } catch {
            } finally {
                try {
                    server.close();
                } catch {}
                try {
                    tcpReader.releaseLock();
                } catch {}
                try {
                    socket.close();
                } catch {}
            }
        })();

        return new Response(null, { status: 101, webSocket: client });
    },
};
```

5. Нажмите **Deploy**.
6. Пример домена: `random-symbols-1234.username.workers.dev`.

---

## 📝 FAQ

### 🔍 Чем отличается `tg://proxy` от обычного прокси?

Формат `tg://proxy` автоматически настраивает подключение к Telegram без необходимости вводить данные вручную.

### ⚠️ Что делать, если приложение не запускается или завершает работу без ошибки?

- Убедитесь, что у вас установлены зависимости: Python и pip.
- Проверьте логи на наличие ошибок.
- Перезапустите систему и попробуйте снова.

---

## 📌 Зависимости

- **Python 3.8+**
- **pip**
- **WebSocket библиотека** (входит в состав проекта)

---

## 📄 Логирование

Файл логов можно указать через аргументы:

```bash
tg-ws-proxy --log-file /path/to/logfile.log --log-max-mb 10 --log-backups 3
```

Это позволяет контролировать размер и количество резервных копий файлов.

---

## 📌 Вывод

TG-WS-Proxy — это мощный инструмент для улучшения работы с Telegram Desktop, позволяющий обходить блокировки, обеспечивает высокую производительность и настраивается под нужды пользователя. Если у вас возникли вопросы или вы хотите предложить новые функции — не стесняйтесь задавать их разработчикам.

[GitHub-репозиторий](https://github.com/yourprojectname/TG_WS_Proxy)
