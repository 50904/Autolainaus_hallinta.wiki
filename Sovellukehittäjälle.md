Sovelluksen rakenne
Sovellus on Pyhton 3.12 -versiolla kirjoitettu PySide6-sovellus. Se on muutettu ajettavaksi tiedostoksi PyInstaller-ohjelmalla ja siitä on tehty NSIS-asennuspaketti. Sovelluksen lähdekoodi on tallennettu tähän repositoriioon. Mukana ovat myös PyInstallerin ja NSIS:n konfiguraatiotiedostot. Lähdekoodi koostuu seuraavista tiedostoista ja hakemistoista:

```Python
# -*- mode: python ; coding: utf-8 -*-


a = Analysis(
    ['administrative.py'],
    pathex=[],
    binaries=[],
    datas=[],
    hiddenimports=[],
    hookspath=[],
    hooksconfig={},
    runtime_hooks=[],
    excludes=[],
    noarchive=False,
    optimize=0,
)
pyz = PYZ(a.pure)

exe = EXE(
    pyz,
    a.scripts,
    [],
    exclude_binaries=True,
    name='administrative',
    debug=False,
    bootloader_ignore_signals=False,
    strip=False,
    upx=True,
    console=True,
    disable_windowed_traceback=False,
    argv_emulation=False,
    target_arch=None,
    codesign_identity=None,
    entitlements_file=None,
)
coll = COLLECT(
    exe,
    a.binaries,
    a.datas,
    strip=False,
    upx=True,
    upx_exclude=[],
    name='administrative',
)

```
Konfiguraatiotiedostossa olevaan `datas`-listaan tarvittavat lisätiedostot, kuten asetustiedostot jne. Tiedostot saadaan myös poistettua Python-konsolin lopullisesta versiosta.

### Tiedostojen lisääminen asennuspakettiin

Seuraavassa kuvassa näkyy pyinstallerin luoma `dist` -hakemisto resurssien hallinnasta katsottuna. Sovelluksen vaatimat kirjastot ja moduulit on pakattu `internal`-kansioon`.`pyd`-muodossa. Sovelluksen koodi on käännetty `.exe`-tiedostoksi `administrative.exe`. Asetustiedosto `setting.json` on luotu sovelluksesta käsin. Se olisi voitu myös kopioida käännöksen yhteydessä lisäämällä `datas=[]-listaan nimi ja suhteellinen polku suhteessa `.exe`-tiedostoon. Nimi ja polku määritellään monikkona (tuple), esim. datas=[('settings.json', '.')],`.

PyInstaller-ohjelman dokumentaation mukaan resurssit, kuten kuva- ja äänitiedostot kannattaa tallentaa saman nimiseen kansioon, kuin mitä lähdekoodissa on käytetty. Esim `noPicture.png`, joka sijaitsee repositorion `uiPictures`-kansiossa voidaan kopioida sovellukseen seuraavalla monikolla `('uiPictures\noPicture.png', 'uipictures')`. Jokerimerkkien avulla voidaan kopioda kaikki tietyn tyyppiset tiedostot esim. png-kuvatiedostot `('uiPictures\*png', 'uipictures')`. PyInstallerissa voidaan käyttää hakemistoerottimena sekä Windowsia `\`-merkkiä, että muissa käyttöjärjestelmissä `/`-merkkiä. Huomaa, että nykyisin `\` on myös erikoismerkkine tunniste (escape character), jolloin kenoviiva on `\\`. Tämä saattaa aiheuttaa ongelmia käännöksen suorittamisessa, joten kannattaa käyttää kauttaviivaa `/`. 

Sovellus ei kuitenkaan aina osaa hakea tiedostoja `_internal`-kansiosta. Autolainaussovelluksen kuva- ja äänikansiot kopioidaan enne lopullista jakelupaketin tekoa sovelluksen kansioon, joka on hallintasovelluksessa `dist\administrative`. Myös `settings.json`-tiedoston voi kopioida, jolloin sovelluksessa on oletusarvot sisältävä asetustiedosto valmiina. 

# Asennusohjelman rakentaminen
Sovelluksen asentaminen tapahtuu **NSIS**-ohjelman avulla. Repositoriossa on `template.nsi`-skripti, joka sisältää tarvittavat tiedot varsinaisen asennusskriptin rakentamiseen. Varsinainen asennusskripti on `administative.nsi`. Asiakasohjelman repositoriossa on vastaava asennuskriptit.

Asennusskriptit käännetään asennusohjelmaksi joko NSIS-ohjelmassa valitsemalla **Compile NSI scripts**. Sovellukselle voi myös tehdä yksinkertaisen asennuspaketin kopioimalla repositorion `dist\administrative`-hakemiston sisällön ja tekemällä siitä **zip**-pakatun tiedoston ja käyttämällä NSIS-ohjelman toimintoa `Installer based on.ZIP file`.