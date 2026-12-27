---
#See https://github.com/HTTPArchive/almanac.httparchive.org/wiki/Authors'-Guide#metadata-to-add-at-the-top-of-your-chapters
title: Tredjepartsresurser
description: Kapitlet om tredjepartsresurser i 2025 års Web Almanac visar vilka tredjeparter som används på webben och analyserar hur de laddar in varandra i kedjor.
hero_alt: Bild där figurer från Web Almanac kopplar in olika saker i en webbsida.
authors: [jazlan01, abubakaraziz]
reviewers: [tunetheweb]
analysts: [jazlan01]
editors: [tunetheweb]
translators: [leonideang]
jazlan01_bio: Muhammad Jazlan är andraårsdoktorand i datavetenskap vid University of California, Davis. Hans forskning handlar om att mäta, upptäcka och motverka spårning på webben.
abubakaraziz_bio: Muhammad Abu Bakar Aziz är doktorand i datavetenskap vid Northeastern University i Boston. Hans forskning handlar om integritet på webben. Han gör särskilt empiriska mätningar av hur tredjeparter och annonsörer på nätet följer integritetslagar som CCPA och GDPR.
results: https://docs.google.com/spreadsheets/d/1FPssodcLgX8iFWFXDrthWVkBCUTl5_IJon2cyaZVudU/edit
featured_quote: Googles domäner dominerar bland de tio vanligaste tredjepartsdomänerna.
featured_stat_1: 90 %
featured_stat_label_1: Sidor med minst en tredjepart
featured_stat_2: 16
featured_stat_label_2: Mediantalet tredjepartsdomäner på en sida
featured_stat_3: 18 %
featured_stat_label_3: Andel webbplatser som använder TCF-standarden
doi: 10.5281/zenodo.18246420
---

## Inledning

Tredjeparter finns överallt på webben. Den som bygger webbplatser förlitar sig på dem för viktiga funktioner som annonsering, analys, koppling till sociala medier, betalningar och innehållsleverans. Det modulära arbetssättet gör det möjligt att snabbt och effektivt införa avancerade funktioner. Samtidigt kan det medföra problem med integritet, säkerhet och prestanda. Nytt för i år är att vi analyserar hur användarnas samtyckesval förs vidare mellan tredjeparter på webben, vilka samtyckesramverk som används och vilka som tar emot signalerna.

I det här kapitlet gör vi en empirisk analys av hur tredjeparter används på webben. Vi undersöker:

- **Förekomst:** Hur många webbplatser som använder tredjeparter och i vilken utsträckning
- **Resurstyper:** Vilka slags resurser tredjeparterna levererar (bilder, JavaScript, typsnitt med mera)
- **Funktionskategorier:** Annonsnätverk, analys, CDN:er, videoleverantörer, tagghanterare och andra
- **Integrationssätt:** Hur tredjeparter laddas direkt eller indirekt på sidor
- **Infrastruktur för samtycke:** Vilka tredjeparter som överför samtyckessignaler och hur det går till i praktiken

## Definitioner

Först slår vi fast några definitioner och termer som vi använder i hela analysen.

### Webbplatser och sidor

I det här kapitlet använder vi, precis som tidigare år, termen webbplats för den del av en domän som går att registrera. Den kallas ofta *extended Top Level Domain plus one* (eTLD+1). För URL:en `https://www.bar.com/` är eTLD+1 till exempel `bar.com`, och för URL:en `https://foo.co.uk` är eTLD+1 `foo.co.uk`. Med sida (eller webbsida) menar vi en unik URL eller, mer specifikt, det dokument (till exempel HTML eller JavaScript) som finns på just den URL:en.

### Vad är en tredjepart?

Vi håller fast vid samma definition av tredjepart som i tidigare utgåvor av Web Almanac, så att resultaten går att jämföra.

