# Kuidas oma aju Claude'iga ühendada

Ühe korra töö, umbes 15 minutit. Pärast seda alustad iga päev ühe klõpsuga.

Vaja on kahte kontot: **GitHub** (sinna elab aju) ja **Claude** (see loeb ja kirjutab aju).

---

## 1. Tee mallist oma aju (GitHub)

1. Logi sisse github.com-i. Kui kontot pole, tee tasuta konto.
2. Ava mall: **github.com/sandramusta/aju-template**
3. Vajuta roheline nupp **Use this template → Create a new repository**.
4. **Repository name:** näiteks `minu-aju`.
5. Vali **Private**. See on kohustuslik — aju on sinu oma, mitte avalik.
6. Vajuta **Create repository**.

Nüüd on sul oma aju koopia. Mallis tehtud hilisemad muudatused sinu ajju ise ei jõua, ja sinu muudatused ei jõua mallijuurde tagasi.

---

## 2. Ühenda GitHub Claude'iga (ühe korra)

1. Ava **claude.ai/code** ja logi sisse.
2. Esimesel korral küsib Claude, kas ühendada GitHub. Vajuta ühenda ja kinnita GitHubis.
3. GitHub küsib, kuhu paigaldada **Claude GitHub App**. Vali **Only select repositories** ja vali ainult oma aju (`minu-aju`).

> **Miks ainult üks repo?** Siis näeb Claude ainult sinu aju, mitte kõike muud, mis su GitHubis on. Hiljem saad juurde lisada.

> Kui kasutad ettevõtte Team- või Enterprise-kontot ja GitHubi ühendamine ei tööta, peab admin selle enne lubama.

---

## 3. Alusta vestlust

claude.ai/code avalehel on kirjakasti all rida nuppe. Vasakult paremale:

| Nupp | Mida see tähendab | Mida valida |
|---|---|---|
| ☁ **Auto / Default** | **Keskkond.** Pilvearvuti, kus Claude töötab: mis sinna on paigaldatud ja kuhu internetti ta tohib minna. | **Auto** või **Default**. Ära muuda. |
| 📘 **repo nimi** | **Milline repo** vestlusse kaasa tuleb. | **Sinu aju** (`minu-aju`). |
| ⑂ **main** | **Haru** ehk millisest versioonist alustatakse. | **main** — see on põhiversioon. |
| **Opus / Sonnet** | **Mudel** ja kui palju ta mõtleb. | Jäta nii, nagu on. |
| **Auto / Accept edits / Plan** | **Luba.** Kui palju Claude tohib ilma küsimata teha. | **Auto**. Kui seda pole, siis **Accept edits**. |

Siis kirjuta esimene lause:

> *Loe mu aju läbi ja ütle, mis siin on ja mis on veel tühi.*

### Keskkond lahti seletatuna

- **Default** — tavaline pilvearvuti. Tal on piiratud internet: GitHub ja tavalised programmide allalaadimise kohad. Ajuga töötamiseks rohkem vaja ei ole.
- **Auto** — Claude valib keskkonna ise. Kui sa pole midagi oma tarbeks seadistanud, kasutab ta Default'i (seda näitab ka „Will use Default").
- **Local** — Claude töötab sinu enda arvutis. Ainult töölauaäpiga. **Algajale mitte** — siis näeb AI su arvuti faile.
- **New environment** — oma keskkond lisaseadetega. Algajale pole vaja.

Keskkonna saab valida ainult enne esimest sõnumit. Hiljem see nupp kaob.

---

## 4. Lõpeta salvestamisega

Claude teeb muudatused oma koopias ehk **kõrvalharus**. Põhiversiooni (main) need ise ei lähe.

Kui lõpetad, ütle:

> *Salvesta kõik muudatused GitHubi põhiversiooni.*

Kui seda ei ütle, jäävad muudatused kõrvalharusse ja järgmine vestlus ei pruugi neid näha.

Vahel pakub Claude nuppu **Create PR**. PR ehk *pull request* on ettepanek muudatused põhiversiooni viia. Ajuga töötades seda vaja ei ole — lihtsam on öelda „salvesta põhiversiooni".

---

## Kui midagi ei tööta

| Mis juhtub | Mida teha |
|---|---|
| Repo nime nimekirjas pole | Claude GitHub App pole sellele repole paigaldatud. Ava github.com → **Settings → Applications → Installed GitHub Apps → Claude → Configure** ja lisa repo. |
| „No linked GitHub account" | GitHub pole ühendatud. Ühenda uuesti claude.ai/code lehel. |
| Claude ütleb, et ta ei saa salvestada (push) | Ütle: *„Salvesta muudatused oma harusse ja ütle, mis haru nimi on."* Siis vaata sama asja koos koolitajaga. |
| Muudatused kadusid | Need on tõenäoliselt kõrvalharus. Ütle: *„Vaata, kas mõnes harus on muudatusi, mis pole main'is."* |
