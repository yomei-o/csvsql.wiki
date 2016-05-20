1. How to Compile

* Simple Use
gcc csvsql.c

* CSVSQL with Operator support


gcc -DI_USE_OPERATOR csvsql.c run_sql.c


* CSVSQL with Kanji support

gcc -DI_USE_EXCEL csvsql.c kanji.c

