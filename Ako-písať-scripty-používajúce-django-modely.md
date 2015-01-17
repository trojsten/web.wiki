Na ostrom webe treba dat namiesto *development* settingov *production*.
Aktuálne (17.1.2015) este neni na www dotenv, takze tie riadky zatial treba zakomentovat, potom ked sa zmenia konfiguraky (snad coskoro), treba naspat odkomentovat.
```python
import os, django
import dotenv
os.environ.setdefault("DJANGO_SETTINGS_MODULE", "trojsten.settings.development")  # setup correct settings
dotenv.read_dotenv()  # read our configuratin

# now your code can go here...
from trojsten.regal.contests.models import Round
print(Round.objects.get(pk=5))
```