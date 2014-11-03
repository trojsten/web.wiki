Na dumpovanie databazy pouzivame

```python manage.py dumpdata 'meno_appky'.'meno_modelu' | python -m json.tool > output.json```

Meno modelu je optional parameter, ak nie je poskytnuty tak sa dumpnu vsetky modely z danej appky.
Na loadnutie sa potom pouziva `python manage.py loaddata subor.json`, subor musi koncit na koncovku `.json` inak to django nerozpozna 