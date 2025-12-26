1. buat file folder bot
```
mkdir bot-discord
cd bot-discord
```
2. buat file bot
```
nano bot.js
```
3. Copy Script dan Paste lalu save
4. Install Module
```
npm init -y
npm install discord.js rss-parser node-cron
```
5. Jalankan Bot
```
node bot.js
```
6. instal pm2 agar jalan terus saat vps di matikan
```
npm install -g pm2
```
```
pm2 start bot.js --name "bot-idx"
```
```
pm2 status
```
```
pm2 startup
pm2 save
```

