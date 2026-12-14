# FitLife Spor Merkezi RAG Tabanlı Soru-Cevap Asistanı

Bu proje, **MYE104 Yapay Zekâ Destekli Modern Yazılım Geliştirme** dersi Ödev 3 kapsamında geliştirilmiş bir RAG (Retrieval-Augmented Generation) tabanlı belge soru-cevap asistanıdır.

## Proje Açıklaması
Asistan, **Google Gemini API**, **FAISS** vektör veritabanı ve **Gradio** arayüzü kullanılarak geliştirilmiştir. Sistem, yalnızca kendisine yüklenen spor salonu üyelik kuralları ve başlangıç seviyesi antrenman/beslenme rehberi belgelerine dayanarak soruları yanıtlar; belgelerde yer almayan konularda halüsinasyon üretmeyerek *"Bu konu belgelerde geçmiyor."* yanıtını verir.

## Klasör Yapısı
* `asistan.ipynb`: Google Colab üzerinde çalıştırılmış ve çıktıları kaydedilmiş ana uygulama defteri.
* `belgeler/`: RAG sistemine yüklenen kaynak metin dosyaları (`uyelik_ve_salon_kurallari.txt`, `antrenman_ve_beslenme_rehberi.txt`).
* `test_sorulari.md`: 7 belge içi ve 3 belge dışı olmak üzere toplam 10 test sorusu ve `chunk_size` (300 vs 1000) karşılaştırma analizi.
* `prompts.md`: Kullanılan LLM modeli, sistem talimatı iterasyonları ve karşılaşılan hataların çözümleri.
* `screenshots/`: Gradio arayüzü, belge içi doğru yanıt ve belge dışı reddetme ekran görüntüleri.

## Belge Kaynakları ve Lisans Bilgisi
* `uyelik_ve_salon_kurallari.txt` ve `antrenman_ve_beslenme_rehberi.txt` belgeleri bu ödev kapsamında kurgusal bir spor merkezi (*FitLife Spor Merkezi*) için özgün olarak oluşturulmuştur.
* Kişisel veri (KVKK kapsamında T.C. kimlik, telefon, e-posta vb.) içermemektedir.
* **Lisans:** Creative Commons Attribution 4.0 International (CC BY 4.0).

## Yapay Zekâ Kullanım Beyanı
Bu projenin kurgusal belge metinlerinin oluşturulması, test senaryolarının yapılandırılması, sistem talimatı (prompt) iyileştirmeleri ve dokümantasyon düzenlemesi aşamalarında üretken yapay zekâ (Google Gemini) desteğinden faydalanılmıştır. Kodların çalıştırılması, testlerin doğrulanması ve değerlendirmeler tarafımdan gerçekleştirilmiştir.