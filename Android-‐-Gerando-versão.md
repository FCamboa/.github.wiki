Vamos supor que você esteja fechando a versão 1.0.x do app Android

## Crie uma branch `release` a partir da `develop`
```
git checkout -b release/1.0.x
```

## Faça as alterações necessárias no `build.gradle.kts`

Modificando o `versionCode` e `versionName`

## Faça o commit
```
git commit -m "update version to 1.0.x"
```

## Crie uma tag para essa versão
```
git tag -a 1.0.x -m "v1.0.x"
```

## Faça o push do commit e da tag (nesta ordem)
```
git push
```
```
git push origin --tags
```

## Crie um PR da release para a develop

Aguarde revisão e o merge, deletando a release

## Crie um PR da develop para a main

Aguarde revisão e o merge, ATENÇÃO: Não delete a `develop`

## Gere a versão pelo Android Studio e suba na Play Store pelo Play Console

Utilizando a keystore e senha correta
