# Notizen: privatehomepagemitkigeschichte

Regeln: Nur diese Datei ändern, maximal 40 Zeilen, Veraltetes streichen. Dateien anderer Bereiche nicht anfassen.

## Erledigt
- Wrenfell läuft privat auf https://wrenfell.pages.dev (Cloudflare Pages, Passwortschutz per Pages Function).
- Tägliches Heft per Cloud-Routine (06:30 UTC): Kapitel KI, Gaming, Filme & Serien, Geschichte.
- Anhang mit Projekten (GameHub, Drop, Second Brain als Abbild, Kestrel öffentlich) und Regal.
- Regal "Spiele ich gerade" liest live aus GameHub (read-only D1-Binding), Fallback data/spiele.json.
- Deploy: GitHub Action ruft Cloudflare-Deploy-Hook bei jedem Push auf main. Passwort liegt als Pages-Secret SITE_PASSWORD (.wrenfell-passwort.txt auf Kevins Freigabe gelöscht).
- Heft 68 (2026-12-15) erschienen; Kapitel 5 „WWE“ seit Heft 52 (Petrol, `wwe`; Routine-Prompt in .claude/news-routine-prompt.md, Datei fehlt im Repo, Prompt kommt aus dem Zeitplan).

## Offen
- Archivansicht mit Zähler `wwe` im Browser ungeprüft.
- Mobile Ansicht der Projektkarten und der Cover-Reihe ungeprüft.
- Kevin entscheidet: Passwort in 1Password sichern, Projekt aus iCloud nach ~/Projekte umziehen.

