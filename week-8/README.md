# Sales Analytics -- UrbanStyle.ltd Andmemeeskond
   ## Meeskonnaliikmed
   | Nimi | Roll (Nädal 8) |
   
   | Kristina Piltjai | A: API Query + Automation  |
   
   | Helena Toompalu | B: Data Processing |

   | Oliver Dalberg | C: Visualization + Saving |



## Mida uurisime/õppisime
Kristina - mina lõin töökindla mooduli UrbanStyle andmete laadimiseks Supabase API-st otse `pandas.DataFrame` kujule. Moodul laeb Supabase API tunnused automaatselt `.env` failist (otsib seda nii töökaitse root-kaustast kui ka `week 7` / `week 8` alamkaustadest). Kasutasin väga palju AI abi ja tiimikaaslane Oliver oli samuti palju abiks.

Helena - Minul oli roll B ehk andmetöötlus ja kirjutasin `transform.py` mooduli. Funktsioon `clean_data` puhastab andmed (eemaldab duplikaadid ja kliendita read, teisendab kuupäevad, täidab puuduvad summad ja lojaalsustasemed), `calculate_weekly_aggregates` arvutab iga nädala käibe, tellimuste arvu ja keskmise tellimuse, `calculate_kpis` perioodi põhinäitajad ning `merge_datasets` ühendab müügi- ja kliendiandmed. Tellimusi loeme `invoice_id` järgi, sest ühel arvel võib olla mitu toodet, ja käive tuleb `total_price` veerust. Funktsioonid testisin Supabase'i päris andmetega (üks kuu müüke). Lisaks tegin rolli D `pipeline.py` esimese versiooni, mis paneb kõik moodulid järjest tööle (andmete pärimine → puhastamine → visualiseerimine → eksport) ning logib iga etapi ja vead; hiljem seda täiendati raporti osaga. Kasutasin AI-d koodi kirjutamiseks; mina kontrollisin, et see vastaks meie päris veergudele ja kursuse töövihiku reeglitele (logimine, veakäsitlus), ning lasin koodi lihtsamaks teha.