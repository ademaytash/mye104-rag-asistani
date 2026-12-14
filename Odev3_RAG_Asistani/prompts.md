# Sistem Talimatları, Kullanılan Model ve Hata Çözümleri

## 1. Kullanılan LLM ve Vektör Altyapısı
* **Büyük Dil Modeli (LLM):** Google Gemini API (`gemini-2.5-flash-lite`, yedek: `gemini-3-flash-preview`)
* **Embedding Modeli:** `gemini-embedding-001`
* **Vektör Veritabanı:** FAISS (`IndexFlatL2`)
* **Arayüz:** Gradio

---

## 2. Sistem Talimatı (System Prompt) Sürümleri

### Sürüm 1 (İlk Taslak - Çok Genel)
> "Sen FitLife Spor Merkezi asistanısın. Sana verilen belgeleri kullanarak kullanıcıların sorularını cevapla."

* **Sorun:** Model belgede olmayan sorulara kendi genel beslenme/spor bilgisini kullanarak cevap verme eğilimi gösterdi (halüsinasyon riski) ve kaynak dosya adını belirtmedi.

### Sürüm 2 (Nihai ve Başarılı Sistem Talimatı)
> "Sen FitLife Spor Merkezi'nin resmi üyelik, antrenman ve beslenme asistanısın. 
> Görevin, kullanıcıların sorularını YALNIZCA sana sağlanan bağlam (context) belgelerindeki bilgilere dayanarak yanıtlamaktır.
> 
> Kurallar:
> 1. Kesinlikle kendi genel kültürünü, varsayımlarını veya belge dışındaki bilgileri kullanma.
> 2. Eğer sorunun cevabı verilen belgelerde açıkça yer almıyorsa, tahmin yürütme ve doğrudan 'Bu konu belgelerde geçmiyor.' şeklinde cevap ver.
> 3. Verdiğin her cevabın sonunda bilginin hangi belgeden alındığını dosya adıyla birlikte belirt (Örn: Kaynak: uyelik_ve_salon_kurallari.txt)."

---

## 3. Karşılaşılan Hatalar ve Çözümleri
1. **Embedding Modeli `404 NOT_FOUND` Hatası:** İlk denemede `text-embedding-004` modeli API üzerinde `404 NOT_FOUND` hatası verdi. **Çözüm:** Embedding modeli güncel `gemini-embedding-001` olarak değiştirildi.
2. **Üretken Model `404 NOT_FOUND` ve `503 UNAVAILABLE` Hataları:** Yeni API anahtarı için `gemini-2.5-flash` modeli `404` hatası verirken, `gemini-3.5-flash-lite` modeli yoğunluk nedeniyle `503 UNAVAILABLE` hatası ve gecikme yaşattı. **Çözüm:** Hızlı ve stabil yanıt veren `gemini-2.5-flash-lite` birincil model olarak ayarlandı, yanına `gemini-3-flash-preview` yedek (fallback) modeli eklendi.
3. **Gradio Dış Tünel (`share=True`) Parse Hatası:** Harici `.gradio.live` bağlantısında oturum yenilendiğinde `SyntaxError: Unexpected token '<'` hatası alındı. **Çözüm:** `arayuz.launch(share=False, inline=True)` parametresiyle arayüz doğrudan Google Colab hücresi içinde kararlı biçimde çalıştırıldı.