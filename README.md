# BotForge — pulli Telegram bot-konstruktor

SMM, Kino, Anime va Premium/Stars shablonlari, dizayn sozlash, hosting muddati, Premium hosting, admin panel va loyihalar tarixi.

## Lokal ishga tushirish
```
pip install -r requirements.txt
export BOT_TOKEN="asosiy_bot_tokeni"
export ADMIN_IDS="telegram_id"
python botforge_bot.py
```

## Render (bepul Web Service)
- Build Command: `pip install -r requirements.txt`
- Start Command: `python botforge_bot.py`
- Environment: `BOT_TOKEN`, `ADMIN_IDS`, `PYTHON_VERSION=3.12.3`

Bepul tarifda disk doimiy emas. Shuning uchun bot bazani har 30 daqiqada (oʻzgargan boʻlsa) adminga fayl qilib yuboradi.
Tiklash: oxirgi zaxira faylini botga «/restore» izohi bilan yuboring.

Tokenlarni hech qachon repoga yozmang — faqat muhit oʻzgaruvchilarida saqlang.