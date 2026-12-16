# Restricted Cloud Run hozzáférés – hibaelhárítás lépésről lépésre

A korábbi feladat elkészítése óta megváltozott a Google Agent Studio felépítése és a webalkalmazások létrehozásának folyamata.

A korábbi felületen a már elkészített promptból közvetlenül, a Deploy as app lehetőséggel lehetett webalkalmazást létrehozni. Az új felületen a webalkalmazások készítése már külön az App builder felületen történik.

Ezért a korábban elkészített prompt önmagában már nem elegendő a teljes folyamat elvégzéséhez. Az alkalmazást az új felületen kell létrehozni, a mentett prompt felhasználásával.

A továbbiakban már ezt az új folyamatot követem.

## 1. A probléma

A korábban telepített webalkalmazás közvetlen megnyitásakor hozzáférési hiba jelentkezett.

A telepítés során a **Require authentication (via Identity Aware Proxy)** hozzáférési módot választottam, mert nem szerettem volna nyilvánosan elérhetővé tenni az alkalmazást.

Az Agent Studio felületén az **Open** gombra kattintva azonban a következő hiba jelent meg:

<img width="708" height="596" alt="Képernyőfotó 2026-12-14 - 16 48 11" src="https://github.com/user-attachments/assets/7864bb14-39a6-4ad1-86bf-c97b1b834e73" />

A Google dokumentációja alapján a Public Preview verzióban a hozzáférés kezelése korlátozott. A probléma megoldásához ezért a Cloud Shellen keresztüli helyi proxy használatát választottam.

A cél az volt, hogy az alkalmazás továbbra se legyen nyilvánosan elérhető, de a saját Google-fiókommal használni tudjam.

