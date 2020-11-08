# デモ環境のアクセス
https://learn-hasura-gaku.herokuapp.com/  
でコンソールにアクセスできる  
※herokuなんで、dynoが寝てる場合、初回数秒かかる  
※ぶっ壊してもらってOK  

# 現状のheroku上のテーブル構成
cards→tasksでリレーションを組んで構成している
```
create table cards
(
    id serial
        constraint cards_pk
            primary key,
    title text
);
create table tasks
(
    id serial
        constraint tasks_pk
            primary key,
    title text,
    description text,
    card_id int
        constraint tasks_cards_id_fk
            references cards (id)
);
```

# 遊び方


