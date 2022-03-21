**Inherits:** _[Node](https://docs.godotengine.org/en/stable/classes/class_node.html) > [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)_  
## Description  
 
 用以在一局游戏中管理队伍和它们之间的关系
  
## Properties 
  
| type | property | default value |  
| ---- | -------- | ------------- |  
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [max_teams_count](teammanager#max_teams_count) | `5` |  
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [teams](teammanager#teams) | `Null` |  
| [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) | [relations](teammanager#relations) | `Null` |  
  
## Methods 
  
| return type | method signature |  
| ----------- | ---------------- |  
| [Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) | **[reset_all](teammanager#reset_all)**() |  
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | **[get_teams](teammanager#get_teams)**() |  
| [TeamLogic](teamlogic) | **[add_team](teammanager#add_team)**([int](https://docs.godotengine.org/en/stable/classes/class_int.html) _team_id, [String](https://docs.godotengine.org/en/stable/classes/class_string.html) _team_name) |  
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | **[remove_team](teammanager#remove_team)**([int](https://docs.godotengine.org/en/stable/classes/class_int.html) _team_id) |  
| [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) | **[get_relations_via_team](teammanager#get_relations_via_team)**([int](https://docs.godotengine.org/en/stable/classes/class_int.html) _team_id) |  
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | **[check_relation](teammanager#check_relation)**([int](https://docs.godotengine.org/en/stable/classes/class_int.html) _team1_id, [int](https://docs.godotengine.org/en/stable/classes/class_int.html) _team2_id) |  
| [Relation] | **[get_relation](teammanager#get_relation)**([int](https://docs.godotengine.org/en/stable/classes/class_int.html) _team1_id, [int](https://docs.godotengine.org/en/stable/classes/class_int.html) _team2_id) |  
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | **[edit_relation](teammanager#edit_relation)**([int](https://docs.godotengine.org/en/stable/classes/class_int.html) _team1_id, [int](https://docs.godotengine.org/en/stable/classes/class_int.html) _team2_id, [int](https://docs.godotengine.org/en/stable/classes/class_int.html) _relation_type) |  
  
## Properties Descriptions  
  
### max_teams_count 
- _[int](https://docs.godotengine.org/en/stable/classes/class_int.html)_ **max_teams_count**  
  
<table><tbody>  
<tr> <th>_Default_</th> <th>`5`</th> </tr>  
</tbody></table>最大队伍数量
  
---------
### teams 
- _[Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)_ **teams**  
  
 队伍
  
---------
### relations 
- _[Array](https://docs.godotengine.org/en/stable/classes/class_array.html)_ **relations**  
  
关系
  
---------
## Method Descriptions  
  
### reset_all 
- _[Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html)_ **reset_all**() 
  
 Called every frame. 'delta' is the elapsed time since the previous frame.
func _process(delta):
	pass
 重置队伍和关系
  
---------
### get_teams 
- _[Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)_ **get_teams**() 
  
 获取队伍
  
---------
### add_team 
- _[TeamLogic](teamlogic)_ **add_team**([int](https://docs.godotengine.org/en/stable/classes/class_int.html) _team_id, [String](https://docs.godotengine.org/en/stable/classes/class_string.html) _team_name) 
  
 添加队伍，_team_id传入-1将自动为新队伍编号
 若已达最大队伍数量，将返回null
  
---------
### remove_team 
- _[int](https://docs.godotengine.org/en/stable/classes/class_int.html)_ **remove_team**([int](https://docs.godotengine.org/en/stable/classes/class_int.html) _team_id) 
  
移除队伍 以及它所在的关系
  
---------
### get_relations_via_team 
- _[Array](https://docs.godotengine.org/en/stable/classes/class_array.html)_ **get_relations_via_team**([int](https://docs.godotengine.org/en/stable/classes/class_int.html) _team_id) 
  
获取指定队伍的所有关系
  
---------
### check_relation 
- _[int](https://docs.godotengine.org/en/stable/classes/class_int.html)_ **check_relation**([int](https://docs.godotengine.org/en/stable/classes/class_int.html) _team1_id, [int](https://docs.godotengine.org/en/stable/classes/class_int.html) _team2_id) 
  
获取两队伍之间的关系枚举
  
---------
### get_relation 
- _[Relation]_ **get_relation**([int](https://docs.godotengine.org/en/stable/classes/class_int.html) _team1_id, [int](https://docs.godotengine.org/en/stable/classes/class_int.html) _team2_id) 
  
获取两队伍之间的关系对象
  
---------
### edit_relation 
- _[int](https://docs.godotengine.org/en/stable/classes/class_int.html)_ **edit_relation**([int](https://docs.godotengine.org/en/stable/classes/class_int.html) _team1_id, [int](https://docs.godotengine.org/en/stable/classes/class_int.html) _team2_id, [int](https://docs.godotengine.org/en/stable/classes/class_int.html) _relation_type) 
  
编辑关系
  
---------
