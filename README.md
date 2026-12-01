# Islamic App Data Assets

Structured, production-tested JSON data for Islamic apps: Quran text, hadith collections, tafseer, azkar, fiqh, seerah and more. Most of it comes from **[Qurubat (قُرُبات)](https://abdalrhmanreda.vercel.app/work/qurubat/)**, a Flutter app on the App Store and Google Play, where every file here is used in production.

Use it in any stack (Flutter, React Native, Swift, Kotlin, web). Please read [Sources & licences](#sources--licences) before shipping.

## Files


### General

| File | Size | Contents |
| :--- | ---: | :--- |
| [`surahs.json`](./surahs.json) | 24.2 KB | All 114 surahs: Arabic/English names, verse count, revelation type, starting page. |
| [`azkar.json`](./azkar.json) | 131.9 KB | Categorised azkar (morning, evening, after prayer, sleep…) with repeat counts and references. **Updated** from Qurubat. |
| [`hisn_almuslim.json`](./hisn_almuslim.json) | 116.9 KB | The complete *Hisn Al-Muslim* (Fortress of the Muslim). |
| [`names_of_alluh.json`](./names_of_alluh.json) | 44.3 KB | The 99 Names of Allah with meaning and explanation. **Updated** from Qurubat. |
| [`prayers.json`](./prayers.json) | 84.9 KB | Quranic and prophetic duas. |
| [`alsonn.json`](./alsonn.json) | 22.3 KB | Daily sunnah practices and etiquette. |
| [`night.json`](./night.json) | 7.2 KB | Night-time supplications. |
| [`tasbeeh.json`](./tasbeeh.json) | 9.0 KB | Tasbeeh phrases for a counter screen. |
| [`islamic_questions.json`](./islamic_questions.json) | 326.5 KB | Quiz question bank. **Updated** from Qurubat (much larger). |
| [`reciters.json`](./reciters.json) | 151.2 KB | Reciters with Arabic/English names and audio server links. |
| [`explore.json`](./explore.json) | 1.4 KB | Home-screen category config. |

### Quran

| File | Size | Contents |
| :--- | ---: | :--- |
| [`quran_text/tanzil-uthmani.txt`](./quran_text/tanzil-uthmani.txt) | 1.33 MB | Tanzil Uthmani Quran text, `surah|ayah|text` per line. Verbatim, with Tanzil's notice. |
| [`quran_text/tanzil-simple-clean.txt`](./quran_text/tanzil-simple-clean.txt) | 762.9 KB | Tanzil simple-clean text (no diacritics), useful for search and recitation matching. |
| [`asbab_nuzul.json`](./asbab_nuzul.json) | 29.3 KB | Asbab al-Nuzul (reasons of revelation), organised by category with ayah references. |
| [`mutashabihat.json`](./mutashabihat.json) | 13.6 KB | Curated groups of similar verses, with the differing words marked, for memorisation review. |
| [`mutashabihat_all.json`](./mutashabihat_all.json) | 52.3 KB | Full generated index of similar verses across the Quran. |
| [`quran_figures.json`](./quran_figures.json) | 930.2 KB | Peoples and figures mentioned in the Quran, with evidence. |

### Hadith

| File | Size | Contents |
| :--- | ---: | :--- |
| [`hadiths/books.json · hadiths/hadiths.json`](./hadiths/books.json) | 29.0 KB | Sahih Al-Bukhari: book list and full collection. |
| `hadiths/<collection>/books.json` | per collection | Book (kitab) list for each collection below. |
| `hadiths/<collection>/hadiths.json` | per collection | `{bookNumber: [{number, ar, en?, grade?}]}`. Collections: muslim, abudawud, tirmidhi, nasai, ibnmajah, malik, ahmed, darimi. |
| [`forty_nawawi.json`](./forty_nawawi.json) | 70.3 KB | Al-Nawawi's Forty Hadith with explanation, topics and benefits. |

### Fiqh, seerah & guides

| File | Size | Contents |
| :--- | ---: | :--- |
| [`fiqh.json`](./fiqh.json) | 108.1 KB | Everyday fiqh: fasting, zakat, Hajj, transactions and more, with evidence. |
| [`salah_guide.json`](./salah_guide.json) | 55.7 KB | Purification and prayer, step by step, with evidence. |
| [`hajj_umrah/umrah.json · hajj.json · library.json`](./hajj_umrah/umrah.json) | 89.5 KB | Hajj and Umrah guide. Every ruling carries a cited Quran/hadith source or a page in Ibn Baz's *Al-Tahqiq wal-Idah*. |
| [`seerah.json`](./seerah.json) | 507.3 KB | The Prophet's biography (seerah) in parts. |
| [`prophet_stories.json`](./prophet_stories.json) | 508.6 KB | Stories of the prophets. |

### Tafseer

| File | Size | Contents |
| :--- | ---: | :--- |
| [`tafser/muyassar.json`](./tafser/muyassar.json) | 2.94 MB | Simplified Tafseer (التفسير الميسر) - short, clear explanations of Quranic verses. |
| [`tafser/saady.json`](./tafser/saady.json) | 6.60 MB | Tafseer Al-Saadi (تفسير السعدي) - modern, easy-to-understand, focus on spiritual lessons. |
| [`tafser/katheer.json`](./tafser/katheer.json) | 15.90 MB | Tafseer Ibn Kathir (تفسير ابن كثير) - classical Hadith-based exegesis. |
| [`tafser/qortoby.json`](./tafser/qortoby.json) | 20.30 MB | Tafseer Al-Qurtubi (تفسير القرطبي) - focus on legal rulings and linguistics. |
| [`tafser/tabary.json`](./tafser/tabary.json) | 35.92 MB | Tafseer Al-Tabari (تفسير الطبري) - the ultimate classical narration-based Tafseer. |
| [`tafser/baghawy.json`](./tafser/baghawy.json) | 8.17 MB | Tafseer Al-Baghawi (تفسير البغوي) - classic narration-based summary. |
| [`tafser/waseet.json`](./tafser/waseet.json) | 19.49 MB | Tafseer Al-Waseet by Tantawi (التفسير الوسيط لطنطاوي) - modern comprehensive exegesis. |
| [`tafser/tanweer.json`](./tafser/tanweer.json) | 28.83 MB | Tafsir Al-Tahrir wa'l-Tanwir by Ibn Ashur (تفسير التحرير والتنوير) - advanced linguistic/rhetorical Tafseer. |
| [`tafser/earab.json`](./tafser/earab.json) | 5.40 MB | Quranic Grammar/I'rab (إعراب القرآن) - grammatical analysis of each verse. |
| [`tafser/maany.json`](./tafser/maany.json) | 844 KB | Vocabulary/Word Meanings (معاني الكلمات) - word-by-word meanings. |
| [`tafser/nozool-wahidy.json`](./tafser/nozool-wahidy.json) | 2.14 MB | Asbab al-Nuzul by Al-Wahidi (أسباب النزول للواحدي) - circumstances/reasons of revelation. |

## Schemas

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

### 6. Quran Tafseer Collections (`tafser/*.json`)
All Tafseer files follow a unified, lightweight structure mapped directly by Surah and Ayah numbers.
*   **Key Fields**: `id` (running index), `sura` (Surah number, 1-114), `aya` (Ayah number), `text` (The actual Tafseer/explanation text).
```json
{
  "id": 1,
  "sura": 1,
  "aya": 1,
  "text": "سورة الفاتحة سميت هذه السورة بالفاتحة؛ لأنه يفتتح بها القرآن العظيم..."
}
```

---

### Downloaded hadith collections (`hadiths/<collection>/hadiths.json`)

```json
{
  "1": [
    { "number": "1", "ar": "…", "en": "…", "grade": "Sahih" }
  ]
}
```

Keys are book numbers matching `books.json`. `grade` is the grading carried by the source (for the Sunan: Al-Albani). Show it to readers: the Sunan include weak narrations.

### Guides (`fiqh.json`, `salah_guide.json`, `asbab_nuzul.json`, `quran_figures.json`)

All share one shape: `{ title, subtitle, categories: [...] }`, where each category holds items with their text and a `reference`/`source` for the evidence.

## Sources & licences

This repository mixes original work and third-party data. Each source keeps its own terms:

| Data | Source | Terms |
| :--- | :--- | :--- |
| `quran_text/*` | [Tanzil Project](https://tanzil.net) | CC BY 3.0. Verbatim copies only; **do not change the text**; keep the copyright block and link to tanzil.net. |
| Hadith collections except Bukhari | [fawazahmed0/hadith-api](https://github.com/fawazahmed0/hadith-api) (text, numbering, gradings) and [AhmedBaset/hadith-json](https://github.com/AhmedBaset/hadith-json) (Arabic book titles, Musnad Ahmad, Sunan Al-Darimi) | hadith-api: Unlicense. hadith-json: no licence published; check with its author before commercial use. |
| Sahih Al-Bukhari | [sunnah.com](https://sunnah.com) data | Check sunnah.com's terms before commercial use. |
| `asbab_nuzul.json` | Al-Wahidi's *Asbab al-Nuzul* (public-domain classical work), text via [tafsir.app](https://tafsir.app) by Nuqayah | tafsir.app publishes no explicit licence; credit both the book and tafsir.app. |
| `prophet_stories.json` | [mohammed-2-5/islamic-library-data](https://github.com/mohammed-2-5/islamic-library-data) | Credit the source repository. |
| `tafser/*` | Classical and modern tafseer works | Credit each tafseer's author. |
| Everything else | Compiled by the Qurubat team | MIT. |

Religious texts are classical works; their digitised editions belong to the projects above. When in doubt, credit the source in your app.

## Accuracy

- Quran text is Tanzil's, unmodified.
- Hajj & Umrah: every ayah is checked byte-for-byte against the Mushaf text, and every hadith quote against the cited narration, by automated checks in the Qurubat project.
- Hadith collections were verified against their published SHA-256 checksums when added here.
- Still, review religious content with a qualified person before you publish it.

## Credits

Data compiled for Qurubat by [Abdalrhman Reda](https://github.com/abdalrhmanreda), [Eslam Aped Ali](https://github.com/Eslam-Aped-Ali) and Mohammed Rageh.
