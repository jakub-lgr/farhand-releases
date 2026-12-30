# Farhand

Jednoduchá vzdálená pomoc v domácí síti. Z počítače s Windows ovládáš jiný
počítač s Windows, nebo telefon či tablet s Androidem. Zařízení se spojují přímo
mezi sebou a šifrovaně, bez cizích serverů a bez registrace.

Tady jsou jen hotové instalátory, zdrojový kód veřejný není.

## Stažení

| Zařízení | Soubor |
| --- | --- |
| Windows 10 a 11 (64bitové) | [Farhand-Setup.exe](https://github.com/jakub-lgr/farhand-releases/releases/latest/download/Farhand-Setup.exe) |
| Android 7 a novější, ovládání na dálku | [Farhand.apk](https://github.com/jakub-lgr/farhand-releases/releases/latest/download/Farhand.apk) |
| Android 7 a novější, jen ukázání obrazovky | [Farhand-Light.apk](https://github.com/jakub-lgr/farhand-releases/releases/latest/download/Farhand-Light.apk) |

**Kterou appku pro Android?** Farhand Light je pro telefon, který se nemá
ovládat, třeba kvůli bankovnictví. Umí jen ukázat obrazovku a nepotřebuje
Usnadnění.

Starší verze najdeš v [Releases](https://github.com/jakub-lgr/farhand-releases/releases).
Soubory `update.txt` a `android.txt` slouží jen automatickým aktualizacím.

## Jak začít

1. Nainstaluj Farhand na oba počítače. Program nemá placený podpis, takže před
   ním Windows můžou varovat: **Další informace → Přesto spustit**.
2. Na počítači, který potřebuje pomoct, otevři **Tento počítač**. Je tam jeho IP
   adresa a heslo.
3. Na svém počítači zadej v **Připojit se** tu adresu. Pak buď heslo, nebo pošli
   žádost, kterou někdo u druhého počítače do 60 sekund povolí.
4. Soubory pošleš tak, že je přetáhneš myší do okna. Mezi počítači je jde
   přetáhnout i z okna ven, k sobě.
5. Mezi počítači funguje i společná schránka na text a tlačítkem **Pustit
   zvuk** uslyšíš, co na druhém počítači hraje.

Dokud je někdo připojený, je na ovládaném zařízení lišta s jeho jménem
a tlačítkem **Odpojit**.

**Farhand pro Android:** po instalaci zapni Farhand v Usnadnění, appka tě tím provede.
Sdílení obrazovky musí člověk u zařízení při připojení potvrdit. Z Androidu se
jinam připojit nejde.

## Farhand Light

Zelená ikona. Kdo se připojí, obrazovku jen vidí: nemůže klepat, psát ani
posílat soubory. Na počítači musí být Farhand 0.4.0 nebo novější.

Jednou ho nastaví ten, kdo pomáhá, v **Nastavení** appky (za zámkem telefonu):

1. **Domácí Wi‑Fi.** Jinde se k telefonu nikdo nepřipojí. Název jiné Wi‑Fi jde
   napsat ručně, když telefon nastavuješ jinde, než se bude používat. Android
   kvůli názvu Wi‑Fi chce povolení přesné polohy a zapnutou polohu, samotnou
   polohu Farhand nečte.
2. **Povolené počítače.** Klepni na **Přidat počítač**, připoj se z něj adresou
   a heslem z telefonu a na telefonu ho potvrď. Ostatní počítače se nepřipojí
   ani se správným heslem.

Pak už stačí:

1. Otevřít na telefonu Farhand Light a říct adresu, která je na něm velkým písmem.
2. Připojit se na ni z povoleného počítače.
3. Na telefonu potvrdit sdílení obrazovky.

Připojit se jde, jen dokud je appka otevřená, nejdéle 15 minut. Sdílení ukončí
odpojení, ztráta Wi‑Fi nebo hodina provozu.

## Když se nejde připojit

- Obě zařízení musí být ve stejné domácí síti. Přes internet Farhand nefunguje.
- Na ovládaném zařízení musí být zapnuté **Povolit připojení**.
- Firewall musí na ovládaném počítači pustit příchozí port **TCP 47820**. Bránu
  Windows nastaví instalace, v jiném firewallu ho může být potřeba povolit ručně.
- Když Windows 11 program zablokuje bez možnosti pokračovat, jde o Inteligentní
  řízení aplikací, které nepodepsané programy nepouští.

## Aktualizace a odinstalace

Nové verze se hledají a instalují samy, na starším Androidu po potvrzení.
Zkontrolovat je můžeš v aplikaci. **Farhand Light se sám neaktualizuje:** stáhni
nový soubor a nainstaluj ho přes starou verzi, nastavení zůstane. Na Windows Farhand odinstaluješ v Nastavení
systému mezi aplikacemi, na Androidu jako každou jinou appku.

---

**In English:** Farhand is simple remote help for your home network. Control
another Windows PC or an Android device from your Windows PC, directly and
encrypted, with no outside servers. Farhand Light is a separate Android app that
only shows the screen and cannot be controlled. Download the installer above; the app is in
Czech and English. The source code is not public.
