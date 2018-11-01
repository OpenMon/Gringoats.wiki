GET /pc -> liste des PC disponibles
[{"id":0,"generation":1,"boxes":3}]

GET /pc/:id -> données du PC
{"id":0,"generation":1,"boxes":3}

GET /pc/:id/box -> liste des boîtes du PC
[{"id":0,"name":"Box 0","theme":0,"slots":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null]},{"id":1,"name":"Box 1","theme":0,"slots":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null]},{"id":2,"name":"Box 2","theme":0,"slots":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null]}]

GET /pc/:id/box/:id -> contenu d’une boîte
{"id":0,"name":"Box 0","theme":0,"slots":[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null]}

GET /pc/:pcId/box/:boxId/rename/:name -> renomme une boite (10 octets max)
Code de retour seulement

GET /pc/:pcId/move/:boxFromId/:slotFromId/:boxToId/:slotToId -> déplace un pokémon. Si un autre pokémon est déjà placé sur le slot voulu, les deux sont échangés.
Code de retour seulement

/!\ Un slot est à null si aucun pokemon n’est contenu.
Sinon ex: {"generation":1,"id":1,"shiny":false,"level":10,"moves":[{"id":33,"pp":35},{"id":45,"pp":40},{"id":73,"pp":10},{"id":0,"pp":0}]}

GET /pc/:pcId/box/:boxId/dump/:slotId -> dump le pokémon
Erreur 404 si slot vide, sinon byte[] du pokémon

GET /pc/:pcId/box/:boxId/poll/:slotId -> dump le pokémon et le retire de la boite (sera ajouté après le système d’historisation)
Erreur 404 si slot vide, sinon byte[] du pokémon

POST /pc/:id/send/[1g,2g]/[pk1,pk2,raw,phbankgb] -> ajout d’un pokémon 1g au format pk1
{"box":0,"slot":1} -> retourne la position choisie pour le stockage (crée une boite si nécessaire)
Aide mémoire: curl -X POST localhost:8080/pc/0/send/1g/pk1 --data-binary @/home/arnaud/Téléchargements/001\ -\ Bulbasaur.pk1

GET /event -> server events

id: 2018-06-13 20:31:31.620474964 +0200 CEST m=+139.742866289
event: slot_update
data: {"location":{"pc":0,"box":29,"slot":3},"data":{"generation":1,"id":6,"shiny":false,"level":73,"moves":[{"id":33,"pp":35},{"id":103,"pp":40},{"id":20,"pp":20},{"id":0,"pp":0}]}}

id: 2018-06-13 20:31:31.62057104 +0200 CEST m=+139.742962433
event: box_create
data: {"location":{"pc":0,"box":4,"slot":0}}

id: 2018-06-13 20:33:13.490106168 +0200 CEST m=+241.612497547
event: box_rename
data: {"location":{"pc":0,"box":0,"slot":0},"name":"test"}
