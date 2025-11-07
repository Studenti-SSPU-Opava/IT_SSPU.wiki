# Git / Linux / Windows — Kompaktní přehled

Tato stránka je zkrácená verze wiki, která skryje dlouhé sekce a zobrazí je pouze po rozkliknutí. Hlavní obsah je organizován do skládacích bloků (<details>), takže se v bočním menu nebudou objevovat všechny podnadpisy.

<details>
<summary><strong>Git — rychlý přehled (rozklikněte pro více)</strong></summary>

**Legenda**
- `""` - Vyplnit hodnotu
- `<>` - Volitelný parametr
- `[]` - Povinný parametr

**Základní konfigurace**
```bash
git config --global user.email "vas@email.com"
git config --global user.name "Vaše Jméno"
```

**Klonování / stahování**
```bash
# HTTPS
git clone https://github.com/jmeno/nazev-repozitaru.git
# SSH
git clone git@github.com:jmeno/nazev-repozitaru.git

git pull
```

**Commitování**
```bash
git add .
git add nazev-souboru.txt
git commit -m "Popis provedených změn"
git commit    # otevře editor
```

**Push**
```bash
git push
git push origin nazev-branch
```

**Zobrazení informací**
```bash
git status
git log
git diff
```

**Práce s větvemi**
```bash
git branch nazev-vetve
git checkout nazev-vetve
git checkout -b nazev-vetve
git branch -a
```

**SSH**
```bash
ssh-copy-id uzivatelske-jmeno@ip-adresa-serveru
```

Užitečné tipy: dělat `git pull` před `git push`, commitovat často, používat `.gitignore`.
</details>

<details>
<summary><strong>Linux — užitečné příkazy (rozklikněte pro více)</strong></summary>

**Správa souborů**
```bash
cd cesta/k/slozce
mkdir nazev-složky
touch adresář/nazev-souboru.txt
ls
ls -la
cp zdroj cil
mv zdroj cil
rm nazev-souboru
rm -r nazev-složky
```

**Uživatelé a oprávnění**
```bash
sudo prikaz
adduser název-uživatele
deluser název-uživatele
addgroup název-skupiny
delgroup název-skupiny
usermod -a -G název-skupiny název-uživatele
chown uzivatel:skupina cesta/k/souboru
chmod 755 cesta/k/souboru
```

**APT (Debian/Ubuntu)**
```bash
sudo apt update
sudo apt install název-balíčku
sudo apt upgrade
apt-cache search název-balíčku
sudo apt remove název-balíčku
```

**Síť**
```bash
ip addr show
ip a
ssh uzivatelske-jmeno@ip-adresa-serveru
scp cesta/k/souboru uzivatel@server:/cilova/cesta/
ping ip-adresa
```

**Textové soubory**
```bash
cat nazev-souboru.txt
head -n 20 soubor.txt
tail -n 20 soubor.txt
tail -f cesta/k/souboru.log
grep "hledany-text" soubor.txt
grep -r "hledany-text" slozka/
```

**Procesy**
```bash
ps aux
top
htop
kill PID
kill -9 PID
killall nazev-procesu
nice -n 10 prikaz
renice -n 19 -p PID
```

**Disky**
```bash
lsblk
blkid
mkfs.ext4 /dev/sdXY
mount /dev/sdXY /mnt/pripojny-bod
umount /mnt/pripojny-bod
df -h
du -sh slozka/
```

**Nástroje**
```bash
screen
nohup prikaz &
watch -n 2 prikaz
ln -s /cesta/k/zdroji /cesta/k/linku
code .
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
cd cesta\ke\slozce
mkdir název-složky
del nazev-souboru.txt
rmdir /s název-složky
copy zdroj cil
move zdroj cil
```

**Síť**
```bash
ipconfig
ipconfig /all
ping adresa
netstat -an
ipconfig /release
ipconfig /renew
ipconfig /flushdns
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