+++
author = "Enzo"
title = "Windows Forensic - ShimCache"
date = "2026-12-06"
categories = [
    "Blue Team"
]
tags = [
    "Windows",
    "Forensic",
    "ShimCache"
]
+++
## Introduction
À l'origine, le ShimCache (ou AppCompatCache) est un mécanisme de compatibilité : Windows maintient un cache des exécutables rencontrés afin de déterminer si une application nécessite un « shim », c'est-à-dire une couche de correction pour fonctionner sur le système. 

Le cache est stocké dans la ruche SYSTEM, sous la clé `SYSTEM\CurrentControlSet\Control\Session Manager\AppCompatCache\AppCompatCache` (Windows 7 et versions ultérieures) mais aussi dans le fichier `C:\Windows\System32\Config\SYSTEM\`. Chaque entrée contient notamment :

 - Le chemin complet de l'exécutable
 - Sa date de dernière modification
 - Un InsertFlag à interpréter avec prudence

Il y a quelques points important à savoir avant de commencer une analyse forensic appuyé sur le `ShimCache` : 

 - Les nouvelles entrées, ne sont écrite dans le registre qu'a l'arrêt (ou au redémarrage) du poste. Avant ça, elles sont écrite dans la mémoire. 
 - Le `ShimCache` est limité à 1024 entrées depuis Win 7 (avant ça il était limité à 512 sur Win Serveur 2003 et 96 sur Win XP) 
 - Le problème avec le `ShimCache` est qu'il possible de voir un `InsertFlag` en `False`alors que l'application à été lancé ... Il faut donc comparé avec les `Prefetch`

## Analyse du ShimCache
Dans cette partie, nous allons voir comment Collecter et Parser les éléments. 

Pour faire cela, nous pouvons d'utiliser un tool, car les données contenu dans la ruche sont en binaire. Pour les parser, nous allons utiliser le tool d'Eric Zimmermann (dans l'analyse forensique son nom revient très souvent) `AppCompatCacheParser` et `.NET v10` avec ces liens là : 
 - AppCompatCacheParser : [Download](https://download.ericzimmermanstools.com/net/AppCompatCacheParser.zip)
 - .NET v10 : [Download](https://builds.dotnet.microsoft.com/dotnet/Runtime/10.0.16/dotnet-runtime-10.0.16-win-x64.exe)

Pour utiliser l'outil, nous avons juste à télécharger et installer les liens disponibles juste au dessus. Une fois ça fait, nous pouvons utiliser `AppCompatCacheParser` avec la commande suivante : 
```Powershell
> .\AppCompatCacheParser.exe --csv . --csvf ShimCache.csv
AppCompatCache Parser version 2026.11.0

Author: Eric Zimmerman (saericzimmerman@gmail.com)
https://github.com/EricZimmerman/AppCompatCacheParser

Command line: --csv . --csvf ShimCache.csv

Console log: C:\Users\%USERS%\Downloads\AppCompatCacheParser\20261214174521_AppCompatCacheParser_2026.11.0_ConsoleLog.txt

Processing hive 'Live Registry'

Found 1,024 cache entries for Windows10C_11 in ControlSet001

Results saved to '.\ShimCache.csv'
```
Voyons voir les arguments présent ici et ceux absolument nécessaire : 
 - `--csv .` : cet argument est obligatoire, il est là pour donner le chemin absolu du `.csv` de sortie
 - `--csvf ShimCache.csv` : donne le nom du fichier qui sera extrait

il y a d'autres option possible : 
```Powershell
AppCompatCacheParser.exe -h

Description:
  AppCompatCache Parser version 2026.11.0

  Author: Eric Zimmerman (saericzimmerman@gmail.com)
  https://github.com/EricZimmerman/AppCompatCacheParser

  Examples: AppCompatCacheParser.exe --csv c:\temp -t -c 2
            AppCompatCacheParser.exe --csv c:\temp --csvf results.csv

            Short options (single letter) are prefixed with a single dash. Long commands are prefixed with two dashes

Usage:
  AppCompatCacheParser [options]

Options:
  -f <f>          Full path to SYSTEM hive to process. If this option is not specified, the live Registry will be used
  --csv <csv>     Directory to save CSV formatted results to. Be sure to include the full path in double quotes
  --csvf <csvf>   File name to save CSV formatted results to. When present, overrides default name
  -c <c>          The ControlSet to parse. Default is to extract all control sets [default: -1]
  -t              Sorts last modified timestamps in descending order
  --dt <dt>       The custom date/time format to use when displaying time stamps. See https://goo.gl/CNVq0k for
                  options [default: yyyy-MM-dd HH:mm:ss]
  --nl            When true, ignore transaction log files for dirty hives
  --debug         Show debug information during processing
  --trace         Show trace information during processing
  --co            When true, save all console messages to <timestamp>_AppCompatCacheParser_<version>_ConsoleLog.txt
                  in the --csv directory. Use --co false to turn it off
  -?, -h, --help  Show help and usage information
  --version       Show version information
```
Je n'ai jamais eut à utiliser les autres arguments, seulement le `--csv` (qui je le rappel est obligatoire) et le `--csvf` pour donner un nom précis au fichier. 

Revenons en à notre extraction de notre `ShimCache`. Celle-ci, nous a donné le fichier suivant : 
![Extract-File](image.png)
Si nous ouvrons ce fichier, nous obtenons ce résultat : 
![Excel-View](image-1.png)
Ici, nous pouvons donc voir et lire les dernières fois qu'un fichier à été lus ou consulté. 
Petit rappel : Le registre est mis à jour une fois l'ordinateur redémarré, donc cela est normal si vous ne voyez pas les applications lancé à l'instant. De plus, je vous conseil de valider l'information que vous donne le ShimCache, car celui ci n'est pas viable à 100%. 

