# Liste des fonctions du module Text_generator :
```python
def query(payload)::
```
Fonction qui se connecte à la base de données via le module ORM

Args : payload (dict) : Les informations à envoyer au serveur

Returns : dict avec les information voulues ou None s'il y a un erreur
```python
def reponce_generator ( dict_analyse ):
```
Args : dict_analyse (dict) : dict retourné par l'analyse de sentiment

Returns : str assistant_response
