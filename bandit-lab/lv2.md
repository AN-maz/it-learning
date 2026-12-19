# Bandit Level 2 → Level 3

## Level Goal
The password for the next level is stored in a file with spaces in its filename, located in the home directory.

## Command
```bash
bandit2@bandit:~$ ls
--spaces in this filename--
bandit2@bandit:~$ cat "./--spaces in this filename--"
<password-bandit3>
```

```bash
$ ssh bandit3@bandit.labs.overthewire.org -p 2220
```

## Penjelasan
Nama file-nya ada **spasi** + mulai dari **`--`**, dua jebakan sekaligus:
- `"` … `"` → spasi di dalem jadi satu argumen utuh, nggak dipecah shell.
- `./` di depan → ngasih tahu `cat` "ini path file", jadi `--` di awal nggak dianggep option/flag.

Alternatif: `cat -- "--spaces in this filename--"` (flag `--` = "setelah ini semua argumen adalah file, bukan option").

---

pass: cat "./--spaces in this filename--"
