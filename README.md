# 🍳 Breakfast Book · ספר ארוחות בוקר · Книга завтраков

A small, installable web app with healthy breakfast, lunch and dinner recipes in **English, Hebrew and Russian**.

**Live app:** https://yogurtcp.github.io/breakfast-book/

## What it does
- **Meal picker:** 🌅 Breakfast / ☀️ Lunch / 🌙 Dinner / 🥖 Baking / 🥨 Snacks at the top of the recipes tab.
- **Recipes:** 102 healthy recipes from twelve cuisines (some fit more than one meal), filterable by cuisine. Each comes with steps and a short "why it's healthy" note.
  - 🫒 **Mediterranean:** boiled eggs with Israeli salad, shakshuka, green shakshuka, ful, labneh, omelette, avocado and egg toast, scrambled eggs, overnight oats, oatmeal and a yogurt bowl
  - 🇯🇵 **Japanese:** grilled fish with miso soup and rice, natto rice, tamagoyaki
  - 🇨🇳 **Chinese:** millet congee, savory oat congee, tomato and egg stir-fry
  - 🇰🇷 **Korean:** gyeran-jjim (steamed egg)
  - 🇮🇳 **Indian:** besan chilla (chickpea-flour pancakes)
  - 🇹🇷 **Turkish:** menemen, çılbır (poached eggs on garlic yogurt)
  - 🇻🇳 **Vietnamese:** quick phở gà (chicken noodle soup)
- **🔎 Advanced recipes:** any recipe that needs an ingredient you usually won't find in a regular Israeli supermarket (natto, miso, dashi, wakame, kimchi) is labeled *Advanced*, and that ingredient is flagged inside the recipe. The *🛒 Regular supermarket* filter hides them. To flag another ingredient, add `special: true` to it in `data.js`.
- **Lunch & dinner:** chicken shawarma bowl, sheet-pan salmon, meatballs in tomato sauce, majadra, tuna Niçoise, Turkish lentil soup, chicken stir-fry, chicken teriyaki bowl, bibimbap, chana masala, bún gà. Breakfast dishes that also work later in the day (shakshuka, menemen, phở…) appear there too.
- **Healthier baking:** whole-wheat banana bread, oat & banana cookies, no-knead spelt loaf, zucchini & feta muffins, carrot & oat muffins, seeded crispbread, whole-wheat za'atar manakish. They show "makes 12 muffins" and calories per piece.
- **Snacks & dips:** roasted chickpeas, homemade hummus, baba ganoush, edamame, tuna onigiri, chia pudding.
- **More meals:** okonomiyaki, chraime, Cantonese steamed fish, sabich with baked eggplant, cold soba with tofu, chicken & barley soup.
- **Supermarket swaps:** ingredients that are hard to find or a hassle in Israel (chicken broth, dashi, miso, gochujang, fish sauce, star anise…) show an *or use:* line with an everyday alternative. Add `alt: { en, he }` to an ingredient in `data.js` to add more.
- **Adjust amounts:** in any recipe, change the servings with − / +, or enter how much you have of one ingredient (e.g. 1 kg chicken). Every quantity scales to match and it tells you how many portions that makes. Whole items like eggs and garlic cloves round to whole numbers.
- **Calories:** every recipe shows ≈ kcal per serving (on the card) and in total (in the recipe), calculated from the ingredients using standard values per 100 g (`NUTRI` in `data.js`). Each ingredient row also shows its own calories and share of the total. The numbers follow the amount adjuster. Optional ingredients show their calories in grey with a + and aren't counted in the total. These are estimates.
- **Favorites:** tap ♡ on any recipe, filter by ♥ Favorites, and use 🎲 *Pick one for me* if you can't decide.
- **At home:** tap the ingredients you have. Recipes then sort by what you can make now and show what's missing.
- **Shopping list:** add a recipe's missing ingredients with one tap, check items off, then move bought items into "At home". You can also share the list.
- **English / עברית / Русский** from the language picker at the top, with a full right-to-left layout for Hebrew. The app starts in your phone's language.
- **Installable (PWA)** and works offline after the first visit. Your data stays in your browser (localStorage).

## Install on your phone
- **Android / Chrome:** open the link, then tap **Install** (or menu → *Install app*).
- **iPhone:** open the link in Safari, then Share → *Add to Home Screen*.

