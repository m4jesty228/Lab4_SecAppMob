# 🔍 Lab 4 — Analyse Statique d'APK Android
### UnCrackable Level 1 · OWASP MASTG · ENSA Marrakech

---

## Introduction

Ce write-up présente l'analyse statique de l'application **UnCrackable Level 1**, un crackme pédagogique officiel de l'OWASP conçu pour s'entraîner au reverse engineering Android.

L'objectif est d'identifier les vulnérabilités de l'application sans l'exécuter — uniquement par lecture du bytecode décompilé. Les outils utilisés sont **JADX GUI** pour la décompilation de l'APK, **dex2jar** pour la conversion DEX→JAR, et **JD-GUI** pour l'analyse comparative.

> ⚠️ Analyse strictement statique et pédagogique. Aucune exploitation réelle n'a été tentée.

---

## Structure de l'application

Après ouverture de l'APK dans JADX GUI, deux packages sont visibles :

```
sg.vantagepoint.a
├── a   → logique de vérification AES
├── b   → détection debuggable
└── c   → détection root (3 méthodes)

sg.vantagepoint.uncrackable1
└── MainActivity → verify() + onCreate()
```

Toute la logique sensible est concentrée dans ces quelques classes — ce qui facilite grandement l'analyse.

---

## Constat #1 — Secret vérifiable par décompilation 🔴 Élevée

Dans `MainActivity.verify()`, la saisie de l'utilisateur est directement comparée via `a.a(string)` :

```java
if (a.a(string)) {
    alertDialogCreate.setTitle("Success!");
    charSequence = "This is the correct secret.";
} else {
    alertDialogCreate.setTitle("Nope...");
    charSequence = "That's not it. Try again.";
}
```
<img width="1917" height="1141" alt="image" src="https://github.com/user-attachments/assets/e8d70911-63a4-480f-897b-8f18b5d8cc34" />

<img width="1917" height="1141" alt="image" src="https://github.com/user-attachments/assets/a6909144-23b4-4dfe-aa2c-c33aeb1b5d99" />


La fonction `a.a()` implémente une vérification AES dont la clé est embarquée dans le bytecode. Elle est reconstructible par analyse statique **sans exécuter l'application**.

**Remédiation :** Déporter la validation côté serveur via une API HTTPS. Ne jamais embarquer un secret dans le code client.

---

## Constat #2 — Détection debuggable contournable 🟠 Moyenne

Dans `onCreate()`, l'application vérifie si elle tourne en mode debug :

```java
if (b.a(getApplicationContext())) {
    a("App is debuggable!");
}
```
<img width="1917" height="1141" alt="image" src="https://github.com/user-attachments/assets/6592230b-e891-411d-85c6-c2ac72df550e" />

Cette vérification est implémentée en Java pur, ce qui la rend **bypassable en une ligne via Frida**. Elle ne constitue pas une protection réelle.

**Remédiation :** Désactiver `android:debuggable` dans le manifeste de production. La détection programmatique seule est insuffisante.

---

## Constat #3 — Détection root bypassable 🟠 Moyenne

Dans `onCreate()` : `if (c.a() || c.b() || c.c())` — trois vérifications dans la classe `c` :

```java
// c.a() — cherche le binaire "su" dans le PATH
for (String str : System.getenv("PATH").split(":")) {
    if (new File(str, "su").exists()) return true;
}

// c.b() — vérifie si Build.TAGS contient "test-keys"
return str != null && str.contains("test-keys");

// c.c() — vérifie l'existence de fichiers root connus
// /system/app/Superuser.apk, /system/xbin/daemonsu...
```
<img width="1918" height="877" alt="image" src="https://github.com/user-attachments/assets/bb9df5d4-d2d5-4881-a34f-fde5e4c7dbbd" />

Malgré les trois couches de vérification, tout est en Java — un attaquant peut bypasser les trois méthodes simultanément avec Frida sans effort particulier.

**Remédiation :** Implémenter la détection root en code natif (NDK) et coupler avec la **Play Integrity API** de Google.

---

## Conversion DEX → JAR

Le fichier `classes.dex` a été extrait de l'APK puis converti en JAR via dex2jar :

```powershell
.\d2j-dex2jar.bat C:\APK-Analysis\dex_out\classes.dex -o C:\APK-Analysis\app.jar
# → app.jar généré (5967 bytes)
```
<img width="1493" height="464" alt="image" src="https://github.com/user-attachments/assets/1c3d582f-2aa4-4254-ac00-5603a85d2ee1" />

Le JAR obtenu est identique en contenu au code décompilé par JADX — JADX GUI reste cependant plus complet car il donne aussi accès aux ressources et au manifeste.

---

## Résumé des constats

| # | Constat | Sévérité | Remédiation clé |
|---|---|---|---|
| 1 | Secret vérifiable par décompilation | 🔴 Élevée | Validation côté serveur |
| 2 | Détection debuggable bypassable | 🟠 Moyenne | Désactiver en production |
| 3 | Détection root bypassable | 🟠 Moyenne | NDK + Play Integrity API |

---

## Conclusion

L'analyse de UnCrackable Level 1 illustre un principe fondamental de la sécurité mobile : **tout ce qui est embarqué dans un APK peut être lu**. Ici, la protection repose entièrement sur du code Java côté client — aucune des trois défenses (vérification du secret, détection debuggable, détection root) ne résiste à une analyse statique basique ou à du hooking Frida.

Les deux leçons à retenir pour le développement d'applications Android sécurisées :
- La validation d'un secret ne doit jamais vivre dans le client.
- Les mécanismes de détection (root, debug) implémentés en Java pur ne sont que des obstacles symboliques — ils ralentissent un attaquant de quelques minutes au mieux.

---

*ENSA Marrakech — Module Sécurité Mobile — Lab 4*
