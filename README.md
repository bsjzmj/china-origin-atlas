---
tags: [ChinaOriginAtlas, GeographicalIndications, EUR-Lex, GeoJSON, OpenData, Terroir]
created: 2026-11-25
status: v1.0_public_release_50_origins
homepage: https://chinaoriginatlas.com/origins/
license: CC-BY-4.0
---

# China Origin Atlas — EU-China Protected Geographical Indications Geospatial Dataset (`50` Flagship Origins)

Official open geospatial index curated by **[China Origin Atlas](https://chinaoriginatlas.com/)**, mapping **50 legally protected Chinese regional teas, wines, fruits, grains, craft spirits, fermented condiments, and heritage livestock terroirs** recognized under the **EU-China Agreement on Geographical Indications** (`EUR-Lex CELEX: 22020A1204(01)`, `OJ L 408I`) and pioneer EU PGI registrations (`Reg (EU) No 1098/2011`).

- **Interactive Web Encyclopedia & Full Lab Specifications**: **[https://chinaoriginatlas.com/origins/](https://chinaoriginatlas.com/origins/)**
- **CERN Zenodo Permanent Academic DOI**: **[`10.5281/zenodo.25292166`](https://doi.org/10.5281/zenodo.25292166)** (All versions: [`10.5281/zenodo.25292165`](https://doi.org/10.5281/zenodo.25292165))
- **Kaggle Public Dataset Mirror**: **[kaggle.com/datasets/chinaoriginatlas/eu-china-geographical-indications-50-origins](https://www.kaggle.com/datasets/chinaoriginatlas/eu-china-geographical-indications-50-origins)**
- **Industrial & Manufacturing County Benchmarks**: **[https://chinaoriginatlas.com/benchmarks/](https://chinaoriginatlas.com/benchmarks/)**
- **Interactive GitHub Pin Map (`RFC 7946 GeoJSON`)**: **[`eu_china_gi_lite.geojson`](./eu_china_gi_lite.geojson)**
- **Clean Tabular Dataset (`UTF-8 CSV`)**: **[`eu_china_gi_lite.csv`](./eu_china_gi_lite.csv)**

---

## Why This Open Geospatial Index Exists

In official European Union legal schedules (`EUR-Lex Annex III` & `Annex V`), protected Chinese regional specialties appear only as unmapped Pinyin strings—such as *Ku'erle Xiang Li*, *Anji Bai Cha*, *Helanshan Dong Lu Pu Tao Jiu*, and *Huanren Bing Jiu*—without county coordinates, botanical taxonomy, or sensory context for international researchers, sommeliers, tea buyers, and data journalists.

This repository provides **verified `WGS84` county coordinates, official EU treaty schedules, canonical English culinary names, and global terroir hooks** across 19 Chinese provinces and autonomous regions—spanning all **six canonical Chinese tea classes** (green, white, yellow, oolong, black, dark), maritime and high-desert fine wine belts, natural lake-effect icewine, glacier-fed desert orchards, cold-temperate black-soil japonica rice, 650-year fermentation-pit grain spirits, and herb-grazed steppe meats.

### Full Physicochemical & Statutory Dossiers on ChinaOriginAtlas.com

To keep the open GIS index lightweight and schema-stable, detailed laboratory and trade parameters are published on each origin's dedicated reference page at **[ChinaOriginAtlas.com/origins/](https://chinaoriginatlas.com/origins/)**:
1. **National `GB/T`, `ISO` & Provincial Analytical Thresholds** (`°Brix` soluble solids, L-theanine amino acids, amylose, titratable acidity, volatile essential oils, intramuscular fat);
2. **China vs. Global Agro-Climatic Terroir Counterparts** (e.g., *Helan Mountain East vs. Mendoza Andean Foothills*, *Anji Bai Cha vs. Uji Gyokuro*, *Shaoxing Rice Wine vs. Amontillado Sherry*, *Wuchang Rice vs. Niigata Uonuma*);
3. **Two-Way Global Cultivar Lineages** (*Overseas -> China Adapted* vs. *China Cradle -> Global Table* vs. *Endemic Chinese Terroir*);
4. **Verified Cultivated Acreage, Annual Output & 6-Digit WCO `HS` Tariff Subheadings**.

---

## Schema (`eu_china_gi_lite.csv` · 11 Columns)

| Column | Type | Description |
| :--- | :--- | :--- |
| `atlas_id` | `string` | Stable China Origin Atlas identifier (`GI-CN-001` to `GI-CN-050`) |
| `eu_legal_schedule` | `string` | Exact treaty item in `EUR-Lex 22020A1204(01)` (`Annex III #N`, `Annex V #N`) or `EU Reg 1098/2011` |
| `eu_official_transcription` | `string` | Character-exact Latin transcription printed in the Official Journal of the EU |
| `chinese_name` | `string` | Official statutory Chinese geographical indication name |
| `english_common_name` | `string` | Mainstream international English culinary / trade name |
| `product_category` | `string` | Product class and processing style |
| `province` | `string` | Provincial-level administrative division in China |
| `latitude_wgs84` | `float` | `WGS84` latitude of the statutory origin core (`decimal degrees`) |
| `longitude_wgs84` | `float` | `WGS84` longitude of the statutory origin core (`decimal degrees`) |
| `global_terroir_hook` | `string` | Qualitative global counterpart, craft distinction, or cultivar lineage summary |
| `atlas_profile_url` | `url` | Canonical dossier URL on `https://chinaoriginatlas.com/origins/[slug]/` |

---

## Complete 50-Origin Directory & Dossier Links

| ID | Protected Origin | Category | Province | EU Schedule | Global Terroir & Culinary Hook | Full Lab & Terroir Dossier |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `GI-CN-001` | **Korla Fragrant Pear** (库尔勒香梨) | Fresh Fruit | Xinjiang | `Annex III #20` | Glacier-fed Tarim desert pear eaten crisp straight off the tree, unlike buttery European Williams (Bartlett) pears | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/korla-fragrant-pear/) |
| `GI-CN-002` | **Anji Bai Cha (White-Leaf Green Tea)** (安吉白茶) | Tea | Zhejiang | `Annex III #1` | Pan-fired albino green tea—misnamed 'white tea'—rivaling shade-grown Japanese Gyokuro in brothy L-theanine umami | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/anji-bai-cha-green-tea/) |
| `GI-CN-003` | **Jinxiang Garlic** (金乡大蒜) | Fresh Bulb Vegetable | Shandong | `Reg 1098/2011` | Yellow River alluvial garlic hub outscaling California's Gilroy as the backbone of global seaborne garlic trade | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/jinxiang-garlic/) |
| `GI-CN-004` | **Gannan Navel Orange** (赣南脐橙) | Fresh Citrus Fruit | Jiangxi | `Annex III #4` | American 'Newhall' navel orange thriving in Jiangxi red-clay hills as the world's largest contiguous navel-orange belt | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/gannan-navel-orange/) |
| `GI-CN-005` | **Yantai Apple** (烟台苹果) | Fresh Fruit | Shandong | `Annex III #9` | 1871 American missionary orchard stock fused with Fuji genetics on Shandong's sea-cooled peninsula, rivaling Honeycrisp snap | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/yantai-apple/) |
| `GI-CN-006` | **Wuchang Fragrant Japonica Rice** (五常大米) | Cereal Grain | Heilongjiang | `Annex III #48` | Rare cold-temperate black-soil japonica uniting Japanese Niigata Uonuma sushi bite with natural pandan-popcorn aroma | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/wuchang-fragrant-rice/) |
| `GI-CN-007` | **Pixian Doubanjiang (Chili Bean Paste)** (郫县豆瓣) | Fermented Culinary Paste & Condiment | Sichuan | `Annex III #6` | Sun-aged clay-crock chili and koji-fava paste acting like Sichuan's savory answer to aged Parmigiano-Reggiano | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/pixian-douban-chili-paste/) |
| `GI-CN-008` | **Jingning High-Altitude Loess Apple** (静宁苹果) | Fresh Fruit | Gansu | `Annex III #27` | High-altitude Loess Plateau Fuji apples with UV-concentrated sweetness akin to Italy's Alpine South Tyrol | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/jingning-loess-apple/) |
| `GI-CN-009` | **Fengjie Three Gorges Navel Orange** (奉节脐橙) | Fresh Citrus Fruit | Chongqing | `Annex V #142` | Frost-free Yangtze Three Gorges thermal microclimate yielding fresh tree-ripened winter-to-spring navel oranges | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/fengjie-navel-orange/) |
| `GI-CN-010` | **Cangxi Red-Fleshed Kiwifruit** (苍溪红心猕猴桃) | Fresh Berry / Vine Fruit | Sichuan | `Annex III #32` | Wild mountain birthplace of smooth-skinned crimson-core kiwifruit, far sweeter than tart green Hayward kiwi | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/cangxi-red-kiwifruit/) |
| `GI-CN-011` | **Anxi Tieguanyin Oolong Tea** (安溪铁观音) | Tea | Fujian | `Annex III #2` | 18th-century Fujian cradle of ball-rolled oolong tea and ancestral forerunner to Taiwan high-mountain oolongs | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/anxi-tieguanyin-oolong/) |
| `GI-CN-012` | **Baoshan High-Altitude Arabica Coffee** (保山小粒咖啡) | Green Coffee Bean | Yunnan | `Annex III #3` | Rain-shadow Himalayan-foothill Arabica sharing mountain-mist growing conditions and plum-citrus brightness with Jamaican Blue Mountain | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/baoshan-arabica-coffee/) |
| `GI-CN-013` | **Pu-erh Tea (Pu'er)** (普洱茶) | Tea | Yunnan | `Annex III #7` | Compressed Yunnan cloud-forest Assamica tea cakes that cellar and evolve over decades like vintage Bordeaux | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/puer-tea/) |
| `GI-CN-014` | **Shanxi Mature Vinegar (Aged Sorghum Vinegar)** (山西老陈醋) | Fermented Grain Vinegar & Condiment | Shanxi | `Annex III #8` | Sun-evaporated and winter-ice-skimmed sorghum vinegar rivaling aged Aceto Balsamico Tradizionale di Modena | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/shanxi-aged-sorghum-vinegar/) |
| `GI-CN-015` | **Anyue Eureka Lemon** (安岳柠檬) | Fresh Citrus Fruit | Sichuan | `Annex III #22` | 1920s California 'Eureka' lemon transplant adapted to Sichuan purple-shale hills, now dominating China's lemon supply | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/anyue-eureka-lemon/) |
| `GI-CN-016` | **Lapsang Souchong (Tongmuguan Black Tea)** (正山小种) | Tea | Fujian | `Annex III #23` | 17th-century pine-smoked Wuyi mountain tea that ignited Europe's black-tea trade, resonant with Islay peat smoke | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/lapsang-souchong-black-tea/) |
| `GI-CN-017` | **Qingyuan Shiitake Mushroom** (庆元香菇) | Edible Forest Fungi | Zhejiang | `Annex III #33` | UN-recognized 12th-century forest birthplace of cultivated shiitake mushrooms, predating the Japanese loanword in English | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/qingyuan-shiitake-mushroom/) |
| `GI-CN-018` | **Turpan Shade-Dried Emerald Raisin** (吐鲁番葡萄干) | Dried Fruit | Xinjiang | `Annex III #40` | Sub-sea-level desert Sultana grapes wind-dried inside mud-brick drying houses to stay emerald green, unlike dark California raisins | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/turpan-emerald-raisin/) |
| `GI-CN-019` | **Fuding Sun-Withered White Tea** (福鼎白茶) | Tea | Fujian | `Annex III #49` | True sun-withered coastal white tea—the polar opposite of pan-fired Anji Bai Cha—and the global Silver Needle benchmark | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/fuding-white-tea/) |
| `GI-CN-020` | **Panjin Coastal Wetland Japonica Rice** (盘锦大米) | Cereal Grain | Liaoning | `Annex III #67` | Alkaline estuary wetland sushi rice co-farmed with live river crabs across coastal marshes akin to Piedmont's risotto plain | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/panjin-wetland-rice/) |
| `GI-CN-021` | **Helan Mountain East Foothills Wine** (贺兰山东麓葡萄酒) | Wine | Ningxia | `Annex III #53` | High-desert Gobi gravel wine belt requiring winter vine-burial, turning obscure French 'Marselan' into a Mendoza-class rival | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/helan-mountain-east-wine/) |
| `GI-CN-022` | **Yantai Wine** (烟台葡萄酒) | Wine | Shandong | `Annex III #55` | 1892 coastal birthplace of Chinese fine wine where Left-Bank Bordeaux-style Cabernet vines overwinter without burial | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/yantai-coastal-wine/) |
| `GI-CN-023` | **Da Hong Pao (Wuyi Rock Tea)** (武夷山大红袍) | Tea | Fujian | `Annex III #38` | Charcoal-roasted Wuyi sandstone canyon oolong prized for Burgundy-like single-cliff minerality and dark-cocoa depth | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/wuyi-da-hong-pao-oolong/) |
| `GI-CN-024` | **Phoenix Dancong Oolong (Fenghuang Dancong)** (凤凰单丛) | Tea | Guangdong | `Annex III #35` | Single-bush mountain oolong naturally expressing lychee, gardenia, and Darjeeling-like muscatel notes with zero added flowers | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/fenghuang-dancong-oolong/) |
| `GI-CN-025` | **Fuzhou Live-Blossom Jasmine Green Tea** (福州茉莉花茶) | Tea | Fujian | `Annex III #14` | Spring green tea scented overnight across multiple passes with live jasmine blossoms—Fuzhou's answer to Grasse perfumery | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/fuzhou-jasmine-tea/) |
| `GI-CN-026` | **Baise Youjiang-Valley Mango** (百色芒果) | Fresh Tropical & Subtropical Fruit | Guangxi | `Annex III #90` | Karst valley 'Guiqi' mango staying emerald-green when peak-ripe inside, delivering fiberless custard unlike stringy Tommy Atkins | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/baise-mango/) |
| `GI-CN-027` | **Nanfeng Seedless Baby Mandarin** (南丰蜜桔) | Fresh Citrus Fruit | Jiangxi | `Annex III #16` | Tang-Dynasty imperial baby mandarin from the ancestral citrus pool behind Japanese Satsuma and Spanish Clementines | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/nanfeng-baby-mandarin/) |
| `GI-CN-028` | **Sichuan Paocai (Lacto-Fermented Pickles)** (四川泡菜) | Fermented Vegetable & Culinary Pickle | Sichuan | `Annex III #92` | Crisp vegetables lacto-fermented in water-sealed jars, codifying clear-brine Pao cai under an international ISO standard distinct from kimchi | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/sichuan-paocai-pickles/) |
| `GI-CN-029` | **Anqiu Export-Grade Plump Ginger** (安丘大姜) | Fresh Spice Rhizome | Shandong | `Annex III #28` | Plump, low-fiber loam-grown ginger rhizomes cellared in deep wells to anchor global fresh and sushi-ginger exports | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/anqiu-export-ginger/) |
| `GI-CN-030` | **Jinghe Glacier-Fed Goji Berry** (精河枸杞) | Dried & Fresh Superfruit Berry | Xinjiang | `Annex III #100` | Glacier-fed 44°N Tianshan oasis producing plump, fig-sweet heirloom goji berries for global superfood bowls | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/jinghe-goji-berry/) |
| `GI-CN-031` | **Shaoxing Rice Wine (Huangjiu)** (绍兴酒) | Fermented Grain Wine | Zhejiang | `Annex III #52` | Clay-jar-aged glutinous rice wine developing nutty caramel and savory depth strikingly akin to Spanish Amontillado Sherry | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/shaoxing-rice-wine/) |
| `GI-CN-032` | **Huanren Frozen-Vine Vidal Icewine** (桓仁冰酒) | Wine | Liaoning | `Annex III #54` | Lake-moderated 'Vidal Blanc' icewine belt freezing naturally on the vine to rival Canada's Niagara Peninsula | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/huanren-vidal-icewine/) |
| `GI-CN-033` | **Lu'an Guapian (Melon Seed) Green Tea** (六安瓜片) | Tea | Anhui | `Annex III #25` | World's only classic green tea crafted strictly from budless, stemless mature leaves roasted in baskets over open charcoal | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/luan-guapian-green-tea/) |
| `GI-CN-034` | **Anhua Dark Tea (Fu Brick Tea)** (安化黑茶) | Tea | Hunan | `Annex III #41` | Compressed Silk Road dark-tea bricks blooming inside with golden probiotic fungi akin to Roquefort's noble mold | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/anhua-golden-flower-dark-tea/) |
| `GI-CN-035` | **Yingde Large-Leaf Black Tea** (英德红茶) | Tea | Guangdong | `Annex III #60` | Subtropical karst 'Yinghong No. 9' black tea marrying Indian Assam malty richness with Cantonese rose-citrus aromatics | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/yingde-black-tea/) |
| `GI-CN-036` | **Changshou Shatian Heirloom Pomelo** (长寿沙田柚) | Fresh Citrus Fruit | Chongqing | `Annex III #34` | Gourd-necked Yangtze heirloom pomelo from the sweet Asian Citrus maxima lineage that mothered Western grapefruit | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/changshou-shatian-pomelo/) |
| `GI-CN-037` | **Luoping High-Oil Small Yellow Ginger** (罗平小黄姜) | Fresh & Dried Spice Rhizome | Yunnan | `Annex III #31` | Highland karst small-knuckle yellow ginger rivaling Indian Cochin spice ginger from China's dominant dried-ginger hub | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/luoping-yellow-spice-ginger/) |
| `GI-CN-038` | **Qianjiang Crayfish (Crawfish)** (潜江龙虾) | Freshwater Crustacean | Hubei | `Annex III #86` | Louisiana's native red swamp crawfish scaled in simultaneous Yangtze rice-paddy co-culture to outproduce its Cajun homeland | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/qianjiang-rice-paddy-crayfish/) |
| `GI-CN-039` | **Jinhua Two-End-Black Heritage Pork** (金华两头乌猪) | Fresh Heritage Meat | Zhejiang | `Annex III #77` | China's slow-grown 'Panda Pig' heritage breed with Spanish Ibérico-class marbling behind dry-cured Jinhua ham | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/jinhua-two-end-black-pork/) |
| `GI-CN-040` | **Qaidam Tibetan-Plateau High-Altitude Goji Berry** (柴达木枸杞) | Dried Superfruit & Botanical Berry | Qinghai | `Annex III #98` | The world's highest commercial goji oases on the Tibetan Plateau, leading China's certified-organic berry exports | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/qaidam-highland-goji-berry/) |
| `GI-CN-041` | **Kweichow Moutai Sauce-Aroma Sorghum Spirit** (茅台酒 (贵州茅台酒)) | Distilled Grain Spirit | Guizhou | `Annex III #65` | Red-river canyon sorghum spirit distilled across seven annual rounds and cellared in stoneware—China's Grande Champagne Cognac | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/kweichow-moutai-spirit/) |
| `GI-CN-042` | **Wuliangye Five-Grain Ancient-Pit Spirit** (五粮液) | Distilled Grain Spirit | Sichuan | `Annex III #66` | Five-grain Sichuan spirit fermented inside 650-year living Ming-Dynasty earth pits, China's benchmark strong-aroma distillate | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/wuliangye-five-grain-spirit/) |
| `GI-CN-043` | **Huoshan Huangya Yellow Tea** (霍山黄芽) | Tea | Anhui | `Annex III #5` | Rare Dabie Mountain imperial yellow tea gently sweltered to complete China's six tea classes with chestnut-sweet mellowness | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/huoshan-huangya-yellow-tea/) |
| `GI-CN-044` | **Meixian Northern-Qinling Emerald Kiwifruit** (眉县猕猴桃) | Fresh Berry / Vine Fruit | Shaanxi | `Annex III #96` | Northern Qinling snowmelt foothills cultivating emerald 'Xuxiang' kiwifruit with sweeter, lower-acid balance than standard Hayward | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/meixian-qinling-kiwifruit/) |
| `GI-CN-045` | **Xixia Funiu-Mountain Export Shiitake** (西峡香菇) | Edible Forest Fungi | Henan | `Annex III #57` | Funiu oak-forest mountain valleys anchoring China's top export hub for thick-capped dried shiitake shipped across Eurasia | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/xixia-export-shiitake/) |
| `GI-CN-046` | **Jianning Hand-Cored Imperial White Lotus Seed** (建宁通心白莲) | Dried Aquatic Botanical Nut / Seed | Fujian | `Annex III #29` | Hand-peeled and bamboo-cored Fujian mountain lotus nuts that simmer ivory-white and chestnut-creamy without bursting | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/jianning-white-lotus-seed/) |
| `GI-CN-047` | **Yibin Yacai (Preserved Mustard Greens)** (宜宾芽菜) | Fermented Culinary Vegetable & Savory Condiment | Sichuan | `Annex III #26` | Brown-sugar and spice-fermented Sichuan preserved mustard greens providing the savory-sweet umami crunch beneath classic Dan Dan noodles | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/yibin-yacai-mustard-greens/) |
| `GI-CN-048` | **Nanjing Salted Duck** (南京盐水鸭) | Prepared Heritage Poultry | Jiangsu | `Annex III #74` | Osmanthus-season Nanjing duck cured with Sichuan-peppercorn salt and poached in aged master stock, a lean foil to French confit | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/nanjing-salted-duck/) |
| `GI-CN-049` | **Otog Arbas Steppe Cashmere-Goat Meat** (鄂托克阿尔巴斯山羊肉) | Fresh Pasture-Raised Meat | Inner Mongolia | `Annex III #69` | Ordos steppe cashmere goats grazing wild desert scallions for virtually game-free, sweet meat rivaling Agneau de Pré-Salé | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/otog-arbas-steppe-goat/) |
| `GI-CN-050` | **Tianzhu Snow-White Alpine Yak Meat** (天祝白牦牛) | Fresh High-Altitude Meat | Gansu | `Annex III #97` | Rare snow-white alpine yak grazing Qilian glacial meadows on the Tibetan Plateau edge, prized for lean, iron-rich tenderness | [Lab & Terroir Specs &rarr;](https://chinaoriginatlas.com/origins/tianzhu-white-alpine-yak/) |

---

## Citation & License

Released under the **[Creative Commons Attribution 4.0 International License (CC BY 4.0)](./LICENSE)**. When using this dataset in visualizations, academic papers, newsletters, or applications, please cite:

> **China Origin Atlas (2026).** *EU-China Protected Geographical Indications Geospatial Dataset (50 Origins, v1.0.1)*. Zenodo. https://doi.org/10.5281/zenodo.25292166 · Web Dossiers: https://chinaoriginatlas.com/origins/
