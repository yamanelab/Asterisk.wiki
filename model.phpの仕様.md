model.phpにはModelクラスが実装してある。
Modelクラスの詳細は以下の通り。
model.phpは仕様変更の可能性あり。

## メソッド

* getMemberList() : Array  
メンバーIDのリストを返す

* getMemberDetail($id) : Member  
メンバーIDに対応する詳細情報を返す(Memberクラスが別途定義されている)

* updateMember($id, $member) : void  
メンバーID($id)の詳細情報を$memberで更新する

* addMember($id, $member) : void  
メンバーID($id)で$memberを追加する

* removeMember($id) : void  
メンバーID($id)を削除する

## メモ

* ファイルはJSON形式でJSON_PATH(="member_data.json")に保存されている
* データの修正の度にデータ更新をしている

## サンプルコード

```
// モデルを取得する(この時点でファイルロードしてる)
$model = new Model();

// 全メンバーの名前書き出し
foreach($model->getMemberList() as $id) {
    $member = $model->getMemberDetail($id);
    echo $member->name;
}

// メンバー追加
$newMember = new Member("ID", "名前", "画像", "コメント", "入退出状況", "更新日時");
$model->addMember($newMember->id, $newMember);
```