# ORM Contexts

Coretex ORM based on two contexts first is global meta-type context and item-related context.

### Meta type context

Coretex contain **CortexContext** that implement **MetaTypeProvider** interface.

This context used to provide any information about predefined meta types like (RegularTypeItem, MetaTypeItem, MetaEnumValueTypeItem, MetaEnumTypeItem, MetaRelationTypeItem)

Using this context ActiveORM perform the following operation like: _item creation, item saving, item removing, query transformation_.

### Item context