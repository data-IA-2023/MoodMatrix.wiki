# Liste des fonctions du module DB :
```python
def connectBd():
```
fonction qui se connecte à la base de données via le module ORM

arg : none

return : dict avec élément de connection et session sqlalchimy ou une erreur
```python
def set_bd(dict_new_data, session):
```
arg : dict_new_data = { texte : "", sentiment : "", resultat : "", feedBack : "", "idConversation" : "", "dateHistorique" : "", statusAnalys : "", codeErrorAnalys : "", statusChatBot : "", codeErrorChatBot : "", statusResult : "", codeErrorResult : "" }

return : None
```python
def get_bd_monitoring(session, engine):
```

arg : la session et la connextion pour la BDD

return : un dataframe des données de la BDD
```python
def get_bd_historique(value, session, engine):
```
arg : la session et la connextion pour la BDD

return : un dataframe des données de la BDD
