# 開発イテレーションメモ

1. `develop`から`feature/xxx`を生やす
2. `feature/xxx`から`develop`へpull-requestを送る
3. `develop`に`feature/xxx`がマージされる
4. `develop`で、**手動で**、`manifest.json`と`package.json`のバージョンを変え、それをコミットし、`tag`もつける
5. `yarn run release`で、その`manifest.json`を含んだビルドをつくる（`demado.zip`）
6. これをリリースし、`tag`をpushし、リリースビルドをアップロードして完了
7. バックアップ的に`develop`を`master`へマージする

TODO: 4と6は、CircleCIにやらせてもいいかもしれない