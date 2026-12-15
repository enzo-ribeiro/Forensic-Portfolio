+++
author = "Enzo"
title = "Windows Forensic - Prefetch"
date = "2026-12-06"
categories = [
    "Blue Team"
]
tags = [
    "Windows",
    "Forensic",
    "Prefetch"
]
+++
## Introduction

À l'origine, le Prefetch est un mécanisme d'optimisation : Windows surveille les fichiers et répertoires sollicités au lancement d'une application et les consigne dans un fichier `.pf`, afin de précharger en mémoire le code et les données nécessaires lors des exécutions suivantes. Pour l'analyste, c'est surtout une preuve d'exécution précieuse.

Ces fichiers sont stockés dans `C:\Windows\Prefetch` et suivent la convention `<NOM.EXE>-<HASH>.pf` (ex. `CHROME.EXE-46AA1511.pf`), le hash étant calculé à partir du chemin complet de l'exécutable (et, pour certains binaires comme `svchost.exe`, de ses arguments de ligne de commande). Chaque fichier contient notamment :

- le nombre total d'exécutions de l'application,
- son chemin d'exécution d'origine,
- les horodatages de dernière exécution (jusqu'à 8 depuis Windows 8, soit 9 avec la date de création du `.pf`).

Quelques points à garder en tête avant de plonger dans l'analyse :

- Le Prefetch est activé par défaut sur les postes de travail (pas sur les serveurs).
- Le dossier est limité à 128 fichiers sur Windows 7 et antérieur, contre 1024 à partir de Windows 8. Les fichiers sont compressés sous Windows 10 et 11.
- Plusieurs `.pf` pour un même exécutable (ex. `cmd.exe`) peuvent trahir un binaire lancé depuis un emplacement inhabituel, une piste intéressante en threat hunting.

Dans la suite de cet article, nous verrons comment les collecter, les parser et les exploiter efficacement lors d'une investigation.

## Investigation avec les Prefetch File

Pour commencer a investiguer il faut princiaplement une machine sous windows (si possible qui a déjà fonctionné pour des artefacts plus concret, mais pas obligatoirement), .NET v10 et PECmd : 
 - .NET v10 : [Download](https://builds.dotnet.microsoft.com/dotnet/Runtime/10.0.16/dotnet-runtime-10.0.16-win-x64.exe)
 - PECmd : [Download](https://builds.dotnet.microsoft.com/dotnet/Runtime/10.0.16/dotnet-runtime-10.0.16-win-x64.exe)

PECmd est un tools de la suite `EZTools` développé par Eric Zimmermann, un instructeur de l'oranisme `SANS`. PECmd sert de "Viewer" pour le fichier `Prefetch`. Voyons en cas partique ce que nous donnes cet outils : 
en me rendant dans le chemin `C:/Windows/Prefetch` je vois ça 
![Prefetch-Explorateur](image.png)
Ce qui m'intéresse actuellement c'est l'`exe` de `Binary Ninja` : `BINARYNINJA.EXE-F2A7692F.pf`, allons voir ce que `PECmd` nous donnes : 
```Powershell
> PECmd.exe -f "C:\Windows\Prefetch\BINARYNINJA.EXE-F2A7692F.pf"
PECmd version 2026.11.0

Author: Eric Zimmerman (saericzimmerman@gmail.com)
https://github.com/EricZimmerman/PECmd

Command line: -f C:\Windows\Prefetch\BINARYNINJA.EXE-F2A7692F.pf

Keywords: temp, tmp

Processing C:\Windows\Prefetch\BINARYNINJA.EXE-F2A7692F.pf

Created on: 2026-09-30 09:13:50
Modified on: 2026-09-30 09:13:50
Last accessed on: 2026-12-10 08:04:11

Executable name: BINARYNINJA.EXE
Hash: F2A7692F
File size (bytes): 14 768
Version: Windows 11

Run count: 1
Last run: 2026-09-30 09:13:39
```
Ici, j'ai utliser PECmd de la manière la plus simple, avec un seul argument `-f <.PF>`, le `-f` déclare seulement le fichier `.pf` que nous voulons analyser. 

Nous pouvons voir ici que `Biniary Ninja` a été lancé pour la première fois le `2026-09-30` à `09:13:50` (-10 secondes car le système garde 10 secondes pour analyser ce qu'a besoin du binaire pour fonctionner), il a été démarré pour la dernière fois le `2026-09-30` à `09:13:39`. 

PECmd, nous donnes également les répertoires que `Binary Ninja` a besoin : 
```Powershell
#0: Name: \VOLUME{01dbbb4be20174a6-e8e21249} Serial: E8E21249 Created: 2025-05-02 10:20:52 Directories: 10 File references: 45

Directories referenced: 10

00: \VOLUME{01dbbb4be20174a6-e8e21249}\USERS
01: \VOLUME{01dbbb4be20174a6-e8e21249}\USERS\
02: \VOLUME{01dbbb4be20174a6-e8e21249}\USERS\%USERS%\APPDATA
03: \VOLUME{01dbbb4be20174a6-e8e21249}\USERS\%USERS%\APPDATA\LOCAL
04: \VOLUME{01dbbb4be20174a6-e8e21249}\USERS\%USERS%\APPDATA\LOCAL\PROGRAMS
05: \VOLUME{01dbbb4be20174a6-e8e21249}\USERS\%USERS%\APPDATA\LOCAL\PROGRAMS\VECTOR35
06: \VOLUME{01dbbb4be20174a6-e8e21249}\USERS\%USERS%\APPDATA\LOCAL\PROGRAMS\VECTOR35\BINARYNINJA
07: \VOLUME{01dbbb4be20174a6-e8e21249}\WINDOWS
08: \VOLUME{01dbbb4be20174a6-e8e21249}\WINDOWS\APPPATCH
09: \VOLUME{01dbbb4be20174a6-e8e21249}\WINDOWS\SYSTEM32
```

Et pour finir, PECmd donne les DLL que le binaire a besoin pour fonctionner, ce qui nous permet de voir si une DLL est +/- legit : 

```Powershell
Files referenced: 34

00: \VOLUME{01dbbb4be20174a6-e8e21249}\WINDOWS\SYSTEM32\NTDLL.DLL
01: \VOLUME{01dbbb4be20174a6-e8e21249}\WINDOWS\SYSTEM32\L_INTL.NLS
02: \VOLUME{01dbbb4be20174a6-e8e21249}\USERS\ENRIBE.PIMEAD\APPDATA\LOCAL\PROGRAMS\VECTOR35\BINARYNINJA\BINARYNINJA.EXE (Executable: True)
03: \VOLUME{01dbbb4be20174a6-e8e21249}\WINDOWS\SYSTEM32\KERNEL32.DLL
04: \VOLUME{01dbbb4be20174a6-e8e21249}\WINDOWS\SYSTEM32\KERNELBASE.DLL
05: \VOLUME{01dbbb4be20174a6-e8e21249}\WINDOWS\SYSTEM32\LOCALE.NLS
06: \VOLUME{01dbbb4be20174a6-e8e21249}\WINDOWS\SYSTEM32\APPHELP.DLL
07: \VOLUME{01dbbb4be20174a6-e8e21249}\WINDOWS\APPPATCH\01DD503EAEC7BDD1.SYSMAIN.SDB
08: \VOLUME{01dbbb4be20174a6-e8e21249}\WINDOWS\SYSTEM32\BCRYPTPRIMITIVES.DLL
09: \VOLUME{01dbbb4be20174a6-e8e21249}\WINDOWS\SYSTEM32\ADVAPI32.DLL
10: \VOLUME{01dbbb4be20174a6-e8e21249}\$MFT
11: \VOLUME{01dbbb4be20174a6-e8e21249}\WINDOWS\SYSTEM32\MSVCRT.DLL
12: \VOLUME{01dbbb4be20174a6-e8e21249}\WINDOWS\SYSTEM32\SECHOST.DLL
13: \VOLUME{01dbbb4be20174a6-e8e21249}\WINDOWS\SYSTEM32\RPCRT4.DLL
14: \VOLUME{01dbbb4be20174a6-e8e21249}\WINDOWS\SYSTEM32\CRYPT32.DLL
15: \VOLUME{01dbbb4be20174a6-e8e21249}\WINDOWS\SYSTEM32\UCRTBASE.DLL
16: \VOLUME{01dbbb4be20174a6-e8e21249}\WINDOWS\SYSTEM32\WS2_32.DLL
17: \VOLUME{01dbbb4be20174a6-e8e21249}\WINDOWS\SYSTEM32\USER32.DLL
18: \VOLUME{01dbbb4be20174a6-e8e21249}\WINDOWS\SYSTEM32\WIN32U.DLL
19: \VOLUME{01dbbb4be20174a6-e8e21249}\WINDOWS\SYSTEM32\GDI32.DLL
20: \VOLUME{01dbbb4be20174a6-e8e21249}\WINDOWS\SYSTEM32\GDI32FULL.DLL
21: \VOLUME{01dbbb4be20174a6-e8e21249}\WINDOWS\SYSTEM32\MSVCP_WIN.DLL
22: \VOLUME{01dbbb4be20174a6-e8e21249}\WINDOWS\SYSTEM32\SHELL32.DLL
23: \VOLUME{01dbbb4be20174a6-e8e21249}\WINDOWS\SYSTEM32\OLE32.DLL
24: \VOLUME{01dbbb4be20174a6-e8e21249}\WINDOWS\SYSTEM32\COMBASE.DLL
25: \VOLUME{01dbbb4be20174a6-e8e21249}\WINDOWS\SYSTEM32\OLEAUT32.DLL
26: \VOLUME{01dbbb4be20174a6-e8e21249}\WINDOWS\SYSTEM32\SECUR32.DLL
27: \VOLUME{01dbbb4be20174a6-e8e21249}\WINDOWS\SYSTEM32\NCRYPT.DLL
28: \VOLUME{01dbbb4be20174a6-e8e21249}\WINDOWS\SYSTEM32\VERSION.DLL
29: \VOLUME{01dbbb4be20174a6-e8e21249}\WINDOWS\SYSTEM32\WSOCK32.DLL
30: \VOLUME{01dbbb4be20174a6-e8e21249}\WINDOWS\SYSTEM32\USERENV.DLL
31: \VOLUME{01dbbb4be20174a6-e8e21249}\WINDOWS\SYSTEM32\MSVCP140.DLL
32: \VOLUME{01dbbb4be20174a6-e8e21249}\WINDOWS\SYSTEM32\VCRUNTIME140.DLL
33: \VOLUME{01dbbb4be20174a6-e8e21249}\WINDOWS\SYSTEM32\VCRUNTIME140_1.DLL
```

Voilà les autres possibilité des arguments dans PECmd : 
```Powershell 
Usage:
  PECmd [options]

Options:
  -f <f>           File to process. Either this or -d is required
  -d <d>           Directory to recursively process. Either this or -f is required
  -k <k>           Comma separated list of keywords to highlight in output. By default, 'temp' and 'tmp' are highlighted. Any additional keywords will be added to these
  -o <o>           When specified, save prefetch file bytes to the given path. Useful to look at decompressed Win10 files
  -q               Do not dump full details about each file processed. Speeds up processing when using --json or --csv
  --csv <csv>      Directory to save CSV formatted results to. Be sure to include the full path in double quotes
  --csvf <csvf>    File name to save CSV formatted results to. When present, overrides default name
  --json <json>    Directory to save JSON formatted results to. Be sure to include the full path in double quotes
  --jsonf <jsonf>  File name to save JSON formatted results to. When present, overrides default name
  --html <html>    Directory to save xhtml formatted results to. Be sure to include the full path in double quotes
  --dt <dt>        The custom date/time format to use when displaying time stamps. See https://goo.gl/CNVq0k for options [default: yyyy-MM-dd HH:mm:ss]
  --mp             When true, display higher precision for timestamps
  --vss            Process all Volume Shadow Copies that exist on drive specified by -f or -d
  --dedupe         Deduplicate -f or -d & VSCs based on SHA-1. First file found wins
  --ads            Scan alternate data streams of every file under -d (or the -f file) and parse any prefetch data found hidden in them
  --debug          Show debug information during processing
  --trace          Show trace information during processing
  --co             When true, save all console messages to <timestamp>_PECmd_<version>_ConsoleLog.txt in the output directory (the first of --csv, --json, --html given). Use --co false to turn it off
  -?, -h, --help   Show help and usage information
  --version        Show version information
```

Ici je parle de PECmd, car c'est l'un des tools les plus connu et celui avec lequel je me sens le plus à l'aise, mais il existe d'autre outils, comme `WinPrefetchView` par exemple. 

## Activation et Désactivation 

Si vous ne trouvez aucun fichier `.pf` sur un poste de travail, ne concluez pas trop vite à l'absence d'exécution : le Prefetch a peut-être été désactivé, que ce soit par un administrateur, par un outil d'optimisation, ou par un attaquant cherchant à limiter les traces. Deux clés de registre pilotent son fonctionnement et méritent d'être auditées.

### 1. `EnablePrefetcher`

```
SYSTEM\CurrentControlSet\Control\Session Manager\Memory Management\PrefetchParameters
```

La valeur `EnablePrefetcher` définit le comportement du Prefetch :

| Valeur | Signification |
|--------|---------------|
| `0` | Désactivé |
| `1` | Prefetch au lancement des applications uniquement |
| `2` | Prefetch au démarrage (boot) uniquement |
| `3` | Prefetch au lancement des applications **et** au boot |

### 2. Le service `SysMain`

```
SYSTEM\CurrentControlSet\Services\SysMain
```

La valeur `Start` indique le mode de démarrage du service :

| Valeur | Signification |
|--------|---------------|
| `0` à `2` | Démarrage automatique |
| `3` | Démarrage manuel |
| `4` | Désactivé |

### À retenir pour l'investigation

- Vérifiez ces deux clés dès que le dossier `C:\Windows\Prefetch` est vide ou anormalement pauvre.
- Une valeur `0` pour `EnablePrefetcher` ou `4` pour `Start` est un indicateur à documenter : modification légitime ou **tentative d'anti-forensics** ?
- Sur les anciennes versions de Windows 7, le Prefetch est parfois désactivé volontairement sur les machines équipées de **SSD**, ce qui ne semble pas être le cas sur les versions plus récentes.

### Un mot sur SuperFetch

Certaines versions de Windows utilisent aussi le dossier Prefetch pour stocker des données **SuperFetch**, dans des fichiers nommés `Ag*.db` (`AgAppLaunch.db`, `AgRobust.db`, etc.). Peu d'outils savent les parser, et leur contenu recoupe souvent celui des fichiers Prefetch classiques : c'est donc rarement prioritaire, mais bon à savoir si vous devez creuser plus loin.
