# Islamic AI Assistant: RAG + Explainable AI + Android (Java)

Semester project. Laptop par Python backend chalta hai (Ollama `llama3.2:3b` ke saath), aur Android app usi se baat karti hai.

```
[Android App (Java)] --sawal--> [FastAPI backend (laptop)]
                                    1. Sawal ki embedding (multilingual-e5)
                                    2. ChromaDB se top 5 ayaat/ahadith/tafsir
                                    3. Ollama llama3.2:3b sirf in sources se jawab likhta hai
                                    4. Explanation: relevance, citations, jumla-wise attribution, confidence
[Android App] <--jawab + sources + explanation--
```

## Folder

```
islamic-ai/
├── backend/
│   ├── data/
│   │   ├── dataset_output/   <- AAPKA DATASET yahan unzip karein
│   │   └── extra/            <- Quran Arabic, English tarjumay (main ne daal diye hain)
│   ├── prepare_data.py       <- Step 1: dataset saaf karke ek file banana
│   ├── ingest.py             <- Step 2: ChromaDB (vector database) banana
│   ├── main.py               <- Step 3: API server
│   ├── rag.py                <- RAG pipeline
│   ├── explain.py            <- Explainable AI ka code
│   ├── database.py           <- Personalization (SQLite)
│   ├── config.py             <- Settings
│   ├── evaluate.py           <- Report ke liye evaluation
│   └── requirements.txt
└── mobile_app/               <- Android Studio project (Java)
```

## Aapke dataset mein se kya use hua

| File | Use hua? | Wajah |
|---|---|---|
| quran.jsonl (6236 ayaat, Urdu) | ✅ | Arabic aur English (Mufti Taqi Usmani) `extra/` se jor diye |
| hadith_bukhari.jsonl | ✅ | 21 kharab/khali records chhore; English tarjuma jor diya |
| hadith_muslim.jsonl | ✅ | 98 kharab/khali records chhore; English tarjuma jor diya |
| tafsir.jsonl (Ibn Kathir Urdu) | ✅ | Lambe hisse chhote chunks mein tode |
| fiqh_shafii.jsonl (Al-Umm, Arabic) | ⚪ optional | Sirf Arabic hai, `--sources ...,fiqh` se shamil karein |
| tafsir_israr.jsonl, bayan-ul-quran-*.json | ❌ | PDF se text kharab nikla (symbols), OCR chahiye |
| bahar-e-shariat-*.json | ❌ | Har page par sirf "www.dawateislami.net" hai |
| fiqh_shafii_urdu.jsonl | ❌ | Aadha OCR ka mohtaj, baqi Urdu ulti/tooti hui hai |
| 1.json ... 114.json | ❌ | tafsir.jsonl hi ki copy |

Total: ~32,000 chunks (fiqh ke saath ~40,000).

---

# PART A: Backend (laptop par)

### A1. Cheezein install karein (sirf ek dafa)
1. **Python 3.11 ya 3.12** (python.org). Install karte waqt ✅ "Add python.exe to PATH" zaroor tick karein.
2. **Ollama** (ollama.com), phir terminal mein: `ollama pull llama3.2:3b`
3. **VS Code** (code editor, optional lekin aasan).

### A2. Dataset rakhein
Apni zip `dataset_output.zip` ko `backend/data/` ke andar unzip karein, taake ye path ban jaye:
`backend/data/dataset_output/quran.jsonl`

### A3. Python environment
`backend` folder mein terminal kholein (VS Code: Terminal > New Terminal):

```bash
python -m venv venv
venv\Scripts\activate            # Windows
# source venv/bin/activate       # Mac/Linux
pip install -r requirements.txt
copy .env.example .env           # Mac/Linux: cp .env.example .env
```
(`pip install` mein 5-15 minute lag sakte hain, torch bara hai.)

### A4. Data tayyar karein (sirf ek dafa)
```bash
python prepare_data.py
```
`data/islamic_data.jsonl` ban jayegi (~40,000 chunks).

### A5. Vector database banayein (sirf ek dafa)
Pehle **chhota test** karein (2-3 minute):
```bash
python ingest.py --limit 300
```
Sab theek chale to **poora data** (laptop CPU par 30-90 minute; beech mein ruk jaye to dobara chalayein, wahin se shuru hoga):
```bash
python ingest.py
```
Pehli dafa embedding model (~1 GB) internet se download hoga.

### A6. Server chalayein
Ollama app khuli ho (system tray mein icon). Phir:
```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```
Browser mein **http://127.0.0.1:8000/docs** kholein → `POST /ask` → "Try it out" → ye likhein → Execute:
```json
{"user_id": "test", "question": "What is the reward of deeds based on?", "language": "English"}
```
Jawab mein `answer`, `sources` aur `explanation` aayein to backend mukammal hai. 🎉

> Har dafa kaam shuru karne par sirf ye do cheezein: `venv\Scripts\activate` aur `uvicorn main:app --host 0.0.0.0 --port 8000`

