# Helyi AI-bemutató

Ez fejlesztői bemutató, nem éles online alkalmazás. Az ügyfelek válaszai a helyi böngészőben tárolódnak, nincs bejelentkezés, ügyfelenkénti elkülönítés, e-mail vagy szerveroldali automatikus beküldés. Valódi ügyféladatokhoz még nem használható. A localhost címen más tároló van, mint a korábbi file:// bemutatóban; az ottani adatok nem kerülnek át automatikusan.

## Indítás

Node.js 22+ és OpenAI API-kulcs szükséges. A kulcsot ne írd be az oldalra és ne oszd meg másokkal. Az OpenAI API külön számlázott szolgáltatás, az AI-elemzés és webes keresés díjköteles lehet. A modell hozzáférhetősége a fióktól függ. A kulcsot csak a helyi PowerShell-munkamenetbe állítsd be, majd a projektmappában indítsd a kiszolgálót:

```powershell
$env:OPENAI_API_KEY = 'IDE_A_SAJAT_API_KULCS'
node server.cjs
```

Nyisd meg a http://127.0.0.1:4177/ oldalt, adj meg próbaadatokat, majd nyisd meg a http://127.0.0.1:4177/osszefoglalo.html címet. Az „Elemzés indítása” művelet költséget okozhat, és elküldi a kérdőív válaszait az OpenAI-nak. Az árkeresés általános kérésből történik, ügyféladatok nélkül. Kilépés: Ctrl+C. A kapott javaslatot és forrásokat mindig ellenőrizd. AI és keresés nem helyettesíti a személyes árazási döntést.

Opcionálisan az OPENAI_MODEL környezeti változóval a fiókod számára elérhető, Responses API és web_search támogatású modellre lehet váltani. Az alapértelmezés a jelenlegi fejlesztői dokumentációban a webes kereséshez ajánlott modell.