## Hinweise
- Pushen mit `git push origin HEAD:main` (klappt auch, wenn der Checkout auf main steht).
- Recherche am schnellsten über RSS-Feeds (heise, TechCrunch, Verge, Ars Technica, GamesIndustry.biz, Eurogamer, VGC, Deadline, THR, IndieWire, archaeology.org, livescience.com/feeds.xml) plus curl mit Browser-UA; WebSearch findet Tagesnews kaum. Feed-URLs beim Auslesen nie mit cut kürzen (abgeschnittene Links laufen ins 404). Deadline-Feed mit ?paged=2,3 für mehr Meldungen.
- Quellen: Quell-URLs nie raten, nur geöffnete Links eintragen (Deadline immer aus dem Feed, IndieWire-Slugs nicht vorhersagbar). Ars Technica und heise gelten nicht als Filmquelle. Panem lief schon 3× als „Neu zu“, nur bei echtem Neuigkeitswert wieder.
- Volltext: Deadline/THR/Eurogamer gut (Absätze `<p class="paragraph …">`), IndieWire per curl lesbar (teils keine <p>: ab erstem Satz des Fließtexts Tags entfernen), PC Gamer ab id="article-body", archaeologymag.com per curl. Guardian und Variety per curl nicht lesbar.
- Geschichte ist oft dünn (am Wochenende besonders): zusätzlich finestresullarte.info (Liste per curl: /flash-news/tutte-le-news.php, Artikel per curl lesbar; rss.php ist 404). Ancient-Origins-RSS veraltet. Greekreporter liefert per curl nur eine 5-KB-Sperrseite, per WebFetch 403, nur RSS-Anriss; Geschichtsartikel dort oft Neuauflagen alter Studien (Datum im og:image-Pfad prüfen). heritagedaily/phys.org/arkeonews-Feeds per curl nicht nutzbar.
- Live Science: Artikeltext steht im Feed unter <content:encoded …> (mit Attributen), nicht im HTML; Bildcredit in <media:credit>, sonst oft unklar (dann „Live Science“). og:image per HTML-Abruf ok. „Astonishing Artifacts“ sind Museumsstücke, keine News.
- Bildquellen meiden: Produktlogos als og:image (Project Helix bei VGC/Eurogamer, PS Store bei VGC, IWGB/Unity-Synty bei GI) gelten als Logo, Meldung dann tauschen. TechCrunch-og oft Stockfoto oder App-Icon (z. B. Claude-Logo), vorher ansehen; dann Bilder im Artikel (wp-content/uploads/…png, nur mit Browser-UA). Verge-og mit „STK“ im Dateinamen = Stock-Illustration. Deadline-og mit „logo“ im Dateinamen meiden, IndieWire-Bild derselben Meldung nehmen. heise-Startseiten-og ist Standardbild, Artikel-og ok. archaeology.org nutzt teils ArchaeologyDefaultImage, dann archaeologymag-Artikel derselben Studie suchen. Ars-Tidal-og war Logo auf Handy. GI-og bei GTA-6-Analysen oft Logo (gta-6-logo-outline); ein anderer GI-Artikel zum selben Thema hatte Spielszene. heise-iX-Aufmacher (z. B. aufmacher_github_actions_…) sind wiederverwendete Symbolbilder. Ars-og aus alten Uploads (z. B. 2025/08/intel-card) = Standardbild.
- Bildquellen gut: archaeologymag.com liefert gute Querformat-Bilder. Fallback: anderen Artikel derselben Meldung nehmen oder Openverse-API (mit &aspect_ratio=wide, Commons-Thumb per /thumb/…/1280px-Datei; Flickr). Wikimedia-API antwortet oft mit Rate-Limit-Text statt JSON.
- Trailer-Links: YouTube-Embeds in Artikeln sind oft Fremdkanäle (JoBlo); Kanal per youtube.com/oembed prüfen, offiziellen Kanal über YouTube-Suche finden.
- Ablauf bewährt (Heft 67, 68): 5 parallele Subagenten, Brief im Scratchpad (Auftrag + Bildregeln + Abschnitt Hinweise), je Kapitel parts/<kat>.json, dann zusammenbauen und prüfen (~5 Min.). Brief muss grep gegen ALLE data/editions/*.json verlangen; kurze Stichworte case-sensitiv greppen (nWay trifft Runway). Heft 68: NemesIIS-Einbruch, ChatGPT Skydive, Gemini-Agent gratis, Oracle, Siri Recap; Xbox-GTA-Sperren, eShop-Regeln, nWay zu, PoE2 1.0, Tarkov offline; Doomsday-Premiere, Gollum-Trailer, Kurtzman/Star Trek, TWD, The Pitt, The Saint; La Fonteta, Derveni, Alanen, Inschriften-Corpus, Canova-Pferd; Cena Classic, Raw Perth, WM43-Termine, Ringleader-Doku. Offen: Doomsday-Kritiken (Sperrfrist 0 Uhr MEZ 16.12.), HP-Premiere 16.12., Dunesday 18.12.; Worlds Collide 16./17.12., NXT 15.12., Gable/Page; Tarkov-Ursache, Divinity PAX East; Magenta-KI, OpenAI-IPO, NemesIIS-Folgen; Pferdekopf Libyen, Portus Abuccini, Murgi-Mosaik.
- Neu: Filmstarts-RSS (filmstarts.de/rss/nachrichten.xml) gut, og 1280x720, Credit in figcaption. Variety per WebFetch Bot-Sperre (tollbit). ScienceAlert-Feed /humans/feed gut. Ars: arstechnica.com/feed/ statt feeds.arstechnica… (nur Gaming). Axios gesperrt. PWInsider-RSS leer. GI/Eurogamer-og bei Firmenmeldungen Logo → Commons-Gebäudefoto (Thumbs nur 1280px). Cageside-og = passende Show-Screenshots.
- WWE: Ergebnisse am besten aus PWTorch-Report (per curl, `<article>`-Block; PWTorch-og bei PLEs oft Vortags-Screenshot), Cageside-Liste per curl cagesideseats.com/wwe (Feed nur ~10), Fightful-RSS ok, dazu Fightful/Wrestling Inc/Cageside; wwe.com-RSS liefert HTML, CBS-Artikeltext per curl nicht lesbar. Wrestling-Inc-og zeigt teils andere Person (Triple H bei Reed-Meldung), vorher ansehen. Smithsonian per curl/WebFetch 403, Guardian-RSS 403. Bronson Reed (†, Heft 52) nur mit Neuem wieder.
- gnwcdn (Eurogamer/GI) liefert WebP, mit -H 'Accept: image/jpeg' JPEG. TechCrunch-Text ab erstem Satz Tags entfernen, Credit in figcaption wp-block-post-featured-image__caption. Bleeping Computer per curl lesbar. Deadline/THR-Credit im <cite>. Openverse-Treffer vorher ansehen. Bildcredits: Deadline/THR als „Courtesy Everett Collection“ bzw. „… via Getty Images“ im HTML, TechCrunch in figcaption. PIL in der Umgebung defekt, Bildmaße per `file`.
- Texte: Highlight nie mit öffnendem „ beginnen lassen, wenn im Body davor ein Satzteil steht.
- Neu (Heft 67): BBC-Entertainment-RSS + Artikel per curl gut, og ohne Branding via /ace/standard/1024/ statt /ace/branded_news/1200/. Business Insider per curl ok (Credit itemprop=creditText). IGN/Kotaku per curl gesperrt (Kotaku per WebFetch). Automaton West per curl gut. Fightful-Text in div.entry-content; Raw aus Australien läuft 12 Uhr MEZ, also nach Heft. archaeology.org = Kurzfassungen von Guardian/Greek Reporter, Zitate dorthin zuordnen. Text-Regex `<p(?:\s[^>]*)?>` statt `<p[^>]*>`. Neu (68): La Brújula Verde (labrujulaverde.com/en/feed/) und scinexx.de/feed/ gut für Geschichte; Nintendo-Life-Feed gut (og 1280x720, ersetzt GI-Nintendo-Logo). heise-Artikel teils per Proxy blockiert. PWTorch-og bei Raw alt/Event-Logo, Cageside-Getty-og mit &w=1200 nehmen. THR-Text: vorher <script> entfernen.

## Entscheidungen
- Cloudflare Pages statt GitHub Pages – Seite soll privat bleiben.
- Deploy-Hook statt Git-Integration – Cloudflare-App hat keinen Zugriff auf das Repo.
- D1-Binding statt Access-Änderung bei GameHub – GameHub bleibt unverändert, Wrenfell liest nur einen Schlüssel.
- Cache 5 Minuten für /api/spiele – schont die Datenbank, Verzögerung ist vertretbar.
- Idee für irgendwann: eigenes Hosting statt GameHub2026-Account, eigene Domain, GitHub-Repo privat.
