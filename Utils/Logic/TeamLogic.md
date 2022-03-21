**Inherits:** _[Object](https://docs.godotengine.org/en/stable/classes/class_object.html)_  
## Description  
 
 关于游戏中的队伍的逻辑内容
  
## Properties 
  
| type | property | default value |  
| ---- | -------- | ------------- |  
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [team_id](teamlogic#team_id) | `-1` |  
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [team_name](teamlogic#team_name) | `"@sDefaultTeamName"` |  
| [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) | [teams_hostile](teamlogic#teams_hostile) | `Null` |  
| [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) | [teams_ally](teamlogic#teams_ally) | `Null` |  
  
## Enumerations  
  
  
enum **Relation**: 
  
- **NEUTRAL = 0**  
- **ALLY = 1**  
- **HOSTILE = 2**  
---------
  
## Properties Descriptions  
  
### team_id 
- _[int](https://docs.godotengine.org/en/stable/classes/class_int.html)_ **team_id**  
  
<table><tbody>  
<tr> <th>_Default_</th> <th>`-1`</th> </tr>  
</tbody></table> 队伍的id，应在一局游戏中是唯一的
  
---------
### team_name 
- _[String](https://docs.godotengine.org/en/stable/classes/class_string.html)_ **team_name**  
  
<table><tbody>  
<tr> <th>_Default_</th> <th>`@sDefaultTeamName`</th> </tr>  
</tbody></table> 队伍的id，应在一局游戏中是唯一的
 队伍名称
  
---------
### teams_hostile 
- _[Array](https://docs.godotengine.org/en/stable/classes/class_array.html)_ **teams_hostile**  
  
 敌对队伍的id[TeamLogic.team_id]列表
  
---------
### teams_ally 
- _[Array](https://docs.godotengine.org/en/stable/classes/class_array.html)_ **teams_ally**  
  
 敌对队伍的id[TeamLogic.team_id]列表
 同盟队伍的id[TeamLogic.team_id]列表
  
---------
