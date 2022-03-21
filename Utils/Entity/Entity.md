**Inherits:** _[Node](https://docs.godotengine.org/en/stable/classes/class_node.html) > [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)_  
## Description  
 
 一局游戏中的实体
  
## Properties 
  
| type | property | default value |  
| ---- | -------- | ------------- |  
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [entity_id](entity#entity_id) | `Null` |  
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [entity_name](entity#entity_name) | `Null` |  
| [Team](team) | [entity_team](entity#entity_team) | `Null` |  
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [entity_velocity](entity#entity_velocity) | `Null` |  
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [entity_rotation](entity#entity_rotation) | `Null` |  
| [float](https://docs.godotengine.org/en/stable/classes/class_float.html) | [entity_acceleration](entity#entity_acceleration) | `Null` |  
  
## Properties Descriptions  
  
### entity_id 
- _[int](https://docs.godotengine.org/en/stable/classes/class_int.html)_ **entity_id**  
  
 实体id 一局游戏中唯一
  
---------
### entity_name 
- _[String](https://docs.godotengine.org/en/stable/classes/class_string.html)_ **entity_name**  
  
 实体的名称
  
---------
### entity_team 
- _[Team](team)_ **entity_team**  
  
 实体的队伍对象
  
---------
### entity_velocity 
- _[float](https://docs.godotengine.org/en/stable/classes/class_float.html)_ **entity_velocity**  
  
 实体的速度 每回合应用于移动计算
  
---------
### entity_rotation 
- _[float](https://docs.godotengine.org/en/stable/classes/class_float.html)_ **entity_rotation**  
  
 实体的旋转 弧度制 每回合应用于旋转计算
  
---------
### entity_acceleration 
- _[float](https://docs.godotengine.org/en/stable/classes/class_float.html)_ **entity_acceleration**  
  
 实体的加速度 每回合应用于速度计算
  
---------
