# s26mini-lineageos wiki

A cheap **"Samsung S26 ULTRA Mini"** is sold all over Brazil. It isn't a Samsung: it's a generic **MediaTek MT6739** board, and its stock firmware ships, **straight out of a sealed box**, with a code loader hidden in Android's core runtime, IMEI-rewriting tools and a faked security patch.

This project replaces the whole system with **LineageOS 21** (Android 14, current security patches) and documents everything found along the way.

> **Repository:** <https://github.com/oauramos/s26mini-lineageos> · **Latest release:** [releases/latest](https://github.com/oauramos/s26mini-lineageos/releases/latest)

## Start here

| If you want to... | Read |
|---|---|
| Know what's wrong with the stock phone | [[Stock Firmware Analysis]] |
| Install LineageOS the easy way (one program, Mac/Windows/Linux) | [Installation Guide → installer](Installation-Guide#the-easy-way-the-installer) |
| Install it by hand with the scripts | [Installation Guide → manual](Installation-Guide#the-manual-way-scripts) |
| Choose with or without Google Play | [Editions and Apps → Google Play](Editions-and-Apps#google-play-optional) |
| Choose between the Full and Termux editions | [[Editions and Apps]] |
| Check what works | [[Device Fixes and Known Issues]] |
| Know what's really inside the phone | [[Hardware]] |
| Understand why things were done this way | [[Design Decisions]] |
| Recover a bricked phone | [[Recovery and Backups]] |
| Decide what to trust the phone with | [[Security Model]] |
| Dig into the Bluetooth bug | [[Bluetooth Deep Dive]] |
| See how the analysis was done | [[How This Was Done]] |
| Get quick answers | [[FAQ]] |

## At a glance

| | Stock | After this project |
|---|---|---|
| OS | Android 10 **Go**, disguised | **LineageOS 21** (Android 14) |
| Security patch | claims 2026-01, really **2020-08** | **2026-09-01** |
| Backdoor loader in `libandroid_runtime.so` | present | **gone** (whole `/system` replaced) |
| IMEI-rewriting / spec-spoofing apps | present, run as system | **gone** |
| Chinese FOTA service (Rsota) | persistent, runs as system | **gone** |
| Free RAM after boot (Termux edition) | – | **~1.9 GB** of 3 GB |

## 🇧🇷 Resumo em português

O "S26 ULTRA Mini" vendido barato no Brasil é um **clone** com placa MediaTek MT6739. O sistema de fábrica já vem, **com a caixa lacrada**, com um **carregador de código escondido** no núcleo do Android (capaz de injetar código em todos os apps, inclusive de banco), **ferramentas de troca de IMEI** e **patch de segurança falso**.

Este projeto troca o sistema inteiro pelo **LineageOS 21** (Android 14, patch de setembro/2026) com um **instalador de um arquivo só** (Mac, Windows e Linux): você ativa a depuração USB, conecta o celular e responde três perguntas, **com ou sem Google Play**. O passo a passo em português está no [README.pt-BR](https://github.com/oauramos/s26mini-lineageos/blob/main/README.pt-BR.md). A Wiki é em inglês.

> ⚠️ Instalar apaga o celular e desbloqueia o bootloader. **Trocar IMEI é crime no Brasil**, e este projeto não apoia isso.
