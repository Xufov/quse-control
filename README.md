# quse-control
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Quse Control</title>
<script src="https://telegram.org/js/telegram-web-app.js"></script>
<style>
*{box-sizing:border-box}
body{margin:0;background:#090612;color:#fff;font-family:Arial,sans-serif;padding:22px}
header{font-size:25px;font-weight:bold;color:#bd75ff;margin:15px 0 25px}
.sub,.small{color:#aaa;font-size:13px;margin-top:6px}
.card{background:#171124;border:1px solid #392456;border-radius:17px;padding:18px;margin:14px 0}
h3{margin:0 0 12px}
.status{color:#ffbf69}
button{width:100%;padding:14px;margin-top:10px;border:0;border-radius:12px;background:#792de0;color:white;font-size:15px;font-weight:bold}
button:disabled{opacity:.5}
#log{white-space:pre-wrap;overflow-wrap:anywhere}
</style>
</head>
<body>
<header>👑 QUSE CONTROL<div class="sub">Панель управления сервером</div></header>

<div class="card">
<h3>Состояние сервера</h3>
<div id="status" class="status">● Проверяем подключение...</div>
<p class="small" id="updated"></p>
</div>

<div class="card">
<h3>Управление автоответчиком</h3>
<button onclick="action('start')">▶ Запустить</button>
<button onclick="action('restart')">↻ Перезапустить</button>
<button onclick="action('stop')">■ Остановить</button>
</div>

<div class="card">
<h3>Ответ сервера</h3>
<p class="small" id="log">Ожидание...</p>
</div>

<script>
const tg = window.Telegram.WebApp;
tg.ready();
tg.expand();

const API = "https://heater-shore-trying-spin.trycloudflare.com";
let sessionToken = "";

async function api(path, method="GET") {
  if (!tg.initData) throw new Error("Открой панель через Telegram");
  if (API.includes("ВСТАВИМ_АДРЕС")) throw new Error("Адрес сервера ещё не настроен");
  if (!sessionToken) {
    const auth = await fetch(API + "/api/session", {
      method: "POST",
      headers: {"X-Telegram-Init-Data": tg.initData}
    });
    const authData = await auth.json();
    if (!auth.ok) throw new Error(authData.error || "Ошибка авторизации");
    sessionToken = authData.session;
  }
  const response = await fetch(API + path, {
    method,
    headers: {
      "Authorization": "Bearer " + sessionToken,
      "Content-Type": "application/json"
    }
  });
  const data = await response.json();
  if (!response.ok) throw new Error(data.error || "Ошибка сервера");
  return data;
}

async function refresh() {
  const status = document.getElementById("status");
  const log = document.getElementById("log");
  try {
    const data = await api("/api/status");
    status.textContent = "● Подключено";
    log.textContent = data.status || "Статус получен";
    document.getElementById("updated").textContent =
      "Обновлено: " + new Date().toLocaleTimeString();
  } catch (e) {
    status.textContent = "● " + e.message;
    log.textContent = e.message;
  }
}

async function action(name) {
  const log = document.getElementById("log");
  const buttons = document.querySelectorAll("button");
  buttons.forEach(b => b.disabled = true);
  try {
    const data = await api("/api/action/" + name, "POST");
    log.textContent = data.result || "Команда отправлена";
    await refresh();
  } catch (e) {
    log.textContent = e.message;
  } finally {
    buttons.forEach(b => b.disabled = false);
  }
}

refresh();
setInterval(refresh, 15000);
</script>
</body>
</html>
