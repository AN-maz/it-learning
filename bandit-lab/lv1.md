# Bandit Level 0 → Level 1

## Level Goal
The password for the next level is stored in a file called - located in the home directory.

## Command
```bash
bandit1@bandit:~$ cat ./-
PK8fYLZg2hnHSz83plBL1iEPKdD3QToB
```

```bash
$ ssh bandit2@bandit.labs.overthewire.org -p 2220
```

## Penjelasan
File bernama `-` itu sah di Unix, tapi `cat -` diartikan "baca dari stdin". Pakai `./-` biar jelas itu path file, bukan argumen stdin.

--
Pass: PK8fYLZg2hnHSz83plBL1iEPKdD3QToB


