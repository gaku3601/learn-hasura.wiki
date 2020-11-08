# デモ環境のアクセス
https://learn-hasura-gaku.herokuapp.com/  
でコンソールにアクセスできる  
※herokuなんで、dynoが寝てる場合、初回数秒かかる  
※まぁ、本番環境だと危険な気がするので、コンソールは表示しない設定で運用かも  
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
![](https://github.com/gaku3601/learn-hasura/blob/master/document/cap1.png?raw=true)
・GraphQLタブでGraphQLクエリ等々を打って、確認できる

![](https://github.com/gaku3601/learn-hasura/blob/master/document/cap2.png?raw=true)
・DATAタブでテーブルの新規作成やデータの格納を行える