Welcome to the MyGit wiki!
SQL Example：
insert ：INSERT INTO user(username,userpassword) values({0},{1}

delete：DELETE FROM user WHERE username={0}

updata：UPDATE user SET username={0},userpassword={1} WHERE username='wyh'

select：SELECT username,userpassword FROM user WHERE username={0}

linksql：Host =”you sever IP“;Database=”you database Name“;Username="you login name";Password=”you password“

among {0}and{1}etc,is placeholder;
you can give the function an "Object[]",The program is automatically populated

**Be careful： When you call "select()" function ,You must manually call the function "DataBaseClose()"**