## Editing recipes
All recipe and ingredient data lives in [`data.js`](data.js). Each recipe ingredient row is
`[ingredientId, quantityEN, quantityHE, optional?]`. Russian text lives in [`ru.js`](ru.js), keyed by recipe and ingredient id, with Russian quantities looked up from the English quantity string (`RU_QTY`). A new recipe without a Russian entry falls back to English. When you change files, bump `VERSION` in `sw.js` and the `?v=` numbers in `index.html` so browsers and installed copies pick up the change.

## Photo credits
Photos are hotlinked from **Wikimedia Commons** under their free licenses (CC0 / CC BY / CC BY-SA). The author of each photo is credited on its recipe page and in the app's ⓘ About screen, with a link to the original file page:

| Recipe | Photo | Author |
|---|---|---|
| Boiled eggs & Israeli salad | [Commons file](https://commons.wikimedia.org/wiki/File:Liat_Portal_for_Foodie_Disorder_-_Healthy_Breakfast_with_Boiled_Egg,_Avocado,_and_Israeli_Salad.jpg) | Liat Portal |
| Shakshuka | [Commons file](https://commons.wikimedia.org/wiki/File:Shakshuka_(Unsplash).jpg) | Jarosław Ceborski (CC0) |
| Green shakshuka | [Commons file](https://commons.wikimedia.org/wiki/File:Liat_Portal_for_Foodie_Disorder_-_Green_shakshuka_with_spinach_and_egg.jpg) | Liat Portal |
| Ful medames | [Commons file](https://commons.wikimedia.org/wiki/File:Ful_medames.jpg) | Zachbe (CC BY-SA 3.0) |
| Labneh plate | [Commons file](https://commons.wikimedia.org/wiki/File:Labneh_(5196911587).jpg) | Leslie Seaton (CC BY 2.0) |
| Omelette | [Commons file](https://commons.wikimedia.org/wiki/File:Omelett.jpg) | Kobako (CC BY-SA 2.5) |
| Avocado & egg toast | [Commons file](https://commons.wikimedia.org/wiki/File:Avocado_toast_with_eggs_(28508171495).jpg) | Luca Nebuloni (CC BY 2.0) |
| Scrambled eggs on toast | [Commons file](https://commons.wikimedia.org/wiki/File:Liat_Portal_for_Foodie_Disorder_-_Scrambled_Eggs_on_Whole_Grain_Toast_with_Yellow_Tomatoes.jpg) | Liat Portal |
| Overnight oats | [Commons file](https://commons.wikimedia.org/wiki/File:Protein_overnight_oats.jpg) | Nervy8924 (CC BY-SA 4.0) |
| Warm oatmeal | [Commons file](https://commons.wikimedia.org/wiki/File:Cooked_oatmeal_in_bowl_(low_angle).jpg) | Bodhi Peace (CC BY-SA 4.0) |
| Yogurt bowl | [Commons file](https://commons.wikimedia.org/wiki/File:Yogurt_fruit_bowl.jpg) | Jumbocombo0811 (CC BY-SA 4.0) |
| Japanese breakfast | [Commons file](https://commons.wikimedia.org/wiki/File:Breakfast_at_Tamahan_Ryokan,_Kyoto.jpg) | MichaelMaggs (CC BY-SA 3.0) |
| Natto rice | [Commons file](https://commons.wikimedia.org/wiki/File:Natto_and_negi_on_rice.jpg) | Dllu (CC BY-SA 4.0) |
| Tamagoyaki | [Commons file](https://commons.wikimedia.org/wiki/File:Tamagoyaki_(3099935773).jpg) | Jessica Spengler (CC BY 2.0) |
| Millet congee | [Commons file](https://commons.wikimedia.org/wiki/File:A_BOWL_OF_FOXTAIL_MILLET_CONGEE.jpg) | Dinkun Chen (CC BY-SA 4.0) |
| Savory oat congee | [Commons file](https://commons.wikimedia.org/wiki/File:Chicken_porridge_with_an_egg.jpg) | ProjectManhattan (CC BY-SA 3.0); shows rice congee |
| Tomato & egg stir-fry | [Commons file](https://commons.wikimedia.org/wiki/File:Tomato_and_eggs.JPG) | Godofnanjing (CC BY-SA 3.0) |
| Gyeran-jjim | [Commons file](https://commons.wikimedia.org/wiki/File:Gyeran-jjim.jpg) | stu_spivack (CC BY-SA 2.0) |
| Besan chilla | [Commons file](https://commons.wikimedia.org/wiki/File:Besan_chilla.jpg) | Patelaahil (CC BY-SA 4.0) |
| Menemen | [Commons file](https://commons.wikimedia.org/wiki/File:Menemen_in_pan.jpg) | FakirNL (CC BY-SA 4.0) |
| Çılbır | [Commons file](https://commons.wikimedia.org/wiki/File:%C3%87%C4%B1lb%C4%B1r_-_Cafe_Rust_2025-03-31.jpg) | Andy Li (CC0) |
| Chicken shawarma bowl | [Commons file](https://commons.wikimedia.org/wiki/File:Chicken_Shwarama_plate.jpeg) | CrunchySkies (CC BY-SA 3.0) |
| Sheet-pan salmon | [Commons file](https://commons.wikimedia.org/wiki/File:Baked_salmon_with_dill_and_lemon.jpg) | MOs810 (CC BY-SA 3.0) |
| Meatballs in tomato sauce | [Commons file](https://commons.wikimedia.org/wiki/File:Egyptian_kofta.jpg) | Mkevy (CC BY-SA 4.0) |
| Majadra | [Commons file](https://commons.wikimedia.org/wiki/File:Mujaddara.jpg) | Bazel (CC BY-SA 3.0) |
| Tuna Niçoise | [Commons file](https://commons.wikimedia.org/wiki/File:Tuna_salade_ni%C3%A7oise.jpg) | CNEcija12345 (CC BY-SA 4.0) |
| Turkish lentil soup | [Commons file](https://commons.wikimedia.org/wiki/File:Mercimek_%C3%A7orbas%C4%B1.jpg) | E4024 (CC BY-SA 4.0) |
| Chicken stir-fry | [Commons file](https://commons.wikimedia.org/wiki/File:Ginger_chicken_(3168342551).jpg) | Ginny (CC BY-SA 2.0) |
| Chicken teriyaki bowl | [Commons file](https://commons.wikimedia.org/wiki/File:Chicken_Teriyaki_(with_rice_and_slaw)_at_Toshi%E2%80%99s_Teriyaki_Grill,_Seattle,_Washington.jpg) | Zheng Zhou (CC BY-SA 4.0) |
| Bibimbap | [Commons file](https://commons.wikimedia.org/wiki/File:Seoul_Bibimbap_(beef)_-_Time_For_Kimchi.jpg) | Andy Li (CC0) |
| Chana masala | [Commons file](https://commons.wikimedia.org/wiki/File:Simple_chana_masala.jpg) | Billjones94 (CC BY-SA 4.0) |
| Bún gà | [Commons file](https://commons.wikimedia.org/wiki/File:Bun_thit_nuong.jpg) | Lưu Ly (public domain); shows the pork version |
| Phở gà | [Commons file](https://commons.wikimedia.org/wiki/File:Vietnamese_Pho.jpg) | Nowforever (CC BY-SA 4.0) |
| Banana bread | [Commons file](https://commons.wikimedia.org/wiki/File:Loaf_of_banana_date_bread_with_a_slice_cut_off.jpg) | Whitney (CC BY 2.0) |
| Oat & banana cookies | [Commons file](https://commons.wikimedia.org/wiki/File:Banana_and_chocolate_oatmeal_cookies_01.jpg) | Ytha67 (CC BY-SA 4.0); shows a chocolate version |
| Spelt loaf | [Commons file](https://commons.wikimedia.org/wiki/File:Brown_bread_made_with_dinkel_wheat_and_millet_01.jpg) | Kritzolina (CC BY-SA 4.0) |
| Zucchini & feta muffins | [Commons file](https://commons.wikimedia.org/wiki/File:Zucchini_Muffins_(3773548211).jpg) | Mack Male (CC BY-SA 2.0) |
| Carrot & oat muffins | [Commons file](https://commons.wikimedia.org/wiki/File:Carrot_Cake_Muffins_(4135137580).jpg) | Veganbaking.net (CC BY-SA 2.0) |
| Seeded crispbread | [Commons file](https://commons.wikimedia.org/wiki/File:Kn%C3%A6kbr%C3%B8d_med_gr%C3%A6skarkerner_(4470234162).jpg) | cyclonebill (CC BY-SA 2.0) |
| Za'atar manakish | [Commons file](https://commons.wikimedia.org/wiki/File:Israeli_zaatar_manakeesh.jpg) | Nsaum75 (CC BY-SA 3.0) |
| Roasted chickpeas | [Commons file](https://commons.wikimedia.org/wiki/File:Leblebi.jpg) | Physicistjedi (public domain) |
| Hummus | [Commons file](https://commons.wikimedia.org/wiki/File:Lebanon,_Baalbek,_Lebanese_Hummus.jpg) | Vyacheslav Argenberg (CC BY 4.0) |
| Baba ganoush | [Commons file](https://commons.wikimedia.org/wiki/File:Baba-Ghannoush.JPG) | Orientalist (public domain) |
| Edamame | [Commons file](https://commons.wikimedia.org/wiki/File:Edamame_by_mdid.jpg) | mdid (CC BY 2.0) |
| Tuna onigiri | [Commons file](https://commons.wikimedia.org/wiki/File:Onigiri_001.jpg) | Ocdp (CC0) |
| Chia pudding | [Commons file](https://commons.wikimedia.org/wiki/File:Chia_pudding_with_coconut_milk_and_berries_(KETO,_LCHF,_Low_Carb,_Gluten_free,_FIT)_-_52774529156.jpg) | Ewelina Podrez-Siama (CC BY 2.0) |
| Okonomiyaki | [Commons file](https://commons.wikimedia.org/wiki/File:Okonomiyaki_001.jpg) | ume-y (CC BY 2.0) |
| Chraime | [Commons file](https://commons.wikimedia.org/wiki/File:%D7%A6%D7%9C%D7%97%D7%AA_%D7%97%D7%A8%D7%99%D7%99%D7%9E%D7%94.png) | Bar.levy141 (CC BY-SA 4.0) |
| Steamed fish | [Commons file](https://commons.wikimedia.org/wiki/File:Ginger_Scallion_Red_Perch_(50-366)_(25058329532).jpg) | Tim Sackton (CC BY-SA 2.0) |
| Sabich | [Commons file](https://commons.wikimedia.org/wiki/File:Sabich.jpg) | Gilabrand (CC BY-SA 3.0) |
| Cold soba | [Commons file](https://commons.wikimedia.org/wiki/File:Zaru_soba_by_spinachdip.jpg) | spinachdip (CC BY-SA 2.0) |
| Chicken & barley soup | [Commons file](https://commons.wikimedia.org/wiki/File:Chicken_Soup_With_Kreplach.jpg) | Yoninah (CC BY 2.5); shows a version with kreplach |
| Turkish breakfast plate (kahvaltı) | [Commons file](https://commons.wikimedia.org/wiki/File:Turkish_breakfast.jpg) | Wimmiden (CC BY-SA 4.0) |
| Bircher muesli | [Commons file](https://commons.wikimedia.org/wiki/File:Home_prepared_yoghurt_and_muesli_with_berries.JPG) | Papathanasiouk (CC BY-SA 3.0) |
| Huevos rancheros | [Commons file](https://commons.wikimedia.org/wiki/File:Huevos_Rancheros_%2811494813583%29.jpg) | Luca Nebuloni (CC BY 2.0) |
| Oat & banana pancakes | [Commons file](https://commons.wikimedia.org/wiki/File:Vegan_Banana_Walnut_Pancakes_%284107494686%29.jpg) | Veganbaking.net (CC BY-SA 2.0) |
| Masala oats | [Commons file](https://commons.wikimedia.org/wiki/File:MASALA_OATS.JPG) | Mkr.lines (CC BY-SA 4.0) |
| Gyeran-bap (Korean egg rice) | [Commons file](https://commons.wikimedia.org/wiki/File:Ganjang-gyeran-bap_3.jpg) | 건강한 레시피 (CC BY 4.0) |
| Kuku sabzi (Persian herb frittata) | [Commons file](https://commons.wikimedia.org/wiki/File:Kookoo-sabzi-3.JPG) | Aron (CC BY-SA 4.0) |
| Buckwheat (kasha) with mushrooms & onion | [Commons file](https://commons.wikimedia.org/wiki/File:%D0%93%D1%80%D0%B5%D1%87%D0%BD%D0%B5%D0%B2%D0%B0%D1%8F_%D0%BA%D0%B0%D1%88%D0%B0.jpg) | Laitr Keiows (CC BY-SA 3.0) |
| Green smoothie | [Commons file](https://commons.wikimedia.org/wiki/File:Green_smoothie.jpg) | Joanna Slodownik (CC BY 2.0) |
| Tabbouleh | [Commons file](https://commons.wikimedia.org/wiki/File:Flickr_-_cyclonebill_-_Tabbouleh.jpg) | cyclonebill (CC BY-SA 2.0) |
| Fattoush | [Commons file](https://commons.wikimedia.org/wiki/File:Fattoush_1.JPG) | Miansari66 (CC0) |
| Greek salad (horiatiki) | [Commons file](https://commons.wikimedia.org/wiki/File:Flickr_-_cyclonebill_-_Gr%C3%A6sk_salat.jpg) | cyclonebill (CC BY-SA 2.0) |
| Lentil salad with roasted pumpkin & feta | [Commons file](https://commons.wikimedia.org/wiki/File:Salade_de_lentilles,_potimarron_r%C3%B4ti_et_Feta.jpg) | Benoît Prieur (CC0) |
| Quinoa & chickpea salad | [Commons file](https://commons.wikimedia.org/wiki/File:Summer_Quinoa_Salad_%28Vegan%29_%287475479352%29.jpg) | Jennifer from Vancouver (CC BY 2.0) |
| Oven-baked falafel | [Commons file](https://commons.wikimedia.org/wiki/File:Baked_Falafel_%2837624379346%29.jpg) | A Healthier Michigan (CC BY-SA 2.0) |
| Chicken burrito bowl | [Commons file](https://commons.wikimedia.org/wiki/File:Burrito_Bowl_-_La_Casa_Restaurant_-_Sarah_Stierch_-_2021-09-29.jpg) | Sarah Stierch (CC BY 4.0) |
| Fresh spring rolls with peanut dip (gỏi cuốn) | [Commons file](https://commons.wikimedia.org/wiki/File:Spring_rolls_with_peanut_sauce.jpg) | T.Tseng (CC BY 2.0) |
| Dal tadka | [Commons file](https://commons.wikimedia.org/wiki/File:Dal_Fry_Tadka,_Cumin_Rice,_Roasted_Papad_on_the_side.jpg) | Monali.mishra (CC BY-SA 4.0) |
| Chicken larb (Thai minced chicken salad) | [Commons file](https://commons.wikimedia.org/wiki/File:LaoFood_LarbNeua.JPG) | Jpatokal (CC BY-SA 4.0); shows Lao beef larb |
| Minestrone | [Commons file](https://commons.wikimedia.org/wiki/File:Minestrone_soup.jpg) | Katrin Morenz (CC BY-SA 2.0) |
| Gazpacho | [Commons file](https://commons.wikimedia.org/wiki/File:Gazpacho_in_a_white_bowl.jpg) | E4024 (CC BY-SA 3.0) |
| Asian chicken & cabbage salad | [Commons file](https://commons.wikimedia.org/wiki/File:Chinesechickensalad.jpg) | phototram (CC BY 2.0) |
| Mercimek köftesi (lentil & bulgur patties) | [Commons file](https://commons.wikimedia.org/wiki/File:Mercimek_k%C3%B6ftesi.jpg) | E4024 (CC BY-SA 4.0) |
| Moroccan chicken tagine with lemon & olives | [Commons file](https://commons.wikimedia.org/wiki/File:Moroccan_food-Chicken_tagine_with_preserved_lemons_and_olives-01.jpg) | Foodista (CC BY 2.0) |
| Stuffed peppers with meat & rice | [Commons file](https://commons.wikimedia.org/wiki/File:Dollma,Speca_te_mbushur_me_mish_dhe_oriz.jpg) | Kkushta (CC BY-SA 4.0) |
| İmam bayıldı (stuffed baked eggplant) | [Commons file](https://commons.wikimedia.org/wiki/File:Imam_bay%C4%B1ld%C4%B1.jpg) | E4024 (CC BY-SA 4.0) |
| Whole-wheat pasta with broccoli pesto | [Commons file](https://commons.wikimedia.org/wiki/File:Whole_Wheat_Pasta_with_Broccoli_Pesto_%282792959651%29.jpg) | Kari Sullivan (CC BY 2.0) |
| Chicken cacciatore | [Commons file](https://commons.wikimedia.org/wiki/File:Chicken_cacciatore.jpg) | Chris Bennett (CC BY 2.0) |
| Chicken fajitas | [Commons file](https://commons.wikimedia.org/wiki/File:Chicken_fajitas.jpg) | jeffreyw (CC BY 2.0) |
| Chili with beans | [Commons file](https://commons.wikimedia.org/wiki/File:Chili_con_carne_%284431800858%29.jpg) | cyclonebill (CC BY-SA 2.0) |
| Pad kra pao (Thai basil chicken) | [Commons file](https://commons.wikimedia.org/wiki/File:Daging_Pad_Kra_Pao.jpg) | Mdsheth1986 (CC BY-SA 4.0); shows beef version |
| Kung pao chicken | [Commons file](https://commons.wikimedia.org/wiki/File:Kung-pao-shanghai.jpg) | Steven G. Johnson (CC BY-SA 3.0) |
| Egg & vegetable fried rice | [Commons file](https://commons.wikimedia.org/wiki/File:Fried_Rice_1_%28Eggs_&_Vegetables%29.jpg) | Gary Dee (CC BY-SA 4.0) |
| Oyakodon (chicken & egg rice bowl) | [Commons file](https://commons.wikimedia.org/wiki/File:Oyakodon_003.jpg) | Ocdp (CC0) |
| Nikujaga (Japanese beef & potato stew) | [Commons file](https://commons.wikimedia.org/wiki/File:Nikujaga_by_Takeshi_aka_Momotaro.jpg) | Takeshi aka. Momotaro (CC BY 2.0) |
| Bulgogi lettuce wraps | [Commons file](https://commons.wikimedia.org/wiki/File:Korean.cuisine-Bulgogi-01.jpg) | ayustety (CC BY-SA 2.0) |
| North Indian chicken curry | [Commons file](https://commons.wikimedia.org/wiki/File:Chicken_Curry_North_Indian_Style.jpg) | Deepti135 (CC BY-SA 4.0) |
| Aloo gobi (spiced cauliflower & potato) | [Commons file](https://commons.wikimedia.org/wiki/File:Vegan_Aloo_Gobi_%286971515438%29.jpg) | Jennifer from Vancouver (CC BY 2.0) |
| Whole-wheat pita | [Commons file](https://commons.wikimedia.org/wiki/File:Homemade_pitas_%285029847867%29.jpg) | jeffreyw (CC BY 2.0) |
| Homemade granola | [Commons file](https://commons.wikimedia.org/wiki/File:Homemade_granola_%2812272245254%29.jpg) | Karen and Brad Emerson (CC BY 2.0) |
| Apple & oat crumble | [Commons file](https://commons.wikimedia.org/wiki/File:Vegan_apple_crumble_%288293111737%29.jpg) | Suzette (CC BY 2.0) |
| Black bean brownies | [Commons file](https://commons.wikimedia.org/wiki/File:Black_bean_Brownies_%2834470711140%29.jpg) | A Healthier Michigan (CC BY-SA 2.0) |
| Baked apples with walnuts & cinnamon | [Commons file](https://commons.wikimedia.org/wiki/File:Baked_apples_01.JPG) | Andrey Korzun (CC BY-SA 4.0) |
| Lahmacun (thin meat flatbread) | [Commons file](https://commons.wikimedia.org/wiki/File:Armenian_lahmacun_%281%29.JPG) | Benoît Prieur (CC0) |
| Tzatziki | [Commons file](https://commons.wikimedia.org/wiki/File:Tzatziki_meze_or_appetizer,_also_used_as_a_sauce.jpg) | Nikodem Nijaki (CC BY-SA 3.0) |
| Muhammara (roasted pepper & walnut dip) | [Commons file](https://commons.wikimedia.org/wiki/File:Muhammara.jpg) | Bazel (Public domain) |
| Smashed cucumber salad (pai huang gua) | [Commons file](https://commons.wikimedia.org/wiki/File:Pine_and_Crane_DTLA_-_smashed_cucumber_salad.jpg) | Benoît Prieur (CC0) |
| Guacamole | [Commons file](https://commons.wikimedia.org/wiki/File:Guacamole_IMGP1256.jpg) | Nikodem Nijaki (CC BY-SA 3.0) |
| Matbucha | [Commons file](https://commons.wikimedia.org/wiki/File:Matboha.jpg) | Chubbychef (CC BY-SA 4.0) |
| Stovetop popcorn with za'atar or paprika | [Commons file](https://commons.wikimedia.org/wiki/File:Bowl_of_Popcorn_%28Unsplash%29.jpg) | Alex Munsell (CC0) |

The nutrition notes are general information, not medical advice.
