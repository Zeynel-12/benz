# Python ile akıllı asistan 
birinci olarak aşşağıdaki kodu yeni oluşturduğunuz bir metin belgesine yapıştırın ve client = Groq(api_key="000000000000000000000000000000000000000000") bu sıfırların olduğu yere "console.groq.com" giriş yaptıktan sonra sağ üst tarafatan API key kısmına girin ve oluşturun oluşturduğunuz kodu buraya girin bu asistanın beyni ve tamamen ücretsizz metin belgesinin adını "asistanim.py" olarak değiştirin sonundaki txt gitmiyorsa eğer dosya gezginini açın ve orta üst kısımdaki sırayla >görümüm>göster>dosya adı uzantılarına tıklayın ve şimdi değiştirin  
sonra "pip install speech_recognition edge-tts pygame AppOpener GPUtil requests groq pyautogui setuptools" bu kodu cmd yazın bu kodun çalışması için gereken eklentileri indiricek 
bunlar indikten sonra kodun pratik bi şekilde çalışması için yeni bi metin belgesi oluşturun ve şunu yazın "python ...." noktalı yere kodu koyduğumuz metin belgesinin konumunu yazın ardından adının sonundaki txt yenine "bat" yazın. muhtemelen kod çalışacaktır. python 13.14 sürümünde bazen sıkıntı olabiliyor o yüzden 13.13 sürümü daha stabil çalışıyor.






import speech_recognition as sr
import os
import asyncio
import edge_tts
import pygame
import webbrowser
import time
import requests
import GPUtil
import pyautogui
import json
from AppOpener import open as app_open
from groq import Groq
from datetime import datetime

# --- ASİSTANIN DIŞ BELLEĞİNİ OKUMA ---
def hafizayi_yukle():
    dosya_adi = "benvex_hafiza.txt"
    if not os.path.exists(dosya_adi):
        with open(dosya_adi, "w", encoding="utf-8") as f:
            f.write("Benvex Hafıza Kaydı\nÖncelik: Patronun tüm komutlarını hızla yerine getirmek.")
        return "Dosya yeni oluşturuldu."
    
    with open(dosya_adi, "r", encoding="utf-8") as f:
        return f.read()

BENVEX_BILGI_BANKASI = hafizayi_yukle()

client = Groq(api_key="000000000000000000000000000000000000000000")
SES_DOSYASI = "cevap.mp3"

async def metni_sese_cevir(metin):
    communicate = edge_tts.Communicate(metin, "tr-TR-AhmetNeural", rate="+30%")
    await communicate.save(SES_DOSYASI)

def konus(metin):
    print(f"Benvex: {metin}")
    try:
        asyncio.run(metni_sese_cevir(metin))
    except:
        loop = asyncio.new_event_loop()
        asyncio.set_event_loop(loop)
        loop.run_until_complete(metni_sese_cevir(metin))
    
    pygame.mixer.init()
    pygame.mixer.music.load(SES_DOSYASI)
    pygame.mixer.music.play()
    while pygame.mixer.music.get_busy():
        pygame.time.Clock().tick(10)
    pygame.mixer.quit()
    if os.path.exists(SES_DOSYASI): 
        try: os.remove(SES_DOSYASI)
        except: pass

def dinle():
    r = sr.Recognizer()
    r.energy_threshold = 250
    with sr.Microphone() as source:
        r.pause_threshold = 1.0
        print("\n[ZİHİN AKTİF - DİNLİYOR]")
        try:
            audio = r.listen(source, timeout=None, phrase_time_limit=10)
            return r.recognize_google(audio, language='tr-TR').lower()
        except:
            return ""

def finans_cek():
    try:
        data = requests.get("https://finans.truncgil.com/today.json", timeout=3).json()
        return f"Gram altın {data['Gram Altın']['Satış']} TL, Dolar {data['USD']['Satış']} TL patron."
    except: return "Borsa verilerine şu an ulaşamıyorum."

# --- ANA SİSTEM ---
konus("Devasa hafıza yüklendi. On binlerce satırlık bilgiye hakimim. Sizi dinliyorum patron.")

while True:
    komut = dinle()
    if not komut: continue
    
    print(f"Siz: {komut}")

    if "saat" in komut:
        konus(f"Saat {datetime.now().strftime('%H:%M')}.")
    
    elif "sıcaklık" in komut or "ekran kartı" in komut:
        gpus = GPUtil.getGPUs()
        konus(f"Sıcaklık {gpus[0].temperature} derece patron." if gpus else "GPU tespiti başarısız.")

    elif "altın" in komut or "dolar" in komut:
        konus(finans_cek())

    elif "aç" in komut or "başlat" in komut:
        uyg = komut.replace("aç", "").replace("başlat", "").replace("'ı", "").replace("'i", "").strip()
        
        if "chrome" in uyg: os.system("start chrome")
        elif "steam" in uyg: os.system("start steam://open/main")
        elif "cs" in uyg: os.system("start steam://rungameid/730")
        elif "ayarlar" in uyg: os.system("start ms-settings:")
        elif "müzik" in uyg: webbrowser.open("https://music.youtube.com")
        else:
            try:
                app_open(uyg, match_closest=True)
            except:
                os.system(f"start {uyg}")
        konus(f"Hemen hallediyorum patron.")

    else:
        try:
            prompt = f"Senin adın Benvex. Karşındaki kişi senin patronun. Bilgi Bankan: {BENVEX_BILGI_BANKASI}. Komut: {komut}. Asla isim kullanma, sadece patron de. Kısa cevap ver."
            
            completion = client.chat.completions.create(
                model="llama-3.3-70b-versatile",
                messages=[{"role": "user", "content": prompt}],
            )
            konus(completion.choices[0].message.content)
        except:
            konus("Zekâ motoru meşgul patron.")

    if "kapat" in komut or "uyku" in komut:
        konus("Görüşürüz patron, zihin dinlenmeye geçiyor.")
        break
