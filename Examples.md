### test example: 2 ply book for standard chess
```
uci
setoption name multipv value 4
ucinewgame
position startpos
generate 2 perft
filter depth 8
size
print
```


### 4 ply book for standard chess
```
uci
setoption name multipv value 4
ucinewgame
position startpos
generate 4 perft
filter depth 12
```