## Command Permissions
* `/bm`: `bomberman.bm`
* `/bm join`: `bomberman.join`
* `/bm leave`: `bomberman.leave`
* `/bm start`: `bomberman.start`
* you get the idea

## Group Permissions

* `bomberman.player` (default: allow)
  * `bomberan.join`
  * `bomberan.leave`
* `bomberman.operator`: (default: ops)
  * `bomberman.start`
  * `bomberman.stop`
  * `bomberman.reload`
* `bomberman.dictator` (default: ops)
  * `bomberman.create`
  * `bomberman.destroy`
  * `bomberman.configure`
* `bomberman.*`: 
  * Everything

Note: The higher level permissions do NOT include the lower level permissions (e.g granting `bomerman.dictator` does not grant `bomberman.player`)