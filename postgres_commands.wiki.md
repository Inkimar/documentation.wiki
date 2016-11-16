#manual
https://www.postgresql.org/docs/9.6/static/index.html

#log-in
$psql -U 'user' clb <br>
i.e : $psql -U postgres clb

#check version
select version();

#Show tables
posgresql:\dt

#Show tables
posgresql:\d

#show databases
posgresql:\l

#show columns
posgresql:\d 'table'

#describe table
posgresql:\d+table

#quit
posgresql:\q

# dump
1.  pg_dump -U postgres --format=c --file=ingimar.sqlc clb
2.  pg_dump -U postgres -s clb > clb.dump

# extension

**what is hstore** <br>
[reference](https://www.postgresql.org/docs/9.6/static/hstore.html) <br>
`the hstore data type for storing sets of key/value pairs within a single PostgreSQL value. This can be useful in various scenarios, such as rows with many attributes that are rarely examined, or semi-structured data. Keys and values are simply text strings.`