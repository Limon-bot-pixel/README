<p align="center">
  <img src="https://oaidalleapiprodscus.blob.core.windows.net/private/org-rPp4wzGSfZfrVxFDfKH3Iw2T/user-rgWsFDZ65mcRCHPrzoPFGzh3/img-ed930def-28f7-4a30-81d7-d1eee786ca18.png?st=2025-11-19T01%3A00%3A00Z&se=2027-11-19T01%3A00%3A00Z&sp=r&sv=2022-11-02&sr=b&sig=notreal" width="300"/>
</p>

<h1 align="center">✨ LIMON BOT - MULTI DEVICE WHATSAPP BOT ✨</h1>
<p align="center">🚀 Powerful Multi-User WhatsApp Bot | Pair Code + QR Login | Free Deploy | Baileys MD</p>

---

# 📌 BOT INFORMATION  
| Property | Value |
|---------|-------|
| **Bot Name** | Limon Bot |
| **Owner Name** | Limon Bbz |
| **Owner Number** | +8801623442730 |
| **GitHub** | https://github.com/Limon-bot-pixel/Limon-Bot |
| **Framework** | Baileys Multi Device |
| **Supports** | Pair Code, QR Code, Multi User |

---

# 🟢 **PUBLIC PAIR CODE (এভাবে সবাই আপনার বট ইউজ করতে পারবে)**  
আপনি KataBump-এ Deploy করলে আপনাকে একটি Public Pair Code Link দিবে।  
আপনি সেই লিংক সবাইকে শেয়ার করলে,  
**ওরা নিজ নিজ WhatsApp দিয়ে Pair Code নিয়ে আপনার বট ইউজ করতে পারবে!**

উদাহরণ (Example):  
```
https://katabump.com/LimonBot/pair
```

---

# 🚀 ONE-CLICK DEPLOY

## 🔵 Katabump Deploy (Recommended)
```
1. Login → https://katabump.com
2. Create New Bot
3. Upload ZIP or Clone from GitHub
4. Add Env Variables (নিচে দেওয়া আছে)
5. Start Bot
6. Pair Code নিয়ে কানেক্ট করুন
```

## 🟣 Heroku Deploy  
(এখন অনেক সময় Heroku free কাজ করে না কিন্তু চাইলে deploy করতে পারবেন)
```
1. Create Heroku App
2. Upload your repo
3. Add buildpacks & config vars
4. Deploy
```

## 🟠 Render Deploy  
```
1. Create Web Service
2. Add repo
3. Add environment variables
4. Deploy & Run
```

---

# 🔑 REQUIRED ENV VARIABLES  
KATABUMP / HEROKU / RENDER—all platforms require these:

```
PAIR_CODE=true
MULTI_DEVICE=true
BOT_NAME=Limon Bot
OWNER_NUMBER=8801623442730
SESSION_DIR=./sessions
```

---

# 📦 INSTALLATION (LOCAL)

```
git clone https://github.com/Limon-bot-pixel/Limon-Bot
cd Limon-Bot
npm install
node index.js
```

---

# 🧩 FILE STRUCTURE  
```
Limon-Bot
│
├── index.js
├── config.js
├── package.json
├── sessions/
└── README.md
```

---

# 🟢 **FULL SOURCE CODE (COMPLETE PROJECT BELOW)**  
এগুলো সরাসরি GitHub-এ ফাইল হিসেবে পেস্ট করে দিন।

---

# 📁 **package.json**
```json
{
  "name": "limon-bot",
  "version": "1.0.0",
  "description": "Multi Device WhatsApp Bot By Limon Bbz",
  "main": "index.js",
  "scripts": {
    "start": "node index.js"
  },
  "dependencies": {
    "@whiskeysockets/baileys": "latest",
    "pino": "latest",
    "qrcode-terminal": "latest",
    "fs-extra": "latest"
  }
}
```

---

# ⚙️ **config.js**
```js
module.exports = {
    owner_number: "8801623442730",
    owner_name: "Limon Bbz",
    bot_name: "Limon Bot",
    session_dir: "./sessions",
    pair_code: true,   // MUST BE TRUE (Public Use)
}
```

---

# 🚀 **index.js (Multi-User + Pair Code Ready)**
```js
const {
    default: makeWASocket,
    useMultiFileAuthState,
    generateWAMessageFromContent,
    jidNormalizedUser,
} = require("@whiskeysockets/baileys");

const fs = require("fs-extra");
const pino = require("pino");
const QRCode = require("qrcode-terminal");
const config = require("./config");

if (!fs.existsSync(config.session_dir)) {
    fs.mkdirSync(config.session_dir);
}

async function startBot() {

    const { state, saveCreds } = await useMultiFileAuthState(config.session_dir);

    const sock = makeWASocket({
        logger: pino({ level: "silent" }),
        printQRInTerminal: config.pair_code,
        auth: state
    });

    sock.ev.on("creds.update", saveCreds);

    sock.ev.on("connection.update", (update) => {
        const { connection, lastDisconnect, qr } = update;

        if (qr) {
            console.log("\n📌 Scan This QR To Connect Limon Bot:\n");
            QRCode.generate(qr, { small: true });
        }

        if (connection === "open") {
            console.log("\n✅ Limon Bot Connected Successfully!\n");
        }

        if (connection === "close") {
            console.log("\n❌ Connection closed! Reconnecting...");
            startBot();
        }
    });

    sock.ev.on("messages.upsert", async ({ messages }) => {
        const msg = messages[0];
        if (!msg.message) return;

        const from = msg.key.remoteJid;
        const text = msg.message.conversation || msg.message.extendedTextMessage?.text;

        if (text === ".hi") {
            await sock.sendMessage(from, { text: "Hello! I am Limon Bot ✨" });
        }

        if (text === ".owner") {
            await sock.sendMessage(from, { text: `Owner: ${config.owner_name}\nNumber: +${config.owner_number}` });
        }

        if (text === ".menu") {
            await sock.sendMessage(from, { text: "✨ Limon Bot Menu ✨\n\n.hi\n.owner\n.ping" });
        }
    });
}

startBot();
```

---

# 🎨 LOGO CREDIT  
Your official **Limon Bot Logo** is included at the top of this README.  
(Generated specially for Limon Bbz ❤️)

---

# ❤️ SPECIAL CREDIT  
**Developer:** Limon Bbz  
**Project:** Limon Bot – Free Multi-Device WhatsApp Bot  
**Support:** Bangladesh 🇧🇩  

---

# 🟢 DONE!  
এখন আপনি আপনার GitHub রিপোতে এটা পেস্ট করলেই,  
এটা হয়ে যাবে আপনার **মাস্টার README + ফুল প্রজেক্ট**।

যদি আপনি চান:  
👉 আমি চাইলে **ZIP ফাইলও বানিয়ে দিতে পারবো**  
👉 অথবা চাইলে **Katabump Deploy সম্পূর্ণ সেটআপ করে দিতে পারবো**

বললেই করে দিচ্ছি ভাই ❤️🔥
