## Command Permissions

| command         | permission            | default  |
|-----------------|-----------------------|----------|
| `/bm`           | `bomberman.bm`        | everyone |
| `/bm join`      | `bomberman.join`      | everyone |
| `/bm leave`     | `bomberman.leave`     | everyone |
| `/bm info`      | `bomberman.info`      | everyone |
| `/bm list`      | `bomberman.list`      | everyone |
| `/bm start`     | `bomberman.start`     | ops      |
| `/bm stop`      | `bomberman.stop`      | ops      |
| `/bm reload`    | `bomberman.reload`    | ops      |
| `/bm create`    | `bomberman.create`    | ops      |
| `/bm destroy`   | `bomberman.destroy`   | ops      |
| `/bm configure` | `bomberman.configure` | ops      |

## Group Permissions

* `bomberman.player`
  * `bomberan.join`
  * `bomberan.leave`
  * `bomberman.list`
  * `bomberman.info`
* `bomberman.operator`
  * `bomberman.start`
  * `bomberman.stop`
  * `bomberman.reload`
* `bomberman.dictator`
  * `bomberman.create`
  * `bomberman.destroy`
  * `bomberman.configure`
* `bomberman.*`: 
  * Everything

Note: The higher level groups do NOT include the lower level groups (e.g granting `bomberman.dictator` does not grant `bomberman.player`)