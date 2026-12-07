---
name: veebilehe-ulevaatus
description: Vaata veebileht või äpp üle enne avaldamist ja hiljem korrapäraselt. Kaardista, mida leht külastajast kogub ja kuhu andmed lähevad, ja kontrolli GDPR-i, küpsiste, ettevõtte andmete, müügi, AI ja ligipääsetavuse nõudeid ELis ja Eestis. Kasuta, kui kasutaja ütleb „vaata leht üle", „kas mu leht on korras", „kuhu andmed lähevad", „kas mul on küpsiste akent vaja", „privaatsustingimused", enne lehe avaldamist või kui lehele lisandub vorm, piksel, analüütika, vestlusaken või makse.
---

# Veebilehe ülevaatus

Vaatab ühe lehe või äpi üle ja kirjutab aruande: mida leht kogub, kuhu andmed lähevad, mis on
korras, mis on puudu ja mida peab kasutaja ise kontrollima. **Ära muuda lehte enne, kui kasutaja
on aruande läbi vaadanud ja parandused heaks kiitnud.**

See ei ole juriidiline nõu. Kui leht töötleb terviseandmeid, laste andmeid, makseandmeid või
palju isikuandmeid, soovita juristi ja andmekaitse mõjuhinnangut.

## Millal

- Enne uue lehe või äpi avaldamist
- Kui lehele lisandub vorm, analüütika, piksel, vestlusaken, video, kaart, broneerimine või makse
- Kui vahetad majutajat või paketti (näiteks tasuline pakett tasuta asemel)
- Iga 6 kuu tagant

## 1. Kaardista andmete teekond

Loe lehe kood läbi (repo, kaust või fail). Kui leht on live, vaata ka live-lehte. Otsi:

| Otsi | Näiteks |
|---|---|
| Vormid ja kuhu need saadavad | `<form>`, `fetch(`, `/api/`, vormiteenused, e-posti saatmine (Resend, Brevo), andmebaas (Supabase, Lovable Cloud), tabel, CRM |
| Välised skriptid | `<script src="https://…">` |
| Pikslid ja reklaamijälgimine | Meta (`fbq`, `connect.facebook.net`), Google (`gtag`, `googletagmanager`), LinkedIn Insight, TikTok |
| Analüütika | Google Analytics, Vercel Web Analytics, Plausible, Hotjar, Clarity |
| Manused, mis ühenduvad teise serveriga | YouTube, Vimeo, Google Maps, Calendly, vestlusaken |
| Fondid väliselt serverilt | `fonts.googleapis.com`, `fonts.gstatic.com` |
| Brauserisse salvestamine | küpsised (`document.cookie`), `localStorage`, `sessionStorage` |
| Saladused koodis | API-võtmed, paroolid, tokenid lehe koodis |
| Majutaja | Vercel, Netlify, Cloudflare, Lovable, GitHub Pages, Zone vms |

Tee tabel:

| Mis | Mida kogub | Kuhu läheb (teenus, riik) | Leping (DPA) olemas? | Nõusolek vaja? |
|---|---|---|---|---|

Kui sa ei tea, kas teenusel on leping või kus ta andmeid hoiab, kirjuta „kontrolli ise" ja ütle,
kust vaadata (teenuse DPA leht, privaatsuspoliitika, hinnaleht). Ära oleta.

## 2. Kontrollnimekiri

### A. Isikuandmed (GDPR)

- **Privaatsusteave lehel** (GDPR art 13). Seal peab olema: kes on vastutav (ettevõtte nimi ja
  kontakt), milliseid andmeid kogutakse, milleks, mis alusel (nõusolek, leping, õigustatud huvi),
  kellele need edastatakse (teenused), kas need lähevad EList välja, kui kaua neid hoitakse,
  inimese õigused (tutvuda, parandada, kustutada, vastu vaielda) ja õigus pöörduda Andmekaitse
  Inspektsiooni poole (aki.ee). Teave peab kirjeldama seda, mida leht päriselt teeb.
- **Leping iga teenusega, kes andmeid sinu eest töötleb** (art 28): majutaja, vormiteenus, e-post,
  andmebaas, CRM, analüütika. Ka majutaja vajab lepingut, sest ta näeb külastaja IP-aadressi.
  Tasuta pakettidel lepingut sageli ei ole (näiteks Vercel Hobby, Lovable Free ja Pro).
- **Andmed EList välja** (art 44 jj): USA teenuse puhul peab lepingus olema alus (EL-USA
  andmekaitseraamistik või standardsed lepingutingimused).
- **Küsi ainult vajalikku.** Vormi iga väli peab olema põhjendatud.
- **Säilitamine.** On kirjas, kui kaua vastuseid hoitakse ja mis saab neist kampaania lõppedes.
  Kasutamata leht, mis kogub andmeid, tehakse mitteaktiivseks.
