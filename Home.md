# Welcome to the FTB Ranks wiki!

### Command List

---

### Editing Permissions

- `/ranks set_permission <rank|player> <permission> <value>` - `setp` also works. Sets permission for rank or player
- `/ranks get_permission <rank|player> <permission>` - `getp` also works. Tells value of a permission

Example: `/ranks set_permission player command.ftbutilities.tpa false` - This will prevent player rank from using /tpa command.

---

### Editing Ranks

- `/ranks info <rank|player>` - Tells information about rank
- `/ranks create <id> [parent ranks...]` - Creates a new rank
- `/ranks delete <rank>` - Deletes a rank

---

### Adding to / removing from players or other ranks

- `/ranks add <rank|player> <parent rank>` - Adds parent to rank
- `/ranks remove <rank|player> [parent rank]` - Removes parent from rank. If parent is not provided, it will remove all parents