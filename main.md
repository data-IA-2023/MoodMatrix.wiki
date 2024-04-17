# Liste des fonctions de main :
```python
def text_analyse_et_generation(texte, idConversation, dateHistorique):
```
analyse le texte en entrée pour en tirer le sence et un sentiment général, pour générer une réponse adapté.

Args : texte (str) : issus de l'input du chat

Returns : dict : un dictionnaire contenant le texte généré, l'émotion détectée et une émogi 'text': "c'est incroiyable." {'reponce': "qu'est ce qui est incroiyable ?", 'emotion': 'admiration', 'emoticon': '😍'}
```python
def get_df_bd_monitoring():
```
Args : none return : dataframe

Returns : None
```python
def get_df_bd_historique(id_conversation):
```
Args : id_conversation (int) return : dataframe

Returns : None
