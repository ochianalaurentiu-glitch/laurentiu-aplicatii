# Aplicațiile lui Laurențiu

Aplicații pentru Mac, gândite pentru a fi folosite complet cu VoiceOver și tastatura.

| Aplicație | Ce face |
|---|---|
| **A.D.T** – Audio Downloader Tools | descarcă doar sunetul de pe YouTube, SoundCloud și multe alte site-uri |
| **Blind Spin** | masă de DJ accesibilă, cu Auto DJ, efecte și treceri automate |
| **Easy Books** | cititor de cărți cu voce: EPUB, PDF, Word, text și poze cu text, citite cu voci românești naturale sau cu vocile Mac-ului |
| **Mixer** | mixer pentru voce și muzică în apeluri și streaming |
| **Playroom** | client Mac neoficial pentru QuentinC's Playroom (qcsalon.net): peste 30 de jocuri de cărți, zaruri și masă, online, cu mod rapid pentru VoiceOver și interfața în română |
| **Real Meteo** | vremea și avertizările ANM în bara de meniu |
| **Easy TV** (fostul TV Accesibil) | televiziune și radio gratuite din toată Europa, în 24 de limbi |
| **Win-App** | player audio cu deck realist, egalizator de 10 benzi, FLAC hi-res și multe alte formate, scurtăturile clasice, radio pe internet (aproape 5.000 de posturi din toată lumea), muzica pe boxe AirPlay |

## Instalare

Instalatoarele sunt în secțiunea **Releases** a acestui depozit. Toate merg pe Mac cu Apple Silicon; toate în afară de Mixer (de la 6.2.1) merg și pe Mac cu Intel. Setările se deschid cu Comandă + virgulă, în toate.

Pentru o instalare nouă, descarcă **„Instalează … .dmg”** al aplicației. Totul e pe un singur ecran, în limba aleasă:
în trei taburi alegi limba (româna, limba sistemului sau oricare din cele 24 de limbi ale Uniunii Europene),
aspectul (Standard sau Sticlă lichidă, de la macOS 26) și locul de instalare; dedesubt citești acordul de licență,
bifezi „Accept” și apeși Instalează. Apoi aplicația îți cere permisiunile de care are nevoie.

Pachetele nu sunt încă semnate cu un certificat Apple: la prima deschidere, macOS poate cere confirmare în
**Configurări sistem → Confidențialitate și securitate → Deschide oricum**.

## Actualizări

Fiecare aplicație are în meniu **„Caută actualizări…”** și verifică singură, o dată pe zi, fișierul
[`versiuni.json`](versiuni.json). Când apare o versiune nouă, anunță prin VoiceOver ce s-a reparat și,
la cerere, descarcă pachetul, îi verifică amprenta (SHA-256) și îl instalează direct, cerând doar parola Mac-ului;
apoi aplicația repornește singură.

Producător: Laurențiu
