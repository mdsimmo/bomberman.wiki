## Command Permissions

The following permissions are required for each command

| command         | permission                 | Default
|-----------------|----------------------------|---------
| `/bm`           | `bomberman.bm`             | Everyone
| `/bm join`      | `bomberman.join `          | Everyone (from `bomberman.player`)
| `/bm join -t`   | `bomberman.join.remote`    | Ops (from `bomberman.remote`)
| `/bm leave`     | `bomberman.leave`          | Everyone (from `bomberman.player`)
| `/bm leave -t`  | `bomberman.leave.remote`   | Ops (from `bomberman.remote`)
| `/bm info`      | `bomberman.info`           | Everyone (from `bomberman.player`)
| `/bm list`      | `bomberman.list`           | Everyone (from `bomberman.player`)
| `/bm start`     | `bomberman.start`          | Ops (from `bomberman.operator`)
| `/bm stop`      | `bomberman.stop`           | Ops (from `bomberman.operator`)
| `/bm reload`    | `bomberman.reload`         | Ops (from `bomberman.operator`)
| `/bm create`    | `bomberman.create`         | Ops (from `bomberman.dictator`)
| `/bm destroy`   | `bomberman.destroy`        | Ops (from `bomberman.dictator`)
| `/bm undo`      | `bomberman.undo`           | Ops (from `bomberman.dictator`)
| `/bm configure` | `bomberman.configure`      | Ops (from `bomberman.dictator`)

## Group Permissions

<table>
  <thead>
    <tr>
      <th>Group</th>
      <th>Sub Permissions</th>
      <th>Default</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>bomberman.player</code></td>
      <td>
        <ul>
          <li><code>bomberman.join</code></li>
          <li><code>bomberman.leave</code></li>
          <li><code>bomberman.list</code></li>
          <li><code>bomberman.info</code></li>
        </ul>
      </td>
      <td>Everyone</td>
    </tr>
    <tr>
      <td><code>bomberman.operator</code></td>
      <td>
        <ul>
          <li><code>bomberman.start</code></li>
          <li><code>bomberman.stop</code></li>
          <li><code>bomberman.reload</code></li>
        </ul>
      </td>
      <td>Ops</td>
    </tr>
    <tr>
      <td><code>bomberman.dictator</code></td>
      <td>
        <ul>
          <li><code>bomberman.create</code></li>
          <li><code>bomberman.destroy</code></li>
          <li><code>bomberman.undo</code></li>
          <li><code>bomberman.configure</code></li>
        </ul>
      </td>
      <td>Ops</td>
    </tr>
    <tr>
      <td><code>bomberman.remote</code></td>
      <td>
        <ul>
          <li><code>bomberman.join.remote</code></li>
          <li><code>bomberman.leave.remote</code></li>
        </ul>
      </td>
      <td>Ops</td>
    </tr>
    <tr>
      <td><code>bomberman.*</code></td>
      <td>
        <ul>
          <li><code>bomberman.player</code></li>
          <li><code>bomberman.operator</code></li>
          <li><code>bomberman.dictator</code></li>
          <li><code>bomberman.remote</code></li>
        </ul>
      </td>
      <td>Ops</td>
    </tr>
  </tbody>
</table>


Note: The higher level groups do NOT include the lower level groups (e.g granting `bomberman.dictator` does not grant `bomberman.player`)

## Special Group
All active players have `group.bomberman` applied. 

This can used when setting up WorldGuard to prevent the region restrictions from affecting active players using `/rg addmember <region> g:bomberman`