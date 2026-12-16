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

## 3. Cloud Shell megnyitása

A következő lépésben a Google Cloud Console felületén megnyitottam a Cloud Shellt.

<img width="410" height="367" alt="Képernyőfotó 2026-12-14 - 16 41 53" src="https://github.com/user-attachments/assets/93f31ed6-c1e9-40f8-b8de-58f3d353b39b" />

1. Lépj vissza az Agent Studio **Manage web app** ablakához.
2. A webalkalmazás sorának végén kattints a három pontra (**⋮**).
3. Válaszd a **Set up local access via Cloud Shell** lehetőséget.
4. A Cloud Shell megnyílik.

A Google leírása szerint a rendszer automatikusan átadja a szükséges parancsot a terminálnak. Nálam ez nem történt meg, ezért a hozzáférést manuálisan állítottam be.

*Ide kerül a Set up local access via Cloud Shell menüpont képernyőképe.*

## 4. A Cloud Run jogosultságok beállítása

A Cloud Shellben először megadtam a saját projekt és a webalkalmazás adatait.

A következő változókat a saját Google Cloud projekted adataival kell kitölteni:

```bash
REGION="europe-west4"
PROJECT_ID="SAJAT_PROJEKT_ID"
EMAIL="SAJAT_GOOGLE_FIÓK_EMAIL"
SERVICE_NAME="CLOUD_RUN_SZOLGALTATAS_NEVE"
```

Az adatokat a Google Cloud Console, illetve a Manage web app ablak alapján lehet megadni.

| Változó | Jelentése |
|---|---|
| `REGION` | A telepítéskor választott régió |
| `PROJECT_ID` | A Google Cloud projekt azonosítója |
| `EMAIL` | A használt Google-fiók e-mail-címe |
| `SERVICE_NAME` | A Cloud Run szolgáltatás neve |

Ezután a következő parancsokat futtattam le egymás után.

**1. IAP kikapcsolása**

```bash
gcloud run services update "${SERVICE_NAME}" \
  --region="${REGION}" \
  --project="${PROJECT_ID}" \
  --no-iap
```

**2. Cloud Run Invoker jogosultság hozzáadása**

```bash
gcloud run services add-iam-policy-binding "${SERVICE_NAME}" \
  --region="${REGION}" \
  --project="${PROJECT_ID}" \
  --member="user:${EMAIL}" \
  --role="roles/run.invoker"
```

**3. Helyi proxy elindítása**

```bash
gcloud run services proxy "${SERVICE_NAME}" \
  --region="${REGION}" \
  --project="${PROJECT_ID}"
```

Az első parancs kikapcsolja a Cloud Run szolgáltatáson közvetlenül beállított IAP-védelmet. A második parancs a saját Google-fiókomnak ad Cloud Run Invoker jogosultságot.

Fontos, hogy az IAP kikapcsolása nem jelenti automatikusan a szolgáltatás nyilvánossá tételét. A hozzáférést továbbra is az IAM jogosultságok szabályozzák. Ellenőrizni kell, hogy a szolgáltatáshoz nincs-e `allUsers` számára hozzáférés engedélyezve.

*Ide kerül a három sikeresen lefuttatott parancs képernyőképe.*

## 5. A proxy működésének ellenőrzése

A harmadik parancs elindítása után a Cloud Shellben a következőhöz hasonló üzenet jelenik meg:

```text
http://127.0.0.1:8080 proxies to https://....run.app
```

Ez azt jelenti, hogy a helyi proxy elindult, és továbbítja a kéréseket a Cloud Run szolgáltatás felé.

A terminált ebben az állapotban nyitva kell hagyni, mert a proxy csak addig működik, amíg a parancs fut.

*Ide kerül a Cloud Shellben megjelenő proxyüzenet képernyőképe.*

## 6. Web Preview megnyitása

A következő lépésben a Cloud Shell böngészős előnézetét használtam.

1. A Cloud Shell eszköztárában kattints a **Web Preview** ikonra.
2. Válaszd a **Preview on port 8080** lehetőséget.
3. Megnyílik egy új böngészőlap a helyi proxyhoz tartozó címmel.

A cím például így nézhet ki:

```text
https://8080-cs-....cloudshell.dev/?authuser=0
```

A `?authuser=0` részt törölni kell a címből.

Ezután a Manage web app ablakban található **Secret Key** értékét kell hozzáadni a címhez:

```text
https://8080-cs-....cloudshell.dev/?key=SECRET_KEY
```

A Secret Key személyes hozzáférési adat, ezért nem szabad megosztani vagy nyilvánosan feltölteni a GitHub-repozitóriumba.

*Ide kerül a Web Preview megnyitásának és a böngészőcímsor beállításának képernyőképe.*

## 7. Az alkalmazás tesztelése

A megfelelő URL megnyitása után elérhetővé vált a korábban létrehozott borászati alkalmazás.

A teszteléshez a szőlőfajta nevét adtam meg:

**Kadarka**

Ezután a **Submit** gombra kattintottam.

Az alkalmazás elkészítette a szőlőfajta rövid szakmai bemutatását, amely tartalmazta az eredetét, termesztési jellemzőit, valamint a szőlő és a belőle készült bor tulajdonságait és aroma- és ízjegyeit.

*Ide kerül a működő alkalmazás és a Kadarka elemzésének képernyőképe.*

## 8. A folyamat lezárása

A tesztelés befejezése után a Cloud Shellben a `Ctrl+C` billentyűkombinációval leállítottam a proxy futását.

A nem használt Cloud Run szolgáltatást szükség esetén törölni lehet, de előtte ellenőrizni kell, hogy valóban nincs már rá szükség.

A Google Cloud költségeinek ellenőrzéséhez a **Billing → Reports → Live costs by SKU** menüpontot használtam.

## 9. Összegzés

A közvetlen Cloud Run URL megnyitásakor jelentkező jogosultsági hibát a helyi Cloud Shell proxy használatával sikerült megkerülni.

A megoldás során módosítottam a Cloud Run szolgáltatás IAP-beállítását, hozzáadtam a saját Google-fiókomhoz a szükséges Invoker jogosultságot, majd elindítottam a helyi proxyt.

A Web Preview és a Secret Key használatával sikerült megnyitni és tesztelni a Gemini-alapú webalkalmazást.

A feladat során megismertem a Cloud Run hozzáférés-kezelését, az IAM jogosultságok beállítását, valamint a Cloud Shell proxy használatát.

**Fontos:** Ez a megoldás a Cloud Run IAM-alapú hozzáférésére épül, nem az eredeti IAP-védelem fenntartására. A két hozzáférési mód nem azonos.
