# 📖 Jak zrobić custom model **dla zbroi** bez optifine?

Dobra wiadomość – to jest **bardzo proste**, zrobisz to w **maksymalnie 5 minut**, a co najważniejsze – **nie potrzebujesz do tego żadnego pluginu**!  
> ⚠️ Działa to tylko powyżej wersji 1.21.2!

---

## 🖌️ Krok 1: Stwórz własne tekstury dla zbroi

Zalecane jest użycie programu blockbench, poniżej załączam film jak taki model stworzyć i zapisać:


https://github.com/user-attachments/assets/1bf678ca-3d2b-409c-a69e-c3fde629cd22


## 📂 Krok 2: Dodaj tekstury do Resource Packa

Umieść textury w niżej wymienionej ścieżce:
```yaml
📁twój_resourcepack
└── 📁assets
    └── 📁twoja_nazwa
        └── 📁textures
            └── 📁entity
                └── 📁equipment
                    └── 📁humanoid/humanoid_leggings
                        └── 🧮przykladowa_nazwa.png
```
## 📂 Krok 3: Utwórz twoją zbroje ( stwórz plik przykladowa_nazwa.png )

1. Przejdź do niżej wymienionej ścieżki:
```yaml
📁twój_resourcepack
└── 📁assets
    └── 📁twoja_nazwa
        └── 📑przykladowa_nazwa.png
```

2. Wklej niżej wymienioną zawartość:

```
{
  "layers": {
    "humanoid": [
      {
        "texture": "twoja_nazwa:przykladowa_nazwa"
      }
    ],
    "humanoid_leggings": [
      {
        "texture": "twoja_nazwa:przykladowa_nazwa"
      }
    ]
  }
}
```

## 4. Jak nadać graczowi zbroje?

# 1.Bez itemedit (komenda z minecraft):
```
1.1 Hełm: /minecraft:give <nick> minecraft:item[equippable={asset_id: "twoja_nazwa:przykladowa_nazwa", slot: "head"}]
1.2 Napierśnik: /minecraft:give <nick> minecraft:item[equippable={asset_id: "twoja_nazwa:przykladowa_nazwa", slot: "chest"}]
1.3 Nogawice: /minecraft:give <nick> minecraft:item[equippable={asset_id: "twoja_nazwa:przykladowa_nazwa", slot: "legs"}]
1.4 Buty: /minecraft:give <nick> minecraft:item[equippable={asset_id: "twoja_nazwa:przykladowa_nazwa", slot: "feet"}]
```

# 📖 Jak zrobić custom model **dla elytry** bez optifine?

Dobra wiadomość – to jest **bardzo proste**, zrobisz to w **maksymalnie 5 minut**, a co najważniejsze – **nie potrzebujesz do tego żadnego pluginu**!  
> ⚠️ Działa to tylko powyżej wersji 1.21.2!

---

## 🖌️ Krok 1: Stwórz własne tekstury dla elytry

Zalecane jest użycie programu blockbench, poniżej załączam film jak taki model stworzyć i zapisać:

https://github.com/user-attachments/assets/cf264b28-3495-4b35-b3ac-728bcf61b203

## 📂 Krok 2: Dodaj tekstury do Resource Packa

Umieść textury w niżej wymienionej ścieżce:
```yaml
📁twój_resourcepack
└── 📁assets
    └── 📁twoja_nazwa
        └── 📁textures
            └── 📁entity
                └── 📁equipment
                    └── 📁wings
                        └── 🧮przykladowa_nazwa_elytra.png
```
## 📂 Krok 3: Utwórz twoją elytre ( stwórz plik przykladowa_nazwa_elytra.png )

1. Przejdź do niżej wymienionej ścieżki:
```yaml
📁twój_resourcepack
└── 📁assets
    └── 📁twoja_nazwa
        └── 📑przykladowa_nazwa_elytra.png
```

2. Wklej niżej wymienioną zawartość:

```
{
    "layers": {
        "wings": [
            {
                "texture": "twoja_nazwa:przykladowa_nazwa_elytra"
            }
        ]
    }
}
```

## 4. Jak nadać graczowi zbroje?

# 1.Bez itemedit (komenda z minecraft):
1.1 Elytra: /minecraft:give <nick> minecraft:elytra[equippable={asset_id: "twoja_nazwa:przykladowa_nazwa_elytra", slot: "chest"}]

