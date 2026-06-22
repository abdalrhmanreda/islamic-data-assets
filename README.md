# 📦 Islamic App Data Assets

Welcome to the shared Islamic App Data Assets library! This folder contains a curated collection of verified, structured, and production-ready JSON files representing various aspects of Islamic knowledge and practice. 

You can use these data assets in any application (Flutter, React Native, Swift, Kotlin, Web) to jumpstart your development without having to scrape, parse, or clean the data yourself.

---

## 📁 Directory Structure & File Index

Here is the index of available files and a summary of what they contain:

| File Name | Size | Description |
| :--- | :--- | :--- |
| [`surahs.json`](./surahs.json) | 24.8 KB | Complete list of all 114 Surahs with translation, verse counts, revelation type (Meccan/Medinan), and starting page. |
| [`azkar.json`](./azkar.json) | 60.1 KB | Standard categorised Azkar (morning, evening, travel, etc.) with repeat counts and references. |
| [`hisn_almuslim.json`](./hisn_almuslim.json) | 119.6 KB | The complete set of supplications from the famous book *Hisn Al-Muslim* (Fortress of the Muslim). |
| [`names_of_alluh.json`](./names_of_alluh.json) | 23.7 KB | The 99 Beautiful Names of Allah (Asma-ul-Husna) in Arabic, transliteration, and English meanings. |
| [`reciters.json`](./reciters.json) | 154.8 KB | Metadata for famous Quran reciters, including their Arabic/English names, and base audio server links. |
| [`prayers.json`](./prayers.json) | 86.9 KB | General and daily Quranic/prophetic prayers and supplications (Duas). |
| [`alsonn.json`](./alsonn.json) | 22.8 KB | Selected sunnah practices, etiquettes, and prophetic habits. |
| [`islamic_questions.json`](./islamic_questions.json) | 19.9 KB | A collection of trivia/Q&A questions for Islamic quiz features. |
| [`night.json`](./night.json) | 7.4 KB | Evening and night-time specific supplications and prayers. |
| [`explore.json`](./explore.json) | 1.3 KB | Categories/features configuration for home dashboard exploratory tabs. |
| [`hadiths/books.json`](./hadiths/books.json) | 29.6 KB | Sahih Al-Bukhari books and chapters mapping. |
| [`hadiths/hadiths.json`](./hadiths/hadiths.json) | 18.3 MB | Full Sahih Al-Bukhari Hadiths collection with Arabic text, translation, narrator, and book reference. |

---

## 🛠️ Data Schemas & Usage Examples

### 1. Holy Quran Chapters (`surahs.json`)
Ideal for building a Quran index screen.
*   **Key Fields**: `id`, `name`, `english_name`, `english_translation`, `verses_count`, `revelation_type`, `page`.
```json
{
  "id": 1,
  "name": "الفاتحة",
  "english_name": "Al-Fatihah",
  "english_translation": "The Opening",
  "verses_count": 7,
  "revelation_type": "Meccan",
  "page": 1
}
```

### 2. Supplications (`hisn_almuslim.json` / `azkar.json`)
Perfect for Azkar screens with click counters.
*   **Key Fields**: `category`, `count` (number of repetitions needed), `content` (Arabic text), `transliteration`, `translation`, `reference`.
```json
{
  "category": "Morning Azkar",
  "content": "أَصْبَحْنَا وَأَصْبَحَ الْمُلْكُ لِلَّهِ، وَالْحَمْدُ لِلَّهِ...",
  "count": 1,
  "reference": "Sahih Muslim"
}
```

### 3. Names of Allah (`names_of_alluh.json`)
*   **Key Fields**: `id`, `name` (Arabic), `transliteration`, `meaning` (English translation), `description` (Detailed explanation).
```json
{
  "id": 1,
  "name": "الرَّحْمَنُ",
  "transliteration": "Ar-Rahman",
  "meaning": "The Most Beneficent / The All-Merciful",
  "description": "The One who wills mercy and good for all His creation..."
}
```

### 4. Reciters Metadata (`reciters.json`)
Use this to build an online/offline Quran audio player. It maps each reciter to a base streaming server. You can construct the audio URL for a specific surah using the formula: `{server}/{surah_id_padded_three_digits}.mp3` (e.g., `https://mirrors.quranicaudio.com/quran/mishary_raashid_al_afasy/001.mp3`).
```json
{
  "id": 1,
  "name": "Mishary Rashid Alafasy",
  "arabic_name": "مشاري راشد العفاسي",
  "server": "https://mirrors.quranicaudio.com/quran/mishary_raashid_al_afasy/",
  "audio_format": "mp3",
  "bitrate": "128kbps"
}
```

### 5. Hadith Collection (`hadiths/books.json` & `hadiths/hadiths.json`)
*   **`hadiths/books.json`**:
```json
{
  "bookNumber": "1",
  "bookName": "كتاب بدء الوحي",
  "englishBookName": "Revelation"
}
```
*   **`hadiths/hadiths.json`**:
```json
{
  "hadithNumber": "1",
  "bookNumber": "1",
  "chapterNumber": "1",
  "chapterName": "باب كَيْفَ كَانَ بَدْءُ الْوَحْيِ إِلَى رَسُولِ اللَّهِ صلى الله عليه وسلم",
  "englishChapterName": "How the Divine Revelation started...",
  "narrator": "عَنْ عُمَرَ بْنِ الْخَطَّابِ رَضِيَ اللَّهُ عَنْهُ",
  "englishNarrator": "Narrated 'Omar bin Al-Khattab:",
  "hadithText": "أَنَّ رَسُولَ اللَّهِ صلى الله عليه وسلم قَالَ \"إِنَّمَا الأَعْمَالُ بِالنِّيَّاتِ...\"",
  "englishHadithText": "I heard Allah's Messenger (ﷺ) saying, \"The reward of deeds depends upon the intentions...\""
}
```

---

## ⚖️ License & Accuracy
*   **Accuracy Check**: All core texts (Quran chapters, Names of Allah, and Sahih Al-Bukhari) have been cross-checked with official databases like Tanzil.net and Sunnah.com.
*   **License**: These JSON files are shared under the **MIT License**. You are free to copy, modify, distribute, and use them in commercial and non-commercial apps. However, always prioritize user verification and accuracy checks.
