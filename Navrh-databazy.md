**Táto vec je veľmi outdated**

Názov: regál alebo Rhaegal

# Zloženie

Hlavné tri časti databázy sú zatiaľ

* People - Person, Address, School, Teacher ...

* ??? - Contest, Year/Semester, Round, Task
 
* ??? - Submits, ???

Väčšina ostatných vecí (fórum, novinky, aktuality, zadania.. budú zrejme mimo regalu)


![Rhaegal](http://people.ksp.sk/~janoh/files/rhaegal.png)

## Ľudia a inštitúcie

Nechajme jednoducho všade id, aj tak tam bude pridané by default automaticky a bude jednoduchšie robiť medzi modelmi foreign key odkazy. Vnútornosti databázy (custom SQL 'n shit) by tak či tak nemalo byť potrebné riešiť.

### Person
*     id
*     firstname
*     surname
*     gender
*     birth date
*     (home_address_id // zrejme bude v properties)
*     (corespondence_address_id // zrejme bude v properties)
*     email

### School
*     id (mozno staci unique short-name)
*     short_name
*     full_name
*     address (correspondence + what goes with the institution)

### Person_props
* person_id
* property_type_id - mozno staci name _(ak bude dobre editovatko, tak id by malo byt ok)_
* value

### Property_type (číslo účtu, rodné číslo, telefon, kraj, velkost tricka, nick, rodič?..)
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

*     person_id
*     school_id
*     finish_year
*     type (zakladna skola, stredna skola, vysoka skola, 8 rocne)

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


<niečo na práva, e.g. webadmin v ksp + obyčajný vedúci vo fks + moze upravovat nieco niekde inde  --- vraj ma na to django modul, pozri, ci to tam nema nejak definovane, ak nie spravil by som nieco na styl props>

## Virtuálne objekty

### Seminar (e.g. KMS, KSP, FKS, UFO, OI)
* todo

### Action (e.g. sustredenie, splav, klub..)
* todo

### Contest 47. rocnik ksp? alebo ksp bude jeden contest s viac ročníkmi?)
* todo

### Round (e.g. 1. kolo letnej casti)
* todo

## Úlohy, riešenia.."

### Task
* todo

### Submit
* task_id
* person_id
* …?
* <nieco na body>








