
# SQL
INSERT INTO nodes (name_fr,parent_id,test_item_id,name_ro,default_selected) values ('Leçon 7','2',NULL,'Lecție 7','0')

SELECT * FROM nodes WHERE  `name_fr` LIKE  '%Leçon%'



## proc stock

CREATE PROCEDURE afficher_nodes(OUT nb INT)
BEGIN
    SELECT count(*) INTO nb FROM nodes;
END|


DROP PROCEDURE afficher_nodes;

CALL afficher_nodes(@nb);
SELECT @nb

DROP PROCEDURE if exists insert_test_item_in_tree|

CREATE PROCEDURE insert_test_item_in_tree(IN ti_ro VARCHAR(100) CHARSET utf8, IN ti_fr VARCHAR(100) CHARSET utf8, IN ti_parent_id INT)
BEGIN
	INSERT INTO test_items (fr,ro) VALUES (ti_fr,ti_ro);
	INSERT INTO nodes (parent_id,test_item_id) VALUES (ti_parent_id,LAST_INSERT_ID());
END|


CALL insert_test_item_in_tree('test_fr','test_ro',14);

SHOW CREATE PROCEDURE insert_test_item_in_tree;
