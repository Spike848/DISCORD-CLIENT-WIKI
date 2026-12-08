# DISCORD CLIENT WIKI

L'elenco in italiano dei client di Discord, ufficiali e non, dei mod e degli strumenti per installarli: cosa sono, dove girano, in che linguaggio sono scritti e se sono ancora vivi.

> [!WARNING]
> Usare client non ufficiali o modificare l'app di Discord va contro i [Termini di servizio di Discord](https://discord.com/terms) e può portare alla sospensione dell'account. Scarica i programmi solo dai link ufficiali dei progetti: su GitHub circolano copie con nomi identici che contengono malware.

## Come leggere le tabelle

- **Stato**
  - 🟢 **Attivo**: aggiornato negli ultimi sei mesi.
  - 🟡 **Rallentato**: ultimo aggiornamento tra sei mesi e un anno fa.
  - 🔴 **Fermo**: nessun aggiornamento da oltre un anno.
  - 🗄️ **Archiviato**: chiuso dall'autore, il codice resta consultabile.
  - 🧪 **In sviluppo**: non ancora disponibile al pubblico.
  - ⚠️ **Sospetto**: ha i segni dello spam o del malware (copia di un progetto famoso da un account sconosciuto, descrizione da esca). Queste voci stanno in fondo alla loro tabella: il link serve a vederle, non scaricare niente.
- **Licenza**: quella dichiarata nel repository; "—" se manca.
- I dati sono aggiornati all'8 dicembre 2026.

## Indice

