## Command Permissions
* `/bm`: `bomberman.bm`
* `/bm join`: `bomberman.join`
* `/bm leave`: `bomberman.leave`
* `/bm start`: `bomberman.start`
* you get the idea

## Group Permissions

* `bomberman.player`
  * `bomberan.join`
  * `bomberan.leave`
* `bomberman.operator`:
  * `bomberman.start`
  * `bomberman.stop`
  * `bomberman.reload`
* `bomberman.dictator`
  * `bomberman.create`
  * `bomberman.destroy`
  * `bomberman.configure`
* `bomberman.*`: 
  * Everything

Note: The higher level permissions do NOT include the lower level permissions (e.g granting `bomerman.dictator` does not grant `bomberman.player`)