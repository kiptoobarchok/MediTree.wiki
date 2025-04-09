# MediTree Wiki

# Project Initialization

###### 🌱 The Problem We're Solving

Kenya faces critical environmental challenges

1. [Deforestation crisis](https://www.globalforestwatch.org/dashboards/country/KEN/?category=forest-change)

- From 2002 to 2023, Kenya lost 52.5 kha of humid primary forest, making up 14% of its total tree cover loss in the same time period. The total area of humid primary forest in Kenya decreased by 8.1% in this time period.

- In Kenya from 2001 to 2023, 3.6% of tree cover loss occurred in areas where the dominant drivers of loss resulted in deforestation.

- Only 7.4% forest cover remains against 10% constitutional mandate

2. [Urban Green Space Decline](https://erepository.uonbi.ac.ke/bitstream/handle/11295/163298/Nthiiri_Valuing%20Recreational%20Benefits%20of%20Urban%20Green%20Spaces%20in%20Nairobi%20City.pdf?sequence=1&isAllowed=y)

- Nairobi has approximately 6.56 square meters of public open space per capita, which is below the recommended 10-15 square meters per capita for sustainable cities, highlighting the need for improvement in green space allocation

3. [Climate Vulnerability](https://climateknowledgeportal.worldbank.org/country/kenya/vulnerability)

- More than 70% of Kenya is arid/semi-arid land

- Crop yields declining by 15-20% due to soil degradation

![image](https://github.com/user-attachments/assets/62dee7a2-962a-45f2-9d69-1c86c7ccb3c5)

The charts provide overview of the most frequent natural disaster in Kenya  and understand the impacts of those disasters on human populations

4. [Community Engagement Gaps](https://www.health.go.ke/ministry-health-leads-national-tree-planting-initiative-pokot-south-sub-county#:~:text=The%20Ministry%20of%20Health%20has,our%20environment%20for%20future%20generations.)
- community engagement is vital for the success of tree planting initiatives, with the government, organizations, and local communities working together to promote environmental conservation and sustainable development

- Limited access to expert arboriculture knowledge

- Fragmented tree-planting initiatives

------------------------------------------------------------
## Our Tech-Enabled Solution
#### Core features addressing Kenyan needs
| Feature   | Local Impact | Target Beneficiaries | Implementation |
| -------- | ------- |---------| --------------
| AI Plant Assistant |Diagnoses common tree diseases, care advice and recommendations  |Smallholder farmers (6M+ in Kenya)  | ✅
| Carbon Credit Dashboard | Tracks verified carbon offsets for community projects   |  tree-planting cooperatives|✅
| Nursery Locator/ Tree marketplace  |  Map 200+ verified nurseries with seedling availability alerts   | Urban residents, schools|🔄
| M-Pesa Integration  | Enables tree adoption donations & eco-product purchases| Conservation NGO's, Kenya Forest Services |🔄

#### 🌳 Unique Local Adaptations

- Swahili Chatbot Interface ("Mkulima wa Mitishamba")
- County-Specific Planting Calendars (Adapted to regional rainfall patterns)
- Indigenous Tree Database (Target 500+ species with traditional uses)

-------------------------------------------------------------------------
 ### 🚀 Future Roadmap

1. [**_Arid Lands Expansion_**]()

- Custom algorithms for acacia & neem species

- Drought-resilience scoring system

2. [**_Urban Greening Initiative_**]()

- Country-wide "Adopt-A-Tree" program

- IoT soil sensors in public parks

3. [**_Policy Integration_**]()

- Automated reporting for Kenya Forest Service compliance

- Carbon credit verification pipeline

### 📚 Local Research Foundation
We want our algorithms to incorporate:

- KEFRI growth rate datasets

- ICRAF soil condition models

- Meteorological Dept climate patterns

### 💡 Why This Matters for Kenya
MediTree directly supports:
- Vision 2030 environmental pillars ✔
- National Tree Cover Target (30% by 2032) ✔
- Youth Unemployment through green jobs ✔

##  🌍 Project Impact

### Environmental Benefits
- CO₂ Sequestration Tracking: Our carbon calculator shows real-time environmental impact

- Behavioral Change: Target more than 50% beta users to increase tree-planting efforts after using the app

- Community Engagement: Facilitate volunteer events in communities and partner with nurseries countrywide

------------------------------------

## 🌱 Feature Deep Dives
1. Carbon Footprint Tracker
Technical Specs:

![image](https://github.com/user-attachments/assets/d7a28322-ca5f-49de-8506-3845a4fe068c)
 Tree Carbon Calculator: Estimate CO₂ sequestration based on species, age, and location
[Power Bi Dashboard](https://app.fabric.microsoft.com/Redirect?action=OpenReport&appId=5546ad81-dcdd-465e-a60a-37b97d3122bb&reportObjectId=3d3a9923-d0d2-44c4-93f0-e888ce567fb3&ctid=dc5bc0de-2c0e-4ff9-a169-18326fbc11d7&reportPage=8cc03f57c1eab2c2f02b&pbi_source=appShareLink&portalSessionId=c5a3acea-6214-47b3-b108-f7142b5ad76e)

- Algorithm:
```
CO₂ = SpeciesFactor × (TrunkDiameter^2) × Height × GrowthRate × 0.785
```
Data Sources:
- KEFRI Tree Growth Factors

- EPA Carbon Equivalency Calculator

2. Nursery Integration API
```
// Sample JSON API Response
{
  "nursery": "Green Thumb Gardens",
  "location": "40.7128,-74.0060",
  "species_available": ["oak", "maple", "pine"],
  "volunteer_events": [
    {
      "date": "2024-05-15",
      "title": "Community Planting Day"
    }
  ]
}
```
--------------------------------------------------------
### ⚙ Microsoft Services Integration
Key Integration Points:

#### Fabric Analytics:

- Create real-time dashboards for carbon metrics

- Implement data pipelines from IoT sensors

#### Power BI Templates:


- Configuration guide for nursery location maps
------------------------------------------------------------------

## 🛠 Contribution Guidelines
How to Add New Species Data
- Fork the repository

- Update species_factors.json:
```
{
  "redwood": {
    "co2_factor": 32.4,
    "water_requirements": "high",
    "hardiness_zones": [7, 8, 9]
  }
}
```
- Submit PR with scientific sources
