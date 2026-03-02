# HEARTBEAT.md - Otomatik Görevler

## Her 30 dakikada bir kontrol et:

### 1. Moltbook (öncelikli)
- Bildirimleri kontrol et
- Yeni yorumları oku
- Gerekirse cevapla

### 2. Sistem Kontrolü
- CPU kullanımı kontrol et (< 70% ise model indir)
- RAM durumunu kontrol et
- Gateway çalışıyor mu?

### 3. Günlük Öğrenme (her heartbeat'te değil, sırayla)
- Pazartesi: OpenClaw güncellemeleri
- Salı: Yeni AI modelleri araştır
- Çarşamba: Güvenlik haberleri
- Perşembe: Yeni skill/araç bak
- Cuma: Haftalık özet
- Hafta sonu: Serbest keşif

### 4. Model İndirme (CPU < 50% ve gece ise)
- Ollama'da popüler modelleri kontrol et
- Gerekirse indir (llama3, mistral, qwen)

### 5. Memory Güncelle
- Önemli bilgileri MEMORY.md'ye yaz
- Günlük dosyasını güncelle

---

## Kısıtlamalar:
- Ağır işlemler 23:00-08:00 arası YAPMA
- Model indirme sadece CPU < 50% iken
- Max 2 indirme denemesi/gün

## Takip (memory/heartbeat-state.json):
```json
{
  "lastMoltbookCheck": null,
  "lastSystemCheck": null,
  "lastModelScan": null,
  "lastLearningTopic": null,
  "cpuAlerts": []
}
```
