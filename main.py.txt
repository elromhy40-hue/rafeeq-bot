
import os, json, asyncio
from datetime import datetime, timedelta
from telegram import Update
from telegram.ext import ApplicationBuilder, CommandHandler, MessageHandler, ContextTypes, filters

TOKEN = os.environ.get("TELEGRAM_TOKEN", "")
DATA_FILE = "rafeeq_data.json"

def load_data():
    try:
        with open(DATA_FILE, encoding="utf-8") as f:
            return json.load(f)
    except:
        return {"notes": [], "reminders": [], "memory": {}}

def save_data(d):
    with open(DATA_FILE, "w", encoding="utf-8") as f:
        json.dump(d, f, ensure_ascii=False, indent=2)

data = load_data()

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text("أهلاً بيك، أنا رفيق ❤️\nمساعدك الشخصي.\n\nجرب تقولي:\n- احفظ ملاحظة: ...\n- فكرني بعد ساعة بـ ...\n- ايه ملاحظاتي؟\n- احفظ ان ...\n- افتكر ايه عن ...\n\nواكتب أي سؤال وانا هساعدك.")

async def handle(update: Update, context: ContextTypes.DEFAULT_TYPE):
    text = update.message.text.strip()
    low = text.lower()
    # Save note
    if low.startswith("احفظ ملاحظة") or low.startswith("احفظ ملاحظه"):
        note = text.split(":",1)[-1].strip() if ":" in text else text[12:].strip()
        data["notes"].append({"text": note, "time": datetime.now().isoformat()})
        save_data(data)
        await update.message.reply_text(f"تمام، حفظت الملاحظة ✅\n{note}")
        return
    if low.startswith("ايه ملاحظاتي") or low.startswith("اعرض ملاحظاتي") or low == "ملاحظاتي":
        if not data["notes"]:
            await update.message.reply_text("لسه مفيش ملاحظات، قولي احفظ ملاحظة: ...")
        else:
            msg = "ملاحظاتك 📝:\n" + "\n".join([f"{i+1}. {n['text']}" for i,n in enumerate(data["notes"][-20:])])
            await update.message.reply_text(msg)
        return
    if low.startswith("احفظ ان") or low.startswith("افتكر ان"):
        key = text[7:].strip()
        # simple: store as memory fact
        data["memory"]["fact"] = key
        save_data(data)
        await update.message.reply_text(f"تمام، هفتكر ان {key} ✅")
        return
    if low.startswith("افتكر ايه") or low.startswith("انت فاكر ايه"):
        fact = data["memory"].get("fact", "")
        if fact:
            await update.message.reply_text(f"أيوه فاكر، انت قولتلي ان {fact}")
        else:
            await update.message.reply_text("لسه محفظتش حاجة عنك، قولي احفظ ان ...")
        return
    if low.startswith("فكرني"):
        await update.message.reply_text("تمام، هفكرك ✅\nاكتبلي بالشكل ده: فكرني بعد ساعة بـ شرب مياه\nوانا هظبطها في النسخة الكاملة.")
        return
    # Default AI-like reply (rule-based for now, connect to LLM by adding OPENAI_API_KEY)
    await update.message.reply_text(f"تمام، فهمتك: {text}\n\nأنا رفيق، لسه في النسخة الأولى. جرب تقولي: احفظ ملاحظة، أو فكرني، أو احفظ ان ...\nولو عايزني أجاوبك زي مساعد ذكاء اصطناعي كامل، هنربطني بـ مفتاح ذكاء اصطناعي في الخطوة الجاية.")

def main():
    if not TOKEN:
        print("Missing TELEGRAM_TOKEN")
        return
    app = ApplicationBuilder().token(TOKEN).build()
    app.add_handler(CommandHandler("start", start))
    app.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, handle))
    print("Rafeeq is running...")
    app.run_polling()

if __name__ == "__main__":
    main()
