# sapienzafeed

> 🇬🇧 **Looking for the English version?** Read [README.en.md](README.en.md).

[![Sito Web](https://img.shields.io/badge/%F0%9F%8C%90%20Sito%20Web-sapienzastudents.net%2Fsapienzafeed-822433?style=flat-square)](https://sapienzastudents.net/sapienzafeed/)
[![Canale Telegram](https://img.shields.io/badge/Telegram-@SapienzaFeed-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://telegram.me/SapienzaFeed)

Un **mirror statico, veloce, accessibile e personalizzabile** delle pagine dei corsi di laurea e delle bacheche docenti del Catalogo dei Corsi di Studio di Sapienza Università di Roma (`corsidilaurea.uniroma1.it`), affiancato da un sistema automatico di notifiche in tempo reale su Telegram.

> [!WARNING]
> **Progetto non ufficiale e limitazione di responsabilità**
>
> **sapienzafeed** è un progetto indipendente e **non ufficiale** realizzato da studenti nell'ambito di [Sapienza Students Network](https://sapienzastudents.net/). **Non è affiliato, approvato né gestito in alcun modo da Sapienza Università di Roma**, dalle sue Facoltà o dai suoi Dipartimenti.
>
> Tutti i contenuti istituzionali appartengono ai rispettivi autori e a Sapienza Università di Roma e vengono replicati automaticamente da pagine pubblicamente accessibili. Le informazioni sono fornite *"così come sono"* (*as is*), senza alcuna garanzia di completezza, accuratezza o aggiornamento istantaneo: per scadenze, bandi, appelli d'esame, regolamenti e comunicazioni aventi valore ufficiale, fare **sempre riferimento ai portali ufficiali di Ateneo** (raggiungibili direttamente tramite il pulsante **`🌐 Fonte`** presente su ogni pagina). Gli autori declinano ogni responsabilità per eventuali errori, disallineamenti, ritardi o mancati invii delle notifiche.

---

## Ambito attuale del progetto

Attualmente il focus principale di **sapienzafeed** è rivolto ai **corsi di laurea** e ai **docenti** afferenti al **Dipartimento di Informatica (DI)** di Sapienza Università di Roma:

| Corso di Laurea | Codice | Tipologia | Lingue | Pagina su sapienzafeed |
| :--- | :---: | :--- | :---: | :--- |
| **Informatica** | `33503` | Laurea Triennale | IT | [Apri ↗](https://sapienzastudents.net/sapienzafeed/corsidilaurea/33503/it/index.html) |
| **Informatica - erogato in modalità prevalentemente a distanza** | `33504` | Laurea Triennale | IT | [Apri ↗](https://sapienzastudents.net/sapienzafeed/corsidilaurea/33504/it/index.html) |
| **ACSAI** *(Applied Computer Science and Artificial Intelligence)* | `33502` | Laurea Triennale | IT / EN | [Apri ↗](https://sapienzastudents.net/sapienzafeed/corsidilaurea/33502/en/index.html) |
| **Computer Science** | `33508` | Laurea Magistrale | IT / EN | [Apri ↗](https://sapienzastudents.net/sapienzafeed/corsidilaurea/33508/en/index.html) |
| **Cybersecurity** | `33516` | Laurea Magistrale | IT / EN | [Apri ↗](https://sapienzastudents.net/sapienzafeed/corsidilaurea/33516/en/index.html) |
| **Data Science** | `33519` | Laurea Magistrale | IT / EN | [Apri ↗](https://sapienzastudents.net/sapienzafeed/corsidilaurea/33519/en/index.html) |

Oltre ai sei corsi di laurea, il sito mantiene un elenco ricercabile di **circa 160 docenti** ([Docenti IT](https://sapienzastudents.net/sapienzafeed/lecturers/it/index.html) · [Lecturers EN](https://sapienzastudents.net/sapienzafeed/lecturers/en/index.html)), ciascuno con la propria pagina bilingue completa di recapiti, notizie in bacheca, orari di ricevimento, curriculum e tabella degli insegnamenti.

---

## Canale Telegram: `@SapienzaFeed`

Per non dover controllare manualmente ogni giorno le pagine dei corsi e le bacheche di decine di docenti, tutti gli aggiornamenti rilevati vengono pubblicati automaticamente sul canale Telegram ufficiale del progetto:

👉 **[https://telegram.me/SapienzaFeed](https://telegram.me/SapienzaFeed)**

Sul canale vengono notificati:
- **Avvisi dei corsi di laurea**: ogni nuovo avviso o modifica a un avviso esistente viene segnalato con link diretto all'ancora dell'avviso specifico. Se lo stesso avviso compare su più corsi o in più lingue, viene raggruppato automaticamente in un unico messaggio aggiornato dinamicamente per evitare spam.
- **Notizie nelle bacheche docenti**: ogni modifica reale di testo o link (es. codici Google Classroom, link a Google Meet, esiti d'esame, spostamenti di lezioni) genera una notifica contenente sia il **link alla pagina aggiornata del docente** sia il **link diretto al diff del commit GitHub**, così da vedere subito esattamente cosa è stato aggiunto, modificato o rimosso.

---

## Confronto con le pagine ufficiali

### 1. Homepage del Corso di Laurea (dati reali: Informatica `33503`)

Le pagine dei corsi di laurea vengono riorganizzate con una barra di ricerca istantanea, gli **avvisi in evidenza** in blocchi comprimibili nativi, una navigazione a schede per categoria (*Frequentare*, *Guide e procedure*, *Servizi e opportunità*, *Informazioni sul corso*, *Presentazione del corso*, *Link esterni*) e un menu dedicato agli **Orari delle Lezioni** che raccoglie più fonti in un solo posto.

| Pagina ufficiale (`corsidilaurea.uniroma1.it`) | `sapienzafeed` |
| :---: | :---: |
| ![Pagina ufficiale Sapienza - Informatica](docs/screenshots/official-course-informatica.png) | ![sapienzafeed - Informatica](docs/screenshots/sapienzafeed-course-informatica.png) |

### 2. Sezione «Frequentare» e Link esterni aggiunti (dati reali: Informatica `33503`)

Sul portale ufficiale la pagina *Frequentare* riunisce insieme link diretti, lunghi blocchi espandibili (come OFA, Tirocini, Tutorato, Laurearsi) e il menu laterale *Come fare per*. Su **sapienzafeed** ciascun elemento viene distribuito nelle schede di categoria pertinenti (*Frequentare*, *Guide e procedure*, *Servizi e opportunità*): i contenuti testuali lunghi diventano pagine indipendenti sotto `attendance/`, mentre i link diretti e il menu *Come fare per* vengono riorganizzati in elenchi ordinati, aggiungendo inoltre la scheda **Link esterni** con collegamenti utili agli studenti (Dipartimento, Facoltà, Wiki del corso e gruppo Telegram).

| Pagina ufficiale «Frequentare» | `sapienzafeed`: Scheda «Link esterni» |
| :---: | :---: |
| ![Pagina ufficiale Sapienza - Frequentare](docs/screenshots/official-course-attendance.png) | ![sapienzafeed - Link esterni Informatica](docs/screenshots/sapienzafeed-course-external-links.png) |

### 3. Pagina Docente (confronto simulato con dati fittizi)

Ogni pagina docente presenta profilo, contatti cliccabili (`mailto:`), bacheca **Notizie**, **Orari di ricevimento**, **Curriculum** e **Insegnamenti** in sezioni espandibili pulite. In particolare, la tabella degli **Insegnamenti** viene ottimizzata fondendo le 8 colonne originali (*Codice*, *Insegnamento*, *Anno*, *Semestre*, *Lingua*, *Corso*, *Codice corso*, *Curriculum*) in **5 colonne compatte e leggibili** ordinate in modo deterministico, con icone uniformi per i link esterni (`↗`).

| Pagina ufficiale (`corsidilaurea.uniroma1.it`) | `sapienzafeed` |
| :---: | :---: |
| ![Pagina docente ufficiale simulata con dati fittizi](docs/screenshots/official-lecturer-fictitious-it.png) | ![Pagina docente su sapienzafeed con dati fittizi](docs/screenshots/sapienzafeed-lecturer-fictitious.png) |

> *Nota: entrambi gli screenshot sopra utilizzano dati fittizi (`ROSSI MARIO`) ma riproducono fedelmente il layout reale di entrambi i siti e tipici contenuti di bacheca (es. codici e link a Google Classroom e Google Meet).*

---

## Migliorie e funzionalità principali

### Accessibilità

Particolare attenzione è stata dedicata alla leggibilità e all'accessibilità su desktop e mobile:

- **Font OpenDyslexic integrato**: attivabile con un solo clic dalla barra superiore (`OpenDyslexic`) su qualsiasi pagina del sito. I font (`Regular`, `Bold`, `Italic`, `Bold-Italic` in formato `WOFF2`) sono ospitati localmente senza dipendenze esterne, normalizzati con `font-size-adjust`, salvati in `localStorage` e sincronizzati in tempo reale tra tutte le schede aperte.
- **Indice automatico, ancore `#` e deep-linking**: le pagine lunghe generano automaticamente un **Indice** (*Table of Contents*) e ancore cliccabili `#` sui titoli che copiano il link diretto negli appunti; aprendo un link con `#ancora`, eventuali blocchi `<details>` genitori si espandono automaticamente.
- **Layout responsivo senza overflow**: tabelle con scorrimento orizzontale fluido (`.table-responsive`), interruzione sicura di URL e parole molto lunghe (`overflow-wrap: anywhere`), barra superiore che si impila automaticamente quando lo spazio si riduce e menu categorie adattivo (pillole su desktop, menu a tendina su mobile).

| Font standard (`sapienzafeed`) | Font `OpenDyslexic` attivo (`sapienzafeed`) |
| :---: | :---: |
| ![Avvisi di Informatica con font standard](docs/screenshots/sapienzafeed-accessibility-standard.png) | ![Avvisi di Informatica con font OpenDyslexic attivo](docs/screenshots/sapienzafeed-accessibility-opendyslexic.png) |

### Stampa e «Salva come PDF»

Ogni pagina di contenuto (avvisi, obiettivi, organizzazione, pagine docenti, ecc.) integra un pulsante dedicato **`🖨️ Salva come PDF`** nella barra superiore, pensato per ottenere documenti puliti da archiviare o condividere:

- **Espansione automatica delle sezioni**: prima di aprire la finestra di stampa, i listener `beforeprint` e `afterprint` espandono automaticamente tutti i blocchi `<details>` chiusi (inclusi i sottoblocchi come *Contatti*, che sul sito ufficiale restano nascosti lasciando solo la parola *"Contatti"* senza gli indirizzi email) per poi richiuderli al termine.
- **Layout pulito dedicato (`@media print`)**: nasconde barre di navigazione, pulsanti di controllo, indice e pulsante *Torna sù*, imposta margini A4 uniformi e mantiene ben separati i singoli blocchi.

| Stampa da pagina ufficiale (`corsidilaurea.uniroma1.it`) | Stampa «Salva come PDF» da `sapienzafeed` |
| :---: | :---: |
| ![Stampa A4 della pagina Contatti ufficiale](docs/screenshots/official-print-informatica.png) | ![Stampa A4 della pagina Contatti su sapienzafeed](docs/screenshots/sapienzafeed-print-informatica.png) |

### Temi e temi personalizzati

Il pannello **`🌓 Tema`** (accessibile da ogni pagina) offre pieno controllo sull'aspetto visivo senza flash di stile al caricamento (applicazione sincrona in `<head>`):

- **Preset pronti all'uso**:
  - **Auto** (segue automaticamente la preferenza chiaro/scuro del sistema operativo);
  - **Chiaro**;
  - **Scuro**, con **6 varianti**: *Predefinita* + 5 varianti basate sulla palette **Catppuccin Mocha** (*Rosewater*, *Mauve*, *Rosso*, *Verde*, *Blu*).
- **Tema Personalizzato**: consente di scegliere liberamente (tramite selettore colore o codice HEX) i 4 colori base (**Sfondo**, **Sfondo secondario**, **Testo** e **Accento**) derivando automaticamente tutti i restanti token CSS in base alle linee guida **WCAG** (*Web Content Accessibility Guidelines*, gli standard internazionali per il contrasto e la leggibilità dei contenuti web, garantendo il rapporto minimo di contrasto `4.5:1` su elementi come le intestazioni delle tabelle).
- **Esporta / Importa JSON e sincronizzazione**: è possibile esportare la propria palette in un file `sapienzafeed_theme.json`, reimportarla su un altro browser/dispositivo o ripristinarla con **Reset**. Tutte le preferenze di tema e font si sincronizzano istantaneamente tra schede diverse dello stesso browser.

| Tema Scuro: Catppuccin Mocha (Mauve) su ACSAI | Tema Personalizzato (palette bordeaux) su Informatica |
| :---: | :---: |
| ![Tema Catppuccin Mocha Mauve su ACSAI](docs/screenshots/sapienzafeed-theme-catppuccin.png) | ![Tema personalizzato su Informatica](docs/screenshots/sapienzafeed-theme-custom.png) |

### Link esterni utili aggiunti

Oltre ai contenuti ufficiali, **sapienzafeed** integra in punti mirati collegamenti utili normalmente sparsi su più portali:

- **Scheda «Link esterni»** in ogni corso di laurea:
  - Sito Web del **Dipartimento di Informatica (DI)** (`di.uniroma1.it`);
  - Sito Web della **Facoltà I3S** (`i3s.web.uniroma1.it`);
  - **Wiki del Corso** su `sapienzastudents.net`;
  - **Gruppo Telegram** dedicato allo specifico corso di laurea.
- **Menu «Orari delle Lezioni»** in *Frequentare*: raccoglie in un unico elenco le diverse fonti disponibili per il corso (fogli `docs.google.com` della Segreteria Didattica, pagina ufficiale su `corsidilaurea.uniroma1.it` e orari su `sapienzastudents.net`).
- **Collegamenti rapidi contestuali**: **Aule studio** (`sapienzastudents.net/rooms/` in *Servizi e opportunità*), **Calendario didattico** della Facoltà I3S (in *Frequentare*), **Percorso formativo** diretto (`study-plan` in *Informazioni sul corso*) e link diretto YouTube al video di presentazione `#IoScelgoSapienza` (sostituendo l'iframe pesante).
- **Riscrittura dei link docenti**: i link ai docenti presenti dentro le pagine dei corsi puntano automaticamente alle corrispondenti pagine locali su **sapienzafeed**, mantenendo la navigazione rapida e coerente con tema e font scelti.

### Mirror, continuità di servizio e performance

- **Continuità in caso di down o manutenzioni**: tutte le pagine vengono generate in formato statico, versionate su Git e distribuite tramite GitHub Pages (CDN). Se `corsidilaurea.uniroma1.it` risulta lento, in manutenzione o temporaneamente irraggiungibile, le informazioni dei corsi, i contatti, gli avvisi e le bacheche docenti restano comunque consultabili. Inoltre, in caso di errore di connessione durante lo scraping, il sistema evita di sovrascrivere gli indici esistenti, proteggendo il mirror da aggiornamenti parziali o corrotti.
- **Caricamento sensibilmente più rapido e snello**: il sito ufficiale si basa su **Drupal 7** con **Bootstrap**, **jQuery 2.2.4**, **FontAwesome**, polyfill legacy (`html5shiv`, `respond.js`, `modernizr`, `css3-mediaqueries`) e iframe YouTube incorporati. **sapienzafeed** elimina completamente server-side rendering, database, framework pesanti e iframe esterni, servendo esclusivamente HTML statico, CSS modulare e JavaScript vanilla:

| Metrica (rilevazione reale su desktop) | `corsidilaurea.uniroma1.it` | `sapienzafeed` |
| :--- | :---: | :---: |
| **Stack frontend** | Drupal 7 + Bootstrap + jQuery 2.2.4 + polyfill legacy | HTML5 statico + CSS puro + JS vanilla |
| **Richieste HTTP (Home corso Informatica)** | **46** richieste (11 CSS, 26 JS + iframe YouTube) | **8** richieste (2 CSS, 5 JS, 1 HTML, ~106 KB non compressi) |
| **Richieste HTTP (Pagina docente)** | **47** richieste | **7** richieste (2 CSS, 3 JS, HTML + `common.html`, ~82 KB) |
| **Ricerca in pagina** | Ricaricamento / navigazione multipagina | **Istantanea client-side** (con stemming singolare/plurale e ricerca docenti indipendente dall'ordine delle parole) |
| **Disponibilità durante manutenzioni Sapienza** | Non disponibile | **Disponibile** (mirror statico su CDN GitHub Pages) |

---

## Automazione e workflow di aggiornamento

L'aggiornamento del mirror e l'invio delle notifiche sono gestiti interamente tramite **GitHub Actions** da due workflow pianificati (entrambi eseguibili anche manualmente tramite `workflow_dispatch`):

| Workflow | File | Frequenza | Cosa aggiorna e notifica |
| :--- | :--- | :---: | :--- |
| **Update Course Pages** | [`.github/workflows/update-course-pages.yml`](.github/workflows/update-course-pages.yml) | **Ogni 10 minuti** (`*/10 * * * *`) | Esegue `scrape-course-pages.py` su tutti i 6 corsi configurati (IT e EN dove presente), aggiornando homepage, metadati, avvisi in evidenza e archivio avvisi, presentazione, obiettivi, sbocchi, orientamento, esperienze internazionali, organizzazione, qualità, iscrizione (`apply`), contatti, *Sapienza per te*, sottosezioni di *Frequentare* e lista docenti del corso. Rileva nuovi avvisi o modifiche tramite fingerprinting SHA-256 (`detect-course-announcement-updates.py`), effettua commit granulari e pubblica/aggiorna i messaggi deduplicati su `@SapienzaFeed`. |
| **Update Professor News** | [`.github/workflows/update-professor-news.yml`](.github/workflows/update-professor-news.yml) | **Ogni 10 minuti** (`*/10 * * * *`) | Sincronizza l'elenco dei docenti (`professors.json`) da `sapienzastudentsnetwork.github.io` senza rimuovere i docenti già tracciati (`scrape-professors.py`), poi esegue `scrape-professor-news.py` per aggiornare profilo, bacheca notizie, ricevimento, CV e tabella insegnamenti ottimizzata in `common.html` e nelle pagine `it`/`en`. Prima di notificare su Telegram, `should-notify-professor-news.py` verifica che siano cambiati effettivamente testi visibili o URL nella bacheca (ignorando semplici riformattazioni HTML o sparizioni temporanee del sito ufficiale) e allega il link al diff GitHub. |

> *Nota: le esecuzioni pianificate (`schedule`) di GitHub Actions possono occasionalmente subire lievi ritardi in base al carico dell'infrastruttura di GitHub.*
