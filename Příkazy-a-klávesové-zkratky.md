# Příkazy a klávesové zkratky


<details>
<summary><strong>Git — rychlý přehled (rozklikněte pro více)</strong></summary>

**Legenda**
- `""` - Vyplnit hodnotu
- `<>` - Volitelný parametr
- `[]` - Povinný parametr

**Základní konfigurace**
```bash
git config --global user.email "vas@email.com"
# Nastaví globálně e-mail, který se použije u commitů

git config --global user.name "Vaše Jméno"
# Nastaví globálně jméno autora commitů
```

**Klonování / stahování**
```bash
# HTTPS
git clone https://github.com/jmeno/nazev-repozitaru.git
# Klonuje vzdálený repozitář do lokální složky

# SSH
git clone git@github.com:jmeno/nazev-repozitaru.git
# Klonuje přes SSH (vyžaduje nastavené SSH klíče)

git pull
# Stáhne změny z remote a automaticky je sloučí do aktuální větve
```

**Commitování**
```bash
git add .
# Přidá všechny změněné soubory do staging area (připravené ke commitu)

git add nazev-souboru.txt
# Přidá konkrétní soubor do staging area

git commit -m "Popis provedených změn"
# Vytvoří commit se zadanou zprávou

git commit    # otevře editor
# Otevře textový editor pro napsání detailní zprávy commitu
```

**Push**
```bash
git push
# Odešle lokální commity do vzdáleného repozitáře pro aktuální větev

git push origin nazev-branch
# Odešle lokální větev na konkrétní větev v remote 'origin'
```

**Zobrazení informací**
```bash
git status
# Zobrazí aktuální stav pracovního adresáře a staging area

git log
# Zobrazí historii commitů v repozitáři

git diff
# Ukáže rozdíly mezi pracovní kopií a staging area nebo mezi dvěma commity
```

**Práce s větvemi**
```bash
git branch nazev-vetve
# Vytvoří novou lokální větev (nepřepne na ni)

git checkout nazev-vetve
# Přepne pracovní kopii na zadanou větev

git checkout -b nazev-vetve
# Vytvoří novou větev a rovnou se na ni přepne

git branch -a
# Vypíše všechny větve (lokální i vzdálené)
```

**SSH**
```bash
ssh-copy-id uzivatelske-jmeno@ip-adresa-serveru
# Zkopíruje váš veřejný SSH klíč na server (pro bezheslové přihlášení)
```

Užitečné tipy: dělat `git pull` před `git push`, commitovat často, používat `.gitignore`.
</details>

<details>
<summary><strong>Linux — užitečné příkazy (rozklikněte pro více)</strong></summary>

**Správa souborů**
```bash
cd cesta/k/slozce
# Změní aktuální pracovní adresář na zadanou cestu

mkdir nazev-složky
# Vytvoří novou složku

touch adresář/nazev-souboru.txt
# Vytvoří nový prázdný soubor nebo aktualizuje čas poslední změny

ls
# Vypíše obsah aktuální složky

ls -la
# Vypíše obsah složky včetně skrytých souborů s podrobnými informacemi

cp zdroj cil
# Zkopíruje soubor nebo adresář ze zdroje na cíl

mv zdroj cil
# Přesune nebo přejmenuje soubor/adresář

rm nazev-souboru
# Smaže zadaný soubor

rm -r nazev-složky
# Rekurzivně smaže složku a její obsah
```

**Uživatelé a oprávnění**
```bash
sudo prikaz
# Spustí příkaz s oprávněními superuživatele (root)

adduser název-uživatele
# Vytvoří nového uživatele

deluser název-uživatele
# Odebere uživatele ze systému

addgroup název-skupiny
# Vytvoří novou skupinu

delgroup název-skupiny
# Odstraní existující skupinu

usermod -a -G název-skupiny název-uživatele
# Přidá uživatele do skupiny (ponechá stávající skupiny)

chown uzivatel:skupina cesta/k/souboru
# Změní vlastníka a skupinu u souboru/adresáře

chmod 755 cesta/k/souboru
# Změní oprávnění souboru/adresáře (čísla určují práva)
```

**APT (Debian/Ubuntu)**
```bash
sudo apt update
# Aktualizuje seznam dostupných balíčků

sudo apt install název-balíčku
# Nainstaluje balíček

sudo apt upgrade
# Aktualizuje nainstalované balíčky na nové verze

apt-cache search název-balíčku
# Hledá balíčky podle názvu/klíčového slova

sudo apt remove název-balíčku
# Odinstaluje balíček (ponechá konfigurační soubory)
```

**Síť**
```bash
ip addr show
# Zobrazí podrobné informace o síťových rozhraních

ip a
# Kratší zápis pro zobrazení adres rozhraní

ssh uzivatelske-jmeno@ip-adresa-serveru
# Přihlásí se na vzdálený server přes SSH

scp cesta/k/souboru uzivatel@server:/cilova/cesta/
# Zkopíruje soubor na vzdálený server přes SSH

ping ip-adresa
# Ověří dostupnost cíle (latence, packet loss)
```