En _tredjepart_ är någon annan än webbplatsens ägare (som också kallas förstapart). Det rör de delar av webbplatsen som ägaren inte själv har byggt och levererar. Mer exakt laddas tredjepartsinnehåll från en annan webbplats än den som användaren ursprungligen besökte. Anta att användaren besöker `example.com` (förstaparten) och att `example.com` visar tokiga kattbilder från `awesome-cats.edu` (till exempel med en `<img>`-tagg). Då är `awesome-cats.edu` tredjepart, eftersom det inte var den webbplatsen användaren ursprungligen besökte. Men om användaren går direkt till `awesome-cats.edu` är `awesome-cats.edu` förstapart.

I analysen ingår bara tredjeparter från domäner vars resurser finns på minst fem unika sidor i HTTP Archives dataset.

När tredjepartsinnehåll levereras direkt från en förstapartsdomän räknas det som förstapartsinnehåll. Det gäller till exempel analysskript, CSS och typsnitt som ligger på den egna servern. På samma sätt räknas förstapartsinnehåll som levereras från en tredjepartsdomän som tredjepartsinnehåll. Vissa tredjeparter levererar innehåll från olika underdomäner. De räknas ändå som en enda tredjepart, oavsett antalet underdomäner.

Det blir dessutom allt vanligare att tredjeparter maskeras som förstapart. Det görs främst med två tekniker:

- **CNAME-maskering** (CNAME cloaking) innebär att en CNAME-post används för att innehåll från en tredjepart ska se ut att komma från förstapartens domän. I den här analysen räknar vi CNAME-maskerade tjänster som förstapart.

- **Spårning på serversidan** (server-side tracking) är en växande trend där webbplatsens ägare bäddar in spåraren som förstapart och skickar alla anrop genom förstapartens domän, så att spåraren ser ut att vara förstapart. Webbplatsen `www.example.com` kan till exempel använda Google Tag Manager på serversidan med Google Analytics och låta underdomänen `sst.example.com` dölja att anropen går till en Google Tag Manager-container. Då skickas anropen till tredjeparter från tagghanterarens server i stället för från användarens webbläsare.

I analysen räknar vi sådana fall som förstapartsinteraktioner, eftersom kommunikationen med tredjeparten sker från server till server och inte syns direkt i HTTP Archives data från klientsidan. Våra mätningar är därför en nedre gräns för hur vanliga tredjeparter faktiskt är på webben.

## Kategorier

Som vi redan har nämnt kan tredjeparter användas till många olika saker, till exempel för att visa videor, annonser eller innehåll från sociala medier. Precis som förra året använder vi repot <a hreflang="en" href="https://github.com/patrickhulce/third-party-web/#third-parties-by-category">Third-Party Web</a> av <a hreflang="en" href="https://x.com/patrickhulce">Patrick Hulce</a> för att kategorisera de tredjeparter vi har hittat. Repot använder följande kategorier:

