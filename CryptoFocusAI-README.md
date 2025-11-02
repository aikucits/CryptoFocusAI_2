# CryptoFocusAI Backend System

Pilnfunkcionāls Python Telegram bots ar AI analītiku un FastAPI backend.

## Funkcijas

✅ **Datu vākšana & kešatmiņa**
- CoinGecko API integrācija (BTC, ETH, SOL, ADA, DOGE)
- Fear & Greed indekss
- Redis kešatmiņa ar 2 min TTL
- Fallback uz demo datiem

✅ **AI analītika** 
- OpenAI GPT-4 integrācija
- Trade ieteikumi (BUY/HOLD/SELL)
- Analīzes kartes ar confidence %
- Pattern skaidrojumi
- Simulēts AI fallback

✅ **Telegram bots**
- 10+ komandas (/market, /analysis, /sentiment, utt.)
- Inline keyboards
- Kanāla ziņojumi ar Markdown
- Grafiku sūtīšana (PNG/BMP)
- Kļūdu apstrāde

✅ **Automatizācija**
- CRON scheduler
- Market reports (ik 4h)
- Sentiment analīze (ik 6h) 
- Daily/Weekly digest
- Konfigurējams grafiks

✅ **API endpoints**
- 12+ REST endpoints
- CORS atbalsts
- Rate limiting
- Pydantic validācija
- OpenAPI dokumentācija

✅ **Deployment**
- Docker Compose setup
- PostgreSQL datubāze
- Redis cache
- Nginx proxy
- Health checks

## Ātrā sākšana

1. ```bash
   git clone <repo>
   cd cryptofocus-ai
   ```

2. ```bash
   cp .env.example .env
   # Rediģēt .env ar saviem API keys
   ```

3. ```bash
   docker-compose up -d
   ```

4. Pārbaudīt: http://localhost:8000/docs

## API dokumentācija

Pilna OpenAPI dokumentācija pieejama: http://localhost:8000/docs

## Bot komandas

- `/market` - Tirgus pārskats
- `/analysis` - AI analīze  
- `/sentiment` - Fear & Greed
- `/chart [coin]` - Cenas grafiks
- `/help` - Visu komandu saraksts

## Tehniskais steks

- **Backend:** Python 3.11, FastAPI, aiogram
- **Database:** PostgreSQL, Redis
- **AI:** OpenAI GPT-4o-mini
- **Deployment:** Docker, Nginx
- **APIs:** CoinGecko, Alternative.me

Viss kods ir modulārs, testējams un production-ready! 🚀