---

# PART B: Android app (Android Studio, Java)

### B1. Project kholein
1. Android Studio install karein (developer.android.com/studio).
2. **File > Open** → `islamic-ai/mobile_app` folder chunein → Open.
3. Neeche "Gradle sync" chalega (pehli dafa 5-10 minute, internet chahiye). Agar Android Studio Gradle/AGP **upgrade** ka mashwara de to "Upgrade" dabayein.

### B2. Emulator par chalayein
1. **Device Manager** → Create Device → Pixel → koi system image (API 34) → Finish.
2. Upar hara ▶ **Run** dabayein.
3. Pehli screen par naam, zubaan, level chunein. Server address `http://10.0.2.2:8000` hi rehne dein (emulator ke liye ye laptop ka address hai).
4. **Connection test karein** dabayein → teeno ✅ aayein → **Save**.

### B3. Asli phone par chalayein
1. Phone: Settings > About phone > "Build number" par 7 dafa tap → Developer options → **USB debugging** on.
2. USB se laptop se jorein, Android Studio mein phone select karke ▶ Run.
3. Laptop ka IP nikalein: Windows terminal mein `ipconfig` → "IPv4 Address" (maslan `192.168.1.5`).
4. App ki Settings mein server: `http://192.168.1.5:8000`. **Phone aur laptop ek hi WiFi par hon.**
5. Connect na ho to Windows Firewall se Python ko "Private network" par allow karein.

APK banana (teacher ko dene ke liye): **Build > Build App Bundle(s)/APK(s) > Build APK(s)**.

---

# App mein kya kya hai

| Feature | Kahan |
|---|---|
| **RAG** chat | Main screen |
| **Sources** (Arabic database se, AI se nahi) + relevance bar + milte alfaaz | Jawab ke neeche "📖 Sources" |
| **Confidence** chip + warning | Har jawab ke upar |
| **Explanation screen**: score kaise bana, har jumla kis source se aaya (✅/❌), sources ranking, pipeline timing | "🔍 Kyun?" button |
| **Personalization**: naam, zubaan (Urdu/English), level, kaun se sources, pichli 3 baatein yaad | Settings + backend |
| **Aaj ki Hadith** aapke sawalon ki base par (aur bataya jata hai kyun chuni) | Menu ⋮ |
| Bookmarks, History, 👍/👎 feedback | Menu ⋮ |

## Explainable AI: 5 techniques (report ke liye)
1. **Retrieval relevance:** sawal aur har source ki cosine similarity (`similarity`), 0-100% bar mein.
2. **Keyword evidence:** sawal ke kaunse alfaaz source mein mile (`matched_terms`).
3. **Citation tracking:** AI ne jawab mein kaunse `[n]` diye (`cited`), ghalat number par warning.
4. **Sentence-level attribution:** jawab ka har jumla har source se compare; ≥ 0.80 = supported. Is se **faithfulness** score.
5. **Confidence score** = 40% top relevance + 40% faithfulness + 20% citations, aur har hisse ki wajah likh kar.

## Evaluation (report ke results)
```bash
python evaluate.py                 # retrieval: Hit@5, MRR
python evaluate.py --llm           # + confidence, faithfulness, time
python evaluate.py --llm --compare # RAG vs baghair RAG
```
`eval_results.csv` Excel mein khol kar table bana lein. `evaluate.py` ki `TESTS` list mein apne 30-50 sawal barhayein. `http://127.0.0.1:8000/stats` par users ka 👍/👎 bhi mil jata hai.

## Masail aur hal

| Masla | Hal |
|---|---|
| `Ollama nahi chal raha` | Ollama app kholein, ya terminal mein `ollama serve` |
| `Model nahi mila` | `ollama pull llama3.2:3b` |
| `Database khali hai` | `python ingest.py` chalayein |
| App: "Server se connect nahi ho saka" | Backend `--host 0.0.0.0` se chal raha ho; address/IP check; ek hi WiFi; firewall |
| Jawab bohat dheema (1-2 min) | CPU par normal hai. `.env` mein `TOP_K=3` kar dein |
| Urdu jawab mein ghaltiyan | llama3.2 ki Urdu kamzor hai; English chunein, ya `ollama pull qwen2.5:3b` karke `.env` mein `OLLAMA_MODEL=qwen2.5:3b` (dono ka muqabla report mein daalein) |
| `pip install` mein error | Python 3.11/3.12 use karein (3.13 par kuch packages masla karte hain) |

## Zaroori ehtiyaat
- App ilm ke liye hai, **fatwa ke liye nahi**. Disclaimer app mein maujood hai.
- Ayaat/ahadith ka asal text hamesha database se dikhaya jata hai; AI ko Arabic likhne se mana kiya gaya hai.
- Data sources: Quran/Hadith text aur tarjumay github.com/fawazahmed0 (quran-api, hadith-api) se; Tafsir Ibn Kathir Urdu (github.com/spa5k/tafsir_api).
