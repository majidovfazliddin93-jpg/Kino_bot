import telebot
import os

TOKEN = os.getenv("7767628193:AAE0MM6JW386enki0F t8XlloemBL7qbQ0zU")
bot = telebot.TeleBot(TOKEN)

@bot.message_handler(commands=['start'])
def send_welcome(message):
    bot.reply_to(message, "Salom! Bot ishlayapti Heroku’da ✅")

@bot.message_handler(func=lambda message: True)
def kino(message):
    text = message.text.strip().lower()
    # Kino kodlari (misol)
    if text == "kino1":
        bot.reply_to(message, "🎬 Mana kino1 linki: https://example.com/kino1.mp4")
    elif text == "kino2":
        bot.reply_to(message, "🎬 Mana kino2 linki: https://example.com/kino2.mp4")
    else:
        bot.reply_to(message, "❌ Bunday kod topilmadi")

bot.infinity_polling()
