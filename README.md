# main.py
from bot import bot from pyrogram import idle import asyncio  async def start_bot():     print("[INFO]: جاري تشغيل البوت")     await bot.start()     print("[INFO]: بدأ تشغيل البوت")     await idle()  loop = asyncio.get_event_loop() loop.run_until_complete(start_bot())
