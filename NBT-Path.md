Lazulib provides `NBTPath`s, which work similar to IO paths. They can be used to easily traverse NBT elements, optionally creating intermediate paths if they don't exist.

An NBT path may contain any number of name and list index nodes mixed in any order.
Name nodes are separated by dots. Many list index nodes follow a name node between
square brackets.

### Examples
- `Only.Name.Nodes`
- `Name.And.List[0].Nodes[1][2]`
- `Name.Nodes.Can."Contain spaces and other unusual characters if".Quoted`


*List index nodes have certain limitations*, such as not being able to create paths
in conditions where it would be impossible.