**Hivatalos forrás:** [Deploy a prompt as a web application – Google Cloud](https://docs.cloud.google.com/gemini-enterprise-agent-platform/agent-studio/deploy-vais-prompt)

## 2. A webalkalmazás megnyitásának ellenőrzése

Létrehoztam és mentettem a korábbi promptot:

<img width="550" height="451" alt="Képernyőfotó 2026-12-14 - 16 35 49" src="https://github.com/user-attachments/assets/61a16e0e-85c1-4c0f-8c1c-fed28d18c17e" />

Ezután az App builder felületén elindítottam az applikáció konfigurálását és a mentett prompt hozzárendelését:

<img width="1116" height="607" alt="Képernyőfotó 2026-12-14 - 16 39 01" src="https://github.com/user-attachments/assets/a4a1329f-77f6-4c7c-9889-3cc50c3deadd" />

<img width="1135" height="714" alt="Képernyőfotó 2026-12-14 - 16 41 19" src="https://github.com/user-attachments/assets/679a1743-f264-4471-aebe-e499ce1db010" />

A közvetlen megnyitáskor a **You don't have access** hiba jelenhet meg.

Ennek oka, hogy a projekt Owner szerepköre önmagában nem biztosít hozzáférést az IAP által védett webalkalmazáshoz.

## 3. Cloud Shell megnyitása és Cloud Run jogosultságok beállítása

A következő lépésben a Google Cloud Console felületén megnyitottam a Cloud Shellt.

<img width="253" height="114" alt="Képernyőfotó 2026-12-14 - 16 48 39" src="https://github.com/user-attachments/assets/1f1c317b-d7d0-401f-84d3-67db020b456d" />

A Cloud Shellben először megadtam a saját projekt és a webalkalmazás adatait.


```bash
REGION="europe-west4"
PROJECT_ID="SAJAT_PROJEKT_ID"
EMAIL="SAJAT_GOOGLE_FIÓK_EMAIL"
SERVICE_NAME="CLOUD_RUN_SZOLGALTATAS_NEVE"
```

Ezután a következő parancsokat futtattam le egymás után.

**1. IAP kikapcsolása**

```bash
gcloud run services update "${SERVICE_NAME}" \
  --region="${REGION}" \
  --project="${PROJECT_ID}" \
  --no-iap
```

<img width="951" height="134" alt="Képernyőfotó 2026-12-14 - 16 53 13" src="https://github.com/user-attachments/assets/02314a24-3a67-4231-8baa-4db33a632cd8" />

**2. Cloud Run Invoker jogosultság hozzáadása**

```bash
gcloud run services add-iam-policy-binding "${SERVICE_NAME}" \
  --region="${REGION}" \
  --project="${PROJECT_ID}" \
  --member="user:${EMAIL}" \
  --role="roles/run.invoker"
```
<img width="1095" height="198" alt="Képernyőfotó 2026-12-14 - 16 53 52" src="https://github.com/user-attachments/assets/0097d8ff-e68c-4b38-b7f0-26df55f8b7a6" />


**3. Helyi proxy elindítása**

```bash
gcloud run services proxy "${SERVICE_NAME}" \
  --region="${REGION}" \
  --project="${PROJECT_ID}"
```

<img width="1049" height="80" alt="Képernyőfotó 2026-12-14 - 16 54 20" src="https://github.com/user-attachments/assets/b54651fd-7345-4c0a-af33-203bdac8739f" />

Az első parancs kikapcsolja a Cloud Run szolgáltatáson közvetlenül beállított IAP-védelmet. A második parancs a saját Google-fiókomnak ad Cloud Run Invoker jogosultságot.

Fontos, hogy az IAP kikapcsolása nem jelenti automatikusan a szolgáltatás nyilvánossá tételét. A hozzáférést továbbra is az IAM jogosultságok szabályozzák. Ellenőrizni kell, hogy a szolgáltatáshoz nincs-e `allUsers` számára hozzáférés engedélyezve.


## 4. A proxy működésének ellenőrzése

A harmadik parancs elindítása után a Cloud Shellben a következőhöz hasonló üzenet jelenik meg:

```text
http://127.0.0.1:8080 proxies to https://....run.app
```

Ez azt jelenti, hogy a helyi proxy elindult, és továbbítja a kéréseket a Cloud Run szolgáltatás felé.

A terminált ebben az állapotban nyitva kell hagyni, mert a proxy csak addig működik, amíg a parancs fut.

## 5. Web Preview megnyitása

A következő lépésben a Cloud Shell böngészős előnézetét használtam.

1. A Cloud Shell eszköztárában kattintottam a **Web Preview** ikonra.
2. A **Preview on port 8080** lehetőséget választottam.
3. Megnyílik egy új böngészőlap a helyi proxyhoz tartozó címmel.

<img width="388" height="116" alt="Képernyőfotó 2026-12-14 - 16 54 48" src="https://github.com/user-attachments/assets/282302df-94cf-424c-8814-9f640513af4c" />

A cím így nézett ki:

```text
https://8080-cs-....cloudshell.dev/?authuser=0
```

A `?authuser=0` részt törölni kell a címből.

Ezután a Manage web app ablakban található **Secret Key** értékét kell hozzáadni a címhez:

```text
https://8080-cs-....cloudshell.dev/?key=SECRET_KEY
```

A Secret Key személyes hozzáférési adat, ezért nem osztom meg nyilvánosan a GitHub-repozitóriumba.


## 6. Az alkalmazás tesztelése

A megfelelő URL megnyitása után elérhetővé vált a korábban létrehozott borászati alkalmazás.

<img width="1363" height="795" alt="Képernyőfotó 2026-12-14 - 16 56 03" src="https://github.com/user-attachments/assets/ace25933-5baf-4271-a03c-5c2b6785d2ed" />

A Cloud Shell proxy és a Web Preview használatával sikerült megnyitni a webalkalmazást. Az oldal betöltődött, és a felhasználói felület is megjelent.

A tesztelés során azonban kiderült, hogy az alkalmazás elemzési funkciója nem működik megfelelően. Csak a korábban lefuttatott szőlőfajta elemzése jelent meg de más szőlő nevének megadása után az elemzés nem futott le, így a várt szakmai leírás sem jelent meg.

Ez azt mutatta, hogy a webalkalmazás elérése önmagában még nem jelenti azt, hogy a Gemini modell meghívása is megfelelően működik.
