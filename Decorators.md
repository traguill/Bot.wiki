A Decorator is a node that allows multiple children. It will execute the nodes in a specific order until one returns a certain value.

 * **Sequence**: execute its children in order of insertion until one returns **FAIL**.

*Insertion: `bt -i decorator sequence`*

 * **Selector**: execute its children in order of insertion until one returns **SUCCESS**.

*Insertion: `bt -i decorator selector`*