# Liste des fonctions du module DB :
```python
def connectBd():
```
Fonction qui se connecte à la base de données via le module ORM

Args : none

Returns : dict avec élément de connexion et session sqlAlchemy ou une erreur
```python
def set_bd(dict_new_data, session):
```
Args : dict_new_data = { texte : "", sentiment : "", resultat : "", feedBack : "", "idConversation" : "", "dateHistorique" : "", statusAnalys : "", codeErrorAnalys : "", statusChatBot : "", codeErrorChatBot : "", statusResult : "", codeErrorResult : "" }

Returns : None
```python
def get_bd_monitoring(session, engine):
```

Args : la session et la connexion pour la BDD

Returns : un dataframe des données de la BDD
```python
def get_bd_historique(value, session, engine):
```
Args : la session et la connexion pour la BDD

Returns : un dataframe des données de la BDD
