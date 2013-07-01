## Ľudia a inštitúcie

### Company
* id
* name
* address_id
* email_ids [] / ja(no) si myslim ze staci 1 email a nie id, rovno hodnota

### Person
*     id
*     firstname
*     surname
*     gender
*     birth date
*     home_address_id
*     corespondence_address_id
*     email_ids [] / ja(no) si myslim ze staci 1 email a nie id, rovno hodnota

### School
*     id
*     company_id
*     short_name
*     type (zakladna skola, stredna skola, vysoka skola, 8 rocne)
*     address (correspondence + what goes with the institution)

### Person_props
* person_id
* property_type_id - mozno staci name
* value
* Property_type (číslo účtu, rodné číslo, telefon, kraj, velkost tricka, nick, rodič?..)
* id - mozno netreba
* name
* name_eng
* unique
* validity_regex

       
### Person_settings
* (pravdepodobne nejake veci so strankou..)

### Teacher
*     person_id
*     school_id
*     subjects[]

### Student

* person_id
*     school_id
*     finish_year

### Participant
*     person_id
*     seminar_id
*     role (veduci, ucastnik, …? stary-veduci?)

### Address
*     id
*     street
*     number
*     town
*     postal_code
*     country

### Email
*     id
*     address
*     valid

* <niečo na práva, e.g. webadmin v ksp + obyčajný vedúci vo fks + moze upravovat nieco niekde inde  ---  vraj ma na to django modul, pozri, ci to tam nema nejak definovane, ak nie spravil by som nieco na styl props>

### Virtuálne objekty
* Seminar (e.g. KMS, KSP, FKS, UFO, OI)
* Action (e.g. sustredenie, splav, klub..)
* Contest (e.g. 47. rocnik ksp)
* Round (e.g. 1. kolo letnej casti)

Úlohy, riešenia..
Task

### Submit
*     task_id
*     person_id
*     …?
* <nieco na body>








