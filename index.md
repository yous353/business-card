# AppImage appears in 8 of 14 Manjaro posts: 6 Loading / startup, 1 Other, 1 Crashing; Shotcut, FreeCAD, libicuuc.so.76, and libwebkit2gtk-4.0.so.37 accompany it.

Manjaro Forum users post problems with third-party software, and each post carries replies, views, and tags. Those posts name many applications, so the table alone cannot show which one recurs. Two searches of the Forum, 14 posts in all, show where AppImage recurs. The category search shows Shotcut and FreeCAD AppImages failing at Loading / startup in 2 of 8 posts. The entity search shows AppImage in all 6 posts: 4 Loading / startup, 1 Other, and 1 Crashing. Two of the four Loading / startup posts name shared libraries, libicuuc.so.76 and libwebkit2gtk-4.0.so.37. These counts show correlations between applications and problem states, not causes.

> *Reply counts register discussion activity and may serve as provisional indicators of user interest or support demand. They do not independently establish the frequency, severity, or technical significance of reported problems. The priorities identified in this analysis are therefore candidates for further investigation, not recommendations for resource allocation. Engineering expertise and operational evidence are required to assess their significance and determine appropriate responses. Reply counts are observations. Support demand is an inference. Problem severity is a separate determination.*

---

## Shotcut and FreeCAD fail to start from AppImage files in posts 49 and 2, both Loading / startup.

**Situation:** Eight Manjaro Forum posts in the Third-Party Software category name 13 applications and five problem states.

**Complication:** Which application recurs across the eight posts, and under which problem state?

**Resolution:** AppImage recurs in posts 49 and 2, and both place it under Loading / startup.

| Sample number | Topic | Replies | Views | Tags | Named Entity 1 | Named Entity 2 | Problem |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 49 | Appimage load error (Shotcut) | 38 | 638 | AppImage | Shotcut |   | Loading / startup |
| 6 | Is it possible to install and run Python 3.11 script in virtual environment? | 17 | 3137 | plasma | Python | Python 3.11 | Other |
| 70 | Firefox addon:Open in VLC media player? | 16 | 621 | Firefox | VLC |   | Incorrect output / behaviour |
| 51 | Are there instructions for how to build from source when a package is not in the repository? | 15 | 834 | package | repository |   | Installation / updating / removal |
| 2 | Freecad appimage fails to start after update | 13 | 227 | FreeCAD | AppImage |   | Loading / startup |
| 34 | Cannot build OpenShot | 12 | 487 | OpenShot |   |   | Installation / updating / removal |
| 56 | How do I install "debug package" of kwin? | 12 | 224 | plasma | KWin |   | Installation / updating / removal |
| 16 | Zombied programs refuse to close with SIGKILL/SIGCHLD | 11 | 195 | SIGKILL | SIGCHLD |   | Freezing / unresponsiveness |

> *TAB1: Third-Party Software category sample results ranked by number of replies, with named entities and problem states derived from subject lines.*

```
Third-Party Software Category Search Results/
├── Loading / startup/
│   ├── AppImage
│   ├── Shotcut
│   └── FreeCAD
├── Other/
│   ├── Python
│   └── Python 3.11
├── Incorrect output / behaviour/
│   ├── Firefox
│   └── VLC
├── Installation / updating / removal/
│   ├── package
│   ├── repository
│   ├── OpenShot
│   └── KWin
└── Freezing / unresponsiveness/
    ├── SIGKILL
    └── SIGCHLD
```

> *DIA1: Relationships between named entities and problem states, derived from the third-party category sample, organized according to the smaller of the two sets.*

---

## AppImage appears in all six entity-search posts: four Loading / startup, one Other, and one Crashing.

**Situation:** Six forum posts from the entity search name five applications and three problem states.

**Complication:** Which application recurs across the six posts, and under which problem states?

**Resolution:** AppImage appears in all six posts and attaches to Loading / startup, Other, and Crashing.

| Sample number | Topic | Replies | Views | Tags | Named Entity 1 | Named Entity 2 | Problem |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2 | Appimage will not launch, missing "libicuuc.so.76" | 15 | 110 | appimage | AppImage | libicuuc.so.76 | Loading / startup |
| 3 | AppImages kann ich nicht mehr öffnen | 14 | 333 | appimage | AppImage |   | Loading / startup |
| 4 | Pcsx2 appimage (execv error: No such file or directory) | 9 | 930 | appimage | PCSX2 | AppImage | Loading / startup |
| 6 | Automate update checks for externally downloaded software (in .tar.gz or .AppImage) | 9 | 319 | bash; script; appimage | AppImage |   | Other |
| 7 | Appimage - error while loading shared libraries: libwebkit2gtk-4.0.so.37 | 8 | 9092 | appimage | AppImage | libwebkit2gtk-4.0.so.37 | Loading / startup |
| 8 | AppImage can’t find hicolor icon theme | 2 | 590 | none | AppImage | hicolor | Crashing |

> *TAB2: Third-Party Software entity sample results ranked by number of replies, with named entities and problem states derived from subject lines.*

---

## libicuuc.so.76 and libwebkit2gtk-4.0.so.37 appear beside AppImage in posts 2 and 7, two of four Loading / startup posts.

**Situation:** The entity tree groups five applications under three problem states, Loading / startup, Other, and Crashing.

**Complication:** Which items sit under Loading / startup, and which of them are files rather than applications?

**Resolution:** Loading / startup holds AppImage, PCSX2, libicuuc.so.76, and libwebkit2gtk-4.0.so.37; two are shared libraries.

```
Third-Party Software Entity Search Results/
├── Loading / startup/
│   ├── AppImage
│   ├── libicuuc.so.76
│   ├── PCSX2
│   └── libwebkit2gtk-4.0.so.37
├── Other: AppImage
└── Crashing/
    ├── AppImage
    └── hicolor
```

> *DIA2: Relationships between named entities and problem states, derived from the third-party software entity sample, organized according to the smaller of the two sets.*
