# Subco

Subco designs, builds, and operates submarine cable systems that carry the world's international data traffic. Our network spans multiple ocean basins, connecting continents with high-capacity, low-latency fibre infrastructure.

---

## Our Network

```mermaid
flowchart LR
    %% Landing stations
    SGP["Singapore<br/>SG"]
    JKT["Jakarta<br/>ID"]
    CCK["Cocos Is.<br/>AU"]
    PER["Perth<br/>AU"]
    SLL["Salalah<br/>OM"]
    MCT["Muscat<br/>OM"]
    ADL["Adelaide<br/>AU"]
    MEL["Melbourne<br/>AU"]
    SYD["Sydney<br/>AU"]

    %% Indigo
    subgraph Indigo
      direction LR
      SGP ---|"Indigo‑West · 40 Tbps"| PER
      JKT ---|"Indigo‑West"| PER
      PER ---|"Indigo‑Central · 40 Tbps"| SYD
    end

    %% OAC
    subgraph OAC
      direction LR
      PER ---|"OAC · 48 Tbps"| CCK
      CCK ---|"OAC"| SLL
      SLL ---|"OAC"| MCT
    end

    %% SMAP
    subgraph SMAP
      direction LR
      PER ---|"SMAP · ~400 Tbps"| ADL
      ADL ---|"SMAP"| MEL
      MEL ---|"SMAP"| SYD
    end

    %% Styling
    classDef au   fill:#3b82f6,color:#fff,stroke:#1d4ed8,stroke-width:2px
    classDef sea  fill:#06b6d4,color:#fff,stroke:#0e7490,stroke-width:2px
    classDef me   fill:#10b981,color:#fff,stroke:#047857,stroke-width:2px

    class PER,ADL,MEL,SYD,CCK au
    class SGP,JKT sea
    class SLL,MCT me
```

### Legend

| Color | Region |
|---|---|
| ![](https://placehold.co/16x16/3b82f6/3b82f6.png) | Australia landing locations |
| ![](https://placehold.co/16x16/06b6d4/06b6d4.png) | Southeast Asia landing locations |
| ![](https://placehold.co/16x16/10b981/10b981.png) | Middle East landing locations |



## What We Do

| Domain | Detail |
|---|---|
| **Cable Systems** | Design, supply, and install wet plant and dry plant |
| **Network Operations** | 24/7 NOC monitoring across all landing stations |
| **Capacity Services** | IRU and leased wavelength on owned and third-party systems |
| **Maintenance** | Ship-based repair and planned maintenance contracts |

## Repositories

Our public repositories cover tooling, automation, and open standards work related to submarine cable operations and network infrastructure.

---

[![Website](https://img.shields.io/badge/sub.co-031634?style=for-the-badge&logo=globe&logoColor=white)](https://sub.co)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/company/subco-connect/)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/subco/)
