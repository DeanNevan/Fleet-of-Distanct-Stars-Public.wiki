**Inherits:** _[Node](https://docs.godotengine.org/en/stable/classes/class_node.html) > [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)_  
## Description  
 
 用以在一局游戏中管理太空实体
  
## Properties 
  
| type | property | default value |  
| ---- | -------- | ------------- |  
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [entities](entitymanager#entities) | `Null` |  
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [max_id](entitymanager#max_id) | `Null` |  
| [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) | [removed_id](entitymanager#removed_id) | `Null` |  
  
## Methods 
  
| return type | method signature |  
| ----------- | ---------------- |  
| [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) | **[reset_all](teammanager#reset_all)**() |  
| [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) | **[add_entity](entitymanager#add_entity)**([Entity](entity) _entity) |  
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | **[remove_entity](entitymanager#remove_entity)**([int](https://docs.godotengine.org/en/stable/classes/class_int.html) _entity_id) |  
| [Entity](entity) | **[get_entity_via_id](entitymanager#get_entity_via_id)**([int](https://docs.godotengine.org/en/stable/classes/class_int.html) _entity_id) |  
  
## Properties Descriptions  
  
### entities 
- _[Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)_ **entities**  
  
 实体
  
---------
### max_id 
- _[int](https://docs.godotengine.org/en/stable/classes/class_int.html)_ **max_id**  
  
  
---------
### removed_id 
- _[Array](https://docs.godotengine.org/en/stable/classes/class_array.html)_ **removed_id**  
  
  
---------
## Method Descriptions  
  
### reset_all 
- _[Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html)_ **reset_all**() 
  
  
---------
### add_entity 
- _[Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html)_ **add_entity**([Entity](entity) _entity) 
  
  
---------
### remove_entity 
- _[int](https://docs.godotengine.org/en/stable/classes/class_int.html)_ **remove_entity**([int](https://docs.godotengine.org/en/stable/classes/class_int.html) _entity_id) 
  
  
---------
### get_entity_via_id 
- _[Entity](entity)_ **get_entity_via_id**([int](https://docs.godotengine.org/en/stable/classes/class_int.html) _entity_id) 
  
  
---------