- **Annons (ad):** Skript som ingår i annonsnätverk och som antingen visar annonser eller mäter dem.
- **Analys (analytics):** Skript som mäter eller spårar användare och vad de gör. Påverkan varierar mycket beroende på vad som spåras.
- **CDN:** En blandning av bibliotek med öppen källkod (till exempel jQuery) som levereras från olika publika CDN:er och användning av privata CDN:er.
- **Innehåll (content):** Skript från innehållsleverantörer eller affiliatespårning för publicister.
- **Kundkontakt (customer success):** Skript från leverantörer av kundsupport och marknadsföring som erbjuder chatt- och kontaktlösningar. De här skripten är oftast tyngre.
- **Webbhotell (hosting):** Skript från webbplattformar (WordPress, Wix, Squarespace med flera).
- **Marknadsföring (marketing):** Skript från marknadsföringsverktyg som lägger till popupfönster, nyhetsbrev och liknande.
- **Sociala medier (social):** Skript som ger sociala funktioner.
- **Tagghanterare (tag manager):** Skript som ofta laddar många andra skript och startar många uppgifter.
- **Verktyg (utility):** Verktyg för utvecklare (API-klienter, övervakning av webbplatser, bedrägeriskydd med mera).
- **Video:** Skript för videospelare och strömning.
- **Samtyckestjänst (consent provider):** Skript som låter webbplatser hantera användarnas samtycke (till exempel för att följa [dataskyddsförordningen, GDPR](https://sv.wikipedia.org/wiki/Allm%C3%A4nna_dataskyddsf%C3%B6rordningen)). De kallas också _cookierutor_ och laddas oftast i den kritiska renderingsvägen.
- **Övrigt (other):** Blandade skript som levereras från en delad källa och som saknar tydlig kategori eller avsändare.

### `Content-Type`

Vi använder HTTP-huvudet [`Content-Type`](https://developer.mozilla.org/docs/Web/HTTP/Headers/Content-Type) för att dela in tredjepartsresurser i olika typer, som skript, HTML, JSON-data, vanlig text och bilder. På så sätt kan vi analysera vilka slags tredjepartsresurser som levereras på webbplatserna.

## Förekomst

{{ figure_markup(
  image="pages-using-at-least-one-3p.png",
  caption="Andel sidor som använder en eller flera tredjeparter.",
  description="Stapeldiagram över andelen sidor i olika rankningsgrupper som använder minst en tredjepart. Omkring 90–92 % av sidorna använder tredjeparter i de olika rankningsgrupperna.",
  chart_url="https://docs.google.com/spreadsheets/d/e/2PACX-1vTrElluFB6gvlkt65HjzZMJ4PtgJ53tVnez46cBrhQNtNxUjDxvNPuS_xmlQBUmhSHZkOMAjd0bTJyr/pubchart?oid=249114645&format=interactive",
  sheets_gid="1741089577",
  sql_file="percent_of_websites_with_third_party_by_ranking.sql"
  )
}}

Jämfört med [året innan](../2024/third-parties#prevalence) ser vi en liten minskning av andelen sidor som använder en eller flera tredjeparter. Trots minskningen är andelen fortfarande minst 90&nbsp;%.

{{ figure_markup(
  image="num-3p-by-rank.png",
  caption="Fördelning av antalet tredjeparter efter rankning.",
  description="Stapeldiagram över fördelningen av antalet tredjeparter per rankningsgrupp. Antalet minskar ju större rankningsgruppen är.",
  chart_url="https://docs.google.com/spreadsheets/d/e/2PACX-1vTrElluFB6gvlkt65HjzZMJ4PtgJ53tVnez46cBrhQNtNxUjDxvNPuS_xmlQBUmhSHZkOMAjd0bTJyr/pubchart?oid=211745165&format=interactive",
  sheets_gid="199539546",
  sql_file="number_of_third_parties_by_rank.sql"
  )
}}

Jämfört med året innan ser vi en betydande minskning av mediantalet tredjepartsdomäner för webbplatser i alla rankningsgrupper. Minskningen är särskilt stor bland webbplatser med lågt rankningsvärde, alltså de mest besökta.

Minskningen kan ha flera orsaker. För det första döljs tredjeparter allt oftare genom `CNAME`-maskering och spårning på serversidan, vilket kan göra dem mindre synliga i mätningar på klientsidan. För det andra interagerar HTTP Archives crawlare inte med webbsidorna och skrollar inte nedåt. Vissa tredjeparter som laddas först vid behov (lazy loading) kanske därför inte laddas ordentligt. Det kan leda till att färre tredjepartsanrop syns.

Vi ser också att sidor på dator i allmänhet har fler tredjeparter än sidor på mobil.

{{ figure_markup(
  image="num-3p-req-per-page-by-rank.png",
  caption="Fördelning av antalet tredjepartsanrop per sida efter rankning.",
  description="Stapeldiagram över mediantalet tredjepartsanrop per sida efter rankning. Antalet ökar från de 1 000 till de 10 000 högst placerade och minskar sedan i större rankningsgrupper.",
  chart_url="https://docs.google.com/spreadsheets/d/e/2PACX-1vTrElluFB6gvlkt65HjzZMJ4PtgJ53tVnez46cBrhQNtNxUjDxvNPuS_xmlQBUmhSHZkOMAjd0bTJyr/pubchart?oid=1763082827&format=interactive",
  sheets_gid="641162136",
  sql_file="number_of_third_party_requests_per_page_by_rank.sql"
  )
}}

De mest besökta webbplatserna gör fler tredjepartsanrop. De 1&nbsp;000 högst placerade har en median på 129 anrop på dator och 106 på mobil, jämfört med 83 på dator och 79 på mobil för alla webbplatser.

Sedan förra året har antalet tredjepartsanrop ökat i alla rankningsgrupper. De 1&nbsp;000 högst placerade webbplatserna har ökat med 15 anrop på dator och 15 på mobil [jämfört med 2024](../2024/third-parties#fig-3), medan hela datasetet har ökat med fem anrop på dator och fem på mobil. Ökningen sker trots att antalet unika tredjepartsdomäner har minskat, som vi såg tidigare. Det tyder på att enskilda tredjeparter skickar fler anrop per sida.

{{ figure_markup(
  image="3p-req-categories-by-rank.png",
  caption="Fördelning av tredjepartsanropens kategorier efter rankning.",
  description="Stapeldiagram över fördelningen av tredjepartskategorier per rankningsgrupp. De största kategorierna är ad, analytics och cdn.",
  chart_url="https://docs.google.com/spreadsheets/d/e/2PACX-1vTrElluFB6gvlkt65HjzZMJ4PtgJ53tVnez46cBrhQNtNxUjDxvNPuS_xmlQBUmhSHZkOMAjd0bTJyr/pubchart?oid=1133634663&format=interactive",
  sheets_gid="445864775",
  sql_file="number_of_third_party_providers_by_rank_and_category.sql"
  )
}}

Stapeldiagrammet visar mediantalet tredjepartsleverantörer per sida efter rankning och kategori. I förra utgåvan gällde analysen antalet tredjepartsdomäner per sida efter rankning och kategori. I år mäter vi i stället antalet unika tredjepartsleverantörer, vilket ger lägre tal överlag. Årets största kategorier är `ad`, `analytics` och `cdn`.

{{ figure_markup(
  image="3p-req-types-by-rank.png",
  caption="Fördelning av tredjepartsanropens typer efter rankning.",
  description="Cirkeldiagram över den procentuella fördelningen av tredjepartsanrop efter innehållstyp. De tre vanligaste innehållstyperna är `script` (24,8 %), `image` (19,9 %) och övrigt (13,9 %).",
  chart_url="https://docs.google.com/spreadsheets/d/e/2PACX-1vTrElluFB6gvlkt65HjzZMJ4PtgJ53tVnez46cBrhQNtNxUjDxvNPuS_xmlQBUmhSHZkOMAjd0bTJyr/pubchart?oid=1309978891&format=interactive",
  sheets_gid="418010554",
  sql_file="percent_of_third_parties_by_content_type.sql"
  )
}}

Diagrammet visar att `script`, `image` och kategorin `other` dominerar bland tredjepartsanropen. Tillsammans står `script`, `image` och `other` för mer än hälften av alla innehållstyper i tredjepartsanrop. Mönstret stämmer med [2024 års utgåva](../2024/third-parties#fig-5), där `script`, `image` och `other` också var de vanligaste typerna. Det tyder på att inte mycket har förändrats sedan förra året.

{{ figure_markup(
  image="top-3p-by-num-pages.png",
  caption="De vanligaste tredjeparterna efter antal sidor.",
  description="Stapeldiagram över de vanligaste tredjeparterna efter andelen sidor där de finns.",
  chart_url="https://docs.google.com/spreadsheets/d/e/2PACX-1vTrElluFB6gvlkt65HjzZMJ4PtgJ53tVnez46cBrhQNtNxUjDxvNPuS_xmlQBUmhSHZkOMAjd0bTJyr/pubchart?oid=194077318&format=interactive",
  sheets_gid="803451847",
  sql_file="top100_third_parties_by_number_of_websites.sql",
  width=600,
  height=498
  )
}}

Tjänster som ägs av Google dominerar bland de tio vanligaste tredjepartsdomänerna, bland annat `fonts.googleapis.com`, `googletagmanager.com`, `google-analytics.com`, `accounts.google.com` och `adservice.google.com`. Metas `facebook.com` är den enda domänen på topp tio som inte är Googles. Den ligger på plats 7 och finns på 21&nbsp;% av sidorna.

## Hur samtycke förs vidare mellan tredjeparter

I det här avsnittet undersöker vi hur olika tredjeparter överför användarnas samtycke på webben. <a hreflang="en" href="https://petsymposium.org/popets/2024/popets-2024-0120.pdf">Tidigare forskning</a> har visat att de ofta använder branschens standardramverk för att förmedla information om samtycke. I analysen fokuserar vi främst på IAB:s tre samtyckesstandarder: <a hreflang="en" href="https://iabeurope.eu/transparency-consent-framework/">Transparency and Consent Framework (TCF)</a>, <a hreflang="en" href="https://iabtechlab.com/standards/ccpa/">CCPA Framework</a> och <a hreflang="en" href="https://iabtechlab.com/gpp/">Global Privacy Protocol (GPP)</a>.

Ramverken anger hur information om samtycke kodas och delas mellan webbplatser och tredjeparter. Vi börjar med att ta reda på vilka samtyckesstandarder som är vanligast bland tredjeparterna i vårt dataset. För att avgöra vilket ramverk en tredjepart använder tittar vi efter särskilda parametrar i anropens URL:er. Så här känner vi igen de olika standarderna:

- **TCF-standarden**: Vi känner igen TCF-ramverket genom att kontrollera om ett tredjepartsanrop innehåller parametrarna `gdpr` eller `gdpr_consent`, enligt specifikationen för IAB TCF.

- **GPP-standarden**: Vi känner igen GPP-ramverket genom att kontrollera om parametrarna `gpp` och `gpp_sid` finns med.

- **USP-standarden och icke-standardiserad USP**: Vi känner igen USP-standarden genom att kontrollera om ett anrop skickar parametern `us_privacy`, enligt definitionen i IAB:s CCPA Framework. Vi känner också igen icke-standardiserad USP genom att upptäcka samtyckessträngar som skickas i de icke-standardiserade parametrar som har identifierats i den <a hreflang="en" href="https://petsymposium.org/popets/2024/popets-2024-0120.pdf">tidigare forskningen</a>.

Vi analyserar hur vanliga samtyckessignaler är efter webbplatsernas rankning, efter tredjepartskategori och bland de tredjeparter som oftast tar emot samtycke.

### Förekomst av samtyckessignaler efter rankning

{{ figure_markup(
  image="consent-signal-prevalence-by-rank.png",
  caption="Förekomst av samtyckessignaler efter rankning.",
  description="Stapeldiagram över hur vanliga olika samtyckesstandarder är i tredjepartsanrop efter webbplatsernas rankning.",
  chart_url="https://docs.google.com/spreadsheets/d/e/2PACX-1vTrElluFB6gvlkt65HjzZMJ4PtgJ53tVnez46cBrhQNtNxUjDxvNPuS_xmlQBUmhSHZkOMAjd0bTJyr/pubchart?oid=2066656520&format=interactive",
  sheets_gid="1614774531",
  sql_file="consent_signal_prevalence_by_third_party_category.sql"
  )
}}

TCF är den dominerande samtyckesstandarden, särskilt bland de mest besökta webbplatserna. Där når den 36&nbsp;%, jämfört med 18&nbsp;% för alla webbplatser. Den högre användningen stämmer med att GDPR ställer hårdare krav på aktivt samtycke. USP-standarden är näst vanligast och används av 9–17&nbsp;% beroende på rankningsgrupp. Det speglar användningen av IAB:s ramverk för samtycke enligt CCPA, som togs fram till följd av den lagen. GPP är fortfarande ovanligt med 3–6&nbsp;%, trots målet att samla samtyckesramverken från olika jurisdiktioner.

### Samtyckesstandarder i olika kategorier

{{ figure_markup(
  image="consent-signal-prevalence-by-category.png",
  caption="Förekomst av samtyckessignaler efter kategori.",
  description="Stapeldiagram över hur vanliga olika samtyckesstandarder är i olika tredjepartskategorier.",
  chart_url="https://docs.google.com/spreadsheets/d/e/2PACX-1vTrElluFB6gvlkt65HjzZMJ4PtgJ53tVnez46cBrhQNtNxUjDxvNPuS_xmlQBUmhSHZkOMAjd0bTJyr/pubchart?oid=828032137&format=interactive",
  sheets_gid="1614774531",
  sql_file="consent_signal_prevalence_by_third_party_category.sql"
  )
}}

Olika kategorier av tredjeparter föredrar olika samtyckesstandarder. Kategorin sociala medier har till exempel högst andel TCF, medan annonsleverantörer har en jämnare blandning av GPP, USP-standarden och en mindre andel TCF. Analysleverantörer använder främst GPP.

### Tredjeparterna som tar emot flest samtyckessignaler

{{ figure_markup(
  image="consent-signal-prevalence-by-domain.png",
  caption="Förekomst av samtyckessignaler efter domän.",
  description="Stapeldiagram över de tredjeparter som tar emot flest samtyckessignaler.",
  chart_url="https://docs.google.com/spreadsheets/d/e/2PACX-1vTrElluFB6gvlkt65HjzZMJ4PtgJ53tVnez46cBrhQNtNxUjDxvNPuS_xmlQBUmhSHZkOMAjd0bTJyr/pubchart?oid=1262795614&format=interactive",
  sheets_gid="1788947788",
  sql_file="consent_signals_by_parameter_and_domain_optimized.sql"
  )
}}

Bland de högst placerade webbplatserna tar `pubmatic.com` emot flest samtyckessignaler, med `adservice.google.com` på andra plats. Merparten av de domäner som tar emot flest samtyckessignaler tillhör annons- och annonsteknikleverantörer: annonsbörser, DSP:er och annonsservrar. Det är logiskt, eftersom tredjepartsleverantörer av annonser och analys i många jurisdiktioner måste få användarnas samtycke innan de använder deras uppgifter för annonser och andra ändamål.

## Inkludering

Som i exemplet tidigare kan `example.com` (förstapart) visa en bild från `awesome-cats.edu` (tredjepart) med en `<img>`-tagg. Det räknas som direkt inkludering. Om bilden i stället laddades av ett tredjepartsskript på webbplatsen via `XMLHttpRequest` skulle det räknas som indirekt inkludering. Tredjeparter som inkluderas indirekt kan i sin tur inkludera fler tredjeparter. Ett tredjepartsskript som ligger direkt på webbplatsen kan till exempel ladda in ännu ett tredjepartsskript. I det här kapitlet gör vi en enkel analys av hur djupa inkluderingskedjorna är.

{{ figure_markup(
  image="median-depth-tp-inclusion-chains.png",
  caption="Mediandjup i tredjeparternas inkluderingskedjor.",
  description="Stapeldiagram över mediandjupet i inkluderingskedjan.",
  chart_url="https://docs.google.com/spreadsheets/d/e/2PACX-1vTrElluFB6gvlkt65HjzZMJ4PtgJ53tVnez46cBrhQNtNxUjDxvNPuS_xmlQBUmhSHZkOMAjd0bTJyr/pubchart?oid=692408075&format=interactive",
  sheets_gid="1518420053",
  sql_file="inclusion_chain.sql"
  )
}}

Mediandjupet i inkluderingskedjan är 3, vilket betyder att de flesta tredjeparter laddar in minst en till på en webbsida. Det största djupet är 2&nbsp;285.

## Slutsats

Våra resultat visar att tredjeparter finns överallt på webben och att användningen blir allt mer koncentrerad. Fler än nio av tio webbsidor har en eller flera tredjeparter. Mediantalet unika tredjepartsdomäner har minskat jämfört med året innan, men det totala antalet anrop från tredjeparter har ökat betydligt. Det tyder på att enskilda leverantörer skickar fler anrop per sida.

När det gäller samtycke är TCF den dominerande standarden i alla rankningsgrupper. Bland enskilda tredjeparter tar `pubmatic.com`, `adservice.google.com` och andra annonsteknikdomäner emot flest samtyckessignaler.

Att det blir vanligare att dölja tredjeparter, till exempel med CNAME-maskering och spårning på serversidan, gör dem mindre synliga i mätningar på klientsidan. Det tyder på att våra resultat är en nedre gräns för hur vanliga de faktiskt är.
