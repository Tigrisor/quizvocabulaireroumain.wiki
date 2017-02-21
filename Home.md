
# SQL
INSERT INTO nodes (name_fr,parent_id,test_item_id,name_ro,default_selected) values ('Leçon 7','2',NULL,'Lecție 7','0')

SELECT * FROM nodes WHERE  `name_fr` LIKE  '%Leçon%'



## Procédures stockées

### Création

CREATE PROCEDURE afficher_nodes(OUT nb INT)
BEGIN
    SELECT count(*) INTO nb FROM nodes;
END|

### Suppression

DROP PROCEDURE afficher_nodes;

### Appel et affichage du paramètre de sortie

CALL afficher_nodes(@nb);
SELECT @nb

### insertion

DROP PROCEDURE if exists insert_test_item_in_tree|

CREATE PROCEDURE insert_test_item_in_tree(IN ti_ro VARCHAR(100) CHARSET utf8, IN ti_fr VARCHAR(100) CHARSET utf8, IN ti_parent_id INT)
BEGIN
	INSERT INTO test_items (fr,ro) VALUES (ti_fr,ti_ro);
	INSERT INTO nodes (parent_id,test_item_id) VALUES (ti_parent_id,LAST_INSERT_ID());
END|


CALL insert_test_item_in_tree('ti_ro','ti_fr',14);

SHOW CREATE PROCEDURE insert_test_item_in_tree;

### suppression item

CREATE PROCEDURE delete_test_item(IN param_test_item_id int) 
BEGIN 
delete from test_items where id=param_test_item_id;
delete from nodes where test_item_id=param_test_item_id;
END|
