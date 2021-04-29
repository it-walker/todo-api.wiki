Welcome to the todo-api wiki!

## UTでハマった

依存性注入がまだスッと入ってこない。。

```
beforeEach(async () => {
  const modRef = await Test.createTestingModle({
    providers: [
      UserService,
      {
        provide: getRepositoryToken(User),
        useClass: Repository,
      }
    ]
  }).compile();
  service = modRef.get(UserService);
  repository = modRef.get<Repository<User>>(getREpositoryToken(User));
});
```

# package.jsonにjestの設定があった
わざわざ設定ファイルを作らなくても、package.jsonに設定できるのね。

下記の設定を入れることでunit testのほうもエイリアスが有効になるっぽい。
tsconfig.jsonと設定を合わせないとね。

```
# package.json
"moduleNameMapper": {
    "^@\/api(.*)$": "<rootDir>/$1"
}

# tsconfig.json
"paths": {
  "@/api/*": ["src/*"]
} 
```