**Textové soubory**
```bash
cat nazev-souboru.txt
# Vypíše obsah souboru na stdout

head -n 20 soubor.txt
# Zobrazí prvních 20 řádků souboru

tail -n 20 soubor.txt
# Zobrazí posledních 20 řádků souboru

tail -f cesta/k/souboru.log
# Sleduje soubor v reálném čase, vypisuje nové řádky

grep "hledany-text" soubor.txt
# Najde a vypíše řádky obsahující zadaný text v souboru

grep -r "hledany-text" slozka/
# Rekurzivně prohledá složku a podadresáře
```

**Procesy**
```bash
ps aux
# Vypíše seznam všech běžících procesů s podrobnostmi

top
# Interaktivní monitoring procesů a zdrojů

htop
# Rozšířená a barevná verze top (často nutno doinstalovat)

kill PID
# Pošle procesu signál SIGTERM (žádost o ukončení)

kill -9 PID
# Pošle procesu signál SIGKILL (vynucené ukončení)

killall nazev-procesu
# Ukončí všechny procesy se zadaným jménem

nice -n 10 prikaz
# Spustí příkaz s upravenou prioritou (nižší priorita = vyšší nice)

renice -n 19 -p PID
# Změní prioritu běžícího procesu
```

**Disky**
```bash
lsblk
# Zobrazí bloková zařízení (disky, partitiony)

blkid
# Ukáže UUID a typy filesystémů na zařízeních

mkfs.ext4 /dev/sdXY
# Vytvoří souborový systém ext4 na zadaném zařízení

mount /dev/sdXY /mnt/pripojny-bod
# Připojí zařízení do souborového systému

umount /mnt/pripojny-bod
# Odpojí připojené zařízení

df -h
# Ukáže využití diskového prostoru (čitelné lidsky)

du -sh slozka/
# Ukáže celkovou velikost složky (čitelné lidsky)
```

**Nástroje**
```bash
screen
# Spustí novou screen session (virtuální terminál)

nohup prikaz &
# Spustí příkaz na pozadí, aby běžel i po odhlášení

watch -n 2 prikaz
# Opakovaně spouští příkaz každé 2 sekundy a aktualizuje výstup

ln -s /cesta/k/zdroji /cesta/k/linku
# Vytvoří symbolický (soft) link na zdroj

code .
# Spustí Visual Studio Code v aktuální složce
```

Tipy: `man prikaz`, `prikaz --help`, Tab pro doplňování, Ctrl+C ukončí.
</details>

<details>
<summary><strong>Windows — základní příkazy (rozklikněte pro více)</strong></summary>

**Základ**
- Otevřít CMD: Win + R → cmd
- Otevřít PowerShell: Win + R → powershell

**Soubory**
```bash
dir
REM Vypíše obsah aktuální složky (CMD)

cd cesta\ke\slozce
REM Změní aktuální pracovní složku

mkdir název-složky
REM Vytvoří novou složku

del nazev-souboru.txt
REM Smaže soubor

rmdir /s název-složky
REM Smaže složku a její obsah (rekurzivně)

copy zdroj cil
REM Zkopíruje soubor ze zdroje na cíl

move zdroj cil
REM Přesune nebo přejmenuje soubor
```

**Síť**
```bash
ipconfig
REM Zobrazí základní IP konfiguraci

ipconfig /all
REM Zobrazí podrobné informace o síťových adaptérech

ping adresa
REM Otestuje konektivitu k cílové adrese

netstat -an
REM Vypíše aktivní síťová připojení a porty

ipconfig /release
REM Uvolní IP adresu (DHCP)

ipconfig /renew
REM Obnoví/požádá o novou IP adresu (DHCP)

ipconfig /flushdns
REM Vyčistí DNS cache systému
```

Tipy: `prikaz /?` pro nápovědu, spuštění jako správce pravým tlačítkem.
</details>

<details>
<summary><strong>Užitečné odkazy a zdroje (rozklikněte)</strong></summary>

- Python (úvod): https://www.youtube.com/watch?v=kqtD5dpn9C8
- Python (hlouběji): https://www.youtube.com/watch?v=_uQrJ0TkZlc
- HTML validátor: https://validator.w3.org
- CSS validátor: https://jigsaw.w3.org/css-validator/
- MDN Web Docs: https://developer.mozilla.org/
- Git dokumentace: https://git-scm.com/doc
- GitHub: https://github.com
- Stack Overflow: https://stackoverflow.com
</details>

<details>
<summary><strong>Klávesové zkratky (rozklikněte)</strong></summary>

Speciální znaky (české rozložení):
- Vlnovka ~: Alt Gr + Shift + 1
- Hashtag #: Alt Gr + X
- Ampersand &: Alt Gr + C
- Pipe |: Alt Gr + W
- Zpětné lomítko \: Alt Gr + Q
- Složené závorky { }: Alt Gr + B / Alt Gr + N
- Hranaté závorky [ ]: Alt Gr + F / Alt Gr + G
- Dolní podtržítko _: Shift + -
- Dolar $: Alt Gr + Ů
- Euro €: Alt Gr + E
- Zavináč @: Alt Gr + V

Tipy: Alt Gr = pravý Alt; pokud nefunguje, zkuste Ctrl + Alt.
</details>

Poznámka: Pokud preferujete oddělení do samostatných stránek (např. jedna stránka pro Git, jedna pro Linux), mohu upravit tuto stránku tak, aby obsahovala jen odkazy na jednotlivé podstránky místo celé dokumentace.