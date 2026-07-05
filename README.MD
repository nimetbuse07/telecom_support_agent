# Cognitive Customer Support Agent: Otonom Destek Asistanı

Bu proje, büyük telekominikasyon iştirakleri gibi yüksek hacimli müşteri trafiğine sahip telekomünikasyon yapıları için geliştirilmiş, **otonom karar verme mekanizmasına sahip (ReAct Pattern)** bilişsel bir destek asistanıdır.

## Proje Hakkında
Geleneksel chatbotların aksine bu agent, sadece önceden tanımlanmış metinlere cevap vermez; gerçek zamanlı veritabanı sorguları yaparak, müşteri şikayetlerini analiz eder ve **"Bilişsel Karar Alma"** süreçlerini kullanarak aksiyon (arıza kaydı açma, çözüm önerisi) üretir.

## Kullanılan Teknolojiler
*   **LLM (Beyin):** Groq API üzerinden Llama-3.3-70b (Hızlı, düşük gecikmeli, yüksek mantık kapasitesi).
*   **Orkestrasyon:** LangChain Core (Agent döngüsü yönetimi).
*   **Veritabanı:** SQLite (Müşteri CRM ve Şebeke Durumu simülasyonu).
*   **Programlama:** Python 3.10+, Pandas (Veri manipülasyonu).

## Agent'ın Çalışma Prensibi
Ajanımız **Execution Loop (While-True döngüsü)** mantığıyla çalışır:
1. **Analiz:** Müşterinin iletisindeki kritik verileri (Customer ID, lokasyon, arıza türü) çıkarır.
2. **Sorgulama:** Veritabanına (Read) bağlanarak müşteri ve bölge şebeke bilgilerini doğrular.
3. **Karar (Cognitive Reasoning):** Fiziksel bir hasar mı yoksa genel bir arıza mı? Eğer basit bir sorunsa çözüm önerir; eğer fiziksel bir hasar (kablo kopması vb.) varsa otonom olarak `create_field_support_ticket` fonksiyonunu tetikler.
4. **Eylem (Action):** Veritabanına yeni bir destek bileti yazar (Write).

## Proje Klasör Yapısı
*   `01_database_setup.ipynb`: Sentetik telekomünikasyon verisinin oluşturulması.
*   `02_agent_development.ipynb`: Ajanın beyninin (LLM), araçlarının (Tools) ve otonom döngüsünün kodlandığı ana dosya.
*   `telecom_support_mock.db`: Yerel veritabanı dosyası.

## Kurulum ve Çalıştırma
1. Gerekli kütüphaneleri yükleyin:
   ```bash
   pip install langchain-core langchain-groq python-dotenv pandas