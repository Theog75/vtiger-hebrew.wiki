This is my own vtiger translation in hebrew, use it at your own risk and responsibility - it "works on my machine" :)

# Usage:
copy the repository files to the languages directory so it will look like:

languages/he_il

add an entry to your database vtiger_language table:
name=Hebrew
prefix=he_il
label=HE Hebrew
active=1

here is the sql query:

`insert into vtiger_language (name,prefix,label,active) values("Hebrew","he_il","HE Hebrew","1");`