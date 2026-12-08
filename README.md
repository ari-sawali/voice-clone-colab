# Voice Clone Arri — Chatterbox Multilingual (Gratis, Colab)

Clone suara dari sample rekaman, **tanpa ElevenLabs**, pakai model open-source
Chatterbox Multilingual (MIT) di GPU gratis Google Colab (Tesla T4).

- Zero-shot cloning: cukup klip referensi ±10–15 detik, tanpa training.
- Notebook: `voice_clone_chatterbox.ipynb`
- Bahasa Indonesia dibacakan lewat proxy `language_id="ms"` (Melayu) — Chatterbox
  0.1.7 belum punya kode `"id"`. Nilai sendiri hasilnya di Step 5.
- Sample suara TIDAK ada di repo ini (privasi) — di-upload langsung di Colab
  saat jalan, atau simpan di Drive sendiri (Step 2b).
- Langkah berikut setelah suara oke: lip-sync avatar (SadTalker/MuseTalk).