- **Turvalisus.** HTTPS, vormi sisestuste kontroll (kohustuslikud väljad, tüüp, pikkus), kontroll ka
  serveris, mitte ainult brauseris. Lehe koodis ei ole võtmeid ega paroole. Failide üleslaadimine
  ainult sisselogimisega.

### B. Küpsised ja jälgimine (ePrivacy direktiiv, Eestis elektroonilise side seadus)

- Toimimiseks vajalikud küpsised (sisselogimine, ostukorv, keelevalik, nõusoleku meelespidamine)
  ei vaja nõusolekut.
- Statistika ja reklaami küpsised ning pikslid vajavad nõusolekut **enne** käivitumist.
- Nõustu ja keeldu on sama lihtsad. Statistika ja reklaami saab valida eraldi.
- Nõusolekut saab hiljem muuta (näiteks link jaluses „Küpsiste seaded").
- „Keeldun" peab päriselt blokeerima. Kontrolli: keeldu ja vaata, kas piksel ikka laadib.
- Kui küpsiseid ega jälgimist ei ole, pole akent vaja. Ütle see privaatsusteabes.
- Välised fondid ja videod saadavad külastaja IP teisele firmale ka ilma küpsisteta. Fondid
  pane lehe enda serverisse. YouTube'i puhul `youtube-nocookie.com` ja mainimine privaatsusteabes.

### C. Ettevõtte andmed lehel (e-kaubanduse direktiiv, Eestis infoühiskonna teenuse seadus)

- Ettevõtte nimi, registrikood, aadress ja e-post on lehel leitavad.
- Kui oled käibemaksukohustuslane, ka KMKR number.

### D. Kui lehel müüakse tarbijale

- Hind koos käibemaksuga ja kõik lisatasud on enne tellimist näha.
- Müügitingimused, tarne ja **14-päevane taganemisõigus** (Eestis võlaõigusseadus), kui see kehtib.
- Tellimisnupp ütleb selgelt, et see tähendab maksmist (näiteks „Telli ja maksa").
- Uudiskiri: eraldi linnuke, vaikimisi märkimata. Tellimine ei ole uudiskirjaga nõustumine.

### E. AI lehel (EL tehisintellekti määrus, art 50, kehtib alates 2.08.2026)

- AI-vestlusakna juures on selgelt öeldud, et inimene räägib AI-ga.
- Kui lehel on AI-ga tehtud pilt, video või hääl, mis võib eksitada (näeb välja nagu päris
  inimene või sündmus), on see märgitud.

### F. Ligipääsetavus (Euroopa ligipääsetavuse akt, alates 28.06.2025)

- Kehtib e-kaubanduse teenustele, kui ettevõte ei ole mikroettevõte (vähem kui 10 töötajat ja
  käive või bilanss kuni 2 mln eurot). Mikroettevõtetele on see soovitus.
- Pildil on alt-tekst, tekst ja taust on piisava kontrastiga, lehte saab kasutada klaviatuuriga,
  vormiväljadel on sildid.

## 3. Aruanne

Kirjuta aruanne kolmes osas, tähtsuse järjekorras:

1. **Puudu või vale.** Mis, miks see oluline on ja kuidas parandada.
2. **Kontrolli ise.** Mida sa koodist ei näe: lepingud, teenuste seaded, kas Analytics on sisse
   lülitatud, kes näeb vastuseid.
3. **Korras.**

Siis küsi, kas teha parandused. Muuda alles loa peale.

Salvesta aruanne ajju selle lehe juurde, failina `ulevaatus-AAAA-KK-PP.md`. Lisa sinna andmete
teekonna tabel. Järgmisel ülevaatusel võrdle eelmisega: mis lisandus, mis kadus.

## Privaatsusteabe mall

Kohanda lehe järgi. Jäta välja read, mida lehel ei ole.

```text
Privaatsus

Lehte haldab [ettevõte], registrikood [kood]. Kontakt: [e-post].

[Kui küpsiseid ega jälgimist ei ole:] Leht ei kasuta küpsiseid ega reklaamijälgimist.

Lehte majutab [majutaja]. Lehe edastamiseks ja turvalisuseks töötleb [majutaja] tehnilisi
päringuandmeid, sealhulgas IP-aadressi ja aega.

[Analüütika:] Külastuste statistikat kogume [teenus]. [Kui küpsisteta: See ei kasuta küpsiseid.]

[Vorm:] Vormi kaudu saadetud [andmed] kasutame [eesmärk]. Neid hoiab [teenus] ja kustutame
[millal].

[Piksel nõusolekul:] Sinu nõusolekul kasutame [piksel], et mõõta reklaamide tulemusi. Nõusolekut
saad muuta lingiga „Küpsiste seaded".

Oma andmete kohta küsimiseks, nende parandamiseks või kustutamiseks kirjuta [e-post]. Kaebusega
võid pöörduda Andmekaitse Inspektsiooni poole (aki.ee).
```
