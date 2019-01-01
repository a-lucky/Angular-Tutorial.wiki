# FlatとNested
https://stackoverflow.com/questions/51056159/material-nested-tree-that-support-drag-and-drop-for-angular-5  
https://docs.google.com/presentation/d/1BoJ-jq-O9zQHAps7LVciiiH9WI9dDqqv-LAlQ6iMh5o/edit#slide=id.g38348a6ff8_0_40  
- Flat Tree
    - Pros
        - Simpler virtual scrolling
        - Can handle lots of data

    - Cons
        - Needs flattener
        - Harder to setup
- Nested Tree
    - Pros
        - Easier to decorate
        - Easier to setup
    - Cons
        - Virtual scrolling is harder

# Angular.js
## angular-drag-and-drop-lists
https://github.com/marceljuenemann/angular-drag-and-drop-lists
- [Demo](http://marceljuenemann.github.io/angular-drag-and-drop-lists/demo)
- Nested方式
- アイテムとアイテムを包含できるコンポーネントがある
- アイテムはテーブルのように並べられる

## Angular UI Tree
https://github.com/angular-ui-tree/angular-ui-tree
- [Demo](http://angular-ui-tree.github.io/angular-ui-tree/)
- Nested方式
- データはネストしたJSONで管理
- ネストしたリストごとDrag and Drop可能
- ネストを展開したり閉じたりできる
- フィルタ機能もある

# Angular
## Angular Material
https://material.angular.io/cdk/drag-drop/overview
- ネストはできない
    - [スライド](https://docs.google.com/presentation/d/1BoJ-jq-O9zQHAps7LVciiiH9WI9dDqqv-LAlQ6iMh5o/edit#slide=id.g38348a6ff8_0_40)を見るとできそうな感じではあるが


## ng2-dnd-list
https://github.com/fjsc/ng2-dnd-list
- [Demo](https://fjsc.github.io/ng2-dnd-list/index.html#/simple-demo)
- angular-drag-and-drop-listsをAngular v2に対応させたもの

## angular-tree-component
https://www.npmjs.com/package/@docsource/angular-tree-component
- [Demo](https://angular2-tree.readme.io/docs)
- Flat方式
    - 子ノードは集合になっているようだが微妙
- ネストを展開したり閉じたりできる
- 子ノードしかDrag and DropするDemogがない
- IE11対応を明示

## ngx-drag-and-drop-lists
https://www.npmjs.com/package/ngx-drag-and-drop-lists
- [Demo](https://ngx-drag-and-drop-lists.herokuapp.com/)
- Nested方式
- angular-drag-and-drop-listsとほぼ同じ


## ngx-nestable
https://www.npmjs.com/package/ngx-nestable
- [Demo](https://cybercomet.github.io/ngx-nestable/)
- Nested方式
- jQueryのプラグイン NestableをAngular化した
- Angular UI Treeに現状一番近い
- データはネストしたJSONで管理
- ネストしたリストごとDrag and Drop可能
- ネストを展開したり閉じたりできる
- IE11で動作するか不明
- eventへの対応が微妙

## ngx-tree-dnd
https://www.npmjs.com/package/ngx-tree-dnd
- [Demo](https://ngx-tree-dnd.stackblitz.io/)
- Nested方式
- eventに対応
- デザインが微妙
- Drag and Drop操作に癖がある