1. [Client ufficiali](#client-ufficiali)
2. [Mod del client desktop](#mod-del-client-desktop)
3. [Client desktop basati sul web](#client-desktop-basati-sul-web)
4. [Client desktop nativi](#client-desktop-nativi)
5. [Client da terminale](#client-da-terminale)
6. [Mod e client per smartphone](#mod-e-client-per-smartphone)
7. [Console, retro e dispositivi particolari](#console-retro-e-dispositivi-particolari)
8. [Client per account bot](#client-per-account-bot)
9. [Strumenti collegati](#strumenti-collegati)
10. [Plugin, temi e add-on](#plugin-temi-e-add-on)
11. [Selfbot](#selfbot)
12. [Librerie per selfbot](#librerie-per-selfbot)

## Client ufficiali

Le app distribuite da Discord stessa: sono il riferimento per tutti gli altri progetti di questa wiki.

| Nome | Piattaforme | Linguaggio | Licenza | Stato | Descrizione |
|---|---|---|---|---|---|
| [Discord (Stable)](https://discord.com/download) | Windows, macOS, Linux | JavaScript (Electron) | Proprietaria | 🟢 Attivo | L'app desktop standard, basata su Electron: la versione stabile che usa la maggior parte delle persone. |
| [Discord PTB](https://ptb.discord.com) | Windows, macOS, Linux | JavaScript (Electron) | Proprietaria | 🟢 Attivo | Public Test Build: riceve le novità qualche giorno prima di Stable; si installa accanto alla versione normale. |
| [Discord Canary](https://canary.discord.com) | Windows, macOS, Linux | JavaScript (Electron) | Proprietaria | 🟢 Attivo | Il canale più sperimentale: aggiornamenti quotidiani e funzioni in prova, a volte instabile. |
| [Discord Web](https://discord.com/app) | Browser | JavaScript | Proprietaria | 🟢 Attivo | La stessa interfaccia dell'app desktop, nel browser, senza installare niente. |
| [Discord per Android](https://play.google.com/store/apps/details?id=com.discord) | Android | React Native | Proprietaria | 🟢 Attivo | L'app ufficiale per telefoni e tablet Android. |
| [Discord per iOS](https://apps.apple.com/app/discord/id985746746) | iOS, iPadOS | React Native | Proprietaria | 🟢 Attivo | L'app ufficiale per iPhone e iPad. |
| [Discord su console](https://discord.com/download) | Xbox, PlayStation 5 | — | Proprietaria | 🟢 Attivo | Non un client completo: permette di entrare nei canali vocali di Discord dalla console. |
| [Discord Phoenix](https://discord.com) | Windows | Nativo | Proprietaria | 🧪 In sviluppo | Nuovo client desktop nativo di Discord, senza Electron. Esiste solo come build di sviluppo ad accesso riservato, distribuita dai server di Discord; non è ancora pubblico. |

## Mod del client desktop

Si installano dentro l'app ufficiale di Discord (o nella versione web) e la estendono con plugin e temi.

| Nome | Piattaforme | Linguaggio | Licenza | Stato | Descrizione |
|---|---|---|---|---|---|
| [Vencord](https://github.com/Vendicated/Vencord) | Windows, macOS, Linux, browser | TypeScript | GPL-3.0 | 🟢 Attivo | Il mod più diffuso: centinaia di plugin integrati, temi CSS, aggiornamenti frequenti. Funziona anche come estensione del browser. |
| [Equicord](https://github.com/Equicord/Equicord) | Windows, macOS, Linux, browser | TypeScript | GPL-3.0 | 🟢 Attivo | Fork di Vencord con molti plugin in più rispetto all'originale. |
| [Illegalcord](https://github.com/ImHisako/Illegalcord) | Windows, macOS, Linux | TypeScript | GPL-3.0 | 🟢 Attivo | Fork di Equicord e Vencord con oltre 300 plugin, orientato a privacy e libertà d'uso: messaggi cifrati (SecurecordOpossum), upload oltre i limiti tramite anon.li, audio stereo. |
| [Testcord](https://www.testcord.dev) | Windows, macOS, Linux | TypeScript | GPL-3.0 | 🟢 Attivo | Fork di Equicord e Vencord con il catalogo di plugin più grande: oltre 800, tra quelli di Vencord, di Equicord e i propri. Sorgente su git.testcord.dev. |
| [MaltCord](https://github.com/maltsoup/MaltCord) | Windows, macOS, Linux | TypeScript | GPL-3.0 | 🟢 Attivo | Fork di Testcord con plugin aggiuntivi. |
| [BetterDiscord](https://github.com/BetterDiscord/BetterDiscord) | Windows, macOS, Linux | TypeScript | Apache-2.0 | 🟢 Attivo | Storico mod con installer, negozio online di plugin e temi creati dalla community. |
| [replugged](https://github.com/replugged-org/replugged) | Windows, macOS, Linux | TypeScript | MIT | 🟢 Attivo | Successore di Powercord: mod leggero con plugin e temi installabili. |
| [moonlight](https://github.com/moonlight-mod/moonlight) | Windows, macOS, Linux, browser | TypeScript | LGPL-3.0 | 🟢 Attivo | Mod pensato per gli sviluppatori di estensioni, con strumenti per lavorare sul codice di Discord. |
| [shelter](https://github.com/uwu/shelter) | Windows, macOS, Linux, browser | TypeScript | CC0-1.0 | 🟢 Attivo | Mod minimale progettato per sopravvivere agli aggiornamenti di Discord; si può affiancare ad altri mod. |
| [Kittycord](https://github.com/KittyCord-Production/Kittycord) | Windows, macOS, Linux | TypeScript | GPL-3.0 | 🟢 Attivo | Mod con plugin e temi dallo stile "carino". |
| [OpenAsar](https://github.com/GooseMod/OpenAsar) | Windows, Linux | JavaScript | AGPL-3.0 | 🟢 Attivo | Rimpiazzo open source del file app.asar del client ufficiale: avvio più rapido, meno telemetria, più opzioni. |
| [powercord](https://github.com/powercord-org/powercord) | Windows, macOS, Linux | JavaScript | MIT | 🔴 Fermo | Mod storico con plugin e temi; sviluppo concluso, il testimone è passato a Replugged. |
| [GooseMod](https://github.com/GooseMod/GooseMod) | Windows, macOS, Linux, browser | JavaScript | MIT | 🗄️ Archiviato | Mod basato su un negozio di plugin; abbandonato. |
| [simple-discord-loader](https://github.com/intrnl/simple-discord-loader) | Windows, macOS, Linux | JavaScript | — | 🔴 Fermo | Caricatore minimale di script per il client desktop. |
| [Fcord](https://github.com/ellecrydansmesdm/Fcord) | Windows, macOS, Linux | — | GPL-3.0 | 🟢 Attivo | Mod del client desktop di Discord con molti plugin; il rilascio include installer Windows, pacchetti macOS e Linux ed estensioni per browser. |
| [Discordlate](https://github.com/Lorenzune/Discordlate) | Windows | JavaScript | — | 🟡 Rallentato | Iniettore indipendente per il client desktop ufficiale di Discord che aggiunge la traduzione bidirezionale dei messaggi tramite Google Translate. |
| [Daucord](https://github.com/realdausita/Daucord) | Windows, browser | TypeScript | GPL-3.0 | 🟢 Attivo | Mod leggera di Discord con 609 plugin, installer a un clic e aggiornamenti verificati con SHA-256. |
| [Vestra](https://github.com/deAYS/Vestra) | Windows | TypeScript | MIT | 🟢 Attivo | Mod desktop open source di Discord con API plugin, libreria di temi e gestore per Windows. |
| [Resocord](https://github.com/resocord/Resocord) | Windows | TypeScript | GPL-3.0 | 🟢 Attivo | Client Discord personalizzato per la comunità araba, interfaccia in arabo e inglese, con pannello audio avanzato; per Windows 10 e 11. |
| [Platinum](https://github.com/resocord/Platinum) | Windows | — | — | 🟢 Attivo | Edizione 'Platinum' di Resocord con pannello voce avanzato e aggiornamenti automatici; scarse informazioni nel repository. |
| [doiksub](https://github.com/ghxstprey/doiksub) | Windows, macOS, Linux, browser | TypeScript | GPL-3.0 | 🟢 Attivo | Fork di Vencord con una selezione di plugin, pacchetti di funzioni propri e plugin presi da Equicord; funziona anche nel browser. |
| [Mecord](https://github.com/menscho/Mecord) | Windows | TypeScript | — | 🟢 Attivo | Mod in Rust per l'app desktop di Discord su Windows con plugin, temi e negozio di plugin firmato; non ufficiale e contro i ToS. |
| [BetterDiscordApp](https://github.com/Jiiks/BetterDiscordApp) | Windows, macOS, Linux | JavaScript | MIT | 🗄️ Archiviato | Ramo storico e deprecato di BetterDiscord, la mod con plugin e temi per l'app desktop, poi proseguita altrove. |
| [EnhancedDiscord](https://github.com/joe27g/EnhancedDiscord) | Windows, macOS, Linux | JavaScript | MIT | 🗄️ Archiviato | Mod leggera per il client desktop con plugin e temi; il progetto è stato chiuso e archiviato. |
| [vizality](https://github.com/vizality/vizality) | Windows, macOS, Linux | JavaScript | GPL-3.0 | 🗄️ Archiviato | Mod per l'app desktop basata su Powercord, con plugin, temi e impostazioni integrate; archiviata dal 2023. |
| [Velocity](https://github.com/Velocity-Discord/Velocity) | Windows, macOS, Linux | JavaScript | MIT | 🗄️ Archiviato | Mod del client Discord per estenderne le funzioni con plugin e temi; progetto archiviato. |
| [aero](https://github.com/aero-mod/aero) | Windows, macOS, Linux | TypeScript | GPL-3.0 | 🗄️ Archiviato | Mod di nuova generazione per Discord pensata per utenti e sviluppatori di plugin; archiviata. |
| [dorpier](https://github.com/dorpier/dorpier) | Windows, macOS, Linux | JavaScript | MIT | 🔴 Fermo | Mod del client Discord basata su script, orientata all'esperienza degli sviluppatori; progetto incompiuto. |
| [Crycord](https://github.com/GeopJr/Crycord) | Windows, macOS, Linux | Crystal | BSD-2-Clause | 🗄️ Archiviato | Mod modulare del client Discord scritta in Crystal, con plugin e iniettore CSS; archiviata. |
| [Rikka](https://github.com/rikka-org/Rikka) | Windows, macOS, Linux | TypeScript | GPL-3.0 | 🗄️ Archiviato | Mod veloce ed estensibile con API per plugin, abbandonata dopo il passaggio di Discord da Babel a SWC. |
| [Plexcord](https://github.com/MutanPlex/Plexcord) | Windows, macOS, Linux | TypeScript | GPL-3.0 | 🟢 Attivo | Fork di Vencord con oltre 300 plugin integrati, temi personalizzati e funzioni per la privacy. |
| [Kernixcord](https://github.com/kanvekin/Kernixcord) | Windows, macOS, Linux | TypeScript | GPL-3.0 | 🟢 Attivo | Fork di Equicord con oltre cento plugin aggiuntivi per il client desktop. |
| [discord-plus](https://github.com/rossinskiy/discord-plus) | Windows, macOS, Linux | TypeScript | GPL-3.0 | 🟢 Attivo | Mod desktop basata su Vencord con plugin propri, profili e una sezione giochi; fork gratuito. |
| [Sernicord](https://github.com/Szmelc-INC/Sernicord) | Windows, macOS, Linux | TypeScript | GPL-3.0 | 🟢 Attivo | Fork di Vencord per sviluppatori, con profilo Discord isolato, sideloader universale e ricostruzione automatica dei plugin. |
| [LawyerCord](https://github.com/SenorLawyer/LawyerCord) | Windows, macOS, Linux | TypeScript | GPL-3.0 | 🟢 Attivo | Fork di ProtonnCord/Equicord rafforzato per la sicurezza, con ricerca locale ed esportazione di prove. |
| [evi](https://github.com/BleedDev/evi) | Windows | TypeScript | GPL-3.0 | 🟢 Attivo | Mod per Discord desktop con negozio unico di plugin e temi, installabile con un clic e resistente agli aggiornamenti. |
| [nebula](https://github.com/orange0730/nebula) | Windows, macOS, Linux | TypeScript | GPL-3.0 | 🟢 Attivo | Mod basata su Vencord con sfondi dinamici dal vivo e un'interfaccia desktop a più finestre libere. |
| [moggcord](https://github.com/moggcord/moggcord) | Windows, macOS, Linux | TypeScript | GPL-3.0 | 🟢 Attivo | Mod con plugin, temi e QuickCSS e interfaccia grafica, disponibile per desktop con versioni mobile e browser. |
| [hub](https://github.com/cloudcord-mod/hub) | Windows, macOS, Linux | TypeScript | — | 🟢 Attivo | Mod commerciale per il client ufficiale che personalizza profilo e aspetto; il repository ospita release e sorgenti condivisi. |
| [phoecord](https://github.com/Nanda070/phoecord) | Windows, Linux | Rust | GPL-3.0 | 🟢 Attivo | Caricatore di plugin e temi per il nuovo client nativo in Rust di Discord (Phoenix), compatibile anche con quello attuale. |
| [ashcord](https://github.com/Tjabooo/ashcord) | Windows, Linux | Rust | MIT | 🟢 Attivo | Plugin in stile Vencord per il client nativo in Rust di Discord (Phoenix) tramite proxy locale, funziona anche con il client attuale. |
| [Pandacord](https://github.com/anjofatiado/Pandacord) | Windows, Android | TypeScript | GPL-3.0 | 🟢 Attivo | Mod di Discord in portoghese con plugin esclusivi e un installatore per Android. |
| [xcord](https://github.com/morveuxfr/xcord) | Windows, macOS, Linux | TypeScript | GPL-3.0 | 🟢 Attivo | Mod del client Discord in francese con aggiornamento automatico, badge e strumenti integrati. |
| [Renuxcord](https://github.com/Renuxchan/Renuxcord) | Windows, macOS, Linux, Android | TypeScript | GPL-3.0 | 🟢 Attivo | Mod gratuita del client Discord con plugin, disponibile per desktop e Android. |
| [Vencord-Italiano](https://github.com/davidev3p0/Vencord-Italiano) | Windows | TypeScript | GPL-3.0 | 🟢 Attivo | Versione italiana di Vencord con aggiornamenti automatici e plugin personalizzati. |
| [MallCord](https://github.com/Sonnyasd/MallCord) | Windows, macOS, Linux | TypeScript | GPL-3.0 | 🟢 Attivo | Mod del client Discord derivata da Vencord e presentata come variante ancora più carina. |
| [nightcord-cleaned-source](https://github.com/luoxthedev/nightcord-cleaned-source) | Windows, macOS, Linux | TypeScript | GPL-3.0 | 🟢 Attivo | Sorgenti ripuliti di Nightcord, client Discord modificato con funzioni che l'originale non ha. |
| [veil](https://github.com/grngxd/veil) | Windows, macOS, Linux | TypeScript | — | 🔴 Fermo | Mod del client Discord basata su script, scritta in TypeScript. |
| [mdga](https://github.com/BxdiS/mdga) | Windows, macOS, Linux | TypeScript | GPL-3.0 | 🟢 Attivo | Mod del client Discord che rimuove le promozioni Nitro, le Quest, le pubblicità e i cosmetici a pagamento. |
| [yelm](https://github.com/adryd325/yelm) | Windows, macOS, Linux | JavaScript | — | 🗄️ Archiviato | Archivio di una mod privata del client Discord sviluppata attorno al 2017, descritta come patcher. |
| ⚠️ [Vencord](https://github.com/shellleechsalvage/Vencord) <sub>(shellleechsalvage)</sub> | Windows | — | GPL-3.0 | ⚠️ Sospetto | **Probabile spam o malware, non scaricare.** Ricarica di Vencord da account sconosciuto, con descrizione piena di parole chiave; origine non verificabile. |
| ⚠️ [BetterDiscord](https://github.com/betterdiscordbd/BetterDiscord) <sub>(betterdiscordbd)</sub> | Windows, macOS, Linux | TypeScript | MIT | ⚠️ Sospetto | **Probabile spam o malware, non scaricare.** Copia di BetterDiscord con descrizione da esca per download gratuiti e confronti con Vencord; origine dubbia. |
| ⚠️ [BetterDiscord](https://github.com/Shlo3796/BetterDiscord) <sub>(Shlo3796)</sub> | Windows | TypeScript | MIT | ⚠️ Sospetto | **Probabile spam o malware, non scaricare.** Copia di BetterDiscord pubblicata da un account sconosciuto, con download su un sito esterno e senza legame verificabile con il progetto originale. |

## Client desktop basati sul web

App separate dal client ufficiale che caricano però l'interfaccia web di Discord (Electron, Tauri o WebView), aggiungendo funzioni, mod integrati o meno consumi.

| Nome | Piattaforme | Linguaggio | Licenza | Stato | Descrizione |
|---|---|---|---|---|---|
| [Vesktop](https://github.com/Vencord/Vesktop) | Windows, macOS, Linux | TypeScript | GPL-3.0 | 🟢 Attivo | App con Vencord integrato, più leggera del client ufficiale e con condivisione schermo con audio su Linux. |
| [Equibop](https://github.com/Equicord/Equibop) | Windows, macOS, Linux | TypeScript | GPL-3.0 | 🟢 Attivo | La versione di Vesktop con Equicord integrato. |
| [Legcord](https://github.com/Legcord/Legcord) | Windows, macOS, Linux | TypeScript | OSL-3.0 | 🟢 Attivo | Client leggero e personalizzabile (ex ArmCord) con mod a scelta tra Vencord, Equicord e shelter. |
| [GoofCord](https://github.com/Milkshiift/GoofCord) | Windows, macOS, Linux | TypeScript | OSL-3.0 | 🟢 Attivo | Client attento alla privacy: blocca la telemetria, cifra i messaggi e integra mod. |
| [WebCord](https://github.com/SpacingBat3/WebCord) | Windows, macOS, Linux | TypeScript | MIT | 🟢 Attivo | Client Electron che non usa le API di Discord direttamente: incapsula il sito web con protezioni per la privacy. |
| [Dorion](https://github.com/SpikeHD/Dorion) | Windows, macOS, Linux | Rust | GPL-3.0 | 🟢 Attivo | Client Tauri leggerissimo (usa la WebView di sistema), con plugin e temi e supporto a Vencord e shelter. |
| [Flooed](https://github.com/SpikeHD/Flooed) | Windows, macOS, Linux | Rust | GPL-3.0 | 🔴 Fermo | Variante ancora più piccola di Dorion, con temi e plugin. |
| [EndcordDesktop](https://github.com/Endcord/EndcordDesktop) | Windows, macOS, Linux | TypeScript | GPL-3.0 | 🟢 Attivo | App desktop leggera del progetto Endcord. |
| [discordmaxxer](https://github.com/MaxxTopia/discordmaxxer) | Windows | TypeScript | GPL-3.0 | 🟢 Attivo | Client leggero pensato per chi gioca in modo competitivo. |
| [discord-sandboxed](https://github.com/khlam/discord-sandboxed) | Windows, Linux | JavaScript | GPL-3.0 | 🔴 Fermo | Client Electron con blocco della telemetria e push-to-talk isolato. |
| [discord-screenaudio](https://github.com/maltejur/discord-screenaudio) | Linux | C++ | — | 🗄️ Archiviato | Client creato per trasmettere lo schermo con l'audio su Linux, prima che altri lo supportassero. |
| [Voxa](https://github.com/voxa-org/Voxa) | macOS | Swift | WTFPL | 🗄️ Archiviato | Client per macOS in SwiftUI basato su WebKit. |
| [HaloCord](https://github.com/DavidHiFi/HaloCord) | Windows | TypeScript | GPL-3.0 | 🟢 Attivo | Client Discord per Windows basato su Electron, orientato alla voce stereo; ritirato e non più mantenuto, sostituito da plugin per Yapfast. |
| [MiniCord](https://github.com/OJddJO/MiniCord) | Windows | Python | — | 🔴 Fermo | Versione minimale di Discord basata sul client web, in Python, con installer per Windows. |
| [webcord](https://github.com/HotPizzaYT/webcord) | Web | HTML | — | 🔴 Fermo | Client web minimale per Discord che richiede solo un token e l'ID di un canale. |
| [Larpcord](https://github.com/aquaxs1/Larpcord) | Windows, Android, iOS | TypeScript | — | 🟢 Attivo | Client Discord open source con installer, APK e IPA che modifica localmente badge, aspetto Nitro e nome, visibili solo a chi lo usa. |
| [Vorion](https://github.com/Zexolver/Vorion) | Linux | Rust | GPL-3.0 | 🟢 Attivo | Fork di Dorion solo per Linux, con WebRTC incluso per supportare la voce. |
| [nixcord-discord](https://github.com/gulfashwrench/nixcord-discord) | — | Rust | Altra | 🟢 Attivo | Repository con file eterogenei (dll, py, rs, go) e senza README, con descrizione generica; origine poco chiara. |
| [dislite2](https://github.com/Storm99999/dislite2) | Windows | HTML | MIT | 🔴 Fermo | Client Discord leggero per Windows in C# con interfaccia HTML mostrata in una WebView; senza voce. |
| [LightWebCord](https://github.com/ehumanreal/LightWebCord) | Web | HTML | MIT | 🟡 Rallentato | Client web leggero in Node.js e Socket.io per chattare in canali scelti di un server senza accedere con un account Discord. |
| [WaveCord](https://github.com/ZickZenni/WaveCord) | Windows, macOS, Linux | TypeScript | MIT | 🗄️ Archiviato | Client desktop open source con gestione di plugin, orientato a privacy e personalizzazione; non aggiornato dal 2024. |
| [Bazinga](https://github.com/bliper2/Bazinga) | Windows, macOS, Linux | TypeScript | GPL-3.0 | 🟢 Attivo | Client desktop Electron con Equicord integrato, 25 plugin aggiuntivi e temi. |
| [Vessel](https://github.com/SauravSreejith/Vessel) | Linux | JavaScript | — | 🟢 Attivo | Wrapper Electron leggero per Discord su Linux, distribuito come AppImage. |
| [TwinCord](https://github.com/Peragami/TwinCord) | Windows | C# | — | 🟢 Attivo | Wrapper leggero di Discord per Windows (C#, WebView2) che permette di tenere due account aperti insieme. |
| [meoew.com](https://github.com/sqzass/meoew.com) | Windows, macOS, Linux | TypeScript | GPL-3.0 | 🟢 Attivo | Fork di Vesktop con il mod doiksub già installato al posto di Vencord; condivisione schermo con audio su Linux. |
| [Pingcord](https://github.com/Giveaways-plusplus/Pingcord) | Windows | JavaScript | — | 🔴 Fermo | Client locale per Windows che si installa con uno script; sviluppo interrotto. |
| [rustCord](https://github.com/ulughann/rustCord) | Windows | — | — | 🔴 Fermo | Piccolo client di circa 5 MB costruito con Pake e Tauri, dimostrativo e con poche funzioni. |
| [OrganicCord](https://github.com/aMathyzinn/OrganicCord) | Windows | TypeScript | GPL-3.0 | 🟢 Attivo | Client desktop leggero e multi-account in Tauri, Rust e React, con voce, presenza e notifiche. |
| [ventauri](https://github.com/lainsec/ventauri) | Windows, macOS, Linux | Rust | — | 🟡 Rallentato | Client desktop leggero in Tauri che inietta script e stili per integrare Vencord nell'app web. |
| [equicord-safari-userscript](https://github.com/mbovezov/equicord-safari-userscript) | macOS, iOS (Safari) | JavaScript | GPL-3.0 | 🟢 Attivo | Caricatore sperimentale tramite userscript che porta Equicord su Safari. |
| ⚠️ [discord-desktop-client](https://github.com/discord-desktop-client/discord-desktop-client) <sub>(discord-desktop-client)</sub> | Windows, Linux | TypeScript | MIT | ⚠️ Sospetto | **Probabile spam o malware, non scaricare.** Repository con descrizione da esca di download ("free open-source") che cita Vencord; origine poco chiara. |
| ⚠️ [Lightcord](https://github.com/thelightcord/Lightcord) <sub>(thelightcord)</sub> | Windows | — | GPL-3.0 | ⚠️ Sospetto | **Probabile spam o malware, non scaricare.** Repository che si presenta come Lightcord, client personalizzabile, ma è una ricarica recente di un progetto dismesso nel 2021: da verificare. |
| ⚠️ [Lightcord-FREE](https://github.com/outpunching/Lightcord-FREE) <sub>(outpunching)</sub> | Windows | — | — | ⚠️ Sospetto | **Probabile spam o malware, non scaricare.** Pagina che offre link di download di una presunta versione gratuita di Lightcord, progetto dismesso: da verificare. |

## Client desktop nativi

Riscrivono il client da zero, senza browser né interfaccia web: consumano molta meno memoria ma implementano solo una parte delle funzioni di Discord.

| Nome | Piattaforme | Linguaggio | Licenza | Stato | Descrizione |
|---|---|---|---|---|---|
| [BACKCORD](https://github.com/Spike848/BACKCORD) | Windows, Linux | Rust | Unlicense | 🟢 Attivo | Client nativo in Rust senza browser, "non regolamentato": si apre in 0,15 s e resta sotto i 120 MB di RAM anche in diretta. Chiamate, dirette in 1080p con codifica GPU, missioni automatiche, oltre 140 funzioni e plugin integrati, plugin personalizzati in Luau. |
| [abaddon](https://github.com/uowuo/abaddon) | Windows, macOS, Linux | C++ | GPL-3.0 | 🟢 Attivo | Client in C++ e GTK con supporto alle chiamate vocali. |
| [dissent](https://github.com/diamondburned/dissent) | Linux, Windows, macOS | Go | GPL-3.0 | 🟢 Attivo | Client nativo in Go e GTK4 (ex gtkcord4), integrato nel desktop GNOME. |
| [dm](https://github.com/DiscordMessenger/dm) | Windows (da Windows 95 in poi) | C++ | MIT | 🟢 Attivo | Client compatibile con Discord che funziona su trent'anni di versioni di Windows, anche su PC molto vecchi. |
| [Ripcord](https://cancel.fm/ripcord/) | Windows, macOS, Linux | C++ (Qt) | Proprietaria | 🟡 Rallentato | Client desktop per Slack e Discord a codice chiuso, molto leggero e con interfaccia densa a schede. |
| [RustCord](https://github.com/VRonGitHub/RustCord) | Windows, macOS, Linux | Rust | Altra | 🟢 Attivo | Client nativo e leggero scritto in Rust. |
| [yapfast](https://github.com/yapfast/yapfast) | Windows, macOS, Linux | Rust | GPL-3.0 | 🟢 Attivo | Client nativo in Rust senza browser, attorno ai 30 MB di RAM a riposo; supporta plugin. |
| [gravecord](https://github.com/LoreanXavier/gravecord) | Windows | Rust | GPL-3.0 | 🟢 Attivo | Client nativo in Rust basato su GPUI. |
| [project-phoenix](https://github.com/RoxasYTB/project-phoenix) | Windows | Rust | Apache-2.0 | 🟢 Attivo | "Discord Phoenix": client nativo e leggero scritto in Rust. |
| [Litecord](https://github.com/Ak4ai/Litecord) | Windows, Linux | Rust | MIT | 🟢 Attivo | Client nativo in Rust che punta a consumi minimi. |
| [MaiCord](https://github.com/maj113/MaiCord) | Windows, Linux | C++ | MPL-2.0 | 🟢 Attivo | Client nativo in C++23. |
| [naticord](https://github.com/Naticord/naticord) | Windows | C# | Apache-2.0 | 🟡 Rallentato | Client nativo per Windows in C#. |
| [Qtcord](https://github.com/mak448a/Qtcord) | Windows, macOS, Linux | Python | MIT | 🟢 Attivo | Client leggero in Python e Qt. |
| [accord](https://github.com/tealbathingsuit/accord) | macOS | Swift | Altra | 🔴 Fermo | Client nativo per Mac moderni scritto in Swift. |
| [wingcord](https://github.com/WingcordApp/wingcord) | macOS | Swift | GPL-3.0 | 🟢 Attivo | Client per Mac scritto in Swift. |
| [LemonCord](https://github.com/japandotorg/LemonCord) | Windows, macOS, Linux | Rust | MIT | 🟡 Rallentato | Client veloce e leggero in Rust. |
| [Rustcord](https://github.com/k-audric/Rustcord) | Windows, macOS, Linux | Rust | MIT | 🟢 Attivo | Client desktop nativo in Rust. |
| [oxidecord](https://github.com/s1099/oxidecord) | Windows, macOS, Linux | Rust | GPL-3.0 | 🟢 Attivo | Client nativo in Rust basato su GPUI. |
| [neucord](https://github.com/faetalize/neucord) | Windows, macOS, Linux | Rust | GPL-3.0 | 🟢 Attivo | Client nativo in Rust. |
| [Riscord](https://github.com/kokorodonguri/Riscord) | Windows, macOS, Linux | Rust | — | 🟢 Attivo | Client leggero in Rust con interfaccia in giapponese. |
| [C-Cord-Client](https://github.com/C-Cord/C-Cord-Client) | Windows, Linux | C | AGPL-3.0 | 🟢 Attivo | Client nativo scritto in C. |
| [silicord](https://github.com/mikketa/silicord) | Windows | C | MIT | 🟢 Attivo | Client nativo per Windows in C e assembly x64. |
| [astra-ds](https://github.com/Flaim92/astra-ds) | Windows, Linux | C | GPL-3.0 | 🟢 Attivo | Client in C da circa 3 MB di memoria (documentazione in russo). |
| [Minicord](https://github.com/thehatkid/Minicord) | Windows, Linux | C++ | MIT | 🔴 Fermo | Client minimale in C++. |
| [nebulon](https://github.com/Tech-Tac/nebulon) | Windows, macOS, Linux, Android | Dart | GPL-3.0 | 🟢 Attivo | Client nativo multipiattaforma in Dart (Flutter). |
| [bottyclient](https://github.com/TudbuT/bottyclient) | Windows, macOS, Linux | JavaScript | Altra | 🟡 Rallentato | Client snello che riduce il traffico di rete. |
| [unofficial-discord-client](https://github.com/Coding-Bunker/unofficial-discord-client) | Windows, Linux | C++ | MIT | 🔴 Fermo | Client in C++ e Qt. |
| [Raven](https://github.com/liz3/Raven) | Windows, macOS, Linux | Kotlin | GPL-2.0 | 🔴 Fermo | Client libero scritto in Kotlin. |
| [mirdorph](https://github.com/ranchester2/mirdorph) | Linux | Python | GPL-3.0 | 🔴 Fermo | Client GTK per GNOME, scritto in Python. |
| [concord](https://github.com/volatide/concord) | Windows, macOS, Linux | Python | GPL-3.0 | 🔴 Fermo | Client in Qt5 rimasto in fase iniziale. |
| [gtkcord3](https://github.com/diamondburned/gtkcord3) | Linux | Go | GPL-3.0 | 🗄️ Archiviato | Predecessore di Dissent, in GTK3. |
| [Fast-Discord](https://github.com/EnyoYoen/Fast-Discord) | Windows, Linux | C++ | MIT | 🗄️ Archiviato | Client in C++ e Qt. |
| [Quarrel](https://github.com/WindowsAppCommunity/Quarrel) | Windows, Xbox | C# | Apache-2.0 | 🗄️ Archiviato | Client UWP per Windows 10 e Xbox, con chiamate vocali. |
| [Venture](https://github.com/ZyrenthDevelopment/Venture) | Windows | JavaScript | GPL-3.0 | 🗄️ Archiviato | Client orientato a velocità e leggerezza. |
| [micro-discord](https://github.com/soukouki/micro-discord) | Windows, macOS, Linux | Ruby | MIT | 🗄️ Archiviato | Client semplice in Ruby. |
| [Pesterchum-Discord](https://github.com/henry232323/Pesterchum-Discord) | Windows, macOS, Linux | Python | MIT | 🗄️ Archiviato | Client che imita l'aspetto di Pesterchum, la chat di Homestuck. |
| [Client](https://github.com/FlickerTeam/Client) | Web | TypeScript | GPL-3.0 | 🗄️ Archiviato | Client Discord di terze parti, archiviato perché spostato su un altro server Git. |
| [DiscordMorph](https://github.com/trungnt2910/DiscordMorph) | Windows, macOS, Linux | C# | Altra | 🔴 Fermo | Client Discord minimale in C# pensato per le esigenze di più account alternativi. |
| [walter-client](https://github.com/harhahrahrahr/walter-client) | Web | HTML | — | 🗄️ Archiviato | Client Discord scritto da zero in HTML, CSS e JavaScript; archiviato. |
| [Discord-Base-Client](https://github.com/rpie/Discord-Base-Client) | Web | JavaScript | MIT | 🔴 Fermo | Semplice client base per Discord scritto in JavaScript. |
| [cordux](https://github.com/frolleks/cordux) | Web | TypeScript | BSD-3-Clause | 🗄️ Archiviato | Client Discord di terze parti che reimplementa l'API di Discord; archiviato. |
| [Fshcord](https://github.com/fsh-org/Fshcord) | Web | JavaScript | MIT | 🟢 Attivo | Client Discord alternativo, aperto e leggero. |
| [fbdc](https://github.com/nakidai/fbdc) | Linux | Python | BSD-2-Clause | 🔴 Fermo | Client Discord basato sul filesystem, scritto in Python. |
| [Ferrocord](https://github.com/LB45440078L/Ferrocord) | Windows, macOS, Linux | Rust | BSD-3-Clause | 🟢 Attivo | Client Discord veloce in Rust con interfaccia nativa egui, voce, video e plugin Luau; rilasci per Windows, macOS e Linux. |
| [bardo](https://github.com/luchoov/bardo) | Windows | Rust | MIT | 🟢 Attivo | Client Discord leggero solo vocale per il gaming, in Rust con Slint. |
| [DragCord](https://github.com/Fawzyy34/DragCord) | Windows | Rust | GPL-3.0 | 🟢 Attivo | Client Discord nativo e leggero per Windows con chat, voce e Go Live, in Rust con Iced. |
| [ReCore](https://github.com/leriart/ReCore) | Windows, macOS, Linux | Rust | GPL-3.0 | 🟢 Attivo | Client Discord nativo con aspetto da terminale e lettore di temi CSS di Discord. |
| [Aerocord](https://github.com/mohamedtechturf/Aerocord) | Windows | C# | GPL-3.0 | 🟢 Attivo | Client di terze parti per Windows in .NET/WinForms con aspetto da MSN Messenger classico; usa il token dell'account personale. |
| [drift](https://github.com/Denizwsa/drift) | Windows, macOS, Linux | Rust | GPL-3.0 | 🟢 Attivo | Client Discord nativo in Rust, ancora in fase di test e non utilizzabile. |
| [Turbulence](https://github.com/TurbulenceDev/Turbulence) | Windows, macOS, Linux | C# | GPL-3.0 | 🔴 Fermo | Client Discord alternativo scritto in C#. |
| [AscendCord](https://github.com/Cxsmo-ai/AscendCord) | Windows, macOS, Linux | Rust | Apache-2.0 | 🟢 Attivo | Client Discord nativo in Rust con voce stereo, basso uso di memoria e supporto ai temi Vencord e BetterDiscord. |
| [rustcord](https://github.com/discordrust/rustcord) | Windows, macOS, Linux | Rust | MIT | 🟢 Attivo | Client Discord nativo e leggero in Rust con egui, senza Electron. |
| [Buzzcord](https://github.com/mtits/Buzzcord) | Windows, macOS | C# | MIT | 🟢 Attivo | Messenger di vecchio stile per Discord con lista amici, finestre di chat, BUZZ e più account. |
| [emerald](https://github.com/KingTimer12/emerald) | Windows, macOS | Rust | — | 🟢 Attivo | Client Discord nativo per macOS e Windows scritto in Rust con gpui; può causare il ban dell'account. |
| [discord-nova](https://github.com/Cavanshirpro/discord-nova) | Windows, macOS, Linux | C++ | GPL-3.0 | 🟢 Attivo | Client Discord nativo in C++20 con interfaccia Qt e TUI FTXUI, basato su discord.cpp-self. |
| [lothocord](https://github.com/drtheodor/lothocord) | Windows, macOS, Linux | GDScript | — | 🟢 Attivo | App Discord realizzata con il motore Godot. |
| [Discore](https://github.com/YousefMohiey/Discore) | Windows | Rust | Apache-2.0 | 🟢 Attivo | Client Discord nativo e leggero per Windows con voce, Go Live, temi ed estensioni. |
| [strife](https://github.com/Gami13/strife) | Windows, macOS, Linux | TypeScript | — | 🟢 Attivo | Client Discord sperimentale e personalizzabile realizzato con Tauri, Rust e SolidJS. |
| [discord-client](https://github.com/CHEAPFISS/discord-client) | Linux | Rust | MIT | 🟢 Attivo | Client Discord leggero per Linux in Rust e Tauri, sperimentale e scritto con aiuto dell'IA. |
| [Lil-Disc](https://github.com/vomitselfie/Lil-Disc) | Linux, Windows, macOS | Go | GPL-3.0 | 🟢 Attivo | Client Discord nativo con interfaccia GTK4 e libadwaita, derivato da Dissent, senza Electron. |
| [discidium](https://github.com/ominit/discidium) | Linux, Windows, macOS | Nix | Apache-2.0 | 🟢 Attivo | Client Discord scritto in Rust, basato su un sistema di plugin. |
| [astra-ds-en](https://github.com/Flaim92/astra-ds-en) | Windows, Linux, macOS | C | GPL-3.0 | 🟢 Attivo | Client Discord scritto in C, molto leggero (circa 3 MB di RAM a riposo), con voce cifrata E2EE, thread e forum; macOS non testato. |
| [rustcord](https://github.com/111citex/rustcord) | Windows, macOS, Linux | Rust | GPL-3.0 | 🟢 Attivo | Client Discord non ufficiale nativo in Rust con GPUI; progetto educativo che avverte del rischio per l'account. |
| [Litecord](https://github.com/ganddtn40/Litecord) | Windows, Linux | Rust | GPL-3.0 | 🟢 Attivo | Client Discord nativo in Rust con Slint e Skia, senza motore browser, con voce, video e condivisione schermo. |
| [VibeCord](https://github.com/NullPointerGang/VibeCord) | macOS | Swift | — | 🗄️ Archiviato | Client Discord in Swift per macOS; archiviato, il README spiega perché un client nativo è un vicolo cieco. |
| [NativeCord](https://github.com/gnustella-lab/NativeCord) | Windows | C++ | — | 🗄️ Archiviato | Client Discord nativo Win32 in C++17 ricostruito dalla build ufficiale 1.0.9262, senza Electron; repository archiviato. |
| [discord-native](https://github.com/turin-dev/discord-native) | Windows | Dart | MIT | 🟢 Attivo | Client Discord nativo non ufficiale per Windows realizzato con Flutter, con voce v8, DAVE e WebRTC. |
| [giskord](https://github.com/jogramming/giskord) | Linux | Go | — | 🔴 Fermo | Client GTK molto semplice, scritto per divertimento; funziona anche con account bot. |
| [waicord](https://github.com/va1dy/waicord) | Windows, macOS, Linux | TypeScript | MIT | 🟢 Attivo | Client alternativo in Rust e Tauri: usa la WebView di sistema invece di Electron, avvio rapido e pochi MB. |
| [Dislite](https://github.com/git-psi/Dislite) | Windows, Linux | TypeScript | MIT | 🟢 Attivo | Client Discord leggero basato su Tauri e SolidJS che parla direttamente con Discord, con voce nativa e avvio rapido. |
| [discord-qt](https://github.com/ruslang02/discord-qt) | Windows, macOS, Linux | TypeScript | GPL-3.0 | 🔴 Fermo | Client desktop con interfaccia nativa Qt tramite NodeGui, molto più leggero di quello Electron ufficiale. |
| [acheron](https://github.com/ouwou/acheron) | Windows, Linux, macOS | C++ | GPL-3.0 | 🟢 Attivo | Client alternativo in C++ con Qt 6 e supporto vocale, pensato per consumare poca memoria e girare anche su Windows 7. |
| [Cressida](https://github.com/Ly-sec/Cressida) | Windows, Linux | C++ | MIT | 🟢 Attivo | Client Discord nativo scritto in C++, con avvisi sui rischi di blocco dell'account. |
| [kind](https://github.com/txtsd/kind) | Windows, macOS, Linux | C++ | GPL-3.0 | 🟡 Rallentato | Client multipiattaforma non ufficiale in C++23 e Qt6 che parla direttamente con Discord, senza Electron. |
| [Swiftcord](https://github.com/SwiftcordApp/Swiftcord) | macOS, iPadOS | — | — | 🟢 Attivo | Client Discord completamente nativo per macOS scritto in SwiftUI. |
| [SakuraCord](https://github.com/SakuraCordApp/SakuraCord) | macOS | Swift | GPL-3.0 | 🟢 Attivo | Client Discord nativo per macOS scritto in Swift e SwiftUI, con DMG scaricabile. |
| [SwiftyCord](https://github.com/zaderenko/SwiftyCord) | macOS | — | MIT | 🟡 Rallentato | Client nativo per macOS basato su Swiftcord, con modulo proxy Socks5 integrato e architettura rivista. |
| [flucord](https://github.com/redstone-md/flucord) | Windows, Linux, macOS | Dart | — | 🟢 Attivo | Client desktop nativo sperimentale costruito con Flutter, senza Electron né browser incorporato. |
| [QDiscord](https://github.com/Gaztin/QDiscord) | Windows, Linux | C++ | MIT | 🗄️ Archiviato | Interfaccia a Discord in C++ con il toolkit Qt; progetto archiviato. |
| [KindDiscord](https://github.com/nillerusr/KindDiscord) | Linux, Windows | C++ | — | 🔴 Fermo | Client alternativo di Discord scritto in C++ con Qt. |
| [DiscordWPF](https://github.com/WamWooWam/DiscordWPF) | Windows | C# | — | 🔴 Fermo | Client Discord in C# con WPF, del 2018 e non più sviluppato. |
| [DisCpp](https://github.com/SeungheonOh/DisCpp) | Linux | C++ | MIT | 🗄️ Archiviato | Client in C++ pensato per l'uso da sola tastiera, senza mouse; archiviato e incompleto. |
| [Lampcord](https://github.com/l6t9/Lampcord) | Android, iOS, Windows, macOS, Linux | Kotlin | GPL-3.0 | 🟢 Attivo | Client leggero in Kotlin Multiplatform con Material 3 per Android, iOS e desktop, in beta. |
| [concord](https://github.com/darrylmorley/concord) | macOS | Swift | GPL-3.0 | 🟢 Attivo | Client discreto per la barra dei menu di macOS: Discord gira nascosto come servizio in background. |
| ⚠️ [RustCord](https://github.com/RustCord-desktop/RustCord) <sub>(RustCord-desktop)</sub> | Windows, macOS, Linux | Rust | Altra | ⚠️ Sospetto | **Probabile spam o malware, non scaricare.** Presunto client Rust per Windows, Linux e macOS; il repository distribuisce un archivio 7z e ha descrizione orientata al download, tipica dello SEO-spam. |
| ⚠️ [yapfast](https://github.com/Aspirationpneumoniadesertwillow707/yapfast) <sub>(Aspirationpneumoniadesertwillow707)</sub> | — | — | Altra | ⚠️ Sospetto | **Probabile spam o malware, non scaricare.** Repository senza codice dichiarato che copia la descrizione di un client Rust e usa tag estranei, tipici dello SEO-spam. |

## Client da terminale

Discord dentro il terminale, con interfaccia testuale (TUI) usabile da tastiera.

| Nome | Piattaforme | Linguaggio | Licenza | Stato | Descrizione |
|---|---|---|---|---|---|
| [discordo](https://github.com/ayn2op/discordo) | Windows, macOS, Linux | Go | GPL-3.0 | 🟢 Attivo | Il client da terminale più diffuso: leggero, sicuro e ricco di funzioni. |
| [endcord](https://github.com/sparklost/endcord) | Windows, macOS, Linux | Python | Altra | 🟢 Attivo | Client da terminale con moltissime funzioni, anche immagini e chiamate. |
| [concord](https://github.com/chojs23/concord) | Windows, macOS, Linux | Rust | Altra | 🟢 Attivo | Client da terminale ricco di funzioni, scritto in Rust. |
| [uncord](https://github.com/owainxyz/uncord) | Linux, macOS | Python | MIT | 🟢 Attivo | Client da terminale con chiamate vocali e video e immagini nel testo. |
| [crcophony](https://github.com/freyamade/crcophony) | Linux, macOS | Crystal | MIT | 🔴 Fermo | Client da terminale veloce, scritto in Crystal. |
| [linecord](https://github.com/sababot/linecord) | Windows, macOS, Linux | Python | — | 🔴 Fermo | Client a riga di comando essenziale. |
| [cordless](https://github.com/Bios-Marcel/cordless) | Windows, macOS, Linux | Go | BSD-3-Clause | 🗄️ Archiviato | Storico client da terminale in Go; chiuso dall'autore. |
| [ToastCord](https://github.com/lhitori/ToastCord) | Windows, macOS, Linux | Python | — | 🗄️ Archiviato | Interfaccia testuale per Discord, dismessa. |
| [discord-curses](https://github.com/RX14/discord-curses) | Linux, macOS | TypeScript | — | 🔴 Fermo | Uno dei primi client da terminale, abbandonato. |
| [DiscordCLI](https://github.com/Derpius/DiscordCLI) | Linux, macOS | Python | — | 🔴 Fermo | Interfaccia a riga di comando (urwid) per controllare un bot Discord; non compatibile con Windows. |
| [Nvicord-ui](https://github.com/Euro20179/Nvicord-ui) | Neovim (Windows, macOS, Linux) | Lua | — | 🔴 Fermo | Interfaccia per Neovim del client Discord Nvicord, scritta in Lua. |
| [Relief](https://github.com/cockier/Relief) | Windows, macOS, Linux | Go | — | 🟢 Attivo | Self-client per Discord scritto in Go e controllato da comandi, che usa un account utente. |
| [discord-shell](https://github.com/johan-perso/discord-shell) | Windows, macOS, Linux | JavaScript | MIT | 🔴 Fermo | Shell per Discord che supporta account utente. |
| [discore](https://github.com/junhg0211/discore) | Windows, macOS, Linux | JavaScript | — | 🟡 Rallentato | Client Discord con interfaccia testuale (TUI). |
| [Distord](https://github.com/Tamino1230/Distord) | Windows, macOS, Linux | Python | MIT | 🟢 Attivo | Applicazione Python che porta un client Discord nel terminale. |
| [Echo-Client](https://github.com/brianwalczak/Echo-Client) | Windows, macOS, Linux | JavaScript | Apache-2.0 | 🟡 Rallentato | Client da console per usare Discord: invia e legge messaggi, scarica immagini. |
| [CLICord](https://github.com/placeholder2703/CLICord) | Multipiattaforma (Python) | Python | — | 🟡 Rallentato | Client Discord da riga di comando molto semplice in Python, in sviluppo iniziale e realizzato con aiuto dell'IA. |
| [DiscordCLI](https://github.com/batuafk/DiscordCLI) | Multipiattaforma (Python) | Python | MIT | 🔴 Fermo | Strumento a riga di comando in Python che usa l'API v10 e un token; descrizione quasi assente. |
| [lowcord](https://github.com/shahaklt/lowcord) | Windows | Go | MIT | 🟢 Attivo | Client Discord solo testuale in Go, leggero (circa 8 MB di RAM), con eseguibile unico e gateway scritto a mano. |
| [vimcord](https://github.com/YetAnotherMechanicusEnjoyer/vimcord) | Linux, macOS, Windows | Rust | MIT | 🟢 Attivo | Client Discord con interfaccia testuale scritto in Rust. |
| [clicord](https://github.com/efekirbas/clicord) | Windows, macOS, Linux | JavaScript | MIT | 🟢 Attivo | Interfaccia da terminale per chattare su Discord, che rileva gli account dai client installati. |
| [dickord](https://github.com/Himatric/dickord) | Windows, macOS, Linux | JavaScript | — | 🔴 Fermo | Interfaccia testuale sperimentale per Discord in Node.js, nata per gioco. |
| [DisCli](https://github.com/wynwxst/DisCli) | Windows, Linux, macOS | Go | MIT | 🔴 Fermo | Client Discord da terminale in Go, derivato da cordless. |
| [discordcli](https://github.com/feelfreelinux/discordcli) | Windows, Linux, macOS | Go | — | 🔴 Fermo | Semplice client Discord da riga di comando scritto in Go; fermo dal 2018. |
| [discord_cli](https://github.com/quangdang46/discord_cli) | Windows, macOS, Linux | Rust | — | 🟢 Attivo | CLI in Rust con server MCP che usa il proprio account per leggere, inviare e cercare messaggi dal terminale. |
| [discord-cli](https://github.com/virat-mankali/discord-cli) | Windows, macOS, Linux | Go | MIT | 🟡 Rallentato | CLI in Go con server MCP per sincronizzare, cercare e inviare messaggi Discord dal terminale. |

## Mod e client per smartphone

Modifiche all'app ufficiale per Android e iOS, e client alternativi per dispositivi mobili.

| Nome | Piattaforme | Linguaggio | Licenza | Stato | Descrizione |
|---|---|---|---|---|---|
| [Aliucord](https://github.com/Aliucord/Aliucord) | Android | Kotlin | OSL-3.0 | 🟢 Attivo | Mod storico dell'app Android, con plugin e temi; si installa con Aliucord Manager. |
| [Manager](https://github.com/Aliucord/Manager) | Android | Kotlin | OSL-3.0 | 🟢 Attivo | Installatore ufficiale di Aliucord. |
| [revenge-bundle](https://github.com/revenge-mod/revenge-bundle) | Android, iOS | TypeScript | BSD-3-Clause | 🟢 Attivo | Mod per l'app mobile (React Native) con plugin e temi; erede di Vendetta. |
| [Kettu](https://github.com/C0C0B01/Kettu) | Android, iOS | TypeScript | BSD-3-Clause | 🟢 Attivo | Prosegue il lavoro di Bunny; il sorgente principale è su Codeberg. |
| [unbound](https://github.com/marioparaschiv/unbound) | Android, iOS | TypeScript | GPL-3.0 | 🟢 Attivo | Mod multipiattaforma per l'app mobile, puntato su controllo e stabilità. |
| [Vendroid](https://github.com/Vencord/Vendroid) | Android | Java | GPL-3.0 | 🟢 Attivo | App Android che carica Discord web con Vencord integrato. |
| [japatch](https://github.com/JAPofc/japatch) | Android | Kotlin | GPL-3.0 | 🟢 Attivo | Insieme di patch per funzioni e privacy sull'app Android. |
| [Bunny](https://github.com/bunny-mod/Bunny) | Android, iOS | TypeScript | BSD-3-Clause | 🗄️ Archiviato | Mod per l'app mobile, ora archiviato (continua in Kettu). |
| [Vendetta](https://github.com/vendetta-mod/Vendetta) | Android, iOS | TypeScript | BSD-3-Clause | 🗄️ Archiviato | Mod pioniere per l'app mobile in React Native; archiviato. |
| [enmity](https://github.com/enmity-mod/enmity) | iOS | TypeScript | GPL-3.0 | 🗄️ Archiviato | Mod per iOS con addon; archiviato. |
| [OpenCord](https://github.com/MateriiApps/OpenCord) | Android | Kotlin | GPL-3.0 | 🗄️ Archiviato | Client Android open source in Material You; archiviato. |
| [Stossycord](https://github.com/Stossycord/Stossycord) | iOS, iPadOS, macOS | Swift | GPL-3.0 | 🟢 Attivo | Client personalizzato per iPhone, iPad e Mac. |
| [endcord-mobile](https://github.com/Endcord/endcord-mobile) | Android, iOS | TypeScript | OSL-3.0 | 🟢 Attivo | Versione mobile del progetto Endcord. |
| [isocord](https://github.com/PalmDevs/isocord) | Android, iOS | TypeScript | Altra | 🟢 Attivo | Ricostruzione libera dell'app mobile in React Native. |
| [Discord-WearOS](https://github.com/Zaffox/Discord-WearOS) | Wear OS | Kotlin | GPL-3.0 | 🟢 Attivo | Client per smartwatch Wear OS. |
| [Discofi-Android](https://github.com/gtrxAC/Discofi-Android) | Android 4.x e precedenti | Java | MIT | 🟢 Attivo | Client Discord per vecchi dispositivi Android sotto la versione 5.0, versione Android di Discofi. |
| [valenced](https://github.com/Valenced/valenced) | Android, iOS | TypeScript | GPL-3.0 | 🟢 Attivo | Modifica del client mobile di Discord con plugin, tra le più recenti nel monorepo. |
| [astral](https://github.com/astral-app/astral) | Android, iOS | Rust | AGPL-3.0 | 🟢 Attivo | Mod nativa per Discord su iOS e Android con plugin Lua, temi e pacchetti di icone ed emoji. |
| [Distra](https://github.com/OMetaVR/Distra) | iOS | TypeScript | GPL-3.0 | 🟢 Attivo | Mod per Discord su iOS che esegue plugin Vendetta, Bunny, Enmity e Aliucord, con temi e icone. |
| [wintry](https://github.com/amsryq/wintry) | Android, iOS | TypeScript | GPL-3.0 | 🟡 Rallentato | Mod sperimentale di Discord pensata per semplicità e integrazione fluida; sviluppo sporadico. |
| [revenge-bundle-next](https://github.com/revenge-mod/revenge-bundle-next) | Android | TypeScript | GPL-3.0 | 🗄️ Archiviato | Bundle di sviluppo della mod Revenge per Discord Android, leggera e orientata agli sviluppatori; archiviato. |
| [AliucordRN](https://github.com/Aliucord/AliucordRN) | Android | TypeScript | OSL-3.0 | 🗄️ Archiviato | Riscrittura di Aliucord per la nuova app Discord in React Native; incompleta e archiviata. |
| [poc](https://github.com/pyoncord/poc) | Android, iOS | TypeScript | BSD-3-Clause | 🗄️ Archiviato | Prova di concetto di mod mobile con caricamento lento dei moduli Metro; interrotta. |
| [Bettercord-Patches](https://github.com/Kevz-ozz/Bettercord-Patches) | Android | Kotlin | GPL-3.0 | 🟢 Attivo | Raccolta di 170 patch offline per Discord su Android, da applicare con Morphe Manager. |
| [discord-experiments-android](https://github.com/JRoy/discord-experiments-android) | Android | Java | Apache-2.0 | 🔴 Fermo | Patcher automatico dell'app Discord Android che abilita funzioni riservate ai dipendenti, come gli esperimenti. |
| ⚠️ [Voidcord-Apk](https://github.com/B-loom/Voidcord-Apk) <sub>(B-loom)</sub> | Android | — | — | ⚠️ Sospetto | **Probabile spam o malware, non scaricare.** Versione Android di Voidcord, client per account utente e bot con livello Vencord; il repository non ha descrizione utile. |

## Console, retro e dispositivi particolari

Client per hardware su cui Discord non esiste.

| Nome | Piattaforme | Linguaggio | Licenza | Stato | Descrizione |
|---|---|---|---|---|---|
| [TriCord](https://github.com/2b-zipper/TriCord) | Nintendo 3DS | C++ | GPL-3.0 | 🟢 Attivo | Client per Nintendo 3DS. |
| [Unofficial-Discord-3DS-Client](https://github.com/yourWaifu/Unofficial-Discord-3DS-Client) | Nintendo 3DS | C++ | MIT | 🔴 Fermo | Client semplice per 3DS, pensato anche come esempio. |
| [NXCord](https://github.com/Grarak/NXCord) | Nintendo Switch | C++ | MIT | 🔴 Fermo | Client non ufficiale per Nintendo Switch. |
| [switchcord](https://github.com/vbe0201/switchcord) | Nintendo Switch | CMake | GPL-3.0 | 🗄️ Archiviato | Client per Switch rimasto incompleto. |
| [bbcord](https://github.com/michioxd/bbcord) | BlackBerry 10 | C++ | GPL-3.0 | 🗄️ Archiviato | Client per i BlackBerry con sistema QNX. |
| [Steamcord](https://github.com/Necrosiak/Steamcord) | Steam Deck, Linux | Python | Altra | 🟢 Attivo | Chat vocale, messaggi diretti e condivisione schermo dentro la modalità gioco di Steam. |
| [discordcc](https://github.com/MCJack123/discordcc) | ComputerCraft (Minecraft) | Lua | — | 🗄️ Archiviato | Client Discord per ComputerCraft, il computer di Minecraft; abbandonato. |
| [Discord-For-The-Nintendo-Wii-U](https://github.com/Cuppaxx/Discord-For-The-Nintendo-Wii-U) | Nintendo Wii U | C | GPL-3.0 | 🟢 Attivo | Client Discord nativo homebrew per Wii U (Aroma) con chat vocale, fotocamera, Go Live ed emoji. |
| [Lyracord](https://github.com/lambdawesta/Lyracord) | Windows 10 Mobile, Windows 10/11 | C# | MIT | 🟢 Attivo | Client non ufficiale per Windows Phone derivato da Unicord, con voce cifrata, videochiamate e condivisione schermo. |
| [discord-j2me](https://github.com/gtrxAC/discord-j2me) | Java ME (MIDP 1.0/2.0), Symbian, Android | Java | MIT | 🟢 Attivo | Client Discord per telefoni Java ME datati; non più sviluppato in favore di Discofi. |
| [Discofi](https://github.com/gtrxAC/Discofi) | Java ME (Nokia, Sony Ericsson) | Java | MIT | 🟢 Attivo | Nuovo client Discord per telefoni Java Nokia e Sony Ericsson, erede di Discord J2ME. |
| [discord-symbian](https://github.com/ruslang02/discord-symbian) | Symbian^3 | TypeScript | GPL-3.0 | 🔴 Fermo | Client Discord per dispositivi Symbian^3 in Qt/QML, che richiede un proxy esterno. |

## Client per account bot

Permettono di usare un account bot come se fosse un utente, da app o pannello web.

| Nome | Piattaforme | Linguaggio | Licenza | Stato | Descrizione |
|---|---|---|---|---|---|
| [DiscordBotClient](https://github.com/aiko-chan-ai/DiscordBotClient) | Windows, macOS, Linux | TypeScript | GPL-3.0 | 🟢 Attivo | Versione modificata di Discord che accetta il login con token di bot e supporta Vencord. |
| [discord-bot-client](https://github.com/samuelscheit/discord-bot-client) | Windows, macOS, Linux | HTML | — | 🗄️ Archiviato | Predecessore del precedente; archiviato. |
| [BetterDiscordPanel](https://github.com/SanjaySunil/BetterDiscordPanel) | Web (self-hosted) | JavaScript | GPL-3.0 | 🔴 Fermo | Pannello self-hosted per scrivere e gestire tramite il proprio bot. |
| [BotClienty](https://github.com/aMathyzinn/BotClienty) | Web | TypeScript | GPL-3.0 | 🟡 Rallentato | Client web moderno per account bot. |
| [bot-client](https://github.com/Uncover-it/bot-client) | Web | TypeScript | MIT | 🟢 Attivo | Interfaccia web per usare un bot. |
| [discord4bot](https://github.com/nedius/discord4bot) | Web | JavaScript | MIT | 🔴 Fermo | Client per account bot. |
| [DisPanel](https://github.com/UCreations/DisPanel) | Web | TypeScript | — | 🟡 Rallentato | Pannello web per gestire il proprio bot Discord: statistiche, messaggi, gestione dei server e log. |
| [SpyAgent-DiscordBotClient](https://github.com/progame1201/SpyAgent-DiscordBotClient) | Windows, macOS, Linux | Python | MIT | 🟢 Attivo | Applicazione console in Python che funge da client per un bot Discord. |
| [discord-bot-client](https://github.com/sh4den/discord-bot-client) | Windows, macOS, Linux | TypeScript | MIT | 🟢 Attivo | Client per bot Discord che permette di usare il bot tramite una shell. |
| [Voidcord](https://github.com/B-loom/Voidcord) | Windows | TypeScript | GPL-3.0 | 🟢 Attivo | Client desktop che riunisce account utente e bot Discord in un'unica app, con una finestra per account; scritto con l'aiuto dell'IA, contro i ToS. |
| [discord-bot-control-panel](https://github.com/OrbitPulseShelter/discord-bot-control-panel) | Web | Rust | Altra | 🟢 Attivo | Pannello web per configurare moduli, monitorare i server e gestire un bot Discord. |
| [diggie](https://github.com/oxydien/diggie) | Windows, Linux | Vue | MIT | 🔴 Fermo | Client grafico basato su Tauri per usare account bot di Discord. |
| [discord-bot-client-web](https://github.com/B-loom/discord-bot-client-web) | Web | JavaScript | MIT | 🟢 Attivo | Client web per usare un account bot, con connessione al Gateway tramite token, senza server né estensioni. |
| [relay-desk](https://github.com/rizamohamedt/relay-desk) | Web | JavaScript | — | 🟢 Attivo | Dashboard per leggere messaggi e DM del proprio bot e rispondere manualmente come bot; disponibile ospitata o self-hosted con Node.js. |
| [Lightcord](https://github.com/Snazzah/Lightcord) | Web | JavaScript | Apache-2.0 | 🗄️ Archiviato | Applicazione web che mostra le applicazioni OAuth e i bot in Discord; archiviata. |

## Strumenti collegati

Non sono client, ma servono a installarli, configurarli o a usare versioni particolari di Discord.

| Nome | Piattaforme | Linguaggio | Licenza | Stato | Descrizione |
|---|---|---|---|---|---|
| [nixcord](https://github.com/4evy/nixcord) | NixOS, Linux, macOS | Nix | MIT | 🟢 Attivo | Configurazione Nix unica per mod, temi e client. |
| [phoenix-patcher](https://github.com/dyrb/phoenix-patcher) | Windows | Python | — | 🟢 Attivo | Installatore e patcher di Discord Phoenix. |
| [Oldcord](https://github.com/oldcordapp/Oldcord) | Web (self-hosted) | JavaScript | GPL-3.0 | 🗄️ Archiviato | Server che fa rivivere le vecchie versioni di Discord (2015-2018). Il progetto si è spostato su git.dere.net. |
| [2018Cord](https://github.com/OldCord-Client/2018Cord) | Windows | CSS | GPL-3.0 | 🔴 Fermo | Installatore per usare l'interfaccia di Discord del 2018. |
| [DiscordLauncher](https://github.com/Zyrenth/DiscordLauncher) | Windows | — | GPL-3.0 | 🗄️ Archiviato | Avvia vecchie versioni del client ufficiale. |
| [reUpdater](https://github.com/cordpackers/reUpdater) | Windows | C++ | MIT | 🟡 Rallentato | Ricostruzione open source dell'aggiornatore del client ufficiale. |
| [Discord-ElectronX](https://github.com/0x4c756e61/Discord-ElectronX) | Windows, Linux | — | — | 🔴 Fermo | Fa girare il client ufficiale con qualsiasi versione di Electron. |
| [ThemeCord](https://github.com/Theme-Cord/ThemeCord) | Windows | Python | Apache-2.0 | 🔴 Fermo | Applicazione in Python/Qt che inietta temi CSS personalizzati nel client Discord, tramite un injector esterno. |
| [status-toolkit](https://github.com/ArviiSoft/status-toolkit) | Windows, macOS, Linux | JavaScript | MIT | 🟢 Attivo | Script JavaScript da eseguire in una sessione Discord attiva per cambiare la piattaforma mostrata dall'account. |
| [discord-manager-menu](https://github.com/hafiz-muhammad/discord-manager-menu) | Linux | Shell | MIT | 🔴 Fermo | Script bash che semplifica installazione e aggiornamento di Discord su Linux. |
| [Wumpdle](https://github.com/cordpackers/Wumpdle) | Windows | JavaScript | AGPL-3.0 | 🗄️ Archiviato | Emulatore del server di aggiornamento per le app desktop di Discord modificate; archiviato. |
| [discord-clients](https://github.com/georgetzlp/discord-clients) | Windows | Batchfile | — | 🗄️ Archiviato | Installatori batch per varie mod di Discord; archiviato. |
| [rePacker](https://github.com/cordpackers/rePacker) | Windows, macOS, Linux | JavaScript | GPL-3.0 | 🔴 Fermo | Crea un installer a partire da un app.asar modificato. |
| [ReloadedCord-CLI](https://github.com/N1-TR0/ReloadedCord-CLI) | macOS | Python | — | 🟡 Rallentato | Utility a riga di comando in Python per macOS datati (10.9-10.15) che scarica e modifica Discord per evitare i loop di Host Update. |
| [Installer](https://github.com/BetterDiscord/Installer) | Windows, macOS, Linux | Go | MIT | 🟢 Attivo | Installer ufficiale grafico di BetterDiscord, in Go con Wails: installa, rimuove e mantiene la mod su Stable, PTB e Canary. |
| [cli](https://github.com/BetterDiscord/cli) | Windows, macOS, Linux | Go | Apache-2.0 | 🟢 Attivo | Strumento da riga di comando in Go per installare, aggiornare e gestire BetterDiscord. |
| [betterdiscordctl](https://github.com/bb010g/betterdiscordctl) | Linux | Shell | MIT | 🟢 Attivo | Script shell per installare e gestire BetterDiscord su Linux, con pacchetti per Arch, Ubuntu, Fedora e Nix. |
| [BetterDiscordAutoInstaller](https://github.com/zwylair/BetterDiscordAutoInstaller) | Windows | Python | MIT | 🟢 Attivo | Script Python che reinstalla automaticamente BetterDiscord dopo gli aggiornamenti di Discord (Stable, PTB, Canary). |
| [BetterDiscord_AutoInstaller](https://github.com/Everstorm1/BetterDiscord_AutoInstaller) | Windows | C++ | — | 🔴 Fermo | Programma C++ che reinstalla BetterDiscord in automatico dopo ogni aggiornamento di Discord. |
| [BBDInstaller](https://github.com/zerebos/BBDInstaller) | Windows | C# | — | 🗄️ Archiviato | Vecchio installer per BandagedBD, fork di BetterDiscord; archiviato e sostituito dall'installer ufficiale. |
| [BDI](https://github.com/JsSucks/BDI) | Windows | C++ | MIT | 🔴 Fermo | Installer storico in C++ per BetterDiscord, ormai non più mantenuto. |
| [enhanced-discord-portable-installer](https://github.com/mokocup/enhanced-discord-portable-installer) | Windows | TypeScript | MIT | 🟢 Attivo | Installer per Discord PTB Portable che applica BetterDiscord, Vencord, Equicord e altre mod. |
| [discord-phoenix-patcher](https://github.com/Braedennn/discord-phoenix-patcher) | Windows | Python | MIT | 🟢 Attivo | Utility Python per applicare patch al client Phoenix di Discord, con backup verificati, notifiche e ripristino. |
| [Installer](https://github.com/Vencord/Installer) | Windows, macOS, Linux | Go | GPL-3.0 | 🟢 Attivo | Installer ufficiale grafico e da terminale di Vencord, scritto in Go. |
| [Equilotl](https://github.com/Equicord/Equilotl) | Windows, macOS, Linux | Go | GPL-3.0 | 🟢 Attivo | Installer grafico e a riga di comando di Equicord, per x64 e ARM64. |
| [BetterVencordPatch](https://github.com/aaronwijes/BetterVencordPatch) | Windows, Linux | Go | GPL-3.0 | 🟢 Attivo | Programma in Go che installa Vencord senza interazione e lo ripatcha a ogni aggiornamento di Discord. |
| [VencordAutoPatcher](https://github.com/fishwaree/VencordAutoPatcher) | Windows | C# | MIT | 🗄️ Archiviato | Strumento C# avviato con Windows che ripatcha Vencord quando Discord si aggiorna; archiviato. |
| [vencord-autopatcher](https://github.com/CyberKird/vencord-autopatcher) | Windows, macOS, Linux | PowerShell | GPL-3.0 | 🟢 Attivo | Script PowerShell che al login controlla se Discord è patchato e riapplica Vencord con l'installer ufficiale. |
| [VencordInstaller](https://github.com/X1nto/VencordInstaller) | Windows, Linux | Kotlin | — | 🔴 Fermo | Installer a riga di comando in Kotlin multipiattaforma per Vencord su tutte le build di Discord. |
| [VencordAutoRepair](https://github.com/Extrautior/VencordAutoRepair) | Windows | Python | MIT | 🟢 Attivo | Programma Python con finestra Tkinter che installa o ripara Vencord su Discord Stable, PTB e Canary. |
| [ez-vencord-install](https://github.com/BlueberryWolf/ez-vencord-install) | Windows | TypeScript | — | 🟡 Rallentato | Installer di Vencord che aggiunge audio stereo e altre modifiche, scritto in TypeScript. |
| [SwarlexManager](https://github.com/swarlex/SwarlexManager) | Windows | Batchfile | GPL-3.0 | 🟢 Attivo | Script batch unico per installare, aggiornare, riparare e salvare Vencord, Spicetify e Millennium. |
| [veskforge](https://github.com/Microck/veskforge) | Windows, macOS, Linux | Rust | MIT | 🟡 Rallentato | Gestore non ufficiale di build personalizzate di Vencord per Vesktop, con plugin utente e controllo della distribuzione. |
| [Vencord-Launcher](https://github.com/MeguminSama/Vencord-Launcher) | Windows, Linux | Rust | GPL-3.0 | 🟡 Rallentato | Launcher in Rust che avvia Vencord senza dover ripatchare Discord a ogni aggiornamento, anche con Flatpak. |
| [Electron-Hook](https://github.com/MeguminSama/Electron-Hook) | Windows, Linux | Rust | LGPL-3.0 | 🟢 Attivo | Libreria Rust che carica mod in app Electron come Discord senza modificare i file, usata da launcher di mod. |
| [Discord-ModLoader-Legacy](https://github.com/MeguminSama/Discord-ModLoader-Legacy) | Windows, Linux | TypeScript | — | 🔴 Fermo | Caricatore di mod in memoria per Discord con profili separati e directory dati isolate; versione storica. |
| [Impregnate](https://github.com/Cumcord/Impregnate) | Windows, macOS, Linux | Go | MIT | 🔴 Fermo | Strumento in Go che installa Cumcord su Discord. |
| [GooseStandalone](https://github.com/Goose-Nest/GooseStandalone) | Windows, macOS, Linux | JavaScript | MIT | 🔴 Fermo | Converte i client Discord in copie separate per mod come GooseMod o patch particolari; sperimentale. |
| [lc-installer-linux](https://github.com/Lightcord/lc-installer-linux) | Linux | Shell | GPL-3.0 | 🔴 Fermo | Installer per Lightcord su Linux; il client è stato dismesso nel 2021. |
| [reliable-discord-client-irc-daemon](https://github.com/mk-fg/reliable-discord-client-irc-daemon) | Linux, Windows, macOS | Python | WTFPL | 🟢 Attivo | Demone IRC in Python che permette di usare Discord da un normale client IRC. |
| [revenge-manager](https://github.com/revenge-mod/revenge-manager) | Android | Kotlin | OSL-3.0 | 🟢 Attivo | Applicazione Android per installare e usare la mod Revenge; è un fork. |
| [Vencord-Italiano-Installer](https://github.com/davidev3p0/Vencord-Italiano-Installer) | Windows | Go | GPL-3.0 | 🟢 Attivo | Installer per Windows di Vencord Italiano, scritto in Go. |
| [QuiTwin](https://github.com/AriesAlex/QuiTwin) | Windows | Rust | MIT | 🟢 Attivo | Launcher in Rust di Equicord per Discord su Windows, resistente agli aggiornamenti. |
| [custom-vencord-auto-installer](https://github.com/ViqoleBoneless/custom-vencord-auto-installer) | Windows | PowerShell | MIT | 🟢 Attivo | Script PowerShell che installa in automatico una versione personalizzata di Vencord con Git e Node.js. |
| [VencordWatch](https://github.com/Shadetail/VencordWatch) | Windows | AutoHotkey | MIT | 🟢 Attivo | Programma AutoHotkey che avvisa quando un aggiornamento di Discord rimuove Vencord e lo reinstalla con un clic. |
| [vencord-auto-patcher](https://github.com/HoppeStudios/vencord-auto-patcher) | Windows | C# | GPL-3.0 | 🟢 Attivo | Applicazione C# nella barra di sistema che ripristina Vencord solo quando Discord non è patchato. |
| [Vencord-Auto-Update](https://github.com/kylejduan/Vencord-Auto-Update) | Windows | C# | GPL-3.0 | 🟢 Attivo | Servizio Windows in C# che ripristina un loader locale verificato di Vencord dopo gli aggiornamenti di Discord. |
| [AutoVencord](https://github.com/Kevanko/AutoVencord) | Windows | PowerShell | — | 🟢 Attivo | Script PowerShell con controllo nascosto che mantiene Vencord patchato dopo ogni aggiornamento di Discord. |
| [VencordGuard](https://github.com/itousouta15/VencordGuard) | Windows | Go | GPL-3.0 | 🟢 Attivo | Programma in Go che controlla e ripara Vencord dopo gli aggiornamenti di Discord. |
| [vencord-startup-patch](https://github.com/0124212/vencord-startup-patch) | Windows | PowerShell | MIT | 🟢 Attivo | Script PowerShell che riapplica la patch di Vencord a ogni accesso a Windows. |
| [Vencord-Custom-Updater](https://github.com/JumbleBumble/Vencord-Custom-Updater) | Windows | PowerShell | — | 🟢 Attivo | Aggiornatore automatico di Vencord per Windows che non rimuove le personalizzazioni. |
| [vencord-watchdog](https://github.com/mliemm/vencord-watchdog) | Windows | Go | MIT | 🟢 Attivo | Strumento in Go che ripatcha Vencord in automatico; deprecato in favore di Vesktop. |
| [vesktop-integrity-launch](https://github.com/Dwarf1er/vesktop-integrity-launch) | Windows | PowerShell | MIT | 🟢 Attivo | Script PowerShell che rileva file Vencord corrotti e lancia vesktop --repair prima dell'avvio. |
| [vencord-manager](https://github.com/smehk/vencord-manager) | Windows | HTML | GPL-3.0 | 🟢 Attivo | Applicazione che installa Vencord e plugin personali in Discord con un clic. |
| [betterdiscord-auto-repair-launcher](https://github.com/yigityildiz0/betterdiscord-auto-repair-launcher) | Windows | C# | MIT | 🟢 Attivo | Launcher C# che controlla Discord dopo gli aggiornamenti e ripara BetterDiscord con l'installer ufficiale. |
| [betterdiscord-mac-installer](https://github.com/R3G1ST/betterdiscord-mac-installer) | macOS | Swift | MIT | 🟢 Attivo | Installer nativo in Swift per macOS con riparazione automatica di BetterDiscord. |
| [betterdiscord-auto-update](https://github.com/yard9/betterdiscord-auto-update) | Windows | PowerShell | MIT | 🟢 Attivo | Script PowerShell che reinstalla BetterDiscord quando un aggiornamento di Discord lo rimuove. |
| [BetterDiscordAutoInstaller](https://github.com/FrostyTwilight/BetterDiscordAutoInstaller) | Windows | C# | MIT | 🟢 Attivo | Strumento C# minimale che scarica e inietta BetterDiscord all'avvio di Discord. |
| [BetterDiscordAutoUpdater](https://github.com/McQueenie/BetterDiscordAutoUpdater) | Linux, macOS | Shell | — | 🔴 Fermo | Script shell che aggiorna BetterDiscord clonando, compilando e iniettando di nuovo. |
| [BetterParasyte](https://github.com/marcussacana/BetterParasyte) | Windows | C# | — | 🟡 Rallentato | Strumento C# che rende persistente BetterDiscord dopo gli aggiornamenti. |
| [discord_installer](https://github.com/lucasheartcliff/discord_installer) | Linux | Shell | MIT | 🔴 Fermo | Script shell per installare più facilmente Discord e BetterDiscord su Linux. |
| [discord_stereo](https://github.com/sittiev/discord_stereo) | Windows | Rust | MIT | 🟢 Attivo | Procedura guidata in Rust che patcha il binario vocale di Discord per ottenere audio stereo dal microfono. |
| [dishub-releases](https://github.com/h0yx/dishub-releases) | Windows | — | — | 🟢 Attivo | Gestore di Discord per Windows con più account su sessioni indipendenti; il repository ospita le release. |
| [discord-desktop-anywhere](https://github.com/siluyla/discord-desktop-anywhere) | Linux, Windows | Python | Apache-2.0 | 🟢 Attivo | Esegue il client desktop ufficiale di Discord nel browser con audio dal vivo, scritto in Python. |
| [discord-notelemetry](https://github.com/sdqfrmnsyh/discord-notelemetry) | Linux | Shell | — | 🟢 Attivo | Launcher shell che avvia Discord disattivando telemetria, Sentry e crash reporter. |
| ⚠️ [Discord-Stable-Desktop-Full-Version-Desktop](https://github.com/CubeBoltHide/Discord-Stable-Desktop-Full-Version-Desktop) <sub>(CubeBoltHide)</sub> | Windows | — | — | ⚠️ Sospetto | **Probabile spam o malware, non scaricare.** Repository sospetto senza codice né README, con testo esca su installazione di Discord per Windows. |
| ⚠️ [Discord-RTC-Connecting-Fix-Fix-Install](https://github.com/pinkriverimplode/Discord-RTC-Connecting-Fix-Fix-Install) <sub>(pinkriverimplode)</sub> | Windows | — | — | ⚠️ Sospetto | **Probabile spam o malware, non scaricare.** Repository sospetto senza codice né README, con testo esca su una correzione per Discord RTC. |
| ⚠️ [Discord-Black-Screen-Fix-Install-Notes](https://github.com/RopemakerConquer/Discord-Black-Screen-Fix-Install-Notes) <sub>(RopemakerConquer)</sub> | Windows | — | — | ⚠️ Sospetto | **Probabile spam o malware, non scaricare.** Repository sospetto senza codice né README, con testo esca su una correzione dello schermo nero di Discord. |
| ⚠️ [Discord-Update-Failed-Fix-RbWin300-v1](https://github.com/WarlockPop36/Discord-Update-Failed-Fix-RbWin300-v1) <sub>(WarlockPop36)</sub> | Windows | — | — | ⚠️ Sospetto | **Probabile spam o malware, non scaricare.** Repository sospetto senza codice né README, con testo esca su una correzione per aggiornamento di Discord fallito. |
| ⚠️ [Discord-Black-Screen-Fix-Install-Notes](https://github.com/Awarenessuaacclaim/Discord-Black-Screen-Fix-Install-Notes) <sub>(Awarenessuaacclaim)</sub> | Windows | — | — | ⚠️ Sospetto | **Probabile spam o malware, non scaricare.** Repository sospetto senza codice, con testo esca identico a quello di altri account su una correzione dello schermo nero. |

## Plugin, temi e add-on

Estensioni per mod e client già esistenti: plugin utente, temi e componenti aggiuntivi.

| Nome | Piattaforme | Linguaggio | Licenza | Stato | Descrizione |
|---|---|---|---|---|---|
| [AliucordPlugins](https://github.com/scrazzz/AliucordPlugins) | Android | Kotlin | — | 🗄️ Archiviato | Plugin per Aliucord, mod di Discord per Android; repository archiviato. |
| [vencord-activity-tracker](https://github.com/Ondra-D/vencord-activity-tracker) | Windows, macOS, Linux | TypeScript | GPL-3.0 | 🟢 Attivo | Plugin utente per Vencord che registra e mostra i cambi di presenza e la digitazione. |
| [Vendetta-discord-theme](https://github.com/kotru21/Vendetta-discord-theme) | Android | — | — | 🗄️ Archiviato | Tema viola in stile AMOLED per Vendetta, mod di Discord per Android; archiviato. |
| [JetBlack](https://github.com/tazz4843/JetBlack) | Windows, macOS, Linux | CSS | MIT | 🔴 Fermo | Tema scuro per Discord in formato Powercord. |
| [BetterDiscordAddons](https://github.com/yungsamd17/BetterDiscordAddons) | Windows, macOS, Linux | CSS | GPL-2.0 | 🔴 Fermo | Plugin e temi personali per BetterDiscord. |
| [DiscordCustomizeTool](https://github.com/seihyoumirai/DiscordCustomizeTool) | Web | JavaScript | — | 🟢 Attivo | Estensione per browser e script per la console che personalizzano il profilo Discord, ad esempio badge e informazioni. |

## Selfbot

Programmi che fanno girare automaticamente un account utente, come se fosse un bot: comandi, notifiche, backup, rich presence e simili. Vanno contro i Termini di servizio di Discord e possono costare il ban dell'account.

| Nome | Piattaforme | Linguaggio | Licenza | Stato | Descrizione |
|---|---|---|---|---|---|
| [Nighty](https://nighty.one/) | Windows 10/11, Server 2022 | — | Proprietaria | 🟢 Attivo | Toolkit/selfbot a pagamento (10 $ una tantum) con comandi slash, backup, rich presence, giveaway joiner e script Python; versione 2.6.3. |
| [Discord-Selfbot](https://github.com/appu1232/Discord-Selfbot) | Windows, macOS, Linux | Python | GPL-3.0 | 🗄️ Archiviato | Selfbot in Python basato su discord.py, con molti comandi utili; archiviato. |
| [StreamBot](https://github.com/ysdragon/StreamBot) | Multipiattaforma (Node.js) | TypeScript | MIT | 🟢 Attivo | Selfbot che trasmette video in streaming nei canali vocali di Discord. |
| [Discord-Screenshare](https://github.com/MainSilent/Discord-Screenshare) | Multipiattaforma (Node.js) | JavaScript | — | 🔴 Fermo | Primo selfbot capace di condividere lo schermo video su Discord. |
| [selfbot.py](https://github.com/cgrok/selfbot.py) | Windows, macOS, Linux | Python | — | 🗄️ Archiviato | Selfbot Python facile da installare basato su discord.py; archiviato. |
| [selfbot.py](https://github.com/killixn/selfbot.py) | Windows, macOS, Linux | Python | MIT | 🟢 Attivo | Selfbot Python che trasforma un account Discord in un bot con molti comandi. |
| [Discord-SelfBot](https://github.com/TheRacingLion/Discord-SelfBot) | Windows, macOS, Linux | JavaScript | MIT | 🗄️ Archiviato | Selfbot JavaScript pronto all'uso in pochi minuti; archiviato. |
| [SharpBot](https://github.com/rayzrdev/SharpBot) | Windows, macOS, Linux | JavaScript | MIT | 🗄️ Archiviato | Selfbot basato su discord.js, installabile in circa un minuto; archiviato. |
| [Selfbot](https://github.com/jagrosh/Selfbot) | Windows, macOS, Linux (Java) | Java | Apache-2.0 | 🗄️ Archiviato | Selfbot Java semplice e veloce da configurare; archiviato. |
| [discord-self-bot-console](https://github.com/rigwild/discord-self-bot-console) | Browser (console) | JavaScript | MIT | 🔴 Fermo | Semplice selfbot eseguito direttamente dalla console degli strumenti sviluppatore del browser. |
| [roxy-selfbot](https://github.com/manishbhaiii/roxy-selfbot) | Windows, macOS, Linux | JavaScript | — | 🟡 Rallentato | Selfbot avanzato in JavaScript con oltre 85 comandi. |
| [ghost](https://github.com/ghostselfbot/ghost) | Windows, macOS, Linux | Python | GPL-2.0 | 🟢 Attivo | Selfbot Discord gratuito e open source in Python, ricco di funzioni. |
| [selfbot](https://github.com/zeenode/selfbot) | Windows, macOS, Linux | Python | MIT | 🔴 Fermo | Selfbot Python per account utente basato su discord.py. |
| [SelfRythm](https://github.com/TheDiscorders/SelfRythm) | Windows, macOS, Linux | JavaScript | MIT | 🔴 Fermo | Bot musicale per Discord che funziona come selfbot su account utente. |
| [DiscordSelfbot](https://github.com/vsec7/DiscordSelfbot) | Windows, macOS, Linux | Python | — | 🔴 Fermo | Semplice selfbot Discord in Python. |
| [Nexus-SelfBot](https://github.com/VatosV2/Nexus-SelfBot) | Windows, macOS, Linux | Python | — | 🟡 Rallentato | Selfbot Python multifunzione per account utente Discord. |
| [nighty-linux-headless](https://github.com/glowxx/nighty-linux-headless) | Linux | Python | — | 🟢 Attivo | Strumento non ufficiale per eseguire Nighty senza interfaccia grafica su Linux. |
| [Kuro](https://github.com/Pitu/Kuro) | Windows, macOS, Linux | JavaScript | MIT | 🗄️ Archiviato | Selfbot in Node.js facile da usare con diverse utilità; archiviato. |
| [Vexil](https://github.com/faiz4sure/Vexil) | Windows, macOS, Linux | JavaScript | MIT | 🟢 Attivo | Selfbot multifunzione in JavaScript con oltre 120 comandi e integrazione di IA. |
| [Discord-Selfbot](https://github.com/zachlmao/Discord-Selfbot) | Windows, macOS, Linux | JavaScript | Apache-2.0 | 🔴 Fermo | Selfbot semplice basato su discord.js. |
| [lxcself](https://github.com/Lxc-xy/lxcself) | Windows, macOS, Linux | Python | — | 🟢 Attivo | Selfbot Discord scritto in Python. |
| [Barro](https://github.com/zaylnn/Barro) | Windows (locale) | JavaScript | — | 🟢 Attivo | Selfbot open source che gira in locale, con quest automatiche, badge e oltre 100 comandi. |

## Librerie per selfbot

Librerie e framework per scrivere selfbot o client che usano un account utente.

| Nome | Piattaforme | Linguaggio | Licenza | Stato | Descrizione |
|---|---|---|---|---|---|
| [discord.py-self](https://github.com/dolfies/discord.py-self) | Multipiattaforma | Python | MIT | 🟢 Attivo | Fork di discord.py per account utente, con supporto alle funzioni client non disponibili ai bot. |
| [discord.js-selfbot-v13](https://github.com/aiko-chan-ai/discord.js-selfbot-v13) | Multipiattaforma (Node.js) | JavaScript | GPL-3.0 | 🗄️ Archiviato | Fork non ufficiale di discord.js per creare selfbot su account utente; progetto archiviato. |
| [Discord-S.C.U.M](https://github.com/Merubokkusu/Discord-S.C.U.M) | Multipiattaforma | Python | MIT | 🔴 Fermo | Wrapper Python delle API di Discord pensato per userbot e selfbot. |
| [CHAOS](https://github.com/caffeine-moe/CHAOS) | Multipiattaforma (JVM) | Kotlin | MIT | 🔴 Fermo | Selfbot modificabile scritto in Kotlin, pensato come base estendibile. |
| [discord-client-rs](https://github.com/UwUDev/discord-client-rs) | Multipiattaforma | Rust | — | 🟢 Attivo | Raccolta di crate Rust per costruire client e selfbot Discord. |
| [Zenon](https://github.com/Zenaker/Zenon) | Multipiattaforma | Python | — | 🟡 Rallentato | Framework per userbot o selfbot Discord che interagiscono con altri utenti. |
| [cumsocket](https://github.com/0x7030676e31/cumsocket) | Multipiattaforma (Node.js) | TypeScript | — | 🔴 Fermo | Selfbot modulare di base scritto in TypeScript con WebSocket puro. |
| [discord.py-self_embed](https://github.com/ghostselfbot/discord.py-self_embed) | Multipiattaforma | Python | MIT | 🔴 Fermo | Estensione per discord.py-self che permette ai selfbot di inviare di nuovo embed. |

---

365 progetti in 12 categorie. Manca un client o un dato è sbagliato? Apri una issue o una pull request.

© 2026 Spike848. Tutti i diritti riservati: è vietato copiare o ripubblicare questo contenuto senza permesso. Vedi [LICENSE](LICENSE).
