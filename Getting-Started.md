Create login file to auto-login toons. Format is:
 `{toon name},{password},{session name},{file to load after login}`.

> If multi-boxing, be sure each toon has a unique session name

```sh
touch ./data/login.csv
echo 'neytiri,password,ney,neytiri.tin' >> ./data/login.csv
echo 'tsutey,password,tsu,tsutey.tin' >> ./data/login.csv
echo 'neysac,password,ney,sac.tin >> ./data/login.csv
cat ./data/login.csv
```

Start tintin++ with jtin

```sh
tt++ j.tin
```

Login with toon from `login.csv`
```txt
log neytiri
```

After login, view available options
```
jt state
```
```
[jt] JediMUD TinTin++

* TOON
  + Name: Neytiri
  + Window: #ney

* MAP: enabled

* ITEM-BRIEF: stats

* DATA LOGS
  + Identify: enabled
  + Kill: disabled
  + Loot: enabled

* AUTO TANK
  + Auto-Buff: disabled
  + Auto-Pummel: disabled
  + Auto-Disarm: disabled
  + Auto-Grapple: disabled
  + Auto-Rescue: disabled
```
