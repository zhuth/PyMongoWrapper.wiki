Welcome to the PyMongoWrapper wiki!

# Objective

This reporsitory is created to mitigate the usage of nested dict objects in Python when connecting to MongoDB with `pymongo`. It provides an object-oriented model for accessing MongoDB databases, and may also help for those who are more familiar to SQL databases.

# Install
```bash
pip3 install pymongo
pip3 install -U git+https://github.com/zhuth/PyMongoWrapper
```

# Basic Usage
```python
from PyMongoWrapper import dbo, F

# Create Connection Context
db = dbo.MongoConnection('mongodb://localhost:27017/testdb')

# Create a DBO class, derived from connection context `db`
class Post(db.DbObject):
    title = str
    content = str
    pubdate = dbo.DbObjectInitializer(lambda: int(time.time()), int)
    

# You may now access `testdb.post` collection in MongoDB with `Post` class
for p in Post.query(F.content.regex('hello')).sort(-F.pubdate, F.id):
    print(p.title)
    p.content += '\nAppend text'
    p.save()
```

Factory objects `F`, `Fn`, `Var` generates objects representing a field, a function, or a variable respectively.

Fields can be used for comparision or make calls to "functions", e.g. `F.content.regex(pattern)` represents `{'content': {'$regex': pattern, '$options': 'i'}}`, `F.pdate > last_update` represents `{'pdate': {'$gt': last_update}}`, etc.

Calls to `Var` simply prefixing '$' to its members, and replaces '_' to additional prefixing '$'s, e.g. `Var.content` is equivalent to `'$content'`, and `Var._t` stands for `'$$t'`. Variables can also be compared, but with different measures of representation. For example, `Var.width > Var.height` stands for `{'$expr': {'$gt': ['$width', '$height']}}`.

Functions are objects that are callable in Python, accepting indefinite arguments and keyword arguments, e.g. `Fn.replaceAll(input=Var.content, replacement='@', find='#')` means `{'$replaceAll': {'input': '$content', 'replacement':
 '@', 'find': '#'}}`, while `Fn.ifNull(Var.title, 'Untitled')` stands for `{'$ifNull': ['$title', 'Untitled']}`.

Caution: `PyMongoWrapper` does not check for argument names and types, and provides no guarantee that all fields and variables could be used as wished. `F`, `Fn`, and `Var` objects are essentially shorthands to their repsective string and dict representation. For instance, `Post.query().update(Fn.replaceAll(input=Var.content, replacement='@', find='#'))` will replace all '@' in `content` field to '#', but `Post.query().update(Fn.replaceAll(input=Field.content, replacement='@', find='#'))` will only replace from the literal string 'content', leaving the content field for all objects in `post` collection to be 'content'.

# Query Expression

`QueryExprParser` converts a query expression (string) to a nested dict, which can be used in `DbObject.query` as well as in raw `pymongo` cursor.

Refer to [Query Expression] for syntax.