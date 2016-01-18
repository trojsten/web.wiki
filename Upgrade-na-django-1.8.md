Pri upgrade z 1.6 treba manualne urobit a pofakovat migracie.

```
./manage.py migrate contenttypes --fake-initial
```
```
./manage.py migrate --fake-initial
./manage.py migrate django_nyt 0005 --fake
./manage.py migrate django_nyt
./manage.py migrate --fake-initial
./manage.py migrate events --fake
./manage.py migrate news --fake-initial --fake
./manage.py migrate --fake-initial
```