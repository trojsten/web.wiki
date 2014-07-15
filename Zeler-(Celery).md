Na spustenie kompilovania zadaní a vzorákov (a časom možno aj na iné veci) budeme používať [zeler](http://www.celeryproject.org/).

Od branche zadanie ja zeler už v reqirements, takže po inštalácii reqirements by ste ho mali mať.
V dev settingsoch je nejaká základná konfigurácia a spúšťa sa to takto:
```
celery -A trojsten worker -l info
```