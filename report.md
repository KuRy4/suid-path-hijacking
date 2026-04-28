## Technické shrnutí – Eskalace privilegií přes SUID a Path Hijacking

**Využitá zranitelnost:**  
Binárka `/usr/bin/syscheck` s nastaveným SUID bitem (root) volala příkaz `date` pomocí `system("date")` bez absolutní cesty. To umožnilo **Path Hijacking** – vložením škodlivého `/tmp/date` na začátek `$PATH` se skript spustil s právy root.

**Rozdíl mezi UID a EUID:**  
- **UID** (Real User ID) zůstává původní – student.  
- **EUID** (Effective User ID) se změní na 0 (root) díky SUID bitu.  
Díky tomu program běží s root právy, i když ho spustil neprivilegovaný uživatel.

**Jak bych systém zabezpečil jako administrátor:**  
1. Vlastní SUID programy vždy volat externí příkazy s plnou absolutní cestou (`/usr/bin/date` místo `date`).  
2. Použít `secure_path` a `env_reset` v `/etc/sudoers`.  
3. Nastavit `nosuid` na mount options pro `/tmp` a `/home`.  
4. Pravidelně spouštět audit: `find / -perm -4000 -type f 2>/dev/null`.  
5. Minimalizovat počet zbytečných SUID binárek na systému.

Exploit je plně reprodukovatelný bez vnější manipulace s kontejnerem.
