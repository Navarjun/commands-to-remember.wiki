## mongoimport
> mongoimport --db db-name --collection collection-name --file filename

* _file_ is expected to be in sort of JSON(each document separated by a new-line character, guess that is BSON)
* _db-name_ and _collection-name_ don't have to exist before running the command

## mongoexport for csv export
> mongoexport --db db-name --collection collection-name --type=csv --fieldFile fields.txt --limit 5 --out filename

* _fields.txt_ is supposed to have a field per line (basically, a new-line delimited document)