# MTANGI EXPRESS – Jinsi ya kupata APK kwa kutumia simu pekee

Mradi huu una workflow inayoweza kujenga APK kwenye GitHub Actions bila kompyuta. Unahitaji akaunti ya GitHub na intaneti.

## Hatua za kutumia simu ya Android
1. Pakua ZIP ya mradi huu na uifungue (Extract) kwa Files/ZArchiver.
2. Fungua github.com kwenye Chrome na uingie au tengeneza akaunti.
3. Tengeneza repository mpya iitwayo `mtangi-express` (unaweza kuchagua Private).
4. Tumia **Add file > Upload files** na pakia yaliyomo ndani ya folda ya mradi uliyo-extract. Hakikisha `.github/workflows/build-apk.yml` imepakiwa pia. Kama GitHub haionyeshi mafaili yanayoanza na nukta, tumia GitHub mobile/desktop site au tengeneza workflow hiyo kwenye GitHub kupitia **Add file > Create new file**, kisha weka path `.github/workflows/build-apk.yml` na maudhui yaliyo kwenye faili hilo.
5. Bonyeza **Commit changes**.
6. Fungua repository > **Actions**. Workflow ya “Build MTANGI EXPRESS APK” itaanza yenyewe. Subiri imalize kwa alama ya kijani.
7. Fungua run iliyokamilika, shuka sehemu ya **Artifacts**, pakua `MTANGI-EXPRESS-APK` na extract ZIP yake.
8. Fungua `app-debug.apk` kwenye simu, ruhusu Chrome/Files kusakinisha apps kutoka chanzo hicho ikiwa Android itauliza, kisha Install.

## Muhimu
- Hii ni debug APK ya majaribio; si toleo la Play Store.
- Game inahitaji intaneti ili kupakia ramani ya satellite na Leaflet.
- Ramani ni picha za Esri na upatikanaji wake unategemea huduma/masharti yao.
- Simulator hii ni toleo la mwanzo la 2D lenye ramani na udhibiti wa basi; si mchezo kamili wa 3D.
